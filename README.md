# MustardMark

An Excel add-in for audit evidence, built for **AudiTree**, an offshore audit firm. It was previously called *Audit Snip*.

> The code belongs to the company and is kept private. This repo describes the project and my role in it.

## What it does

Auditors usually check numbers by switching between Excel and a pile of PDFs. MustardMark brings the client's documents (PDFs, scans, photos, Excel files) into Excel and links every number in the working paper to its source. A reviewer can then check any figure in one click.

## Key features

- **Documents** – open, zoom and search client files inside Excel, with OCR for scanned pages
- **Capture** – snip single values, sums and whole tables; bulk invoice extraction
- **Checking** – go to source, tick marks, smart matching for vouching, bank match, cross-referencing
- **FS Suite** – casting with suggested totals, balance checks, statement-to-notes cross-check, prior-period check, version compare, Word financial statements
- **Audit trail** – tracks changes and deletions; links follow cells when they move
- **Review** – evidence list, sign-off, review notes, exception report, sampling, review dashboard

## Tech stack

- JavaScript, Office.js (Excel add-in)
- Webpack, Babel
- Vitest unit tests, Husky pre-commit hooks
- Azure Static Web Apps hosting, rolled out through the Microsoft 365 admin centre

## My role

- Built and maintain the add-in, from the first prototype to v11
- Gathered requirements by surveying auditors on the features they use every day
- Planned new features with the audit team and turned their feedback into releases
- Wrote unit tests and worked with testers on test cases and bug fixes
- Set up the Azure deployment with the IT team
