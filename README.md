# recon-statement

[![tests](https://github.com/deebamir/recon-statement/actions/workflows/tests.yml/badge.svg)](https://github.com/deebamir/recon-statement/actions/workflows/tests.yml)

A small Python tool that matches bank statement lines to cashbook lines and produces the formal **bank reconciliation statement**, proving the difference is nil.

> All data in this repo is **mock data** with planted errors. No real company or bank is involved.

## The problem

At month end the cashbook balance and the bank statement balance rarely agree. Finding out why is slow, manual work in Excel. This tool does the matching, explains what is left over, suggests the correcting journals and shows the books and the bank agreeing.

## What it does

1. **Matches** bank lines to cashbook lines using ordered rules. Every match records the rule used, a confidence score and a plain-English explanation.
2. **Batch matcher**: finds one bank line (for example a payroll run) that equals several cashbook lines added together, within a date window and with a safety cap so it cannot run away.
3. **Statement**: builds the reconciliation statement (adjusted cashbook vs adjusted bank) in Excel, with a sign-off block (prepared by, reviewed by, date). A switch gives UK or US wording.
4. **Exception triage**: classifies what is left (timing difference, missing bank charge, possible duplicate, transposed digits, reversed sign, direct debit, dishonoured cheque, bank interest), suggests journals and produces an ageing report.

## Sample output

The statement before triage (two items on the bank side and three in the cashbook still unresolved):

![Bank reconciliation statement](docs/statement_uk.png)

After posting the suggested journals, the books and the bank agree:

![Triage result](docs/triage_result.png)

## Quick start

Needs Python 3.10 or newer.

```
git clone https://github.com/deebamir/recon-statement.git
cd recon-statement
python -m venv .venv
.venv\Scripts\activate        # on Mac/Linux: source .venv/bin/activate
python -m pip install -e .
python -m recon_statement.generator
python -m recon_statement.cli --terms UK
python -m recon_statement.triage
```

Run the tests:

```
python -m pip install pytest
python -m pytest -q
```

### Command line options

| Option | Meaning |
| --- | --- |
| `--bank` | Bank statement CSV |
| `--cashbook` | Cashbook CSV |
| `--balances` | Closing balances CSV |
| `--terms` | `UK` or `US` wording |
| `--period-end` | Statement date |
| `--out` | Where to write the Excel file |

Without options it uses the mock files in `data/sample/`. Use those files as the example of the CSV layout for your own data.

## How matching works

Rules run in order. Each bank line and cashbook line can be used once.

| Rule | Confidence | Idea |
| --- | --- | --- |
| exact_amount_and_reference | 0.98 | Same amount and same reference |
| amount_and_close_date | 0.70 | Same amount, dates close together |
| batch_sum | 0.95 / 0.80 | One bank line equals several cashbook lines; higher if they share a reference |

## Design decisions

- **Money is integer pence, never floats**, so there are no rounding surprises.
- **Sign convention**: money in is positive, money out is negative.
- **UK/US wording lives in one config**, so adding another terminology is a small change.
- **Every match is explainable**: rule, confidence and reason are stored.
- **Safety caps** on the batch matcher (7 day window, 2 to 6 lines, limited candidates and tries).

## Project layout

```
src/recon_statement/   the code (matcher, batch, statement, triage, cli)
tests/                 pytest tests
data/sample/           mock data
docs/                  design notes and screenshots
```

## Honest limitations

- Mock data only. It has not been tested on real bank files.
- One currency, one bank account at a time.
- Matching is rule based. It suggests, it does not decide: a human must review the matches and the journals.
- Journals are suggestions only. Nothing is posted anywhere.
- Not accounting software and not a substitute for professional judgement.

## Licence

MIT. See `LICENSE`.
