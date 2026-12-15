# User Guide: `exportOrganisationBe.py`

## 1. Purpose

`exportOrganisationBe.py` reads an Informatica MDM **Business Entity** definition (a `.dat` JSON file) from an Azure DevOps Git repository and produces an **Excel workbook** that documents every attribute of that entity.

In short:

1. Authenticate to Azure DevOps.
2. Find the `.dat` file whose `rootGuid` matches the Business Entity you want.
3. Download it to a local `in` folder.
4. Convert its field hierarchy into an `.xlsx` file in a local `out` folder: one **Summary** sheet plus one sheet per field group.

## 2. Prerequisites

| Requirement | Details |
|---|---|
| Python | Python 3 (standard library plus the packages below) |
| `openpyxl` | Required. `pip install openpyxl` |
| `azure-identity` | Only needed if no PAT is set (interactive browser sign-in). `pip install azure-identity` |
| Azure DevOps access | Read access to the repository configured in the script (see section 3) |
| Network | Access to `https://dev.azure.com` |

### Authentication options

The script tries these in order:

1. **Personal Access Token (PAT)**: set one of these environment variables (checked in this order):
   - `AZURE_DEVOPS_EXT_PAT`
   - `ADO_PAT`
   - `AZURE_DEVOPS_PAT`

   The PAT needs the **Code (Read)** scope.
2. **Interactive browser sign-in** via `azure-identity` (`InteractiveBrowserCredential`), used only if no PAT variable is set.

If neither is available, the script stops with a message explaining what to set or install.

Example (PowerShell):

```powershell
$env:AZURE_DEVOPS_EXT_PAT = "<your-pat>"
python src\exportOrganisationBe.py
```

## 3. Configuration

Settings are constants at the top of the script. Edit them to point at a different source.

| Constant | Current value | Meaning |
|---|---|---|
| `ROOT_GUID` | `c360_organization_1790640643461` | Default Business Entity to export |
| `ADO_ORG` | `MSD-Production` | Azure DevOps organisation |
| `ADO_PROJECT` | `Enterprise-Data-Management` | Azure DevOps project |
| `ADO_REPO` | `informatica_iics` | Git repository |
| `ADO_BRANCH` | `development` | Branch that is read |
| `BE_FOLDER` | `/Explore/M1 MDM Configuration/Business Entity` | Repo folder containing the `.dat` files |
| `ADO_RESOURCE_ID` | `499b84ac-1321-427f-aa17-267ca6975798` | Azure DevOps resource ID used when requesting a browser-sign-in token |
| `PAT_ENV_VARS` | see section 2 | Environment variables searched for a PAT |
| `IN_DIR` / `OUT_DIR` | `<project>/in`, `<project>/out` | Download and output folders (`<project>` is the parent of the folder containing the script) |

Styling constants (`HEADERS`, `HEADER_FILL`, `HEADER_FONT`, `DISABLED_FONT`, `THIN`, `BORDER`) control the column headings and the look of the workbook.

## 4. How to run

```text
python src\exportOrganisationBe.py [rootGuid]
```

- **No argument**: exports the entity defined by `ROOT_GUID`.
- **With an argument**: the first command-line argument overrides `ROOT_GUID`.

Example:

```text
python src\exportOrganisationBe.py c360_organization_1790640643461
```

### What you get

- Downloaded source: `in/<name>.dat` (the matching file only; the `in` folder is created if missing).
- Output workbook: `out/<EntityNameWithoutSpaces>_BusinessEntity_Attributes.xlsx` (the `out` folder is created if missing).
- Console messages: `Downloaded <path> -> <local file>` and `Saved <file> with N group sheets`.

## 5. Output workbook layout

### Summary sheet

- Title, then entity name, entity GUID, description and source location.
- A table listing each sheet: **Sheet** (hyperlink), **Group Path**, **Group Label**, **Attribute Count**, **Group Allows Many**, **Group Disabled**, **System Group**.
- A **Notes** section at the bottom.

