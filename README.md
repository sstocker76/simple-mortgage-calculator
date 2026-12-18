# Simple Mortgage Calculator

A single-file, no-dependency mortgage calculator that runs entirely in your browser. Enter a property price, deposit, term and rates and it shows your monthly payment, total interest, a year-by-year balance table, and when you could pay the mortgage off early.

![Screenshot of the calculator](docs/screenshot.png)

> **Disclaimer:** For illustrative purposes only. Results are estimates, not financial advice or a mortgage offer. Speak to your lender or an independent adviser before making decisions.

## Features

- **Property price, deposit, term and interest rate** inputs with live results as you type
- **Rate change after an initial period** (e.g. 3.5% for 5 years, then 4.5%). The payment is recalculated on the remaining balance when the rate changes
- **Repayment or interest-only** mortgage types
- **Loan-to-value (LTV)** indicator with a colour-coded bar
- **Early payoff**: enter a balance (e.g. £80,000) and see when you reach it, the lump sum needed to clear the loan, the interest paid up to that point, and the interest saved versus running the full term
- **Total repayment breakdown** (principal vs interest)
- **Year-by-year table** showing rate, monthly payment, interest, principal and closing balance, with the payoff year highlighted
- Responsive layout (desktop and mobile)
- Works offline: one HTML file, no build step, no tracking, no data leaves your browser

## Quick start

No installation needed.

```bash
git clone https://github.com/sstocker76/simple-mortgage-calculator.git
cd simple-mortgage-calculator
open index.html        # macOS; use xdg-open on Linux or `start` on Windows
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

The page loads two fonts (Playfair Display and DM Sans) from Google Fonts. If you are offline it falls back to system serif and sans-serif fonts and everything still works.

## Inputs

| Input | Meaning | Default |
|---|---|---|
| Property price | Purchase price of the property | £300,000 |
| Deposit | Amount paid upfront. Loan = price − deposit | £60,000 |
| Term (years) | Total length of the mortgage | 25 |
| Initial rate | Annual interest rate during the initial period | 3.5% |
| Initial period (yrs) | How long the initial rate applies. `0` or the full term means a single flat rate | 5 |
| Rate after period | Annual interest rate once the initial period ends | 4.5% |
| Mortgage type | Repayment (capital + interest) or Interest only | Repayment |
| Early payoff | Pay the mortgage off in full when the balance falls to this amount. `0` switches it off | £80,000 |

The default initial rate of 3.5% is a placeholder. Replace it with your real figure.

## How it works

Full details are in [docs/CALCULATIONS.md](docs/CALCULATIONS.md). In short:

- The loan is simulated month by month, with interest charged on the outstanding balance each month at `annual rate ÷ 12`.
- For repayment mortgages the standard annuity formula gives the monthly payment, and it is recalculated on the remaining balance and remaining months when the rate changes.
- For interest-only mortgages the payment is `balance × monthly rate` and the full loan remains due at the end of the term.

## Documentation

| Document | Contents |
|---|---|
| [docs/USAGE.md](docs/USAGE.md) | Walkthrough of every input and result, with worked examples |
| [docs/CALCULATIONS.md](docs/CALCULATIONS.md) | The maths, assumptions and limitations |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Code structure, customising colours, testing, deploying to GitHub Pages |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [ROADMAP.md](ROADMAP.md) | Planned improvements |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |

## Limitations

The calculator does not currently model fees, early repayment charges, overpayments, payment holidays, daily-interest lenders, or stamp duty/taxes. See [docs/CALCULATIONS.md](docs/CALCULATIONS.md#limitations) for the full list.

## Design

The colour palette (deep purple, red and pink-tinted neutrals) is inspired by the colours of a well-known UK retail bank. This project is independent and is **not affiliated with, endorsed by or connected to NatWest Group or any other bank**. It uses no logos or trademarks.

## Licence

[MIT](LICENSE)
