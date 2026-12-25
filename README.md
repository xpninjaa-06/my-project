# MarginMate

A free, browser-based break-even and profit calculator for students, freelancers and small businesses. It turns cost and sales assumptions into understandable business metrics.

## Run locally

1. Download or clone this repository:
   `git clone https://github.com/xpninjaa-06/my-project.git`
2. Open `index.html` in any modern browser.

No installation, server, external libraries, account or API key required. All calculations are performed locally in your browser.

## What it calculates

- Contribution per unit and profit-volume (P/V) ratio
- Break-even in whole units and theoretical sales revenue
- Expected profit or loss at a planned sales volume
- Units required to reach a target profit
- Revenue and margin of safety
- Interactive revenue versus total-cost chart

Supports INR, USD, EUR and GBP display formats (no exchange-rate conversion).

### Worked example

| Input | Value |
|---|---:|
| Selling price per unit | ₹100 |
| Variable cost per unit | ₹60 |
| Fixed costs | ₹10,000 |
| Planned units | 300 |
| Desired profit | ₹5,000 |

Expected results: contribution ₹40, P/V ratio 40%, break-even 250 units or ₹25,000, planned profit ₹2,000, target 375 units, and margin of safety ₹5,000.

## Tests

With Node.js installed, run:

```sh
node test.js
```

The test script evaluates the same calculation function embedded in the HTML file. It covers the worked example, rounding, losses, zero/negative contribution, zero fixed costs and invalid inputs.

## Assumptions and limits

The model assumes a single product, constant price and variable cost per unit, and fixed costs within the relevant activity range. It is a learning and scenario-planning tool, not a substitute for business-specific accounting or financial advice. Break-even and target units are rounded up to whole units. If contribution is zero or negative, these values are not calculated.

## Contributing

Bug reports, improvement suggestions, accessibility fixes and translations are welcome via GitHub issues and pull requests.

## License

MIT — see [LICENSE](LICENSE).
