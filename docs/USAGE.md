# Usage guide

## 1. Property & Deposit

Enter the **property price** and your **deposit**. The calculator derives the loan (`price − deposit`) and the **loan-to-value (LTV)** ratio, shown under the inputs with a coloured bar:

| LTV | Colour / note |
|---|---|
| 60% or below | Green, "best rates" |
| 60–85% | Purple (neutral) |
| 85–95% | Red, "limited deals" |
| Over 95% | Dark red, "high risk" |

These bands are rough guides to how lender pricing typically behaves, not lender rules.

## 2. Loan Details

- **Term (years):** total mortgage length.
- **Initial rate / Initial period / Rate after period:** model a deal that changes rate. For example 3.5% for 5 years then 4.5% for the remaining 20.
  - For a single flat rate, set the initial period to `0`, or to the full term, and use the initial rate.
- **Mortgage type:**
  - *Repayment* pays off interest and capital each month so the balance reaches £0 at the end of the term.
  - *Interest only* pays only the interest. The balance never falls and the full loan is due at the end. A notice appears as a reminder.

## 3. Early Payoff

Enter the balance at which you expect to clear the mortgage in one go (for example £80,000). The **Early payoff** card then shows:

| Item | Meaning |
|---|---|
| Headline | When the balance first falls to or below your target |
| Monthly payments made | Total of all monthly payments up to that month |
| Lump sum to clear | The outstanding balance at that month |
| Interest paid | Interest accrued up to that month |
| Interest saved | Full-term interest minus interest paid up to payoff |

The year-by-year table highlights the payoff year with a tag and greys out the years after it.

Set the field to `0` to hide the card. It is not available for interest-only mortgages because the balance never falls. If your loan is already below the target, the card says so.

> Early repayment charges and annual overpayment limits are **not** included. Check your mortgage terms.

## 4. Reading the results

- **Monthly payment** (hero card): the payment in the first period. If the rate changes, the later payment is shown underneath.
- **Total repaid / Total interest:** over the full term, including the rate change.
- **Interest cost:** total interest as a percentage of the amount borrowed.
- **Total repayment breakdown:** principal vs interest as a bar.
- **Year-by-year summary:** click the header to expand. Each row shows the rate that applied at year end, the monthly payment, the interest and principal paid that year, and the closing balance.

## Worked example

Price £300,000, deposit £60,000, 25 years, 3.5% for 5 years then 4.5%, repayment, payoff at £80,000:

| Result | Value |
|---|---|
| Loan | £240,000 (80% LTV) |
| Payment, years 1–5 | £1,201.50 |
| Payment, from year 6 | £1,310.65 |
| Total interest over full term | £146,647 |
| Balance reaches £80,000 | after 19 years 3 months (month 231) |
| Lump sum to clear | £79,552 |
| Interest saved by paying off early | £10,884 |