### One sheet per group

The first sheet covers the **root-level** fields. Every field group (including nested groups) gets its own sheet, named after the group path with `.` replaced by `_`. Each sheet has:

- Row 1: group path (title). Row 2: label and flags (`allows many`, `disabled`, `system`).
- Row 4: column headers. Data starts at row 5, with frozen headers and filters.
- Columns:

| Column | Source field in the `.dat` JSON |
|---|---|
| Position | `position` |
| Attribute Name | `name` |
| Label | `label.en` |
| Type | Part of `eClass` after `#//`, with the text `Field` removed (e.g. `TextField` becomes `Text`) |
| Length | `length` |
| Mandatory | `mandatory` (Y/N) |
| Allow Many | `allowMany` (Y/N) |
| Disabled | `disabled` (Y/N) |
| System Field | `systemField` (Y/N) |
| Default Value | `defaultValue` |
| Lookup Reference Entity | GUID extracted from `codeField.$ref` |

- Disabled fields are shown in grey italic text, and the tab of a disabled group is grey (others are dark blue).

## 6. Function reference

### Class `NoRedirect`

**`NoRedirect.redirect_request(self, req, fp, code, msg, headers, newurl)`**
Subclass of `urllib.request.HTTPRedirectHandler` that always returns `None`, so HTTP redirects are **not followed**. This matters because Azure DevOps answers an unauthenticated request with a redirect to a sign-in page. Blocking it lets the script detect a credential problem instead of silently downloading a login page.

### Authentication and HTTP

**`getAuthHeader()`**
Builds the HTTP `Authorization` header.
- If a PAT is found in one of the `PAT_ENV_VARS`, returns a `Basic` header (Base64 of `:<pat>`).
- Otherwise imports `azure-identity`, opens an interactive browser sign-in, requests a token for `ADO_RESOURCE_ID` and returns a `Bearer` header.
- If `azure-identity` is not installed, exits with an explanatory message.

**`adoGet(endpoint, params, headers)`**
Performs a GET against the Azure DevOps Git REST API for the configured organisation, project and repository (`.../_apis/git/repositories/<repo>/<endpoint>`).
- Adds the branch (`versionDescriptor.version` = `ADO_BRANCH`, type `branch`) and `api-version=7.1` to the query.
- Uses the `NoRedirect` opener.
- Returns the raw response bytes.
- On HTTP 301, 302, 203, 401 or 403, exits with a message that the credentials were rejected and that the PAT needs Code (Read) scope. Any other HTTP error exits with the status code and the URL.

### Retrieving the Business Entity

**`listDatFiles(headers)`**
Lists the items directly inside `BE_FOLDER` (`recursionLevel=OneLevel`) and returns the paths of the non-folder items that end with `.dat`.

**`fetchBusinessEntity(rootGuid)`**
Finds and downloads the requested entity.
1. Gets credentials with `getAuthHeader()`.
2. Lists `.dat` files with `listDatFiles()`.
3. Downloads each file in turn and parses it as JSON (decoding with `utf-8-sig` to handle a byte-order mark).
4. When a file's `rootGuid` equals the requested `rootGuid`, saves the raw file into `IN_DIR`, prints a message and returns the parsed data.
5. If no file matches, exits with an error that lists every file checked and its `rootGuid`.

### Reading the field structure

**`refName(ref)`**
Takes a reference object (such as `codeField`) and returns the text between `guid='` and the next `'` in its `$ref` value. Returns an empty string if the reference is empty or has no GUID. Used to fill the *Lookup Reference Entity* column.

**`fieldRow(f)`**
Converts one field definition into one spreadsheet row (a list of 11 values matching `HEADERS`). It derives the type from `eClass`, converts boolean flags to `Y`/`N`, reads the English label and calls `refName()` for the lookup reference.

