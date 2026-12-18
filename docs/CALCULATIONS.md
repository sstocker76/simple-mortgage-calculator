# Calculations and assumptions

## Definitions

- `L` loan amount = property price − deposit (never below 0)
- `n` total number of monthly payments = term in years × 12
- `r` monthly interest rate = annual rate (%) ÷ 100 ÷ 12

## Monthly payment (repayment)

The standard annuity formula, for balance `B` over `m` remaining months at monthly rate `r`:

```
payment = B × r × (1 + r)^m / ((1 + r)^m − 1)
```

If the rate is 0%, this reduces to `B / m`.

## Monthly payment (interest only)

```
payment = B × r
```

The balance never changes, so the full loan is due at the end of the term. The calculator adds `L` to the total repaid to reflect this.

## Rate changes

The loan is simulated month by month. At month 1 and again at the first month after the initial period, the payment is **recalculated on the current balance over the months remaining**, using the rate that now applies. This reproduces how lenders reset the payment after a fixed or introductory period so that the mortgage still ends at £0 at the original term.

Each month:

```
interest  = balance × r
principal = payment − interest      (0 for interest only)
balance   = balance − principal
```

Totals are accumulated from these monthly figures. The year-by-year table groups them in blocks of 12 months.

## Early payoff

During the simulation the first month in which `balance ≤ target` is recorded (repayment mortgages only). From that month:

- lump sum = balance at the end of that month
- interest paid = cumulative interest to that month
- interest saved = full-term interest − interest paid to that month
- payments made = cumulative principal + interest to that month

## Rounding

All calculations use full floating-point precision. Values are rounded only for display: whole pounds for totals, pounds and pence for monthly payments.

## Limitations

- No fees (arrangement, valuation, legal), and no option to add fees to the loan
- No early repayment charges or overpayment allowances
- No overpayments or payment holidays
- Interest is applied monthly. Some lenders charge daily interest, which gives slightly different results
- Only one rate change is modelled
- Rates are assumed constant within each period, with no tracker or variable-rate modelling
- Taxes (such as stamp duty) and insurance are not included
- Currency is fixed to GBP (£)
- No inflation adjustment

Results will therefore differ slightly from a lender's illustration. Always rely on your lender's own figures.

## Verification

The default scenario was checked against an independent month-by-month simulation, and the edge cases (payoff disabled, target above the loan, interest only) were exercised. See [DEVELOPMENT.md](DEVELOPMENT.md#testing) for how to run the same checks.
