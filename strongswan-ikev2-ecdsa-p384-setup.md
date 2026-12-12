# strongSwan IKEv2 VPN with Windows 11

Certificate authentication with ECDSA P-384 (no SHA-1)

Server: vpn.mycomp.co.nz (RHEL 10.3, charon-systemd)   |   Client: Windows 11 built-in IKEv2   |   11 December 2026

## 1. Summary

This guide records the setup that worked: a strongSwan IKEv2 server using certificate authentication, a Windows 11 machine connecting with the built-in VPN client, and an ECDSA P-384 certificate pair so that no SHA-1 signature is needed anywhere.

**Why ECDSA:** with an RSA client certificate, the Windows built-in client signed its IKE_AUTH with the legacy RSA method (it sent no signature-hash notify). As far as we could tell this is PKCS#1 with SHA-1, which the RHEL 10 OpenSSL policy blocks, so authentication failed with `signature validation failed`. ECDSA P-384 certificates avoid this without weakening any crypto policy.

| **Component** | **Choice** |
|---|---|
| Server OS / daemon | RHEL 10.3, `charon-systemd` (service `strongswan`), configured with `swanctl.conf` |
| Authentication | IKEv2, certificate (`pubkey`) on both sides; Windows uses a machine certificate |
| CA | RSA 4096 root `C=NZ, O=Mycomp, CN=strongSwan Root CA`, certificates signed with SHA-384 |
| Server certificate | ECDSA P-384, SAN `vpn.mycomp.co.nz`, EKU serverAuth |
| Client certificate | ECDSA P-384, SAN `win1.mycomp.co.nz`, EKU clientAuth, stored in Local Machine\Personal |
| IKE / ESP crypto | AES-256 (GCM or CBC), SHA-384 PRF, ECP384 DH group; ESP AES-256-GCM with ECP384 PFS |

## 2. Certificate authority (reference)

An RSA root CA already existed in this setup and was kept. The commands below show how it is created. Run them on a secure machine and keep the CA key offline. On RHEL the tool is invoked as `strongswan pki` (as `pki` on some other distributions).

```bash
strongswan pki --gen --type rsa --size 4096 --outform pem > strongswanRootCAKey.pem
strongswan pki --self --ca --lifetime 3652 --in strongswanRootCAKey.pem \
  --dn "C=NZ, O=Mycomp, CN=strongSwan Root CA" --digest sha384 \
  --outform pem > strongswanRootCACert.pem
chmod 600 strongswanRootCAKey.pem
```

Better practice is a dedicated intermediate CA used only to issue VPN client certificates, so other certificates from the same root cannot log in.

## 3. VPN server certificate (ECDSA P-384)

```bash
strongswan pki --gen --type ecdsa --size 384 --outform pem > vpnHostEcKey.pem
strongswan pki --req --type priv --in vpnHostEcKey.pem \
  --dn "C=NZ, O=Mycomp, CN=vpn.mycomp.co.nz" --san vpn.mycomp.co.nz \
  --outform pem > vpnHostEc.csr
strongswan pki --issue --cacert strongswanRootCACert.pem \
  --cakey strongswanRootCAKey.pem --type pkcs10 --in vpnHostEc.csr \
  --digest sha384 --flag serverAuth --lifetime 825 --outform pem \
  > vpnHostEcCert.pem
```

Windows requires the server certificate to carry the serverAuth EKU and the VPN hostname in its SAN. It accepts ECDSA only on the P-256 and P-384 curves, not P-521 or EdDSA.

## 4. Windows 11 client certificate (ECDSA P-384)

```bash
strongswan pki --gen --type ecdsa --size 384 --outform pem > win1EcKey.pem
strongswan pki --req --type priv --in win1EcKey.pem \
  --dn "C=NZ, O=Mycomp, CN=win1.mycomp.co.nz" --san win1.mycomp.co.nz \
  --outform pem > win1Ec.csr
strongswan pki --issue --cacert strongswanRootCACert.pem \
  --cakey strongswanRootCAKey.pem --type pkcs10 --in win1Ec.csr \
  --digest sha384 --flag clientAuth --lifetime 365 --outform pem \
  > win1EcCert.pem

openssl pkcs12 -export -inkey win1EcKey.pem -in win1EcCert.pem \
  -certfile strongswanRootCACert.pem -out win1Ec.pfx
```

Check any issued certificate before installing it:

```bash
openssl x509 -in win1EcCert.pem -noout -text | \
  grep -E "Public-Key|ASN1 OID|Signature Algorithm|Extended Key|DNS:"
```