**`collect(fields, path, groups, order)`**
Recursive walk of the field tree.
- `groups` is a dictionary keyed by group path (root = `"Root"`); each value holds the group's `meta` (its field definition) and its `rows`.
- `order` records the order in which groups are found (this becomes the sheet order).
- For a plain field, adds a row to the current group.
- For a field whose `eClass` ends with `FieldGroup`, adds a row for the group in the parent, registers a new group with the path `parent.child`, then recurses into its child fields.

### Building the Excel file

**`sheetName(name, used)`**
Creates a valid, unique worksheet name: replaces `.` with `_`, truncates to 31 characters (Excel's limit), and appends `_2`, `_3`... if the name is already in the `used` set.

**`writeSheet(ws, title, subtitle, rows)`**
Fills one group worksheet: title and subtitle, styled header row, data rows with borders (grey italic for disabled rows), auto-sized column widths (between 10 and 50), frozen header and an auto-filter.

**`main()`**
Entry point. Takes the entity GUID from the first command-line argument (or `ROOT_GUID`), calls `fetchBusinessEntity()` and then `buildWorkbook()`.

**`buildWorkbook(data, rootGuid)`**
Builds and saves the workbook.
1. Reads the entity payload from `data["exportedMetadataObjects"][rootGuid]["payload"]` and sets the output file name.
2. Calls `collect()` to gather all groups.
3. Creates the **Summary** sheet (entity details, group table with hyperlinks, notes).
4. Creates one sheet per group using `writeSheet()` and sets the tab colour.
5. Creates `OUT_DIR` if needed, saves the file and prints the result.

### Script guard

`if __name__ == "__main__": main()` runs `main()` only when the file is executed directly, not when it is imported.

## 7. Troubleshooting

| Message / symptom | Likely cause and action |
|---|---|
| `No credentials. Set a PAT ...` | No PAT variable is set and `azure-identity` is not installed. Set `AZURE_DEVOPS_EXT_PAT` or run `pip install azure-identity`. |
| `Azure DevOps rejected the credentials (HTTP ...)` | PAT is missing, expired, for a different organisation, or lacks Code (Read) scope. |
| `Azure DevOps request failed: HTTP ...` | Wrong organisation, project, repository, branch or folder in the constants, or a service problem. The URL is printed. |
| `No .dat file in <folder> has rootGuid '<guid>'` | The GUID is wrong or the entity is not in `BE_FOLDER` on the configured branch. The error lists the `rootGuid` of every file found. |
| `KeyError` in `buildWorkbook` | The downloaded file has no `exportedMetadataObjects[<rootGuid>]` entry (a different file structure than the script expects). |
| `ModuleNotFoundError: openpyxl` | Run `pip install openpyxl`. |

## 8. Notes and limitations

Stated by the script (also written into the Summary sheet):

- *Length* applies to Text fields only. Lookup fields take their length from the referenced reference entity, which is not resolved.
- Greyed italic rows are disabled fields or groups.
- System field templates applied to groups (for example `b360.entityXrefSourceLastUpdateDate`) are not expanded.

Observations from reading the code (the script was **not run** while preparing this guide, so these are not confirmed against real data):

- **Type value for groups.** `fieldRow()` removes the text `Field` from the `eClass` name, so a group's type would become `Group`, not `FieldGroup`. The two comparisons against `"FieldGroup"` (the default-value condition in `fieldRow()` and the `leafCount` calculation in `buildWorkbook()`) would therefore never be false. As a result, the Summary's **Attribute Count** likely includes child-group rows as well as leaf attributes. If a count of leaf attributes only is required, compare against `"Group"` instead.
- **Every run downloads files until a match is found.** `fetchBusinessEntity()` downloads each `.dat` file in the folder one at a time, so run time grows with the number of files before the match.
- **Sheet names.** `sheetName()` handles length, `.` and duplicates but does not remove other characters that Excel disallows in sheet names (such as `: \ / ? * [ ]`).
- **Code-style note.** The script uses tab indentation and camelCase names, consistent with the project guidelines.

---

## Appendix: Source code (`src/exportOrganisationBe.py`)

```python
import base64
import json
import os
import sys
import urllib.error
import urllib.parse
import urllib.request
from pathlib import Path
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.utils import get_column_letter

# Change this to export a different business entity (an optional first command-line argument overrides it)
ROOT_GUID = "c360_organization_1790640643461"

ADO_ORG = "MSD-Production"
ADO_PROJECT = "Enterprise-Data-Management"
ADO_REPO = "informatica_iics"
ADO_BRANCH = "development"
BE_FOLDER = "/Explore/M1 MDM Configuration/Business Entity"
ADO_RESOURCE_ID = "499b84ac-1321-427f-aa17-267ca6975798"
PAT_ENV_VARS = ["AZURE_DEVOPS_EXT_PAT", "ADO_PAT", "AZURE_DEVOPS_PAT"]

PROJECT_DIR = Path(__file__).resolve().parent.parent
IN_DIR = PROJECT_DIR / "in"
OUT_DIR = PROJECT_DIR / "out"

HEADERS = ["Position", "Attribute Name", "Label", "Type", "Length", "Mandatory", "Allow Many", "Disabled", "System Field", "Default Value", "Lookup Reference Entity"]
HEADER_FILL = PatternFill("solid", fgColor="1F4E78")
HEADER_FONT = Font(bold=True, color="FFFFFF")
DISABLED_FONT = Font(color="808080", italic=True)
THIN = Side(style="thin", color="BFBFBF")
BORDER = Border(left=THIN, right=THIN, top=THIN, bottom=THIN)


class NoRedirect(urllib.request.HTTPRedirectHandler):
	def redirect_request(self, req, fp, code, msg, headers, newurl):
		return None


def getAuthHeader():
	for envVar in PAT_ENV_VARS:
		pat = os.environ.get(envVar)
		if pat:
			token = base64.b64encode((":" + pat).encode("utf-8")).decode("ascii")
			return {"Authorization": "Basic " + token}
	try:
		from azure.identity import InteractiveBrowserCredential
	except ImportError:
		raise SystemExit("No credentials. Set a PAT (Code: Read) in the environment variable " + PAT_ENV_VARS[0] + ", or run: pip install azure-identity")
	credential = InteractiveBrowserCredential()
	token = credential.get_token(ADO_RESOURCE_ID + "/.default").token
	return {"Authorization": "Bearer " + token}


def adoGet(endpoint, params, headers):
	baseUrl = "https://dev.azure.com/" + ADO_ORG + "/" + ADO_PROJECT + "/_apis/git/repositories/" + ADO_REPO + "/" + endpoint
	query = urllib.parse.urlencode({**params, "versionDescriptor.version": ADO_BRANCH, "versionDescriptor.versionType": "branch", "api-version": "7.1"})
	opener = urllib.request.build_opener(NoRedirect)
	try:
		with opener.open(urllib.request.Request(baseUrl + "?" + query, headers=headers)) as resp:
			return resp.read()
	except urllib.error.HTTPError as err:
		if err.code in (301, 302, 203, 401, 403):
			raise SystemExit("Azure DevOps rejected the credentials (HTTP " + str(err.code) + "). Check the PAT has Code (Read) scope for " + ADO_ORG)
		raise SystemExit("Azure DevOps request failed: HTTP " + str(err.code) + " " + err.reason + " - " + baseUrl + "?" + query)


def listDatFiles(headers):
	raw = adoGet("items", {"scopePath": BE_FOLDER, "recursionLevel": "OneLevel"}, headers)
	items = json.loads(raw)["value"]
	return [i["path"] for i in items if not i.get("isFolder") and i["path"].endswith(".dat")]


def fetchBusinessEntity(rootGuid):
	headers = getAuthHeader()
	found = []
	for path in listDatFiles(headers):
		raw = adoGet("items", {"path": path, "download": "true"}, headers)
		data = json.loads(raw.decode("utf-8-sig"))
		found.append(path.rsplit("/", 1)[-1] + " -> " + str(data.get("rootGuid")))
		if data.get("rootGuid") == rootGuid:
			IN_DIR.mkdir(exist_ok=True)
			datFile = IN_DIR / path.rsplit("/", 1)[-1]
			datFile.write_bytes(raw)
			print("Downloaded", path, "->", datFile)
			return data
	raise SystemExit("No .dat file in " + BE_FOLDER + " has rootGuid '" + rootGuid + "'. Found:\n  " + "\n  ".join(found))


def refName(ref):
	if not ref:
		return ""
	value = ref.get("$ref", "")
	marker = "guid='"
	if marker in value:
		start = value.index(marker) + len(marker)
		return value[start:value.index("'", start)]
	return ""


def fieldRow(f):
	fieldType = f["eClass"].split("#//")[1].replace("Field", "")
	return [
		f.get("position"),
		f["name"],
		f.get("label", {}).get("en", ""),
		fieldType,
		f.get("length"),
		"Y" if f.get("mandatory") else "N",
		"Y" if f.get("allowMany") else "N",
		"Y" if f.get("disabled") else "N",
		"Y" if f.get("systemField") else "N",
		f.get("defaultValue") if fieldType != "FieldGroup" else None,
		refName(f.get("codeField")),
	]


def collect(fields, path, groups, order):
	rootKey = path or "Root"
	if rootKey not in groups:
		groups[rootKey] = {"meta": None, "rows": []}
		order.append(rootKey)
	for f in fields:
		if f["eClass"].endswith("FieldGroup"):
			childPath = path + "." + f["name"] if path else f["name"]
			groups.setdefault(childPath, {"meta": None, "rows": []})
			groups[childPath]["meta"] = f
			if childPath not in order:
				order.append(childPath)
			groups[rootKey]["rows"].append(fieldRow(f))
			collect(f["field"], childPath, groups, order)
		else:
			groups[rootKey]["rows"].append(fieldRow(f))


def sheetName(name, used):
	clean = name.replace(".", "_")[:31]
	base = clean
	i = 2
	while clean in used:
		clean = base[:28] + "_" + str(i)
		i += 1
	used.add(clean)
	return clean


def writeSheet(ws, title, subtitle, rows):
	ws["A1"] = title
	ws["A1"].font = Font(bold=True, size=14)
	ws["A2"] = subtitle
	ws["A2"].font = Font(italic=True, color="595959")
	for c, h in enumerate(HEADERS, 1):
		cell = ws.cell(row=4, column=c, value=h)
		cell.fill = HEADER_FILL
		cell.font = HEADER_FONT
		cell.alignment = Alignment(horizontal="center", vertical="center")
		cell.border = BORDER
	for r, row in enumerate(rows, 5):
		isDisabled = row[7] == "Y"
		for c, v in enumerate(row, 1):
			cell = ws.cell(row=r, column=c, value=v)
			cell.border = BORDER
			if isDisabled:
				cell.font = DISABLED_FONT
	for c in range(1, len(HEADERS) + 1):
		width = max(len(str(ws.cell(row=rr, column=c).value or "")) for rr in range(4, 5 + len(rows)))
		ws.column_dimensions[get_column_letter(c)].width = min(max(width + 3, 10), 50)
	ws.freeze_panes = "A5"
	ws.auto_filter.ref = "A4:" + get_column_letter(len(HEADERS)) + str(4 + len(rows))


def main():
	rootGuid = sys.argv[1] if len(sys.argv) > 1 else ROOT_GUID
	data = fetchBusinessEntity(rootGuid)
	buildWorkbook(data, rootGuid)


def buildWorkbook(data, rootGuid):
	be = data["exportedMetadataObjects"][rootGuid]["payload"]
	outFile = OUT_DIR / (be["name"].replace(" ", "") + "_BusinessEntity_Attributes.xlsx")
	groups = {}
	order = []
	collect(be["field"], "", groups, order)

	wb = Workbook()
	used = set()

	summary = wb.active
	summary.title = "Summary"
	used.add("Summary")
	sheetNames = {}
	for key in order:
		sheetNames[key] = sheetName(key, used)

	summary["A1"] = be["name"] + " Business Entity - Attribute Export"
	summary["A1"].font = Font(bold=True, size=14)
	info = [
		("Entity name", be["name"]),
		("Entity GUID", be["guid"]),
		("Description", be.get("description", "")),
		("Source", ADO_PROJECT + " / " + ADO_REPO + " / " + ADO_BRANCH + " / " + BE_FOLDER),
	]
	for i, (k, v) in enumerate(info, 3):
		summary.cell(row=i, column=1, value=k).font = Font(bold=True)
		summary.cell(row=i, column=2, value=v)
	headRow = 8
	for c, h in enumerate(["Sheet", "Group Path", "Group Label", "Attribute Count", "Group Allows Many", "Group Disabled", "System Group"], 1):
		cell = summary.cell(row=headRow, column=c, value=h)
		cell.fill = HEADER_FILL
		cell.font = HEADER_FONT
		cell.border = BORDER
	for i, key in enumerate(order, headRow + 1):
		meta = groups[key]["meta"]
		leafCount = sum(1 for r in groups[key]["rows"] if r[3] != "FieldGroup")
		vals = [
			sheetNames[key],
			key,
			meta.get("label", {}).get("en", "") if meta else "Root level fields",
			leafCount,
			("Y" if meta.get("allowMany") else "N") if meta else "",
			("Y" if meta.get("disabled") else "N") if meta else "",
			("Y" if meta.get("systemField") else "N") if meta else "",
		]
		for c, v in enumerate(vals, 1):
			cell = summary.cell(row=i, column=c, value=v)
			cell.border = BORDER
		summary.cell(row=i, column=1).hyperlink = "#'" + sheetNames[key] + "'!A1"
		summary.cell(row=i, column=1).font = Font(color="0563C1", underline="single")
	notes = headRow + len(order) + 2
	summary.cell(row=notes, column=1, value="Notes").font = Font(bold=True)
	noteLines = [
		"Length applies to Text fields only. Lookup fields take their code length from the referenced reference entity (not resolved here).",
		"Greyed italic rows are disabled fields or groups.",
		"System field templates applied to groups (e.g. b360.entityXrefSourceLastUpdateDate) are not expanded.",
	]
	for j, line in enumerate(noteLines, notes + 1):
		summary.cell(row=j, column=1, value=line)
	for col, w in zip("ABCDEFG", [28, 30, 24, 16, 18, 15, 14]):
		summary.column_dimensions[col].width = w

	for key in order:
		meta = groups[key]["meta"]
		ws = wb.create_sheet(sheetNames[key])
		label = meta.get("label", {}).get("en", "") if meta else "Root level fields"
		flags = []
		if meta:
			if meta.get("allowMany"):
				flags.append("allows many")
			if meta.get("disabled"):
				flags.append("disabled")
			if meta.get("systemField"):
				flags.append("system")
		subtitle = "Label: " + label + (" | " + ", ".join(flags) if flags else "")
		writeSheet(ws, key, subtitle, groups[key]["rows"])
		ws.sheet_properties.tabColor = "808080" if (meta and meta.get("disabled")) else "1F4E78"

	OUT_DIR.mkdir(exist_ok=True)
	wb.save(outFile)
	print("Saved", outFile, "with", len(order), "group sheets")


if __name__ == "__main__":
	main()

```
