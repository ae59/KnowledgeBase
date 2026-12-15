# User Guide: `exportInformaticaRolePrivileges.py`

## 1. Purpose

This script exports every **role** in an Informatica Intelligent Cloud Services (IICS) organisation, together with the **privileges** assigned to each role, into a formatted Excel workbook (`.xlsx`).

High-level flow:

1. Read connection settings from a YAML file.
2. Get an access token from Microsoft Entra ID (OAuth 2.0 password grant).
3. Exchange that token for an Informatica session ID (`loginOAuth`).
4. Fetch the list of roles.
5. Fetch the privileges for each role.
6. Write one row per role/privilege pair to Excel.

- **Script:** `src/exportInformaticaRolePrivileges.py`
- **Default config:** `in/informaticaRolePrivileges.yaml`
- **Output folder:** `out/`

> Note: the file name referenced in the request (`exportInformaticaRolePriviledges.py`) does not exist in the project. This guide covers `exportInformaticaRolePrivileges.py`, the closest match.

---

## 2. Prerequisites

| Requirement | Detail |
|---|---|
| Python | 3.x (the project's cached bytecode is for 3.14) |
| Packages | `requests`, `pyyaml`, `openpyxl` |
| Access | An Entra ID app registration and a user account that can sign in to Informatica via OAuth, with permission to read roles |
| Network | Access to `login.microsoftonline.com` and the Informatica Cloud URLs |

Install the packages:

```bash
pip install requests pyyaml openpyxl
```

---

## 3. How to Run

```bash
# Use the default config (in/informaticaRolePrivileges.yaml)
python src/exportInformaticaRolePrivileges.py

# Use a different config file
python src/exportInformaticaRolePrivileges.py path/to/otherConfig.yaml
```

Progress is printed as `[n/total] roleName`. At the end the script prints the number of rows written, the number of roles, and the output path, for example:

```
Wrote 1234 rows for 25 roles to ...\out\informaticaRolePrivileges.xlsx
```

---

## 4. Configuration File

All keys below are **required**. If any is missing or empty, the script stops with a `ValueError`.

| Key | Description |
|---|---|
| `baseUrl` | Informatica login/pod URL used for `loginOAuth` |
| `orgId` | Informatica organisation ID |
| `msLoginUrl` | Microsoft login base URL (`https://login.microsoftonline.com`) |
| `tenantId` | Entra ID tenant ID |
| `clientId` | Entra app registration (client) ID |
| `clientSecret` | Entra app client secret |
| `scope` | OAuth scope requested for the Informatica API |
| `grantType` | OAuth grant type (this script sends it as given; the sample uses `password`) |
| `username` | Service account user name |
| `password` | Service account password |
| `baseApiUrl` | Informatica REST API base URL (the `/saas` URL) |
| `rolesPath` | Roles endpoint path (e.g. `/public/core/v3/roles`) |
| `rolePrivilegesParameter` | Query string appended to the roles path. `{roleId}` is replaced with the role's ID |
| `outputFile` | Excel file name written into the `out/` folder |

> **Security warning:** the config file holds a client secret and a user password in plain text. Do not commit it to source control or share it. Consider rotating these credentials if the file has been shared, and storing secrets in environment variables or a vault.

---

## 5. Module-Level Constants

| Constant | Purpose |
|---|---|
| `PROJECT_DIR` | Project root (two levels above the script file) |
| `DEFAULT_CONFIG_FILE` | Default YAML config path |
| `OUT_DIR` | Output folder (`out/`) |
| `REQUEST_TIMEOUT_SECONDS` | HTTP timeout (60 seconds) for all requests |
| `REQUIRED_KEYS` | Config keys that must be present |
| `HEADERS` | Excel column titles |
| `ROLE_FIELDS` | Role attributes exported, in column order |
| `PRIVILEGE_FIELDS` | Privilege attributes exported, in column order |
| `HEADER_FILL`, `HEADER_FONT`, `THIN`, `BORDER` | Excel styling (dark-blue header, white bold text, thin grey borders) |

---

## 6. Function Reference (`def` blocks)

### 6.1 `loadConfig(configFile=DEFAULT_CONFIG_FILE)`

**What it does:** Reads the YAML configuration file and validates it.

- Opens the file as UTF-8 and parses it with `yaml.safe_load`. An empty file is treated as `{}`.
- Compares the result with `REQUIRED_KEYS`. Any key that is missing or has an empty value is collected.
- Raises `ValueError` listing the missing keys; otherwise returns the config as a dictionary.

**Input:** path to the YAML file (defaults to `in/informaticaRolePrivileges.yaml`).
**Output:** `dict` of settings.

---

### 6.2 `getEntraAccessToken(config)`

**What it does:** Authenticates against Microsoft Entra ID and returns an OAuth access token.

- Builds the URL `{msLoginUrl}/{tenantId}/oauth2/v2.0/token`.
- Sends a form-encoded POST with `client_id`, `client_secret`, `scope`, `grant_type`, `username` and `password`.
- Raises `RuntimeError` if the HTTP status is not successful (the status code and response body are included), or if the response has no `access_token`.

**Input:** config dictionary.
**Output:** access token string.

---

### 6.3 `getInformaticaSession(config, accessToken)`

**What it does:** Logs in to Informatica using the Entra token and returns a session ID.

- POSTs JSON `{orgId, oauthToken}` to `{baseUrl}/ma/api/v2/user/loginOAuth`.
- Raises `RuntimeError` on a failed response or when `icSessionId` is missing.
- Returns the session ID and the `serverUrl` from the response.

**Input:** config dictionary, Entra access token.
**Output:** tuple `(sessionId, serverUrl)`.

> `serverUrl` is returned but not used by `main()`. The API calls use `baseApiUrl` from the config instead.

---

### 6.4 `getJson(url, sessionId, description)`

**What it does:** Generic helper for authenticated GET calls to Informatica.

- Sends a GET with JSON headers and the `INFA-SESSION-ID` header.
- Raises `RuntimeError` on a failed response. The `description` text (e.g. `roles`) is used in the error message so you can see which call failed.
- Returns the parsed JSON body.

**Input:** full URL, session ID, short description for error messages.
**Output:** parsed JSON (`list` or `dict`).

---

### 6.5 `getRoles(config, sessionId)`

**What it does:** Retrieves the list of all roles.

- Builds the URL `{baseApiUrl}{rolesPath}` and calls `getJson`.

**Output:** list of role objects. The list does not contain the privileges (the script fetches them separately).

---

### 6.6 `getRoleWithPrivileges(config, sessionId, roleId)`

**What it does:** Retrieves one role together with its privileges.

- Replaces `{roleId}` in `rolePrivilegesParameter` with the real role ID.
- Calls `{baseApiUrl}{rolesPath}{parameter}` (for example `...?q=roleId==<id>&expand=privileges`).
- Returns the first element of the result, or `None` if the result is empty.

**Input:** config, session ID, role ID.
**Output:** a role dictionary including a `privileges` list, or `None`.

---

### 6.7 `buildRows(config, sessionId, roles)`

**What it does:** Turns the roles into a flat table, one row per role/privilege combination.

For each role:

1. Prints progress `[index/total] roleName`.
2. Calls `getRoleWithPrivileges`. If that returns nothing, it falls back to the role from the list.
3. Extracts the role fields in the order of `ROLE_FIELDS`.
4. If the role has **no privileges**, adds one row with the role values and blank privilege columns, so the role still appears in the report.
5. Otherwise adds one row per privilege, with the role values repeated and the privilege values taken from `PRIVILEGE_FIELDS`.

**Output:** list of rows (each a list matching `HEADERS`).

Note that this makes one API call per role, so run time grows with the number of roles.

---

### 6.8 `writeExcel(rows, outputFile)`

**What it does:** Creates and saves the formatted Excel workbook.

- Creates a workbook with a sheet named **Role Privileges** and writes `HEADERS` as the first row.
- Formats the header row (dark-blue fill, white bold font, centred, bordered).
- Appends all data rows and adds thin borders to the data cells.
- Auto-sizes each column to its longest value plus 2 characters, capped at 80.
- Freezes the header row (`A2`) and enables an auto-filter over the whole range.
- Creates `out/` if it does not exist and saves the file there.

**Input:** list of rows, output file name.
**Output:** `Path` of the saved file.

An existing file with the same name is overwritten. If it is open in Excel the save will fail.

---

### 6.9 `main()`

**What it does:** Entry point that runs the whole process in order.

1. Uses the first command-line argument as the config file, or the default if none is given.
2. `loadConfig` → validate settings.
3. `getEntraAccessToken` → Entra token.
4. `getInformaticaSession` → Informatica session ID.
5. `getRoles` → role list.
6. `buildRows` → flattened rows.
7. `writeExcel` → save the workbook.
8. Prints a summary line.

It runs only when the file is executed directly (`if __name__ == "__main__":`), not when imported.

---

## 7. Function Call Flow

```
main
 ├── loadConfig
 ├── getEntraAccessToken
 ├── getInformaticaSession
 ├── getRoles ──────────────► getJson
 ├── buildRows
 │     └── getRoleWithPrivileges ─► getJson   (once per role)
 └── writeExcel
```

---

## 8. Output Format

One sheet, **Role Privileges**, with these columns:

| Column | Source field | Level |
|---|---|---|
| Role id | `id` | Role |
| Role name | `roleName` | Role |
| Role display name | `displayName` | Role |
| Description | `description` | Role |
| Display description | `displayDescription` | Role |
| System role | `systemRole` | Role |
| Status | `status` | Role |
| Privilege id | `id` | Privilege |
| Privilege name | `name` | Privilege |
| Privilege description | `description` | Privilege |
| Privilege service | `service` | Privilege |
| Privilege status | `status` | Privilege |

Role columns repeat on every privilege row of that role. Roles without privileges show blank privilege columns.

---

## 9. Troubleshooting

| Message / symptom | Likely cause | Action |
|---|---|---|
| `Missing values in <file>: ...` | A required key is missing or empty | Complete the YAML file |
| `Entra token request failed (400/401...)` | Wrong tenant, client ID/secret, scope, credentials, or the account requires MFA (password grant doesn't support it) | Check the response text printed in the error |
| `Entra response did not contain an access_token` | Unexpected token response | Check the app registration and scope |
| `Informatica loginOAuth failed ...` | Wrong `orgId` or `baseUrl`, or the user is not mapped in Informatica | Verify the org and user setup |
| `Informatica roles request failed ...` | Wrong `baseApiUrl` / `rolesPath`, or insufficient rights | Confirm the pod URL and the user's permissions |
| `PermissionError` when saving | The output Excel file is open | Close it and re-run |
| `FileNotFoundError` for config | Wrong path passed on the command line | Check the path |

---

## 10. Limitations

- The script performs no retries or pagination. Every request uses a 60-second timeout and any failure stops the run.
- Roles are processed sequentially, one request each.
- Credentials are stored in plain text in the YAML file.
- Only the role and privilege fields listed in `ROLE_FIELDS` and `PRIVILEGE_FIELDS` are exported. To export more, add them there and to `HEADERS` in matching order.

---

## 11. Appendix A: Configuration File (`in/informaticaRolePrivileges.yaml`)

> Sensitive values (`username`, `password` and `clientSecret`) are masked in this document.

```yaml
baseUrl: https://dm-ap.informaticacloud.com
orgId: 9WQUYudL6cpjp7piBVYZMv
msLoginUrl: https://login.microsoftonline.com
tenantId: e40c4f52-99bd-4d4f-bf7e-d001a2ca6556
clientId: a1353fcf-5f99-4711-9822-afcb47d32fa3
clientSecret: ********
scope: api://9WQUYudL6cpjp7piBVYZMv.dm-ap.informaticacloud.com/Custom.Read
grantType: password
username: ********
password: ********
baseApiUrl: https://apse1.dm-ap.informaticacloud.com/saas
rolesPath: /public/core/v3/roles
rolePrivilegesParameter: ?q=roleId=={roleId}&expand=privileges
outputFile: informaticaRolePrivileges.xlsx

```

---

## 12. Appendix B: Full Source Code (`src/exportInformaticaRolePrivileges.py`)

```python
import sys
from pathlib import Path

import requests
import yaml
from openpyxl import Workbook
from openpyxl.styles import Alignment, Border, Font, PatternFill, Side
from openpyxl.utils import get_column_letter

PROJECT_DIR = Path(__file__).resolve().parent.parent
DEFAULT_CONFIG_FILE = PROJECT_DIR / "in" / "informaticaRolePrivileges.yaml"
OUT_DIR = PROJECT_DIR / "out"
REQUEST_TIMEOUT_SECONDS = 60
REQUIRED_KEYS = [
	"baseUrl", "orgId", "msLoginUrl", "tenantId", "clientId",
	"clientSecret", "scope", "grantType", "username", "password",
	"baseApiUrl", "rolesPath", "rolePrivilegesParameter", "outputFile",
]

HEADERS = [
	"Role id", "Role name", "Role display name", "Description", "Display description",
	"System role", "Status", "Privilege id", "Privilege name", "Privilege description",
	"Privilege service", "Privilege status",
]
ROLE_FIELDS = ["id", "roleName", "displayName", "description", "displayDescription", "systemRole", "status"]
PRIVILEGE_FIELDS = ["id", "name", "description", "service", "status"]
HEADER_FILL = PatternFill("solid", fgColor="1F4E78")
HEADER_FONT = Font(bold=True, color="FFFFFF")
THIN = Side(style="thin", color="BFBFBF")
BORDER = Border(left=THIN, right=THIN, top=THIN, bottom=THIN)


def loadConfig(configFile=DEFAULT_CONFIG_FILE):
	with open(configFile, "r", encoding="utf-8") as f:
		config = yaml.safe_load(f) or {}
	missing = [key for key in REQUIRED_KEYS if not config.get(key)]
	if missing:
		raise ValueError(f"Missing values in {configFile}: {', '.join(missing)}")
	return config


def getEntraAccessToken(config):
	url = f"{config['msLoginUrl'].rstrip('/')}/{config['tenantId']}/oauth2/v2.0/token"
	payload = {
		"client_id": config["clientId"],
		"client_secret": config["clientSecret"],
		"scope": config["scope"],
		"grant_type": config["grantType"],
		"username": config["username"],
		"password": config["password"],
	}
	response = requests.post(url, data=payload, timeout=REQUEST_TIMEOUT_SECONDS)
	if not response.ok:
		raise RuntimeError(f"Entra token request failed ({response.status_code}): {response.text}")
	accessToken = response.json().get("access_token")
	if not accessToken:
		raise RuntimeError("Entra response did not contain an access_token")
	return accessToken


def getInformaticaSession(config, accessToken):
	url = f"{config['baseUrl'].rstrip('/')}/ma/api/v2/user/loginOAuth"
	headers = {"Content-Type": "application/json", "Accept": "application/json"}
	payload = {"orgId": config["orgId"], "oauthToken": accessToken}
	response = requests.post(url, json=payload, headers=headers, timeout=REQUEST_TIMEOUT_SECONDS)
	if not response.ok:
		raise RuntimeError(f"Informatica loginOAuth failed ({response.status_code}): {response.text}")
	user = response.json()
	sessionId = user.get("icSessionId")
	if not sessionId:
		raise RuntimeError("Informatica response did not contain an icSessionId")
	return sessionId, user.get("serverUrl")


def getJson(url, sessionId, description):
	headers = {
		"Content-Type": "application/json",
		"Accept": "application/json",
		"INFA-SESSION-ID": sessionId,
	}
	response = requests.get(url, headers=headers, timeout=REQUEST_TIMEOUT_SECONDS)
	if not response.ok:
		raise RuntimeError(f"Informatica {description} request failed ({response.status_code}): {response.text}")
	return response.json()


def getRoles(config, sessionId):
	url = f"{config['baseApiUrl'].rstrip('/')}{config['rolesPath']}"
	return getJson(url, sessionId, "roles")


def getRoleWithPrivileges(config, sessionId, roleId):
	parameter = config["rolePrivilegesParameter"].replace("{roleId}", roleId)
	url = f"{config['baseApiUrl'].rstrip('/')}{config['rolesPath']}{parameter}"
	result = getJson(url, sessionId, f"role privileges (roleId {roleId})")
	return result[0] if result else None


def buildRows(config, sessionId, roles):
	rows = []
	for index, listedRole in enumerate(roles, start=1):
		roleId = listedRole["id"]
		print(f"[{index}/{len(roles)}] {listedRole.get('roleName')}")
		role = getRoleWithPrivileges(config, sessionId, roleId) or listedRole
		roleValues = [role.get(field) for field in ROLE_FIELDS]
		privileges = role.get("privileges") or []
		if not privileges:
			rows.append(roleValues + [None] * len(PRIVILEGE_FIELDS))
		for privilege in privileges:
			rows.append(roleValues + [privilege.get(field) for field in PRIVILEGE_FIELDS])
	return rows


def writeExcel(rows, outputFile):
	wb = Workbook()
	ws = wb.active
	ws.title = "Role Privileges"
	ws.append(HEADERS)
	for cell in ws[1]:
		cell.fill = HEADER_FILL
		cell.font = HEADER_FONT
		cell.alignment = Alignment(horizontal="center", vertical="center")
		cell.border = BORDER
	for row in rows:
		ws.append(row)
	for row in ws.iter_rows(min_row=2):
		for cell in row:
			cell.border = BORDER
	for index in range(1, len(HEADERS) + 1):
		maxLength = max(len(str(cell.value or "")) for cell in ws[get_column_letter(index)])
		ws.column_dimensions[get_column_letter(index)].width = min(maxLength + 2, 80)
	ws.freeze_panes = "A2"
	ws.auto_filter.ref = ws.dimensions
	OUT_DIR.mkdir(parents=True, exist_ok=True)
	outputPath = OUT_DIR / outputFile
	wb.save(outputPath)
	return outputPath


def main():
	configFile = Path(sys.argv[1]) if len(sys.argv) > 1 else DEFAULT_CONFIG_FILE
	config = loadConfig(configFile)
	accessToken = getEntraAccessToken(config)
	sessionId, serverUrl = getInformaticaSession(config, accessToken)
	roles = getRoles(config, sessionId)
	rows = buildRows(config, sessionId, roles)
	outputPath = writeExcel(rows, config["outputFile"])
	print(f"Wrote {len(rows)} rows for {len(roles)} roles to {outputPath}")


if __name__ == "__main__":
	main()

```