Expect `secp384r1`, a 384-bit key, a SHA-384 signature, the correct DNS name, and TLS Web Client Authentication (client) or TLS Web Server Authentication (server). A 10-year client lifetime (3652 days) was used for testing; see section 11.

## 5. Install on the server

```bash
sudo cp vpnHostEcCert.pem /etc/strongswan/swanctl/x509/
sudo cp vpnHostEcKey.pem /etc/strongswan/swanctl/private/
sudo cp strongswanRootCACert.pem /etc/strongswan/swanctl/x509ca/
sudo chmod 600 /etc/strongswan/swanctl/private/vpnHostEcKey.pem
sudo restorecon -R /etc/strongswan/swanctl      # RHEL uses SELinux
sudo swanctl --load-creds
swanctl --list-certs
```

- The server does not need client certificates. Each client sends its own and the server checks it against the CA in `cacerts`. Do not leave old `win1` certificates in `/etc/strongswan/swanctl/x509/`.
- **OpenSSL plugin:** in this setup `/etc/strongswan/strongswan.d/charon/openssl.conf` had `load = no`, which caused `PRF_HMAC_SHA2_384 not supported`, `key derivation failed` and `found encrypted message, but no keys available`. Set `load = yes` and restart the service (`sudo systemctl restart strongswan`). A plugin change needs a restart, not just `swanctl --load-all`.
- The `tpm` plugin warning (`could not load libtss2-tcti-tabrmd.so.0`) and the missing `triplets.dat` message are harmless on hardware with no TPM and no EAP-SIM.
- `sudo dnf install tpm2-abrmd` may be required if `libtss2-tcti-tabrmd.so.0` is missing.

## 6. swanctl.conf

Recommended configuration for the Windows 11 setup. If your working file differs (the address pool, the `id` form), keep the values that matched your working setup.

```text
connections {
    ikev2-pubkey {
        version = 2
        proposals = aes256gcm16-prfsha384-curve25519-ecp384-modp3072,aes256-sha384-curve25519-ecp384-modp3072,aes256-sha384-modp2048
        pools = vpn-pool-ipv4
        fragmentation = yes
        dpd_delay = 30s
        local {
            auth = pubkey
            certs = vpnHostEcCert.pem
            id = vpn.mycomp.co.nz
        }
        remote {
            auth = pubkey
            cacerts = strongswanRootCACert.pem
            id = "C=NZ, O=Mycomp, CN=*"
            # revocation = ifuri   # enable once client certs carry a CRL URI
        }
        children {
            ikev2-pubkey {
                local_ts = 0.0.0.0/0
                dpd_action = clear
                rekey_time = 0s
                esp_proposals = aes256gcm16-curve25519-ecp384-modp3072,aes256-sha256-curve25519-ecp384-modp3072
            }
        }
    }
}

pools {
    vpn-pool-ipv4 {
        addrs = 10.10.10.0/27
        dns = 192.168.1.1
    }
}
```

- Rekeying is left at the defaults (about 4 hours for IKE and 1 hour for the child SA). If the tunnel drops at the first child rekey, set `rekey_time = 0s` in the child section only, so the client initiates it.
- No SHA-1, 3DES, MD5 or MODP-1024/2048 proposals. Remove any weak proposals added while testing, then run `swanctl --load-all` and reconnect to confirm.
- Use a pool outside your LAN range (an address inside `192.168.1.0/24` needs proxy ARP and can clash with client home networks). Push only the internal DNS server if you want internal names to resolve.
- Optional hardening: restrict `remote { id = ... }` to your organisation, for example `"C=NZ, O=Mycomp, CN=*"`. This was suggested but not tested here, so confirm it still matches your client certificates.

## 7. Server host and firewall (RHEL 10, firewalld)

These steps assume firewalld is running and `enp3s0` is the interface the clients connect to. Replace the interface name and the pool address `10.10.10.0/27` with yours. Run only one IKE daemon: `charon-systemd` (the `strongswan` service) for `swanctl.conf`, not `strongswan-starter`.

### 7.1 Kernel forwarding

```bash
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-sysctl.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward           # should print 1

Add followings to /etc/sysctl.d/99-sysctl.conf file:

net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0

```

### 7.2 Open the IKE ports

```bash
sudo firewall-cmd --state
ZONE=$(sudo firewall-cmd --get-zone-of-interface=enp3s0)
echo $ZONE
sudo firewall-cmd --permanent --zone=$ZONE --add-service=ipsec
sudo firewall-cmd --reload
sudo firewall-cmd --zone=$ZONE --query-service=ipsec     # should print yes
```

