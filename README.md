# Bishrim Neupane - Frontend Portfolio

Responsive, AI-assisted independent demonstrations built with HTML, CSS, JavaScript and React. These are portfolio samples, not paid client commissions.

## Verified live sites

- General portfolio: https://bishrim-neupane.netlify.app/
- Contact-free demonstration portfolio: https://bishrim-frontend-demos.netlify.app/
- Restaurant: https://bishrim-neupane.netlify.app/01-cafe/
- Digital agency: https://bishrim-neupane.netlify.app/02-agency/
- SaaS landing page: https://bishrim-neupane.netlify.app/04-saas/
- Travel: https://bishrim-neupane.netlify.app/05-travel/
- React storefront: https://bishrim-neupane.netlify.app/03-shop/

The first two root URLs and the restaurant, agency and SaaS pages were opened in Chrome. The deployment includes all five sample folders; see verification notes for the exact interaction checks performed.

## Structure

| Folder | Sample | Main interactions |
|---|---|---|
| `01-cafe/` | Fern & Finch Cafe | Menu category filters, simulated reservation |
| `02-agency/` | Northline Studio | FAQ accordion and simulated inquiry |
| `03-shop/` | Morrow Goods | Product search, filters, details, cart and local storage |
| `04-saas/` | Flowframe | Monthly/annual prices, FAQ and signup preview |
| `05-travel/` | Stilltrail Escapes | Search, combined filtering and booking preview |
| `upwork/` | Contact-free portfolio copy | Its own demos and contact-free resume |

## Local preview

Requires Node.js. From this repository run:

```sh
node preview-server.cjs
```

Open http://127.0.0.1:4173/. No build step or package installation is required for these static samples. Source files and original SVG illustrations are stored with each sample.

## Deployment and maintenance

Both sites were published to Netlify on the existing Free plan. Deployment is currently manual. Publish the repository's public files, excluding `.git`, or upload only `upwork/` to the separate contact-free project. Preserve the contact-free site's own links when sharing it on Upwork.

Forms, bookings, signup and checkout are simulations. No orders, reservations or messages are delivered. Demo prices are fictional. No testimonials, paid-client results or real payment functionality are claimed.

The storefront still bundles legacy React 16 from the recovered starter kit. Upgrading it to a supported release remains outstanding; this runtime is not suitable for a production store. WordPress is not part of this repository and no completed WordPress project is claimed.

## Verification notes

- Local static checks: 12 HTML pages, no missing local link targets or image alt text.
- Local browser: portfolio theme persistence, 375-pixel menu expansion and Escape dismissal, restaurant category filtering and SaaS pricing toggle.
- Hosted browser: restaurant breakfast filter, agency FAQ and inquiry preview, SaaS prices changing from $19/$39 to $15/$31 with annual mode.
- A complete six-width test sweep, fresh screenshots for every sample, Lighthouse and full accessibility testing are still outstanding.

Education and the 2021 SmartSites internship are based on the user's confirmed profile information. Courses and skills are candidate-reported. The samples remain clearly distinguished from professional client work.
