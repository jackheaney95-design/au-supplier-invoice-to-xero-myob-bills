# AU supplier invoice extraction: ABN, GST and bill-import CSV reference

A small, public-domain (CC0) reference for anyone turning Australian supplier invoices into accounting imports. It covers:

- reading supplier invoices from **text PDFs and CSVs** without uploading them anywhere
- the **ATO 11-digit ABN checksum**
- **10% GST** splits (GST-inclusive, GST-exclusive, GST-free) with cent-accurate rounding
- **duplicate invoice** detection
- the **47% no-ABN withholding** rule and the BAS labels it touches
- the column layouts for **Xero Bills**, **MYOB Purchases** and **QuickBooks Online Bills** CSV imports

It is the rule set behind [BillDrop AU](https://billdrop.crispsuite.com), a browser-only supplier invoice extractor from [CrispSuite](https://crispsuite.com). You don't need BillDrop to use anything here.

> General information only, not tax advice. Confirm GST and withholding treatment with a registered tax or BAS agent.

## Contents

| Path | What it is |
| --- | --- |
| [`specs/abn-gst-and-csv-specs.md`](specs/abn-gst-and-csv-specs.md) | Algorithms, rounding rules and full column specs |
| [`samples/au-supplier-invoices-sample.csv`](samples/au-supplier-invoices-sample.csv) | 7 fictional AU supplier bills (8 lines): valid, invalid and missing ABNs, a duplicate, a mixed GST / GST-free bill |
| [`samples/xero-bills-import-example.csv`](samples/xero-bills-import-example.csv) | Those bills as a Xero Bills import (duplicate excluded) |
| [`samples/myob-purchases-example.csv`](samples/myob-purchases-example.csv) | The same as a MYOB service purchases import |
| [`samples/qbo-bills-example.csv`](samples/qbo-bills-example.csv) | The same as a QuickBooks Online bills import |

Supplier names in the samples are illustrative and the ABNs are checksum-valid examples, not those businesses' real ABNs.

## 1. Getting text out of supplier invoices

Most supplier invoices arrive as **text PDFs** (emailed or downloaded from a portal). The text layer can be read in the browser with [pdf.js](https://mozilla.github.io/pdf.js/) and no server:

1. `getTextContent()` returns positioned text items per page.
2. Drop rotated items (watermarks), convert coordinates to top-down, and group items whose baselines are within about half a text height into one **visual line**, sorted left to right.
3. Join items with a wide gap using several spaces, so `Total` and `$343.75` stay distinguishable.
4. Run label rules over the lines (below). If a page has almost no characters it is a scan or photo: there is no text to read, and OCR is a different problem.

To keep it fully local, serve the pdf.js worker, CMaps and standard fonts from your own origin and set `connect-src 'self'; worker-src 'self' blob:` in your Content-Security-Policy.

### Label rules that work on AU invoices

| Field | Labels (case-insensitive) | Notes |
| --- | --- | --- |
| ABN | `ABN`, `A.B.N.`, `ABN No`, `ABN:` followed by 11 digits in any grouping | Take the first one: the supplier's ABN is printed at the top; the customer's (if any) comes later |
| Invoice number | `Invoice No`, `Invoice Number`, `Invoice #`, `Tax Invoice No` | Must contain a digit |
| Invoice date | `Invoice Date`, `Date of issue`, `Issue date`, `Date` | Day-first: `02/12/2026` is 2 December |
| Due date | `Due date`, `Payment due`, `Pay by`, `Due by` | |
| Total | in priority order: `Total (inc GST)`, `Total amount due/payable`, `Amount due`, `Invoice total`, `Total` | Never `Total ex GST` or `Total includes GST of …` |
| GST | `Total includes GST of`, `GST included`, `Total GST`, `GST`, `GST 10%`, `Tax (10%)` | Skip lines saying `inc GST`, `ex GST` or `GST-free` |
| Net | `Subtotal`, `Total ex GST`, `Amount ex GST` | |

Money values should be parsed straight to **integer cents** (`"$1,234.50"` → `123450`), never through floating point.

## 2. ATO ABN checksum

An ABN is 11 digits. To validate it:

1. Subtract 1 from the first (left-most) digit.
2. Multiply each digit by its weight: **10, 1, 3, 5, 7, 9, 11, 13, 15, 17, 19**.
3. Add the 11 products.
4. The ABN is valid if the total divides evenly by **89**.

Worked example (the ATO's own), `51 824 753 556`: `(5−1)×10 + 1×1 + 8×3 + 2×5 + 4×7 + 7×9 + 5×11 + 3×13 + 5×15 + 5×17 + 6×19 = 534 = 6 × 89` → valid.

```ts
const W = [10, 1, 3, 5, 7, 9, 11, 13, 15, 17, 19];
export function isValidAbn(input: string): boolean {
  const d = input.replace(/\s/g, '');
  if (!/^[1-9]\d{10}$/.test(d)) return false;
  const sum = [...d].reduce((s, c, i) => s + (Number(c) - (i === 0 ? 1 : 0)) * W[i], 0);
  return sum % 89 === 0;
}
```

A pass means the number is well-formed (it catches typos and transpositions). It does **not** prove the ABN is active, belongs to that supplier or is registered for GST; check new suppliers on [ABN Lookup](https://abr.business.gov.au/).

## 3. GST: 10%, to the cent

| Amount type | GST | Net | Total |
| --- | --- | --- | --- |
| GST-inclusive total `T` | `round(T / 11)` | `T − GST` | `T` |
| GST-exclusive net `N` | `round(N × 10%)` | `N` | `N + GST` |
| GST-free `A` | `0` | `A` | `A` |

Round half away from zero on integer cents: GST-inclusive is `floor((2·|T| + 11) / 22)`, GST-exclusive is `floor((|N| + 5) / 10)`, then restore the sign. Examples: `$343.75 → $31.25`, `$150.00 → $13.64`, `$589.00 ex → $58.90`.

**Mixed invoices.** If an invoice states GST lower than 1/11th of its total (beyond a couple of cents of rounding), the difference is usually GST-free items. Split it into a taxable line of `GST × 11` and a GST-free line for the rest: `$152.50` total with `$8.00` GST → `$88.00` taxable + `$64.50` GST-free.

A **tax invoice** is needed to claim GST credits on purchases over **A$82.50** (GST-inclusive), so it's worth flagging invoices over that amount that aren't labelled "Tax invoice".

## 4. Duplicate invoices

Flag a bill as a duplicate of an earlier one in the batch when both:

- come from the same supplier: same **valid ABN**, or (when there's no valid ABN) the same **normalised name** (lower case, punctuation and `Pty Ltd`-style suffixes removed), and
- have the same **normalised invoice number**: upper case, non-alphanumerics removed, a leading `INV`/`INVOICE` prefix and leading zeros dropped, so `INV-000123` matches `inv 123`.

Leave duplicates out of exports by default and list them for review. Bills without an invoice number can't be matched this way.

## 5. 47% no-ABN withholding

If a supplier making a supply to your business doesn't quote an ABN, you may have to **withhold 47%** of the payment and send it to the ATO, reported at **W4** on the BAS. An ABN that fails the checksum is treated as not quoted. Common exceptions:

- the payment is **A$75 or less, excluding GST**
- the supplier is an individual or hobbyist and gives you a signed **Statement by a supplier**
- the supply is wholly private or domestic for the supplier, or the supplier isn't carrying on an enterprise in Australia

A practical flag: *no valid ABN* **and** *net amount over A$75* → show `round(total × 47%)` as the possible withholding amount and let a person decide.

## 6. BAS labels from a batch of bills

| Label | Meaning | From bills |
| --- | --- | --- |
| G10 | Capital purchases | Bills you mark as capital |
| G11 | Non-capital purchases | Sum of totals (GST-inclusive), excluding duplicates |
| G14 | Purchases with no GST in the price | Sum of GST-free lines |
| 1B | GST on purchases | Sum of GST |
| W4 | Amounts withheld where no ABN quoted | Sum of flagged 47% amounts you actually withheld |

## 7. Import CSV formats (summary)

Full column-by-column specs are in [`specs/abn-gst-and-csv-specs.md`](specs/abn-gst-and-csv-specs.md).

- **Xero Bills** (`Business › Bills to pay › Import`): one row per line, `*ContactName, *InvoiceNumber, *InvoiceDate, *DueDate, *Quantity, *UnitAmount, *AccountCode, *TaxType` required. Tax types `GST on Expenses` / `GST Free Expenses`. Choose "Tax inclusive" if `UnitAmount` includes GST.
- **MYOB Purchases** (`File › Import Data › Purchases › Service Purchases`): `Co./Last Name, Date, Supplier Invoice #, Inclusive, Description, Account #, Amount, Inc-Tax Amount, Tax Code (GST/FRE), GST Amount …`, a **blank line between purchases**.
- **QuickBooks Online Bills**: `Bill No, Supplier, Bill Date, Due Date, Memo, Account, Line Description, Line Amount, Line Tax Code, Line Tax Amount`; amounts exclusive of tax.

All dates `DD/MM/YYYY`; all amounts plain decimals with two places, no currency symbol. Neutralise cells that start with `=`, `+`, `@` or `-` (when not a number) to avoid spreadsheet formula injection.

## Try it

[BillDrop AU](https://billdrop.crispsuite.com) applies all of the above in your browser, with a one-click sample batch that shows every check. Free for up to 5 bills per batch; Pro is A$29 once. Other browser-local tools for AU bookkeeping are at [crispsuite.com](https://crispsuite.com).

## License

[CC0 1.0 Universal](LICENSE): public domain. Copy, adapt and reuse without attribution.