The `ipsec` service opens UDP 500 (IKE), UDP 4500 (NAT-T) and the ESP/AH protocols. If your firewalld has no `ipsec` service, or you prefer explicit rules, use these instead:

```bash
sudo firewall-cmd --permanent --zone=$ZONE --add-port=500/udp
sudo firewall-cmd --permanent --zone=$ZONE --add-port=4500/udp
sudo firewall-cmd --permanent --zone=$ZONE --add-protocol=esp
sudo firewall-cmd --reload
```

Windows moves from UDP 500 to UDP 4500 during the exchange, so both ports must be open. If the server sits behind another router or firewall, forward UDP 500 and 4500 to it there as well.

### 7.3 Let client traffic through and out to the LAN

```bash
sudo firewall-cmd --zone=$ZONE --list-all           # look for "forward: yes"
# only if it says "forward: no":
sudo firewall-cmd --permanent --zone=$ZONE --add-forward

# NAT the VPN pool (narrow rule, recommended):
sudo firewall-cmd --permanent --zone=$ZONE \
  --add-rich-rule='rule family="ipv4" source address="10.10.10.0/27" masquerade'
# or, for everything leaving this zone:
# sudo firewall-cmd --permanent --zone=$ZONE --add-masquerade

sudo firewall-cmd --reload
sudo firewall-cmd --zone=$ZONE --list-all
```

NAT is not needed if the LAN router has a route for the pool (10.10.10.0/27) pointing at this server. Without NAT or such a route, the tunnel comes up but clients cannot reach LAN hosts.

### 7.4 Start strongSwan and test

```bash
sudo systemctl enable --now strongswan
sudo swanctl --load-all
sudo tcpdump -ni enp3s0 udp port 500 or udp port 4500    # during a client attempt
```

In the capture you should see the client's IKE_SA_INIT arrive on port 500, the server's reply, and then IKE_AUTH on port 4500. If nothing arrives, the problem is in the firewall or network path and not in strongSwan.

### 7.5 If the connection still does not establish

```bash
sudo firewall-cmd --set-log-denied=all               # temporary
# reproduce the connection attempt, then:
sudo journalctl -k --since "10 minutes ago" | grep -iE "REJECT|DROP"
sudo firewall-cmd --set-log-denied=off               # turn logging off again

sudo ausearch -m avc -ts recent                      # SELinux denials
```

- **No packets in tcpdump:** an upstream router, ISP or cloud firewall is blocking UDP 500 and 4500, or the wrong interface or zone was used.
- **Packets arrive but charon logs nothing:** check `systemctl status strongswan` and that `swanctl --list-conns` shows `ikev2-pubkey`.
- **Tunnel up but no traffic:** recheck sections 7.1 and 7.3 (forwarding and NAT), then clamp TCP MSS if large transfers stall.

These firewalld commands follow the standard firewalld syntax and were not run on your RHEL 10.3 server, so adjust them to your zone layout.

## 8. Windows 11 client

Run these in an elevated PowerShell. Use the same scope for every command: add `-AllUserConnection` to all of them or to none, otherwise the IPsec settings are applied to a different profile and Windows falls back to its default proposal (AES-CBC-256 with MODP_2048).

### 8.1 Install the certificates

```powershell
Import-PfxCertificate -FilePath .\win1Ec.pfx `
  -CertStoreLocation Cert:\LocalMachine\My -Password (Read-Host -AsSecureString)
certutil -addstore -f Root .\strongswanRootCACert.pem
```

Make sure `Cert:\LocalMachine\My` holds exactly one `win1` certificate (remove any old RSA one) with a private key, and that the root CA is in `Cert:\LocalMachine\Root`.

### 8.2 Create the VPN profile and apply the crypto settings

```powershell
Add-VpnConnection -Name "MyComp VPN" -ServerAddress "vpn.mycomp.co.nz" `
  -TunnelType IKEv2 -AuthenticationMethod MachineCertificate `
  -EncryptionLevel Required -SplitTunneling $false

Set-VpnConnectionIPsecConfiguration -ConnectionName "MyComp VPN" `
  -AuthenticationTransformConstants GCMAES256 `
  -CipherTransformConstants GCMAES256 `
  -EncryptionMethod AES256 -IntegrityCheckMethod SHA384 `
  -DHGroup ECP384 -PfsGroup ECP384 -PassThru -Force
