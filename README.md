# RupeeLens

A browser-based TypeScript dashboard for exploring synthetic UPI transaction risk, security logs, and Indian Union Budget data. All processing and model training run locally in your browser.

[Open the live app](https://deepusleepy.github.io/RupeeLens/)

## What it includes

### Transaction risk

- Generates synthetic UPI transactions with adjustable fraud rates.
- Trains a logistic regression model and a decision forest in the browser on the generated dataset, then scores single transactions or uploaded CSV batches.
- Computes validation metrics, feature importance, a confusion matrix, and an ROC curve on a held-out test split.
- Filters and exports transaction tables.

### Security logs

- Accepts separate CSV uploads for login, session, authentication, request, and service logs.
- Flags brute-force attempts, credential retries, request floods, long sessions, and suspended services.
- Shows anomaly queues, hourly trends, a day-by-hour heatmap, and downloadable reports.

### Union Budget

- Tracks five ministries from FY2014-15 to FY2024-25, plus selected figures from Union Budget 2026-27 linked to the Ministry of Finance [Budget at a Glance](https://www.indiabudget.gov.in/doc/budget_at_glance/bag1.pdf) document.
- Compares allocations, shares, year-on-year changes, and ministry trends.
- Plots linear and polynomial projections with approximate confidence bands.
- Supports custom CSV uploads, text queries, and spreadsheet exports.

## Data and limits

- Included transaction and security records are synthetic.
- Uploaded CSV files stay in your browser and are not sent to a server or stored.
- The transaction models demonstrate feature encoding, training, and held-out validation on synthetic data only. Do not use them to approve or block real payments.
- Budget numbers are estimates, not actual expenditure.

## Stack

- React 19, strict TypeScript, Vite, and Tailwind CSS
- Plain CSS and HTML Canvas charts
- In-browser ML with light and true-black dark themes, keyboard navigation, CSV header validation, and table pagination

## Run locally

Requires Node.js 22.13 or newer.

```bash
git clone https://github.com/Deepusleepy/RupeeLens.git
cd RupeeLens
npm install
npm run dev
```

Open <http://localhost:5173/RupeeLens/>.

## Checks

```bash
npm run lint
npm run typecheck
npm run test:unit
npm test
npm run test:integration
```

`npm test` runs the unit tests. `npm run test:integration` builds the GitHub Pages bundle and runs the HTML checks.

## Status

RupeeLens is a student project and analytical prototype, not production payment or security software.

## License

MIT. See [LICENSE](LICENSE).
