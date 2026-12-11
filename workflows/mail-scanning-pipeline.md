# Mail Scanning Pipeline

A workflow for turning piles of paper mail into organized digital files with minimal effort from the owner.

## Overview

```mermaid
flowchart LR
    A["Owner scans mixed batch<br/>(any scanner)"] --> B["Scan inbox folder"]
    B --> C["Split batch into<br/>one PDF per document"]
    C --> D["Identify document:<br/>date, organization, type"]
    D --> E["Name date-first:<br/>YYYY-MM-DD Organization - Doc Type.pdf"]
    E --> F["File into structured folders"]
    F --> G["Show owner a summary<br/>of what was filed where"]
```

## Step 1: Scan

- The owner scans paper mail in mixed batches, whatever is in the pile, in any order.
- Multi-page documents and several documents can be in one scan file.
- Save scans to a single **scan inbox** folder, for example `/Personal/Scans to File`.

## Step 2: Split

- Review each batch and identify where one document ends and the next begins (letterhead, page numbers, new dates, new organizations).
- Split the batch into **one PDF per document**.
- Keep multi-page documents together.
- Keep the original batch file until the owner confirms the split looks right.

## Step 3: Identify

For each document, determine:

- **Document date:** the date printed on the document, not the scan date. If none is printed, use the scan date and note it.
- **Organization:** the business or agency that issued it, using a short, consistent name.
- **Document type:** for example, Statement, Bill, Receipt, Notice, Letter, Policy, Invoice.

If a document is unclear, put it in a "Needs review" list rather than guessing.

## Step 4: Name

Use a date-first naming pattern so files sort chronologically:

```
YYYY-MM-DD Organization - Doc Type.pdf
```

Examples (generic):

```
2026-03-04 Example Utility Co - Bill.pdf
2026-03-05 Example Bank - Statement.pdf
2026-03-07 Example Landscaping - Invoice.pdf
```

Rules:

- Use ISO dates (`YYYY-MM-DD`).
- Use consistent organization names (pick one spelling and stick to it).
- Avoid special characters that cause trouble across operating systems: `/ \ : * ? " < > |`.
- If two documents would get the same name, add a short suffix such as ` (2)`.

## Step 5: File

Use a simple folder structure based on the owner's life. Example:

```
/House
  /Bank
  /Landscaping
  /Utilities
  /Insurance
/Personal
  /Legal
  /Medical
  /Scans to File      <- scan inbox
/Business
  /Receipts
  /Tax
```

Rules:

- Household papers go under the household folders by category.
- Private legal documents go in a dedicated private folder.
- **Never rename the owner's older files.**
- **Never delete anything.** After filing, leave the original batch in place or move it to an archive folder, and let the owner decide when to remove it.
- If a destination is uncertain, ask rather than guessing.

## Step 6: Report

After each batch, show the owner a short summary:

| Original batch | New file | Filed in |
| --- | --- | --- |
| Batch 2026-03-08 | `2026-03-04 Example Utility Co - Bill.pdf` | `/House/Utilities` |
| Batch 2026-03-08 | `2026-03-05 Example Bank - Statement.pdf` | `/House/Bank` |

Include any items that need review, and any deadlines spotted in the documents (for example, a bill due date), without taking action on them.
