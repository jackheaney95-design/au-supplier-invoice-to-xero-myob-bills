# ABN, GST and bill-import CSV specifications

Reference specs for extracting Australian supplier invoices and producing Xero, MYOB and QuickBooks Online bill imports. CC0. Used by [BillDrop AU](https://billdrop.crispsuite.com).

General information only, not tax advice.

## 1. Money

- Store every amount as **integer cents**. Parse strings directly: strip `A$`, `$`, `AUD`, spaces and thousands separators; `(12.00)`, `-12.00`, `12.00-` and `12.00 DR` are negative; `12.00 CR` is positive. A third decimal rounds half away from zero.
- Output as plain decimals: `1234.5` → `1234.50`, `-0.5` → `-0.50`.

## 2. ABN

| Item | Rule |
| --- | --- |
| Format | 11 digits; printed as `NN NNN NNN NNN` |
| First digit | 1–9 (a leading 0 is never valid) |
| Weights | `[10, 1, 3, 5, 7, 9, 11, 13, 15, 17, 19]` |
| Algorithm | `Σ (dᵢ − [i = 0]) × wᵢ ≡ 0 (mod 89)` |
| Worked example | `51 824 753 556` → 534 = 6 × 89 → valid |
| Status | `valid` (passes), `invalid` (present but fails or wrong length), `missing` (none on the invoice) |

Test vectors:

| ABN | Weighted sum | Valid |
| --- | --- | --- |
| 51 824 753 556 | 534 | yes |
| 51 824 753 557 | 553 | no |
| 15 824 753 556 | — | no |
| 63 901 234 280 | multiple of 89 | yes (sample) |
| 92 904 321 041 | not a multiple of 89 | no (sample typo of 92 904 321 040) |

## 3. GST

AU GST rate: 10%.

| Function | Definition (integer cents, sign restored after) |
| --- | --- |
| `gstInclusive(T)` | `floor((2·|T| + 11) / 22)`: 1/11th, half away from zero |
| `gstExclusive(N)` | `floor((|N| + 5) / 10)`: 10%, half away from zero |
| inclusive split | `gst = gstInclusive(T)`, `net = T − gst` |
| exclusive split | `gst = gstExclusive(N)`, `total = N + gst` |
| GST-free | `gst = 0`, `net = total` |

Test vectors: `34375 → 3125`, `15000 → 1364`, `100 → 9`, `6 → 1`, `5 → 0`; exclusive `58900 → 5890`, `15 → 2`, `14 → 1`, `5 → 1`, `4 → 0`.

**Reconstructing lines from document totals** (total `T`, stated GST `G`):

1. `G = 0` → one GST-free line of `T`.
2. `|gstInclusive(T) − G| ≤ 2` → one taxable line: total `T`, GST `G`.
3. otherwise → a taxable line (total `11·G`, GST `G`) and a GST-free line (`T − 11·G`).

If no GST is stated: use `T − net` when a net/subtotal is printed; `0` when the invoice says GST-free or shows no ABN; otherwise assume `gstInclusive(T)` and warn.

Tax invoice threshold: GST credits on purchases over **A$82.50** (GST-inclusive) need a tax invoice.

## 4. Duplicates

```
supplierKey = abnStatus == 'valid' ? 'abn:' + abn : 'name:' + normSupplier(name)
invoiceKey  = upper(invoiceNo) → remove [^A-Z0-9] → strip leading (INVOICE|INV|TAXINV|NO) before a digit → strip leading zeros
duplicate   = an earlier bill in the batch has the same supplierKey + invoiceKey
```

`normSupplier`: lower case, `&` → `and`, punctuation removed, words `pty ltd limited proprietary the inc co company trust trustee for as atf australia aust au` removed, whitespace collapsed. A bill with no valid ABN also matches an earlier bill whose supplier (with a valid ABN) has the same normalised name.

## 5. No-ABN withholding

| Condition | Result |
| --- | --- |
| ABN valid | not flagged |
| ABN missing or invalid, net ≤ A$75.00 | not flagged (below threshold) |
| ABN missing or invalid, net > A$75.00 | flagged; amount = `floor((|T| × 47 + 50) / 100)` (47%, half up) |

Other exceptions (Statement by a supplier, private or domestic supplies, non-enterprise) need a human decision. Withheld amounts are reported at **W4**.

## 6. Supplier invoice CSV input

Header aliases (matched after lower-casing and removing punctuation and bracketed text):

| Field | Accepted headers |
| --- | --- |
| Supplier | supplier, supplier name, vendor, vendor name, contact, contact name, payee, co last name, business name, from, name |
| ABN | abn, supplier abn, vendor abn, australian business number |
| Invoice number | invoice number, invoice no, invoice, invoice id, invoice ref, bill number, bill no, supplier invoice, reference, ref, document number |
| Invoice date | invoice date, date, bill date, issue date, tax date, document date |
| Due date | due date, payment due, date due |
| Description | description, line description, item, item description, memo, details, product, service |
| Total (inc GST) | total, total inc gst, amount inc gst, gross, gross amount, inc tax amount, line total, total amount |
| Net (ex GST) | net, net amount, amount ex gst, subtotal, total ex gst, ex gst |
| Amount | amount, line amount, value, price, unit amount |
| GST | gst, gst amount, tax, tax amount, gst total |
| Tax code | tax code, gst code, tax type, gst treatment, tax treatment, gst status, tax rate |

Tax code values: `FRE`, `GST-free`, `GST Free Expenses`, `N-T`, `Input Taxed`, `Exempt`, `BAS Excluded`, `0%` → GST-free; `Ex`, `Exclusive`, `Ex GST`, `Plus GST` → exclusive; `GST`, `Inc`, `Inclusive`, `10%`, `GST on Expenses`, `CAP`, `NCG` → inclusive.

Rows with the same supplier + invoice number are one bill (one line per row). A row with blank supplier and invoice number continues the previous bill. The header row may follow a few preamble rows. Delimiter `,`, `;` or tab is auto-detected.

## 7. Xero Bills import CSV

Import: *Business › Bills to pay › Import*. One row per bill line; rows with the same `*ContactName` + `*InvoiceNumber` form one bill.

| # | Column | Required | Value |
| --- | --- | --- | --- |
| 1 | `*ContactName` | yes | Supplier name |
| 2 | `EmailAddress` | | |
| 3–10 | `POAddressLine1`…`POAddressLine4`, `POCity`, `PORegion`, `POPostalCode`, `POCountry` | | |
| 11 | `*InvoiceNumber` | yes | Supplier invoice number |
| 12 | `*InvoiceDate` | yes | `DD/MM/YYYY` |
| 13 | `*DueDate` | yes | `DD/MM/YYYY` (invoice date if none) |
| 14 | `Total` | | Bill total on the first line |
| 15 | `InventoryItemCode` | | |
| 16 | `Description` | | Line description |
| 17 | `*Quantity` | yes | `1` |
| 18 | `*UnitAmount` | yes | Line total **inc GST** (import as "Tax inclusive") |
| 19 | `*AccountCode` | yes | e.g. `300` Purchases, `425` Freight & Courier, `429` General Expenses, `489` Telephone & Internet |
| 20 | `*TaxType` | yes | `GST on Expenses` or `GST Free Expenses` |
| 21 | `TaxAmount` | | Line GST |
| 22–25 | `TrackingName1`, `TrackingOption1`, `TrackingName2`, `TrackingOption2` | | |
| 26 | `Currency` | | `AUD` |

## 8. MYOB Purchases import (service purchases)

Import: *File › Import Data › Purchases › Service Purchases*, comma-separated, first record is a header. A **blank line ends each purchase**; consecutive rows are lines of the same purchase.

| Column | Value |
| --- | --- |
| `Co./Last Name` | Supplier card name (must match) |
| `First Name` | blank for companies |
| `Purchase #` | blank (MYOB numbers it) |
| `Date` | `DD/MM/YYYY` |
| `Supplier Invoice #` | Supplier invoice number |
| `Inclusive` | `X` = amounts include tax |
| `Description` | Line description |
| `Account #` | e.g. `6-2300` |
| `Amount` | Line net (ex GST) |
| `Inc-Tax Amount` | Line total (inc GST) |
| `Tax Code` | `GST` or `FRE` |
| `Non-GST Amount` | GST-free portion |
| `GST Amount` | Line GST |
| `Import Duty Amount` | `0.00` |
| `Journal Memo` | Source file, ABN, withholding note |
| `Purchase Status` | `B` (bill) |
| `Promised Date` | Due date |
| `Card ID` | optional |

## 9. QuickBooks Online Bills import CSV

One row per line; rows with the same `Bill No` + `Supplier` form one bill. Amounts are **exclusive of tax**.

| Column | Value |
| --- | --- |
| `Bill No` | Supplier invoice number |
| `Supplier` | Supplier name |
| `Bill Date` | `DD/MM/YYYY` |
| `Due Date` | `DD/MM/YYYY` |
| `Terms` | optional |
| `Location` | optional |
| `Memo` | Source file, ABN, withholding note |
| `Account` | Expense account name, e.g. `Telephone` |
| `Line Description` | Line description |
| `Line Amount` | Line net (ex GST) |
| `Line Tax Code` | `GST` or `GST free` |
| `Line Tax Amount` | Line GST |
| `Currency Code` | `AUD` |

## 10. GST / BAS credit summary CSV

One row per bill: `Supplier, ABN, ABN status, Invoice number, Invoice date, Category, Total (inc GST), GST credit (1B), Net (ex GST), Taxable purchases (inc GST), GST-free purchases (G14), Tax invoice, 47% withholding flag, 47% withholding amount, Duplicate of, Source file`, then label totals `G11`, `G14`, `1B`, `W4`, bills included, duplicates excluded and bills flagged for withholding.

Sample batch totals (duplicates excluded): G11 `2009.15`, G14 `284.50`, 1B `156.79`, W4 `336.05`.
