# Assemble the AFPS Survey Mailing List

## Overview

This workflow builds the annual AFPS survey mailing list. One row represents a company at one location in the current federal processor, provincial processor or receiver frame. Last year's contact details and notes are carried onto the matching current rows.

The workflow produces an Excel workbook with these sheets.

| Sheet | Purpose | Always present |
|---|---|---|
| **Mailing List** | The list used for the mail merge | Yes |
| **Review** | Source rows for uncertain matches and conflicting values | Only when there are entries |
| **Unmatched prior notes** | Notes from last year's rows with no current site | Only when there are notes to keep |

## Before You Start

- Python 3.10 or newer
- The `openpyxl` package. If needed, run `%pip install openpyxl` in a notebook cell.
- The four input workbooks (three current frames and last year's list)

The workflow runs locally and prints counts only. Run the code blocks below in order, from top to bottom, in a single Python session such as Jupyter. Each block depends on the ones before it.

## Workflow at a Glance

1. **Settings.** Point the workflow at this year's files.
2. **Read the data.** Load the three current frames and last year's list.
3. **Matching tools.** Define how company names and addresses are standardized and compared.
4. **Group current licences.** Combine licences held by the same company at the same site.
5. **Link last year's information.** Attach prior contacts and notes to one current site each.
6. **Build the rows.** Choose mailing fields and flag anything needing a decision.
7. **Write the workbook.** Save the Excel file and check it.
8. **Run everything.** Execute the full workflow and read the summary counts.
9. **Review and finish.** Work through the Review sheet and prepare for the merge.

---

## Step 1. Set the Files for This Survey

**What this does.** It names the input workbooks, the sheet to read in each, and the output file. It also holds optional decisions made after a first run.

**What to change each year.**

- `YEAR` and `DATA` (the folder holding the files)
- The filenames in `FILES`
- The sheet names in `SHEETS`, if they differ

The defaults use the four supplied workbooks in Downloads. The previous list can also be a workbook produced by this notebook. Give the output a new name if you have edited a previous run.

**Default inputs**

| Key | File | Sheet |
|---|---|---|
| Federal | `Federal Processors.xlsx` | `Sheet1` |
| Provincial | `Provincial Processors.xlsx` | `processors` |
| Receiver | `receivers.xlsx` | `receivers` |
| Prior | `2025 AFPS Mailing List & Records.xlsx` | `Mailing List` |

**Optional decisions (`SAME_SITE` and `PRIOR_DECISIONS`).** Leave both empty on a first run. After checking the **Review** sheet, copy the row references shown there into these settings and rerun.

- `SAME_SITE` lists pairs of current rows confirmed to be one site. Each pair combines the entire company and site groups.
- `PRIOR_DECISIONS` assigns a prior row to one current site. Use `None` to confirm that a prior row is unrelated to any current site.
- Clear both settings before changing the input workbooks or the row order, because the references depend on row positions.

```python
from collections import Counter, defaultdict
from dataclasses import dataclass
from difflib import SequenceMatcher
from itertools import combinations
from pathlib import Path
from tempfile import NamedTemporaryFile
import re
import unicodedata

from openpyxl import Workbook, load_workbook
from openpyxl.styles import Font, PatternFill
from openpyxl.utils import get_column_letter

YEAR = 2026
DATA = Path.home() / "Downloads"
FILES = {
    "Federal": DATA / "Federal Processors.xlsx",
    "Provincial": DATA / "Provincial Processors.xlsx",
    "Receiver": DATA / "receivers.xlsx",
    "Prior": DATA / "2025 AFPS Mailing List & Records.xlsx",
}
SHEETS = {"Federal": "Sheet1", "Provincial": "processors",
          "Receiver": "receivers", "Prior": "Mailing List"}
OUTPUT = DATA / f"{YEAR} AFPS Mailing List - generated.xlsx"

# Optional decisions from Review. Copy the references shown on that sheet.
# Confirmed current pairs combine entire company/site groups. A prior row can
# be assigned to one current site, or to None to confirm it is unrelated.
# Clear these annual decisions before changing the input workbooks or row order.
SAME_SITE = []           # e.g. [("Federal!12", "Receiver!8")]
PRIOR_DECISIONS = {}     # e.g. {"Prior!20": "Federal!12", "Prior!24": None}
```

---

## Step 2. Read the Frame and Last Year's Records

**What this does.** It reads each workbook, checks that the expected columns exist, and turns every row into a standard record.

**How the fields are filled.**

| Mailing field | Source |
|---|---|
| **Fed_License** | The federal establishment number |
| **Prov_License** | The full licence numbers from provincial processors and receivers |
| **Role** | The source sheet (processor or receiver) |
| **Premises address** | The federal establishment address |
| **Delivery address** | A separate client mailing address, when available |

The reader stops with a clear message when a column is missing or a header is repeated. Zero-padded identifiers such as `0997` are preserved.

```python
COMPANY, FED, PROV, ROLE = "Company", "Fed_License", "Prov_License", "Type"
EMAIL, PHONE, MAIL = "Email Address", "Phone", "Client Mailing Address"
NOTES = ["Nil_Reason", "NIL_Explain", "No_Contact_Notes"]
LIST_TYPE = "List Type"
FIELDS = [COMPANY, FED, PROV, ROLE, EMAIL, PHONE, MAIL, *NOTES, LIST_TYPE]
KINDS = ("Federal", "Provincial", "Receiver")
EST = ["estAddress", "estCity", "estProvince", "estPostalCode"]

def text_key(value):
    return re.sub(r"[^a-z0-9]", "", value.casefold())

def as_text(cell):
    value = cell.value
    if value is None:
        return ""
    if isinstance(value, (int, float)) and not isinstance(value, bool):
        if int(value) == value:
            # Honour zero-padded Excel identifiers as well as text such as 0997.
            width = len(cell.number_format) if re.fullmatch("0+", cell.number_format) else 0
            return str(int(value)).zfill(width)
    return str(value).strip()

def read_rows(kind, required):
    book = load_workbook(FILES[kind], read_only=True, data_only=True)
    try:
        sheet = book[SHEETS[kind]]
        rows = iter(sheet.rows)
        headers = [text_key(as_text(c)) for c in next(rows)]
        named = [h for h in headers if h]
        if len(set(named)) != len(named):
            raise ValueError(f"{kind}: repeated column header")
        missing = [h for h in required if text_key(h) not in named]
        if missing:
            raise ValueError(f"{kind} is missing columns {missing}. Check FILES and SHEETS.")
        result = {}
        for number, row in enumerate(rows, 2):
            values = {h: as_text(c) for h, c in zip(headers, row) if h}
            if any(values.values()):
                result[f"{kind}!{number}"] = values
        return result
    finally:
        book.close()

def field(row, *names):
    return next((row[text_key(n)] for n in names if row.get(text_key(n))), "")

def join_distinct(values, separator=", "):
    kept = {}
    for value in values:
        if value:
            kept.setdefault(value.casefold(), value)
    return separator.join(kept.values())

@dataclass
class Record:
    ref: str
    company: str
    site: str
    mail: str
    email: str
    phone: str
    federal: str
    provincial: str
    role: str
    notes: tuple = ()
    city: str = ""
    postal: str = ""

def contacts(row):
    return (field(row, EMAIL, "Email", "E-mail address"),
            field(row, PHONE, "Phone Number", "Telephone", "Telephone Number"))

def load_records():
    current = {}
    for kind in KINDS:
        is_fed = kind == "Federal"
        required = [COMPANY, "estRefNum", *EST] if is_fed else ["Client Name", MAIL, "Licence Number"]
        for ref, row in read_rows(kind, required).items():
            mail = field(row, MAIL, "Mailing Address")
            site = mail
            if is_fed and field(row, EST[0]):
                parts = [field(row, h).strip(" ,") for h in EST]
                site = ", ".join(p for p in parts if p and p != "-")
            current[ref] = Record(ref, field(row, COMPANY, "Client Name"), site, mail,
                                  *contacts(row), field(row, "estRefNum") if is_fed else "",
                                  "" if is_fed else field(row, "Licence Number"),
                                  "receiver" if kind == "Receiver" else "processor",
                                  city=field(row, "estCity"), postal=field(row, "estPostalCode"))
    prior = {}
    for ref, row in read_rows("Prior", [COMPANY, FED, PROV, MAIL, *NOTES]).items():
        mail = field(row, MAIL)
        prior[ref] = Record(ref, field(row, COMPANY), mail, mail, *contacts(row),
                            field(row, FED), field(row, PROV), field(row, ROLE),
                            tuple(field(row, h) for h in NOTES))
    return current, prior
```

---

## Step 3. Matching Tools for Companies and Locations

**What this does.** It defines how names and addresses are standardized so that the same company or site can be recognized across files.

**Key points**

- Matching ignores case, punctuation and common spelling differences.
- It retains company numbers, vessel names, civic numbers, units and PO boxes.
- A postal code can narrow a search, but several premises can share one.
- Matching uses normalized copies, and the mailing list uses the original display values.
- Fuzzy scores only shortlist names. They never authorize a transfer of information on their own.

**Why street numbers stay separate.** In a test using the supplied 2026 frames, the earlier notebook's RapidFuzz `WRatio` cutoff of 87 accepted two different civic numbers on the same street (for example, 1805 and 1807) as a match, with a score of about 94. Keeping the street numbers separate avoids transferring one site's contact history to the other. In the opposite direction, two federal numbers and seven receiver licences held by one company share one standardized site and combine into one mailing row.

```python
def words(value):
    value = unicodedata.normalize("NFKD", value.casefold())
    return "".join(c for c in value if not unicodedata.combining(c))

def company_key(value):
    value = re.sub(r"^legal business name\s*:\s*", "", words(value))
    value = value.replace("&", " and ")
    for long, short in {"limited":"ltd", "incorporated":"inc", "corporation":"corp",
                        "company":"co"}.items():
        value = re.sub(rf"\b{long}\b", short, value)
    return text_key(value)

POSTAL = re.compile(r"\b([a-z]\d[a-z])\s*(\d[a-z]\d)\b", re.I)
STREET = {"road":"rd", "street":"st", "avenue":"ave", "drive":"dr", "highway":"hwy",
          "place":"pl", "lane":"ln", "boulevard":"blvd", "court":"ct", "crescent":"cres",
          "east":"e", "west":"w", "north":"n", "south":"s", "station":"stn"}

def location(value):
    value = words(value).replace(".", "").replace("'", "").replace("’", "")
    match = POSTAL.search(value)
    postal = "".join(match.groups()) if match else ""
    if match:
        value = value[:match.start()] + " " + value[match.end():]
    value = re.sub(r"\bbritish columbia\b", "bc", value)
    # All Canadian V postal codes are in BC. Some prior addresses omit the province.
    if postal.startswith("v"):
        value = re.sub(r"\bbc\b", "", value)
    value = re.sub(r"[–—−]", "-", value)
    value = re.sub(r"\bp\s*o\s+box\b|\bpost office box\b", "po box", value)
    value = re.sub(r"^\s*box\s+(?=\d)", "po box ", value)
    value = re.sub(r"\b(\d+)(?:st|nd|rd|th)\b", r"\1", value)
    value = re.sub(r"\b[a-z]+\b", lambda m: STREET.get(m[0], m[0]), value)
    value = re.sub(r"\b([nsew]) island hwy\b", r"island hwy \1", value)
    # '1234 Example Rd Unit 21S' and '21S-1234 Example Rd' identify one unit.
    value = re.sub(r"^\s*(.+?)\s+(?:-\s*)?(?:unit\s+|suite\s+|#\s*)([\w]+)\s*(?=,|$)",
                   r"\2-\1", value, count=1)
    value = re.sub(r"^\s*(?:unit|suite)\s+([\w]+)\s*[;, -]+", r"\1-", value)
    body = " ".join(re.findall(r"[a-z0-9]+", value))
    # City-only, postal-only and general-delivery records cannot identify premises.
    landmark = body.startswith(("foot of ", "end of ")) and bool(postal)
    usable = (bool(re.search(r"\d", body)) and bool(re.search(r"[a-z]", body))) or landmark
    return body, postal, usable

def fits_locality(record, address):
    # Surviving city/postal fields still constrain a record with no street.
    city = words(record.city).strip()
    postal = location(record.postal)[1]
    other_postal = location(address)[1]
    return ((not postal or not other_postal or postal == other_postal)
            and (not city or re.search(rf"\b{re.escape(city)}\b", words(address))))

def licences(record):
    # Keep identifier namespaces and the full annual provincial prefix.
    return {(kind, token.strip().casefold())
            for kind, value in (("fed", record.federal), ("prov", record.provincial))
            for token in re.split(r"[,;\n]", value) if token.strip()}

def looks_related(left, right):
    # Fuzzy scores only shortlist names; they never authorize a transfer.
    return (bool(left and right) and re.findall(r"\d+", left) == re.findall(r"\d+", right)
            and SequenceMatcher(None, left, right, autojunk=False).ratio() >= 0.88)

def small_address_typo(a, b):
    # Some exports repeat the end of a street name, e.g. "Maple Rdple Rd".
    # Require identical numeric/unit tokens and one repeated alphabetic fragment.
    if re.findall(r"\b\w*\d\w*\b", a) != re.findall(r"\b\w*\d\w*\b", b):
        return False
    short, long = sorted((a.replace(" ", ""), b.replace(" ", "")), key=len)
    width = len(long) - len(short)
    if not 3 <= width <= 12:
        return False
    return any(long[i:i+width].isalpha()
               and long[i:i+width] == long[i+width:i+2*width]
               and long[:i] + long[i+width:] == short for i in range(len(short)))

def name_variant(a, b):
    # Accept an optional middle initial only in the "surname, given name" format.
    personal = r"^\s*([\w'’-]+),\s*([\w'’-]+)(?:\s+([a-z])\.?)?\s*$"
    x, y = (re.fullmatch(personal, words(s)) for s in (a, b))
    return bool(x and y and x.groups()[:2] == y.groups()[:2]
                and (not x[3] or not y[3] or x[3] == y[3]))
```

---

## Step 4. Combine Current Licences at the Same Site

**What this does.** It groups the current rows so that each company site appears once. All three frames enter the list, including receiver-only businesses.

**Grouping rules**

- An exact company and full location form one group.
- A missing address can be recovered when the company and full licence identify a single known address.
- An incomplete location stays separate when that evidence is unavailable.
- Pairs listed in `SAME_SITE` are merged into one group.

```python
def group_current(current, prior):
    known = defaultdict(set)
    for r in [*current.values(), *prior.values()]:
        if r.company and r.site and location(r.site)[2]:
            for lic in licences(r):
                known[company_key(r.company), lic].add(r.site)
    groups = defaultdict(list)
    for r in current.values():
        site = r.site
        if not site:
            candidates = {a for lic in licences(r) for a in known[company_key(r.company), lic]
                          if fits_locality(r, a)}
            if len({location(a) for a in candidates}) == 1:
                site = sorted(candidates)[0]
        body, postal, usable = location(site)
        name = company_key(r.company)
        key = (name, body, postal) if name and usable else (r.ref,)
        if name and body.startswith("general delivery") and postal:
            # A shared delivery point is sufficient within the provincial mailing frames.
            if not r.ref.startswith("Federal!"):
                key = (name, body, postal)
        groups[key].append(r.ref)
    owners = {ref: key for key, refs in groups.items() for ref in refs}
    for keep, absorb in SAME_SITE:
        a, b = owners[keep], owners[absorb]
        if a != b:
            refs = groups.pop(b)
            groups[a].extend(refs)
            owners.update(dict.fromkeys(refs, a))
    return {refs[0]: [current[ref] for ref in refs] for refs in groups.values()}
```

---

## Step 5. Link Last Year's Information to One Current Site

**What this does.** It attaches each prior row (contacts and notes) to the single current site it belongs to.

**Automatic links**

- A full company and address match carries notes across annual licence renewals.
- A unique company, street, unit and municipality identifies a site after a postal code correction.
- A matching licence helps recover a missing address or a prior PO box.

**Sent to Review**

- A different street or unit on a shared licence
- A changed company
- Conflicting site evidence, when prior information is at stake
- Fuzzy name matches at the same address, which are treated as suggestions only

**Left out.** Prior-only businesses stay outside the mailing list.

```python
def link_history(groups, prior):
    names, addresses, ids = defaultdict(set), defaultdict(set), defaultdict(set)
    sites = defaultdict(set)
    owner = {}
    for group, records in groups.items():
        for r in records:
            owner[r.ref] = group
            if r.company:
                names[company_key(r.company)].add(group)
            for lic in licences(r):
                ids[lic].add(group)
            for addr in {r.site, r.mail} - {""}:
                loc = location(addr)
                sites[group].add(loc)
                if loc[2] or (loc[0].startswith("general delivery") and loc[1]):
                    addresses[loc[:2]].add(group)
    links, issues, absent = defaultdict(list), [], []
    unknown = PRIOR_DECISIONS.keys() - prior.keys()
    if unknown:
        raise ValueError(f"Prior row references no longer exist: {unknown}")
    for old in prior.values():
        name = company_key(old.company)
        same_name = names.get(name, set())
        body, postal, usable = location(old.mail)
        at_address = addresses.get((body, postal), set())
        exact = same_name & at_address
        id_hits = set().union(*(ids.get(i, set()) for i in licences(old)))
        supported = same_name & id_hits
        # Same address text apart from postal code, or a duplicated fragment in
        # an otherwise identical address with the same postcode.
        similar_site = {g for g in same_name if usable and any(
            (body == street or (postal and postal == code and small_address_typo(body, street)))
            for street, code, _ in sites[g])}
        # Use the legal name of a numbered company when the prior entry also
        # supplied a trading name and both the establishment ID and site agree.
        aliases = {g for g in at_address if any(
            name_variant(old.company, r.company) or
            (g in id_hits and re.match(r"^\d{5,}", name)
             and company_key(old.company.split("/")[0]) == company_key(r.company))
            for r in groups[g])}
        target = None
        if old.ref in PRIOR_DECISIONS:
            chosen = PRIOR_DECISIONS[old.ref]
            if chosen is None:
                absent.append(old)
                continue
            target = owner[chosen]
        elif len(exact) == 1 and (not id_hits or exact <= id_hits):
            target = next(iter(exact))
        elif not exact:
            strong = similar_site | aliases
            if len(strong) == 1 and (not id_hits or id_hits == strong):
                target = next(iter(strong))
        if (not target and old.ref not in PRIOR_DECISIONS and len(supported) == 1
                and len(id_hits) == 1 and not (exact - supported)):
            group = next(iter(supported))
            close_address = any(body == loc[0] and usable for loc in sites[group])
            prior_delivery = body.startswith(("po box ", "general delivery"))
            missing_site = not sites[group] and all(fits_locality(r, old.mail) for r in groups[group])
            if not old.mail or missing_site or close_address or (prior_delivery and sites[group]):
                target = group
        if target:
            links[target].append(old)
            continue

        # Concentrate review on usable information, including old address gaps.
        carries_data = any((old.email, old.phone, *old.notes))
        candidates = exact | id_hits | similar_site | aliases
        candidates |= {g for g in at_address if any(
            looks_related(name, company_key(r.company)) for r in groups[g])}
        if not candidates and carries_data:
            candidates = same_name
        # A distinct historical delivery address can matter for federal-only sites.
        delivery_gap = bool(old.mail and supported and not any(
            r.mail for g in supported for r in groups[g]))
        if candidates and (carries_data or delivery_gap or any(not r.site for g in candidates for r in groups[g])):
            for g in sorted(candidates):
                issues.append(("Confirm prior site", g, old.ref))
        else:
            absent.append(old)
    return links, issues, absent
```

---

## Step 6. Choose Mailing Fields and Identify Exceptions

**What this does.** It builds one finished row per site and flags anything that needs a human decision.

**Email and phone.** Current values come first, then matched prior values. Distinct alternatives at the chosen priority are retained and flagged.

**Delivery address.** The order of preference is the current client mailing address, then a matched prior mailing address, then the federal establishment address. When only the postal code changed at the same street, the current address is used.

**Prior notes.** Review last year's three note fields before choosing recipients. A prior NIL reason and a request for no contact can have different implications.

**Review reasons**

| Review entry | Meaning |
|---|---|
| Confirm prior site | A prior row may belong to this site and needs confirmation |
| Same licence at different sites | One licence appears at more than one current site |
| Similar company names at one address | Two near-identical names share an address |
| Similar streets for the same company | One company has two very similar street addresses |
| Choose one email / phone for delivery | More than one distinct value was found |
| Choose mailing address | More than one distinct delivery address was found |
| Missing company, address or licence | The row lacks one of the required details |
| Reconcile prior entries for a note field | Prior notes from linked rows disagree |

```python
def contact_value(records, attr):
    choices = {}
    for r in records:
        value = getattr(r, attr)
        if value:
            alternatives = [value]
            if attr == "email":
                parts = [s.strip() for s in re.split(r"[,;\n]", value) if s.strip()]
                if parts and all("@" in s for s in parts):
                    alternatives = parts
            for item in alternatives:
                key = re.sub(r"[\s().-]", "", item) if attr == "phone" else item.casefold()
                choices.setdefault(key, item)
    return "; ".join(choices.values()), len(choices)

def assemble(groups, links):
    output, issues = {}, []
    for g, records in groups.items():
        older = links[g]
        def issue(reason):
            issues.append((reason, g, ""))
        row = {COMPANY: next((r.company for r in records if r.company), ""),
               FED: join_distinct(r.federal for r in records),
               PROV: join_distinct(r.provincial for r in records),
               ROLE: join_distinct(role for role in ("processor", "receiver")
                                   if any(r.role == role for r in records))}
        row[LIST_TYPE] = "HC" if any(r.role == "processor" for r in records) else "REC"
        for column, attr in [(EMAIL, "email"), (PHONE, "phone")]:
            value, count = contact_value(records, attr)
            if not value:
                value, count = contact_value(older, attr)
            row[column] = value
            if count > 1:
                issue(f"Choose one {column.lower()} for delivery")
        # Collapse formatting variants. Never concatenate two delivery addresses.
        addresses = {}
        site = next((r.site for r in records if r.site), "")
        for pool in (records, older):
            for r in pool:
                if r.mail:
                    addresses.setdefault(location(r.mail)[:2], r.mail)
            if addresses:
                break
        address = next(iter(addresses.values()), site)
        current_postal_resolves = False
        if not any(r.mail for r in records) and site and address:
            street, code, usable = location(site)
            if usable and code and street == location(address)[0]:
                address = site
                current_postal_resolves = all(old_street == street for old_street, _ in addresses)
        if len(addresses) > 1 and not current_postal_resolves:
            issue("Choose mailing address: " + " / ".join(addresses.values()))
        row[MAIL] = address
        if not row[COMPANY] or not address or not (row[FED] or row[PROV]):
            issue("Missing company, address or licence")
        for i, label in enumerate(NOTES):
            values = [r.notes[i] for r in older if r.notes[i]]
            row[label] = join_distinct(values, "\n")
            if len(set(values)) > 1:
                issue(f"Reconcile prior entries for {label}")
        output[g] = row
    return output, issues

def current_exceptions(groups):
    # Compare within address or company/postal blocks. Different units, civic
    # numbers and PO boxes are strong evidence for separate locations.
    by_address, by_name_zip, by_licence = defaultdict(set), defaultdict(set), defaultdict(set)
    for g, records in groups.items():
        for r in records:
            body, postal, usable = location(r.site)
            if usable:
                by_address[body, postal].add(g)
                if postal:
                    by_name_zip[company_key(r.company), postal].add(g)
            for lic in licences(r):
                by_licence[lic].add(g)
    issues = set()
    for bucket in by_licence.values():
        for a, b in combinations(sorted(bucket), 2):
            issues.add(("Same licence at different sites", a, b))
    for bucket in by_address.values():
        for a, b in combinations(sorted(bucket), 2):
            if any(looks_related(company_key(x.company), company_key(y.company))
                   for x in groups[a] for y in groups[b]):
                issues.add(("Similar company names at one address", a, b))
    for bucket in by_name_zip.values():
        for a, b in combinations(sorted(bucket), 2):
            for x in groups[a]:
                for y in groups[b]:
                    one, two = location(x.site)[0], location(y.site)[0]
                    if (re.findall(r"\d+[a-z]*", one) == re.findall(r"\d+[a-z]*", two)
                            and SequenceMatcher(None, one, two).ratio() >= 0.85):
                        issues.add(("Similar streets for the same company", a, b))
    return sorted(issues)
```

---

## Step 7. Write and Check the Workbook

**What this does.** It saves the results to Excel, then reopens the file to confirm the **Mailing List** sheet was written correctly. The output filename must differ from every input file.

**Mailing List columns**

| Columns | Content |
|---|---|
| A to G | Last year's layout (Company, Fed_License, Prov_License, Type, Email Address, Phone, Client Mailing Address) |
| H to J | The three note fields (Nil_Reason, NIL_Explain, No_Contact_Notes), carrying the original O to Q headings |
| K | **List Type** |

**List Type.** HC (human consumption) applies to every site in either current processor frame, including sites also listed as receivers. Receiver-only sites are REC. **Type** retains both roles when they overlap.

**Other sheets**

- **Review** gives source rows for uncertain matches and conflicting values.
- **Unmatched prior notes**, when present, preserves notes from prior records without an assigned current site or an outstanding suggestion. Those rows do not add recipients.

```python
def add_sheet(book, title, headers, rows, widths):
    ws = book.create_sheet(title)
    for number, values in enumerate([headers, *rows], 1):
        for col, value in enumerate(values, 1):
            if value:
                cell = ws.cell(number, col, value)
                cell.data_type = "s"  # Identifiers, phone numbers and free text are literal.
    for cell in ws[1]:
        cell.font = Font(bold=True, color="FFFFFF")
        cell.fill = PatternFill("solid", fgColor="24465A")
    for col, width in enumerate(widths, 1):
        ws.column_dimensions[get_column_letter(col)].width = width
    ws.freeze_panes = "B2"
    ws.auto_filter.ref = ws.dimensions

def write_result(output, issues, absent, current, prior, path):
    if path.resolve() in {p.resolve() for p in FILES.values()}:
        raise ValueError("Choose an output filename distinct from every input.")
    all_records = {**current, **prior}
    rows = sorted(output.values(), key=lambda r: (company_key(r[COMPANY]), r[MAIL], r[FED], r[PROV]))
    book = Workbook()
    book.remove(book.active)
    add_sheet(book, "Mailing List", FIELDS, [[r[h] for h in FIELDS] for r in rows],
              [42, 20, 38, 22, 38, 24, 70, 24, 55, 60, 14])
    if issues:
        details = []
        for reason, g, other in issues:
            a = current[g]
            b = all_records.get(other)
            details.append([reason, g, a.company, a.site, other, b.company if b else "",
                            b.site if b else "", *(b.notes if b and b.notes else ("", "", ""))])
        add_sheet(book, "Review", ["Reason", "Current source row", COMPANY, "Current source location",
                  "Compare with", "Other company", "Other location", *NOTES],
                  details, [52, 21, 40, 65, 20, 40, 65, 22, 52, 55])
    archived = [r for r in absent if any(r.notes)]
    if archived:
        add_sheet(book, "Unmatched prior notes", ["Prior source row", COMPANY, MAIL, *NOTES],
                  [[r.ref, r.company, r.mail, *r.notes] for r in archived], [20, 42, 65, 24, 55, 60])
    path.parent.mkdir(parents=True, exist_ok=True)
    # Reopen the temporary workbook before replacing the previous generated run.
    with NamedTemporaryFile(dir=path.parent, suffix=".xlsx", delete=False) as tmp:
        temp = Path(tmp.name)
    try:
        book.save(temp)
        check = load_workbook(temp, read_only=True)
        try:
            saved = iter(check["Mailing List"].values)
            assert list(next(saved)) == FIELDS
            assert [tuple(v or "" for v in row) for row in saved] == [
                tuple(r[h] for h in FIELDS) for r in rows]
        finally:
            check.close()
        temp.replace(path)
    finally:
        book.close()
        temp.unlink(missing_ok=True)
```

---

## Step 8. Run the Workflow

**What this does.** It runs every step in sequence, verifies that no source row was lost, writes the workbook and prints a summary.

**Built-in checks**

- Every current row appears in exactly one group.
- Every licence number survives into the output.
- List Type is correct for every row.
- Every prior row is linked, awaiting review or archived, and none is counted twice.

**Summary printed**

- Frame rows combined into company locations
- Source rows included from each frame
- Mailing locations by list type (HC and REC)
- Prior rows linked and current locations matched
- Prior rows with notes (total, linked, awaiting review and archived)
- Review entries and the saved file location

```python
current, prior = load_records()
groups = group_current(current, prior)
links, prior_issues, absent = link_history(groups, prior)
output, field_issues = assemble(groups, links)
issues = prior_issues + current_exceptions(groups) + field_issues

# Verify every input row contributes exactly once and all its licence IDs survive.
assert Counter(r.ref for rows in groups.values() for r in rows) == Counter(current.keys())
represented = Counter()
for g, records in groups.items():
    frames = {r.ref.split("!")[0] for r in records}
    expected_list = "REC" if frames == {"Receiver"} else "HC"
    assert output[g][LIST_TYPE] == expected_list, f"Check List Type for {g}"
    for r in records:
        for label, licence in [(FED, r.federal), (PROV, r.provincial)]:
            assert not licence or licence in output[g][label].split(", ")
        represented[r.ref.split("!")[0]] += 1

linked = [old.ref for matches in links.values() for old in matches]
pending = {ref for _, _, ref in prior_issues}
assert len(linked) == len(set(linked))
assert set(prior) == set(linked) | pending | {r.ref for r in absent}
write_result(output, issues, absent, current, prior, OUTPUT)
print(f"{len(current)} frame rows combined into {len(output)} company locations.")
for frame in KINDS:
    source_count = sum(ref.startswith(frame + "!") for ref in current)
    print(f"{frame}: {represented[frame]} of {source_count} source rows included.")
list_counts = Counter(r[LIST_TYPE] for r in output.values())
print(f"Mailing locations: {list_counts['HC']} HC and {list_counts['REC']} REC.")
print(f"{len(linked)} prior rows linked; {sum(bool(v) for v in links.values())} current locations matched.")
print(f"Prior rows with notes: {sum(any(r.notes) for r in prior.values())} total, "
      f"{sum(any(prior[k].notes) for k in linked)} linked, "
      f"{sum(any(prior[k].notes) for k in pending)} awaiting review, "
      f"{sum(any(r.notes) for r in absent)} archived.")
print(f"{len(issues)} review entries. Workbook saved to {OUTPUT}")
```

---

## Step 9. Review and Finish

1. Open the generated workbook and start with the **Review** sheet, if present.
2. For a confirmed match, copy the references into `SAME_SITE` or `PRIOR_DECISIONS` in Step 1 and rerun.
3. For email, phone or address choices, edit the generated **Mailing List** directly before the mail merge. Save the edited workbook under a new name.
4. Check the prior notes (Nil_Reason, NIL_Explain, No_Contact_Notes) before selecting recipients.
5. Use the **Mailing List** sheet for the merge.
6. For the next cycle, use the saved, annotated mailing list as the prior workbook.
