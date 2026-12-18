# Development guide

## Structure

The whole project is one file, `index.html`, with three sections:

1. `<style>`: CSS with design tokens in `:root`
2. HTML markup: header, input panels (`<aside>`), results (`.results-panel`)
3. `<script>`: a single `calc()` function that reads the inputs, simulates the loan and writes the results

There is no framework, bundler or package manager.

## Key code

| Function / area | Purpose |
|---|---|
| `fmt(n)` / `fmtd(n)` | Format as whole pounds / pounds and pence (`en-GB`) |
| `calc()` | Reads inputs, runs the month-by-month simulation, updates every result |
| `pmt(balance, rate, months)` | Monthly payment for the current mode (repayment or interest only) |
| `toggleTable()` | Expands and collapses the year-by-year table |
| Event listeners | Every input triggers `calc()` on change; `calc()` also runs once on load |

## Customising

### Colours
Edit the tokens at the top of the stylesheet:

```css
:root {
  --ink: #401664;      /* primary purple */
  --gold: #D71C2B;     /* accent red (name kept from an earlier theme) */
  --cream: #faf8fc;    /* page background */
  ...
}
```

A few elements (the header, hero card, charts) use the hex values directly, so search for `#401664` and `#D71C2B` to change them everywhere.

### Currency
The `£` symbol appears in the input prefixes and in `fmt()` / `fmtd()`. Change those and the locale string (`'en-GB'`) to switch currency.

### Defaults
Change the `value="..."` attributes on the inputs.

## Testing

There is no test framework. To check the maths without a browser, stub the DOM and call `calc()` in Node:

```js
const fs = require('fs');
const html = fs.readFileSync('index.html', 'utf8');
const js = html.slice(html.indexOf('<script>') + 8, html.indexOf('</script>'));
// create fake document.getElementById(...) elements with the input values,
// run new Function(js + ';globalThis.calc = calc;')(), then call calc()
// and read back textContent from the stubbed result elements
```

Cross-check outputs against a spreadsheet using the same inputs: `PMT(rate/12, months, -loan)`.

Known-good reference (default inputs): monthly £1,201.50 then £1,310.65, total interest £146,647, payoff at £80,000 in month 231.

## Deploying to GitHub Pages

1. Push the repository to GitHub.
2. **Settings → Pages**.
3. Under *Build and deployment*, choose *Deploy from a branch*, then select `main` and `/ (root)`.
4. After a minute the site is live at `https://<username>.github.io/simple-mortgage-calculator/`.

Any other static host (Netlify, Cloudflare Pages, S3) works the same way: upload `index.html`.

## Browser support

Any modern evergreen browser (Chrome, Edge, Firefox, Safari). It uses CSS grid, CSS custom properties and `Intl`/`toLocaleString`.