```

- `-DHGroup` and `-PfsGroup` set the key-exchange groups. They do not choose the certificate curve, and there is no client setting for that.
- `-EncryptionMethod AES256` matches the server's second IKE proposal (`aes256-sha384-ecp384`). `GCMAES256` is also accepted by the cmdlet and matches the first proposal, but it was not tested for the IKE SA here.
- `SHA384` is used as the PRF. The hostname in `-ServerAddress` must resolve and match the server certificate SAN.

### 8.3 Connect and verify

```powershell
Get-VpnConnection -ConnectionName "MyComp VPN"
rasdial "MyComp VPN"
rasdial "MyComp VPN" /disconnect
```

## 9. Verifying the tunnel

```bash
swanctl --list-sas       # negotiated IKE and child SA
swanctl --list-conns
swanctl --list-certs
swanctl --log            # live log while a client connects
```

In `--list-sas` look for AES-256, a SHA-384 PRF and ECP384. If it shows MODP_2048, the client is still using Windows' default proposal, so check the profile scope in section 8. Leave the tunnel up past the first child rekey (about an hour) to confirm it survives.

## 10. Troubleshooting notes from this setup

| **Symptom** | **Cause** | **Fix** |
|---|---|---|
| `received proposals unacceptable` / `N(NO_PROP)` | No overlap between the IKE proposals. The log line `received proposals:` shows what Windows sent. Windows defaults are AES-CBC-256 with SHA-1/256/384 and MODP_2048. | Apply the IPsec settings to the same profile Windows uses (section 8) and compare with the server `proposals`. |
| `PRF_HMAC_SHA2_384 not supported`, `key derivation failed`, `found encrypted message, but no keys available` | The `openssl` plugin was disabled (`load = no`), so charon could not derive keys. | Set `load = yes` in `openssl.conf`, then restart `strongswan`. |
| `signature validation failed`, `N(AUTH_FAILED)` with an RSA client cert | Windows' legacy RSA signature is SHA-1 as far as we could tell, and RHEL 10 blocks SHA-1 signatures (`openssl dgst -sha1 -sign` gave `invalid digest`). | Use ECDSA P-384 certificates, as in this guide. No policy change is needed. |
| Windows error 13806 | Windows found no suitable machine certificate: wrong store, no private key, missing clientAuth EKU, CA not trusted, or the profile not applied. | Check `Cert:\LocalMachine\My` and `\Root`, then recreate the profile and re-apply the IPsec settings. |
| Windows error 13801 | Server name does not match the certificate, or the serverAuth EKU is missing. | Put the hostname in the server SAN and add `--flag serverAuth`. |
| `tpm` plugin / `triplets.dat` messages | Plugins that need TPM or EAP-SIM files; the server has neither. | Harmless. Optionally set `load = no` for those plugins. |
| Client times out; no `received packet` lines in the server log | UDP 500 or 4500 is blocked by firewalld or an upstream firewall. | Section 7.2, then check with `tcpdump` (section 7.4). |
| Tunnel connects but no traffic reaches the LAN | IP forwarding, firewalld forwarding or NAT is missing. | Section 7.1 and 7.3. |
| Tunnel drops about an hour after connecting | Windows may reject server-initiated child rekeying. | Set `rekey_time = 0s` in the child section. |

## 11. Security notes and open items

- **SHA-1:** it was not re-enabled, either system-wide or for the strongswan service. The crypto policy is unchanged.
- **Client certificate lifetime:** 10 years is acceptable for testing but too long for production. Use a shorter lifetime, or publish a CRL, add its URI to the certificates and set `revocation = ifuri` so a lost machine can be cut off.
- **CA scope:** `cacerts` trusts everything the root signs. Use a dedicated issuing CA for VPN clients and/or restrict the client `id`.
- **Protect keys:** the CA key stays offline; `/etc/strongswan/swanctl/private` keys are mode 600. Import the client PFX without `-Exportable` so the key cannot be copied off the machine.
- **Not verified here:** exact `pki` option names on your version (run `strongswan pki --help` if one is rejected), the SELinux commands on RHEL 10.3, and the `GCMAES256` IKE variant. The commands in sections 3, 4 and 8 were run in this setup, and the connection worked. The firewalld commands in section 7 were not run on your server.
- **IPv6:** the config is IPv4 only, so IPv6 traffic from clients bypasses the tunnel. Add an IPv6 pool and `::/0`, or disable IPv6 on clients if that matters.
