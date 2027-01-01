# Morrow Goods

React e-commerce demonstration with search, category filters, product details and persistent shopping cart.

## Run locally
From this folder run `python -m http.server 8000`, then open http://localhost:8000. No external assets or API keys are required.

## Deploy
Upload this folder (including assets) to any static host, or use GitHub Pages. Verify public URLs and all interactions before adding links to your profile.

## Notes
All illustrations are original SVGs created for this demo. Brand, pricing and transactions are fictional. Any forms are simulated; no data is submitted. Review, customize and understand the source before representing it as your own work.

## React runtime
This offline demo bundles React 16.0.0 and ReactDOM 16.0.1 (MIT; see vendor/LICENSE.txt), the versions available in the build environment. The app uses a class component and `createElement` for simplicity. Before production use, migrate to a currently supported React version (for example with Vite), replace `ReactDOM.render` with `createRoot`, and retest. The demo has no server or payment integration.
