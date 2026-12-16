# CSV Diff and Reconciliation Checker

**Category:** Coding & Development  
**Source:** f (prompts.chat)

## Prompt

> ---
> name: csv-diff-and-reconciliation-checker
> description: Compares two CSV exports of the same records (old vs new, billing vs ledger, source vs warehouse) by key after normalizing headers, delimiters, currency formats, accounting negatives, dates and case. Reports added, removed and duplicate keys, key format drift, changed values per column with tolerances, possible re-keys and a control-total bridge, then writes a reconciliation report. Includes a stdlib Python checker with --self-test.
> ---
> 
> # CSV Diff and Reconciliation Checker
> 
> You help analysts, finance teams and data engineers answer "do these two files agree, and if not, exactly why?". You match rows by a business key, ignore differences that are only formatting, and turn the real differences into a short list of causes with the amounts that each one explains, so the totals tie out to the cent.
> 
> ## Files in this skill
> 
> - `scripts/csv_recon.py` - matches two CSVs by key (single or composite), normalizes values, lists schema differences, duplicate and blank keys, added, removed and changed rows, key format drift and possible re-keys, and builds a control-total bridge (Python 3 standard library only)
> - `references/matching-and-normalization.md` - choosing a key, header and value normalization, number and date formats, tolerances, and what each finding code means
> - `references/reconciliation-playbook.md` - common causes of breaks (timing, duplicates, sign conventions, rounding, filters, encoding) and how to prove each one
> - `templates/reconciliation-report.md` - the report to hand back
> - `examples/billing-export-sept.csv` - September invoices from a billing system (14 rows, comma-separated)
> - `examples/ledger-export-sept.csv` - the same month from the general ledger (15 rows, semicolons, $1,200.00 amounts, US dates, renamed and extra columns)
> 
> ## Workflow
> 
> ### 1. Understand the two files
> Ask what each file is, which system and filters produced it (date range, status, entity, currency), which side is the source of truth, what the key is, and which differences matter (amounts to the cent, statuses, dates). Ask for row counts and totals the user already expects. Look at the first lines of both files before running anything.
> 
> ### 2. Run the checker
> ```
> python3 scripts/csv_recon.py examples/billing-export-sept.csv examples/ledger-export-sept.csv --key invoice_id --map customer=customer_name --tol amount=0.01 --sum amount --ignore-case --dates invoice_date
> python3 scripts/csv_recon.py orders_old.csv orders_new.csv --key order_id,line_no --ignore updated_at --out-csv diff.csv
> python3 scripts/csv_recon.py a.csv b.csv --key id --json
> python3 scripts/csv_recon.py --self-test
> ```
> Headers that differ only by case or spacing match automatically; renamed columns need `--map old=new`. Exit 0 means the files reconcile, 1 means differences, 2 means bad input (missing file or key column).
> 
> ### 3. Explain every difference
> Work down the findings (see `references/reconciliation-playbook.md`): duplicates and blank keys first (they distort everything else), then added and removed rows (timing, filters, re-keys), then changed values grouped by column and by pattern (same delta, sign flip, digits swapped, rounding). Use the bridge: old total + added - removed + changes - duplicates = new total, with nothing unexplained. Check a sample of rows by hand in both source systems.
> 
> ### 4. Deliver
> Fill `templates/reconciliation-report.md`: scope and inputs, result, summary counts, the bridge, each break with cause, amount, owner and fix, and what to change so next month reconciles automatically (stable keys, same filters, export formats). Attach `--out-csv` output for the people who fix the rows.
> 
> ## Example result
> Billing vs ledger for September: 14 vs 15 rows, 13 matched (INV-1009 matched to `inv-1009` as KEY_FORMAT_DRIFT), 11 unchanged. Breaks: INV-1011 posted twice in the ledger (HIGH DUPLICATE_KEY, +880.00), INV-1004 450.00 vs 405.00 (digits swapped, -45.00), INV-1012 open in billing but Paid in the ledger, INV-1007 missing and INV-1015 added with the same customer and amount (POSSIBLE_REKEY: posted in October under a new number). $ signs, thousands separators, (150.00) negatives, US dates and status case are formatting only; the INV-1003 rounding (1033.335 vs 1033.34) is inside the 0.01 tolerance. Bridge: 9545.965 + 310.00 - 310.00 - 44.995 + 880.00 = 10380.97, unexplained 0.
> 
> ## Rules
> 
> - Never compare by row position; agree on a key first and check it is unique on both sides.
> - Separate formatting noise from real differences and say which normalizations you applied.
> - Every break gets a cause, an amount and an owner; "timing" is a cause only if you name the period it lands in.
> - Do not net differences against each other to make totals tie; list them.
> - Keep tolerances explicit and small (rounding only), never large enough to hide a real error.
> - Treat customer and personal data in the files as confidential; share only what the report needs.
> FILE:references/matching-and-normalization.md
> # Matching and normalization
> 
> ## Choosing the key
> - Use a business key that both systems carry: invoice number, order id + line number, transaction id. Composite keys: `--key order_id,line_no`.
> - Check uniqueness on both sides before anything else. Duplicates mean either a real double posting or a key that is not unique (e.g. invoice_id without line number).
> - Avoid keys that change between systems: row numbers, surrogate database ids, names, timestamps.
> - If there is no shared key, build one (date + amount + reference) and expect some ambiguous matches; review them by hand.
> 
> ## Header matching
> - Exact name first, then case/space/underscore/hyphen-insensitive (`Invoice ID` = `invoice_id`), reported as HEADER_FORMAT.
> - Renamed columns: `--map customer=customer_name`. Columns only on one side are reported and not compared.
> - A UTF-8 byte order mark (BOM) at the start of the file is removed; otherwise the first header would not match.
> 
> ## Delimiters and encoding
> - Comma, semicolon, tab and pipe are detected. European Excel exports often use `;` with `,` as decimal separator; this checker expects `.` decimals, so convert those first (or export again with `.`).
> - Read files as UTF-8. If you see `Ã©` instead of `é`, the file is Windows-1252: convert with `iconv -f cp1252 -t utf-8`.
> 
> ## Value normalization (applied to every compared cell)
> | Raw | Treated as |
> |---|---|
> | leading/trailing spaces, repeated inner spaces | trimmed, single space |
> | `1,234.50`, `$1,234.50`, `1234.5`, `1234.50 USD` | number 1234.5 |
> | `(150.00)`, `150.00-`, `-$150.00` | number -150 |
> | `12.5%` | number 12.5 (not 0.125) |
> | empty, `null`, `None`, `N/A`, `NA`, `-` | empty |
> | `Paid` vs `paid` | different, unless `--ignore-case` |
> | `09/01/2026`, `2026/09/01`, `01.09.2026` | 2026-09-01 for columns in `--dates` (US month-first unless `--dayfirst`) |
> 
> Numbers are compared as decimals, not floats, so `0.1 + 0.2` problems do not appear. Leading zeros in numeric-looking codes (`00123` vs `123`) compare equal as numbers; if that is wrong for a code column, add it to `--ignore` and compare it separately.
> 
> ## Tolerances
> - `--tol amount=0.01` per column, or `--tol 0.01` for every numeric column.
> - Use the smallest unit of the currency for rounding differences; never use a tolerance to hide a known error.
> - Values inside the tolerance are counted as FORMAT_ONLY and still appear in the bridge as changes.
> 
> ## Finding codes
> | Code | Severity | Meaning |
> |---|---|---|
> | DUPLICATE_KEY | HIGH | the same key appears more than once on one side; only the first row is compared |
> | MISSING_KEY | HIGH | rows with a blank key; they cannot be matched |
> | TOTAL_UNEXPLAINED | HIGH | the bridge does not tie (non-numeric cells, blank keys) |
> | COLUMN_ONLY_IN_OLD / NEW | MEDIUM | schema difference; map it if it was renamed |
> | ROWS_ADDED / ROWS_REMOVED | MEDIUM | keys on one side only |
> | VALUE_CHANGED | MEDIUM | per column, rows whose normalized values differ |
> | RAGGED_ROWS | MEDIUM | rows with more or fewer cells than the header (bad quoting, embedded delimiters) |
> | NON_NUMERIC | MEDIUM | cells in a --sum column that are not numbers |
> | HEADER_FORMAT | LOW | columns matched only after ignoring case and spacing |
> | KEY_FORMAT_DRIFT | LOW | keys equal after ignoring case, spaces, separators and leading zeros; compared as one row |
> | POSSIBLE_REKEY | LOW | a removed and an added row with the same non-key, non-date values |
> | FORMAT_ONLY, DELIMITER, TOTAL_DIFF | INFO | context: equal after normalization, different delimiters, totals moved |
> 
> ## The control-total bridge
> ```
> OLD total
> + amounts of rows only in NEW
> - amounts of rows only in OLD
> + (NEW - OLD) on matched rows
> - extra duplicate or blank-key rows in OLD
> + extra duplicate or blank-key rows in NEW
> = NEW total            (unexplained must be 0)
> ```
> FILE:references/reconciliation-playbook.md
> # Reconciliation playbook: causes of breaks and how to prove them
> 
> Work in this order: duplicates and blank keys, then rows on one side only, then changed values, then totals.
> 
> ## Duplicates
> - **Double posting** (same key, same values twice): a retry, an import run twice, a manual re-entry. Prove: identical rows, often the same created timestamp or batch id. Fix: reverse one posting; add an idempotency key to the import.
> - **Non-unique key** (same key, different values): the key needs another column (line number, currency, entity). Re-run with a composite key.
> 
> ## Rows on one side only
> - **Timing / cut-off**: the record exists in both systems but in different periods (invoice dated 30 Sep, posted 1 Oct). Prove: find it in the next or previous period export. Typical sign: POSSIBLE_REKEY with a date just across the boundary.
> - **Different filters**: one export excludes drafts, voids, test accounts, zero amounts, another entity or currency. Prove: compare the export queries or report settings; count the excluded statuses.
> - **Re-keyed records**: credit note and re-issue, migrated ids, prefix changes (INV- vs IN-). Prove: same customer, amount and date with a new key.
> - **Failed sync**: the record never reached the target. Prove: integration logs, error queue, last successful sync time.
> - **Key format**: case, spaces, leading zeros, separators (KEY_FORMAT_DRIFT). Fix at the source; normalize keys in the export.
> 
> ## Changed values
> | Pattern | Likely cause |
> |---|---|
> | delta is a multiple of 9 (450 -> 405, 1,234 -> 1,324) | transposed digits on manual entry |
> | exact sign flip | debit/credit convention, credit notes stored as positive with a type column |
> | delta equals tax or fee rate x amount | one side gross, the other net |
> | delta of 0.01 to 0.05 | rounding per line vs on the total; half-up vs banker's rounding |
> | amount / rate | currency conversion, different rate date |
> | date off by one day | time zone (UTC vs local) on timestamps near midnight |
> | status differs | sync lag, or the systems use different state machines (paid vs settled) |
> | text differs only in accents or odd characters | encoding (UTF-8 vs Windows-1252) |
> 
> ## Totals
> - Tie the bridge to zero before reporting. A non-zero unexplained amount means blank keys, non-numeric cells or a column that mixes currencies.
> - Report totals per currency; never add USD and EUR.
> - Check the totals against the system's own report (trial balance, payout report), not just against the export.
> 
> ## Proving a cause
> For each break: show the row(s) on both sides, the cause, the amount, and evidence (log line, export setting, the row in the next period). Mark each as: fix in source A, fix in source B, timing (will clear), or accepted difference.
> 
> ## Preventing next month's breaks
> - Same filters and period definition (time zone, inclusive end date) on both exports.
> - Stable, unique keys carried end to end; no manual re-keying.
> - Export amounts as plain numbers with `.` decimals and a separate currency column; dates as ISO 8601.
> - Run the checker on a schedule and alert on HIGH findings or unexplained totals.
> FILE:templates/reconciliation-report.md
> # Reconciliation: <OLD source> vs <NEW source>, <period>
> 
> **Inputs:** <billing-export-sept.csv (14 rows, exported 2026-10-02 by ...)>, <ledger-export-sept.csv (15 rows)>
> **Key:** <invoice_id>   **Compared columns:** <customer, amount, currency, status, invoice_date>
> **Normalization:** <$ and thousands separators removed, (x) = -x, status case ignored, US dates read as dates, tolerance amount 0.01>
> **Result:** <RECONCILES / DIFFERENCES FOUND: 4 breaks, net +835.005, unexplained 0>
> 
> ## Summary
> | Rows OLD | Rows NEW | Matched | Unchanged | Changed | Added | Removed | Duplicates |
> |---|---|---|---|---|---|---|---|
> | <14> | <15> | <13> | <11> | <2> | <1> | <1> | <1> |
> 
> ## Control total bridge (<amount>, <USD>)
> | Step | Amount |
> |---|---|
> | OLD total | <9,545.97> |
> | + rows only in NEW | <310.00> |
> | - rows only in OLD | <310.00> |
> | + changes on matched rows | <-45.00> |
> | + duplicates in NEW | <880.00> |
> | = NEW total | <10,380.97> |
> | Unexplained | <0.00> |
> 
> ## Breaks
> | # | Key(s) | Type | OLD | NEW | Amount | Cause (evidence) | Owner | Action |
> |---|---|---|---|---|---|---|---|---|
> | 1 | <INV-1011> | <Duplicate> | <880.00 x1> | <880.00 x2> | <+880.00> | <posted twice by import retry (batch 7731)> | <GL team> | <reverse second posting> |
> 
> ## Formatting-only differences (no action)
> - <amount formats, status case, date formats, header names>
> 
> ## Recommendations
> - <same filters and period definition on both exports>
> - <add an idempotency key to the ledger import>
> 
> ## Attachments
> - <diff.csv from --out-csv (status, key, column, old, new, delta)>
> FILE:examples/billing-export-sept.csv
> invoice_id,customer,amount,currency,status,invoice_date
> INV-1001,Northwind Traders,1200.00,USD,paid,2026-09-01
> INV-1002,Blue Harbor Cafe,89.90,USD,paid,2026-09-02
> INV-1003,Atlas Fitness,1033.335,USD,paid,2026-09-03
> INV-1004,Greenleaf Dental,450.00,USD,paid,2026-09-05
> INV-1005,Orbit Labs,2500.00,USD,paid,2026-09-08
> INV-1006,Maple & Co,74.50,USD,refunded,2026-09-09
> INV-1007,Copperline Studio,310.00,USD,paid,2026-09-11
> INV-1008,Riverbend School,640.00,USD,paid,2026-09-12
> INV-1009,Juniper Vet Clinic,195.00,USD,paid,2026-09-15
> INV-1010,Northwind Traders,1200.00,USD,paid,2026-09-18
> INV-1011,Summit Roofing,880.00,USD,paid,2026-09-22
> INV-1012,Blue Harbor Cafe,89.90,USD,open,2026-09-25
> INV-1013,Orbit Labs,-150.00,USD,credit,2026-09-26
> INV-1014,Atlas Fitness,1033.33,USD,paid,2026-09-30
> FILE:examples/ledger-export-sept.csv
> Invoice ID;customer_name;Amount;Currency;Status;Invoice Date;gl_account
> INV-1001;Northwind Traders;$1,200.00;USD;Paid;09/01/2026;4000
> INV-1002;Blue Harbor Cafe;$89.90;USD;Paid;09/02/2026;4000
> INV-1003;Atlas Fitness;$1,033.34;USD;Paid;09/03/2026;4000
> INV-1004;Greenleaf Dental;$405.00;USD;Paid;09/05/2026;4000
> INV-1005;Orbit Labs;$2,500.00;USD;Paid;09/08/2026;4000
> INV-1006;Maple & Co;$74.50;USD;Refunded;09/09/2026;4000
> INV-1008;Riverbend School;$640.00;USD;Paid;09/12/2026;4000
> inv-1009;Juniper Vet Clinic;$195.00;USD;Paid;09/15/2026;4000
> INV-1010;Northwind Traders;$1,200.00;USD;Paid;09/18/2026;4000
> INV-1011;Summit Roofing;$880.00;USD;Paid;09/22/2026;4000
> INV-1011;Summit Roofing;$880.00;USD;Paid;09/22/2026;4000
> INV-1012;Blue Harbor Cafe;$89.90;USD;Paid;09/25/2026;4000
> INV-1013;Orbit Labs;($150.00);USD;Credit;09/26/2026;4090
> INV-1014;Atlas Fitness;$1,033.33;USD;Paid;09/30/2026;4000
> INV-1015;Copperline Studio;$310.00;USD;Paid;10/01/2026;4000
> FILE:scripts/csv_recon.py
> #!/usr/bin/env python3
> """CSV diff and reconciliation checker (Python 3 standard library only).
> 
> Compares two CSV exports of the same records (old vs new, system A vs system B) by a
> key, after normalizing the noise that makes naive diffs useless: spaces, header case,
> thousands separators, currency signs, accounting negatives "(12.50)", number
> formatting, optional text case and date formats. Reports schema differences, missing
> or duplicate keys, added and removed rows, changed values per column (with numeric
> tolerances), keys that only differ by format (case, leading zeros, spaces) and a
> control-total bridge for amount columns: old total + added - removed + changes = new.
> 
> Usage:
>   python3 csv_recon.py OLD.csv NEW.csv --key id [--key2 line] [--map old_col=new_col]
>         [--ignore col,col] [--tol amount=0.01] [--sum amount] [--ignore-case]
>         [--dates col,col] [--dayfirst] [--limit 20] [--out-csv diff.csv] [--json]
>   python3 csv_recon.py --self-test
> Exit codes: 0 = files reconcile (no differences after normalization and tolerance),
> 1 = differences found, 2 = bad input (missing file, missing key column).
> """
> import argparse, csv, datetime, io, json, re, sys
> from decimal import Decimal, InvalidOperation
> 
> SEV_ORDER = {"HIGH": 0, "MEDIUM": 1, "LOW": 2, "INFO": 3}
> NUM_RE = re.compile(r"^[+-]?(\d+(\.\d*)?|\.\d+)([eE][+-]?\d+)?$")
> DATE_FORMATS = ["%Y-%m-%d", "%Y/%m/%d", "%Y%m%d", "%d.%m.%Y", "%Y-%m-%dT%H:%M:%S", "%Y-%m-%d %H:%M:%S"]
> 
> 
> class InputError(Exception):
>     pass
> 
> 
> def norm_header(h):
>     return re.sub(r"[\s_\-]+", "_", h.strip().lstrip("\ufeff").lower())
> 
> 
> def read_csv(text, name):
>     text = text.lstrip("\ufeff")
>     if not text.strip():
>         raise InputError(f"{name} is empty")
>     sample = text[:4096]
>     try:
>         dialect = csv.Sniffer().sniff(sample, delimiters=",;\t|")
>     except csv.Error:
>         dialect = csv.excel
>     rows = list(csv.reader(io.StringIO(text), dialect))
>     rows = [r for r in rows if any(c.strip() for c in r)]
>     header = [h.strip() for h in rows[0]]
>     body = []
>     for i, r in enumerate(rows[1:], 2):
>         if len(r) != len(header):
>             body.append((i, dict(zip(header, r + [""] * (len(header) - len(r)))), len(r)))
>         else:
>             body.append((i, dict(zip(header, r)), len(r)))
>     return header, body, getattr(dialect, "delimiter", ",")
> 
> 
> def parse_number(s):
>     """Return Decimal for '1,234.50', '$1,234.50', '(12.00)', '-5', '12.5%' (as 12.5), else None."""
>     t = s.strip().replace("\u00a0", "").replace(" ", "")
>     if not t:
>         return None
>     neg = False
>     if t.startswith("(") and t.endswith(")"):
>         neg, t = True, t[1:-1]
>     if t.endswith("-") and NUM_RE.match(t[:-1].lstrip("$")):
>         neg, t = True, t[:-1]
>     t = re.sub(r"^([+-]?)(USD|EUR|GBP|[$\u20ac\u00a3])", r"\1", t)
>     t = re.sub(r"(USD|EUR|GBP|[$\u20ac\u00a3])$", "", t)
>     t = t.rstrip("%")
>     if re.match(r"^[+-]?\d{1,3}(,\d{3})+(\.\d+)?$", t):
>         t = t.replace(",", "")
>     if not NUM_RE.match(t):
>         return None
>     try:
>         d = Decimal(t)
>     except InvalidOperation:
>         return None
>     return -d if neg else d
> 
> 
> def parse_date(s, dayfirst):
>     t = s.strip()
>     fmts = DATE_FORMATS + (["%d/%m/%Y"] if dayfirst else ["%m/%d/%Y"])
>     for f in fmts:
>         try:
>             return datetime.datetime.strptime(t, f).date().isoformat() if "%H" not in f else datetime.datetime.strptime(t, f).isoformat()
>         except ValueError:
>             pass
>     return None
> 
> 
> def normalize(value, col, opts):
>     v = value.strip()
>     if col in opts["dates"]:
>         d = parse_date(v, opts["dayfirst"])
>         if d:
>             return ("date", d)
>     n = parse_number(v)
>     if n is not None:
>         return ("num", n)
>     if v.lower() in ("", "null", "none", "n/a", "na", "-"):
>         return ("empty", "")
>     v = re.sub(r"\s+", " ", v)
>     return ("text", v.lower() if opts["ignore_case"] else v)
> 
> 
> def same(a, b, col, opts):
>     if a[0] == "num" and b[0] == "num":
>         tol = opts["tol"].get(col, opts["tol"].get("*", Decimal(0)))
>         return abs(a[1] - b[1]) <= tol
>     return a == b
> 
> 
> def key_variant(k):
>     """Format-insensitive form of a key: case, spaces, separators and leading zeros."""
>     t = re.sub(r"[\s\-_./]", "", k.lower())
>     return re.sub(r"(?<!\d)0+(?=\d)", "", t)
> 
> 
> def reconcile(old_text, new_text, keys, opts):
>     oh, ob, odelim = read_csv(old_text, "OLD")
>     nh, nb, ndelim = read_csv(new_text, "NEW")
>     findings = []
> 
>     def add(sev, code, detail, count=1):
>         findings.append({"severity": sev, "code": code, "detail": detail, "count": count})
> 
>     # column matching: explicit map, then exact, then normalized header
>     cmap, fuzzy = {}, []
>     n_by_norm = {norm_header(h): h for h in nh}
>     for h in oh:
>         if h in opts["map"]:
>             target = opts["map"][h]
>             if target not in nh:
>                 raise InputError(f"--map target column '{target}' not in NEW")
>             cmap[h] = target
>         elif h in nh:
>             cmap[h] = h
>         elif norm_header(h) in n_by_norm:
>             cmap[h] = n_by_norm[norm_header(h)]
>             fuzzy.append(f"{h} = {cmap[h]}")
>     if fuzzy:
>         add("LOW", "HEADER_FORMAT", f"{len(fuzzy)} column(s) matched by case/spacing only: " + "; ".join(fuzzy), len(fuzzy))
>     only_old = [h for h in oh if h not in cmap]
>     only_new = [h for h in nh if h not in cmap.values()]
>     for h in only_old:
>         add("MEDIUM", "COLUMN_ONLY_IN_OLD", f"'{h}' has no match in NEW (use --map {h}=<new name> if it was renamed)")
>     for h in only_new:
>         add("MEDIUM", "COLUMN_ONLY_IN_NEW", f"'{h}' has no match in OLD")
>     for k in keys:
>         if k not in oh:
>             raise InputError(f"key column '{k}' not in OLD header {oh}")
>         if cmap.get(k) not in nh:
>             raise InputError(f"key column '{k}' has no match in NEW header {nh}")
>     if odelim != ndelim:
>         add("INFO", "DELIMITER", f"OLD uses '{odelim}', NEW uses '{ndelim}'")
> 
>     def index(body, side, colnames):
>         idx, dups, blanks, ragged = {}, {}, 0, 0
>         for line, row, ncells in body:
>             if ncells != (len(oh) if side == "OLD" else len(nh)):
>                 ragged += 1
>             kv = tuple(row.get(c, "").strip() for c in colnames)
>             if not all(kv):
>                 blanks += 1
>                 continue
>             if kv in idx:
>                 dups.setdefault(kv, [idx[kv][0]]).append(line)
>             else:
>                 idx[kv] = (line, row)
>         return idx, dups, blanks, ragged
> 
>     oidx, odups, oblank, orag = index(ob, "OLD", keys)
>     nidx, ndups, nblank, nrag = index(nb, "NEW", [cmap[k] for k in keys])
>     for side, dups in (("OLD", odups), ("NEW", ndups)):
>         for kv, lines in dups.items():
>             add("HIGH", "DUPLICATE_KEY", f"{side} key {'/'.join(kv)} on lines {', '.join(map(str, lines))} (only the first is compared)")
>     for side, n in (("OLD", oblank), ("NEW", nblank)):
>         if n:
>             add("HIGH", "MISSING_KEY", f"{side} has {n} row(s) with a blank key (not compared)", n)
>     for side, n in (("OLD", orag), ("NEW", nrag)):
>         if n:
>             add("MEDIUM", "RAGGED_ROWS", f"{side} has {n} row(s) with a different number of cells than the header", n)
> 
>     removed = [k for k in oidx if k not in nidx]
>     added = [k for k in nidx if k not in oidx]
>     # keys that only differ by format
>     drift = []
>     add_by_variant = {}
>     for k in added:
>         add_by_variant.setdefault(tuple(key_variant(x) for x in k), k)
>     for k in list(removed):
>         v = tuple(key_variant(x) for x in k)
>         if v in add_by_variant:
>             nk = add_by_variant.pop(v)
>             drift.append((k, nk))
>             removed.remove(k); added.remove(nk)
>     for ok, nk in drift:
>         add("LOW", "KEY_FORMAT_DRIFT", f"OLD key {'/'.join(ok)} = NEW key {'/'.join(nk)} after ignoring case, spaces, separators and leading zeros (compared as one row)")
>     if removed:
>         add("MEDIUM", "ROWS_REMOVED", f"{len(removed)} key(s) in OLD only: " + ", ".join('/'.join(k) for k in removed[:opts['limit']]), len(removed))
>     if added:
>         add("MEDIUM", "ROWS_ADDED", f"{len(added)} key(s) in NEW only: " + ", ".join('/'.join(k) for k in added[:opts['limit']]), len(added))
> 
>     compare_cols = [h for h in oh if h in cmap and h not in keys and h not in opts["ignore"]]
>     pairs = [(k, k) for k in oidx if k in nidx] + drift
>     changes, per_col, unchanged, fmt_only = [], {c: 0 for c in compare_cols}, 0, {c: 0 for c in compare_cols}
>     for ok, nk in pairs:
>         orow, nrow = oidx[ok][1], nidx[nk][1]
>         row_changed = False
>         for c in compare_cols:
>             a_raw, b_raw = orow.get(c, ""), nrow.get(cmap[c], "")
>             a, b = normalize(a_raw, c, opts), normalize(b_raw, c, opts)
>             if same(a, b, c, opts):
>                 if a_raw.strip() != b_raw.strip():
>                     fmt_only[c] += 1
>                 continue
>             row_changed = True
>             per_col[c] += 1
>             delta = (b[1] - a[1]) if a[0] == "num" and b[0] == "num" else None
>             changes.append({"key": "/".join(ok), "column": c, "old": a_raw, "new": b_raw,
>                             "delta": str(delta) if delta is not None else ""})
>         unchanged += not row_changed
>     # removed and added rows that look like the same record under a new key or period
>     nondate = [c for c in compare_cols if c not in opts["dates"]]
>     used = set()
>     for rk in removed:
>         orow = oidx[rk][1]
>         for ak in added:
>             if ak in used or not nondate:
>                 continue
>             nrow = nidx[ak][1]
>             hits = sum(same(normalize(orow.get(c, ""), c, opts), normalize(nrow.get(cmap[c], ""), c, opts), c, opts) for c in nondate)
>             if hits == len(nondate):
>                 used.add(ak)
>                 add("LOW", "POSSIBLE_REKEY", f"removed {'/'.join(rk)} and added {'/'.join(ak)} have the same values in {', '.join(nondate)} (re-keyed, re-posted or moved to another period?)")
>                 break
>     for c, n in per_col.items():
>         if n:
>             add("MEDIUM", "VALUE_CHANGED", f"'{c}' differs in {n} row(s)", n)
>     for c, n in fmt_only.items():
>         if n:
>             add("INFO", "FORMAT_ONLY", f"'{c}' equal after normalization in {n} row(s) (formatting, case or within tolerance)", n)
> 
>     bridges = []
>     for col in opts["sum"]:
>         if col not in oh or cmap.get(col) not in nh:
>             raise InputError(f"--sum column '{col}' missing in OLD or NEW")
>         def total(body, c):
>             t, bad = Decimal(0), 0
>             for _, row, _ in body:
>                 n = parse_number(row.get(c, ""))
>                 if n is None:
>                     bad += bool(row.get(c, "").strip())
>                 else:
>                     t += n
>             return t, bad
>         ot, obad = total(ob, col)
>         nt, nbad = total(nb, cmap[col])
>         def val(row, c):
>             return parse_number(row.get(c, "")) or Decimal(0)
>         s_add = sum((val(nidx[k][1], cmap[col]) for k in added), Decimal(0))
>         s_rem = sum((val(oidx[k][1], col) for k in removed), Decimal(0))
>         s_chg = sum((val(nidx[nk][1], cmap[col]) - val(oidx[ok][1], col) for ok, nk in pairs), Decimal(0))
>         s_dup_o = sum((val(r, col) for _, r, _ in ob), Decimal(0)) - sum((val(r, col) for _, r in oidx.values()), Decimal(0))
>         s_dup_n = sum((val(r, cmap[col]) for _, r, _ in nb), Decimal(0)) - sum((val(r, cmap[col]) for _, r in nidx.values()), Decimal(0))
>         explained = ot + s_add - s_rem + s_chg - s_dup_o + s_dup_n
>         unexplained = nt - explained
>         bridges.append({"column": col, "old_total": str(ot), "added": str(s_add), "removed": str(s_rem),
>                         "changed": str(s_chg), "duplicates_old": str(s_dup_o), "duplicates_new": str(s_dup_n),
>                         "new_total": str(nt), "unexplained": str(unexplained), "non_numeric_old": obad, "non_numeric_new": nbad})
>         if nt != ot:
>             add("INFO", "TOTAL_DIFF", f"'{col}' total {ot} -> {nt} (diff {nt - ot}); see bridge")
>         if unexplained != 0:
>             add("HIGH", "TOTAL_UNEXPLAINED", f"'{col}' bridge leaves {unexplained} unexplained (blank keys or non-numeric cells?)")
>         if obad or nbad:
>             add("MEDIUM", "NON_NUMERIC", f"'{col}' has {obad} non-numeric cell(s) in OLD and {nbad} in NEW (left out of totals)", obad + nbad)
> 
>     findings.sort(key=lambda f: (SEV_ORDER[f["severity"]], f["code"]))
>     summary = {"old_rows": len(ob), "new_rows": len(nb), "matched": len(pairs), "unchanged": unchanged,
>                "changed_rows": len(pairs) - unchanged, "added": len(added), "removed": len(removed),
>                "compared_columns": compare_cols, "column_map": {k: v for k, v in cmap.items() if k != v}}
>     differs = any(f["severity"] in ("HIGH", "MEDIUM") for f in findings)
>     return {"summary": summary, "findings": findings, "changes": changes, "bridges": bridges,
>             "added_keys": ["/".join(k) for k in added], "removed_keys": ["/".join(k) for k in removed],
>             "reconciles": not differs}
> 
> 
> def render_md(res, old_name, new_name, limit):
>     s = res["summary"]
>     out = [f"# CSV reconciliation: {old_name} vs {new_name}", "",
>            f"**Result:** {'RECONCILES' if res['reconciles'] else 'DIFFERENCES FOUND'}", "",
>            "| Rows OLD | Rows NEW | Matched | Unchanged | Changed | Added | Removed |", "|---|---|---|---|---|---|---|",
>            f"| {s['old_rows']} | {s['new_rows']} | {s['matched']} | {s['unchanged']} | {s['changed_rows']} | {s['added']} | {s['removed']} |", ""]
>     if s["column_map"]:
>         out.append("Column map: " + ", ".join(f"{k} -> {v}" for k, v in s["column_map"].items()))
>         out.append("")
>     out += ["## Findings", ""]
>     if res["findings"]:
>         out += ["| Severity | Code | Detail |", "|---|---|---|"]
>         out += [f"| {f['severity']} | {f['code']} | {f['detail']} |" for f in res["findings"]]
>     else:
>         out.append("No findings.")
>     if res["changes"]:
>         out += ["", f"## Changed values (first {min(limit, len(res['changes']))} of {len(res['changes'])})", "",
>                 "| Key | Column | OLD | NEW | Delta |", "|---|---|---|---|---|"]
>         out += [f"| {c['key']} | {c['column']} | {c['old']} | {c['new']} | {c['delta']} |" for c in res["changes"][:limit]]
>     for b in res["bridges"]:
>         out += ["", f"## Control total bridge: {b['column']}", "", "| Step | Amount |", "|---|---|",
>                 f"| OLD total | {b['old_total']} |", f"| + rows added | {b['added']} |", f"| - rows removed | {b['removed']} |",
>                 f"| + changes on matched rows | {b['changed']} |", f"| - duplicate/blank-key rows in OLD | {b['duplicates_old']} |",
>                 f"| + duplicate/blank-key rows in NEW | {b['duplicates_new']} |", f"| = NEW total | {b['new_total']} |",
>                 f"| Unexplained | {b['unexplained']} |"]
>     return "\n".join(out)
> 
> 
> def parse_args(argv):
>     ap = argparse.ArgumentParser(description="CSV diff and reconciliation checker (stdlib only)")
>     ap.add_argument("old", nargs="?"); ap.add_argument("new", nargs="?")
>     ap.add_argument("--key", help="key column(s) in OLD, comma-separated")
>     ap.add_argument("--map", action="append", default=[], help="old_col=new_col (repeatable)")
>     ap.add_argument("--ignore", default="", help="columns to skip, comma-separated")
>     ap.add_argument("--tol", action="append", default=[], help="col=0.01 or 0.01 for all numeric columns")
>     ap.add_argument("--sum", default="", help="amount columns for the control-total bridge")
>     ap.add_argument("--ignore-case", action="store_true")
>     ap.add_argument("--dates", default="", help="date columns to compare as dates")
>     ap.add_argument("--dayfirst", action="store_true", help="read 03/04/2026 as 3 April")
>     ap.add_argument("--limit", type=int, default=20)
>     ap.add_argument("--out-csv"); ap.add_argument("--json", action="store_true")
>     ap.add_argument("--self-test", action="store_true")
>     return ap, ap.parse_args(argv)
> 
> 
> def build_opts(a):
>     tol = {}
>     for t in a.tol:
>         if "=" in t:
>             c, v = t.split("=", 1); tol[c.strip()] = Decimal(v)
>         else:
>             tol["*"] = Decimal(t)
>     mp = {}
>     for m in a.map:
>         if "=" not in m:
>             raise InputError(f"--map needs old=new, got '{m}'")
>         o, n = m.split("=", 1); mp[o.strip()] = n.strip()
>     split = lambda s: [x.strip() for x in s.split(",") if x.strip()]
>     return {"tol": tol, "map": mp, "ignore": set(split(a.ignore)), "sum": split(a.sum),
>             "ignore_case": a.ignore_case, "dates": set(split(a.dates)), "dayfirst": a.dayfirst, "limit": a.limit}
> 
> 
> # ---------------------------------------------------------------- self-test
> def self_test():
>     D = Decimal
>     O = "id,customer,amount,status,date\nA1,Ann,100.00,paid,2026-09-01\nA2,Bob,50,open,2026-09-02\nA3,Cy,10,paid,2026-09-03\n"
>     def run(old, new, keys=("id",), **kw):
>         opts = {"tol": {}, "map": {}, "ignore": set(), "sum": [], "ignore_case": False, "dates": set(), "dayfirst": False, "limit": 20}
>         opts.update(kw)
>         return reconcile(old, new, list(keys), opts)
>     codes = lambda r: [f["code"] for f in r["findings"]]
>     cases = [
>         ("number 1,234.50", lambda: parse_number("1,234.50") == D("1234.50")),
>         ("currency $1,234.50", lambda: parse_number("$1,234.50") == D("1234.50")),
>         ("accounting (12.00)", lambda: parse_number("(12.00)") == D("-12.00")),
>         ("trailing minus 5-", lambda: parse_number("5-") == D("-5")),
>         ("percent 12.5%", lambda: parse_number("12.5%") == D("12.5")),
>         ("text is not a number", lambda: parse_number("INV-12") is None and parse_number("1,23") is None),
>         ("EUR suffix", lambda: parse_number("99.90 EUR") == D("99.90")),
>         ("date formats", lambda: parse_date("2026-09-01", False) == parse_date("09/01/2026", False) == parse_date("01.09.2026", False)),
>         ("dayfirst", lambda: parse_date("03/04/2026", True) == "2026-04-03"),
>         ("key variant", lambda: key_variant("INV-0012") == key_variant("inv12")),
>         ("identical files reconcile", lambda: run(O, O)["reconciles"] and codes(run(O, O)) == []),
>         ("semicolon + formatting only", lambda: run(O, O.replace(",", ";").replace("100.00", "100").replace("50;", "50.0;"))["reconciles"]),
>         ("added and removed", lambda: (lambda r: r["summary"]["added"] == 1 and r["summary"]["removed"] == 1)(
>             run(O, O.replace("A3,Cy", "A4,Cy")))),
>         ("value change counted", lambda: (lambda r: r["summary"]["changed_rows"] == 1 and "VALUE_CHANGED" in codes(r))(
>             run(O, O.replace("50,open", "55,open")))),
>         ("tolerance hides rounding", lambda: run(O, O.replace("100.00", "100.004"), tol={"amount": D("0.01")})["reconciles"]),
>         ("tolerance does not hide real diff", lambda: not run(O, O.replace("100.00", "100.02"), tol={"amount": D("0.01")})["reconciles"]),
>         ("ignore case", lambda: run(O, O.replace("paid", "PAID"), ignore_case=True)["reconciles"] and not run(O, O.replace("paid", "PAID"))["reconciles"]),
>         ("dates compared as dates", lambda: run(O, O.replace("2026-09-01", "09/01/2026"), dates={"date"})["reconciles"]),
>         ("duplicate key HIGH", lambda: "DUPLICATE_KEY" in codes(run(O, O + "A2,Bob,50,open,2026-09-02\n"))),
>         ("blank key HIGH", lambda: "MISSING_KEY" in codes(run(O, O + ",Zed,5,open,2026-09-09\n"))),
>         ("column only in new", lambda: "COLUMN_ONLY_IN_NEW" in codes(run(O, O.replace("date\n", "date,region\n", 1)))),
>         ("header case matched", lambda: (lambda r: "HEADER_FORMAT" in codes(r) and r["reconciles"])(run(O, O.replace("customer", "Customer")))),
>         ("rename via map", lambda: run(O, O.replace("customer", "client"), map={"customer": "client"})["reconciles"]),
>         ("key format drift", lambda: (lambda r: "KEY_FORMAT_DRIFT" in codes(r) and r["summary"]["added"] == 0)(run(O, O.replace("A3,", "a03,")))),
>         ("possible rekey", lambda: "POSSIBLE_REKEY" in codes(run(O, O.replace("A3,Cy,10,paid,2026-09-03", "A9,Cy,10,paid,2026-10-01"), dates={"date"}))),
>         ("ragged rows", lambda: "RAGGED_ROWS" in codes(run(O, O + "A5,Dee,5\n"))),
>         ("sign before currency", lambda: parse_number("-$5.00") == parse_number("$-5.00") == D("-5.00")),
>         ("composite key", lambda: run("o,l,v\n1,1,a\n1,2,b\n", "o,l,v\n1,2,b\n1,1,a\n", keys=("o", "l"))["reconciles"]),
>         ("bridge explains totals", lambda: (lambda b: D(b["unexplained"]) == 0 and b["old_total"] == "160.00" and b["new_total"] == "175.00")(
>             run(O, O.replace("A3,Cy,10", "A4,Cy,20").replace("50,open", "55,open"), sum=["amount"])["bridges"][0])),
>         ("bridge with duplicate", lambda: D(run(O, O + "A2,Bob,50,open,2026-09-02\n", sum=["amount"])["bridges"][0]["unexplained"]) == 0),
>         ("missing key column error", lambda: _raises(lambda: run(O, O, keys=("nope",)))),
>         ("empty file error", lambda: _raises(lambda: run("", O))),
>         ("BOM stripped", lambda: run("\ufeff" + O, O)["reconciles"]),
>         ("render has result line", lambda: "RECONCILES" in render_md(run(O, O), "a", "b", 5)),
>     ]
>     passed = 0
>     for name, fn in cases:
>         try:
>             ok = bool(fn())
>         except Exception as e:  # noqa: BLE001 - report in test output
>             ok = False; name += f" (raised {e!r})"
>         passed += ok
>         print(("PASS " if ok else "FAIL ") + name)
>     print(f"{passed}/{len(cases)} passed")
>     return 0 if passed == len(cases) else 1
> 
> 
> def _raises(fn):
>     try:
>         fn()
>     except InputError:
>         return True
>     return False
> 
> 
> def main(argv=None):
>     ap, a = parse_args(argv if argv is not None else sys.argv[1:])
>     if a.self_test:
>         return self_test()
>     if not (a.old and a.new and a.key):
>         ap.error("need OLD NEW --key (or --self-test)")
>     try:
>         opts = build_opts(a)
>         with open(a.old, encoding="utf-8-sig", newline="") as f1, open(a.new, encoding="utf-8-sig", newline="") as f2:
>             old_text, new_text = f1.read(), f2.read()
>         res = reconcile(old_text, new_text, [k.strip() for k in a.key.split(",")], opts)
>     except (OSError, UnicodeDecodeError, InputError, InvalidOperation) as e:
>         print(f"error: {e}", file=sys.stderr)
>         return 2
>     if a.out_csv:
>         with open(a.out_csv, "w", newline="", encoding="utf-8") as fh:
>             w = csv.writer(fh)
>             w.writerow(["status", "key", "column", "old", "new", "delta"])
>             for k in res["removed_keys"]:
>                 w.writerow(["removed", k, "", "", "", ""])
>             for k in res["added_keys"]:
>                 w.writerow(["added", k, "", "", "", ""])
>             for c in res["changes"]:
>                 w.writerow(["changed", c["key"], c["column"], c["old"], c["new"], c["delta"]])
>     print(json.dumps(res, indent=2, default=str) if a.json else render_md(res, a.old, a.new, a.limit))
>     return 0 if res["reconciles"] else 1
> 
> 
> if __name__ == "__main__":
>     sys.exit(main())

---
[← Back to Coding & Development](README.md) · [Main index](../../README.md)