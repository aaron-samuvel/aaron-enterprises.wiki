Official documentation for the **Aaron Enterprises** website — an industrial spare parts & solutions catalog.

## 🔗 Quick links

| Resource | Link |
|---|---|
| 🌐 Live website | https://aaron-samuvel.github.io/aaron-enterprises/ |
| 💻 Source code | https://github.com/aaron-samuvel/aaron-enterprises |
| 🐛 Issues & roadmap | https://github.com/aaron-samuvel/aaron-enterprises/issues |
| 📋 Project board | https://github.com/users/aaron-samuvel/projects |
| 🔒 Security policy | https://github.com/aaron-samuvel/aaron-enterprises/security/policy |

## 🏗️ Overview

The site is a business-focused storefront for industrial machine spare parts:

- **Product catalog** — categories, product detail pages, stock status, GST-inclusive pricing
- **Cart & wishlist** — add items, review quantities, prepare orders
- **Bulk enquiry** — quote modal for procurement requests
- **Demo dashboards** — admin panel, customer dashboard, invoices, support chat
- **Responsive design** — desktop, tablet and mobile layouts

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| UI | React 19 + TypeScript 5 |
| Build tool | Vite 7 |
| Styling | Tailwind CSS 4 |
| Animation | Framer Motion |
| Icons | lucide-react |

## 💻 Local development

```bash
git clone https://github.com/aaron-samuvel/aaron-enterprises.git
cd aaron-enterprises
npm install
npm run dev       # start dev server
```

| Command | Purpose |
|---|---|
| `npm run dev` | Local development server |
| `npm run build` | Typecheck + production build |
| `npm run preview` | Preview the production build |

## 📁 Project structure

```
├── index.html              # Entry HTML (favicon, meta tags)
├── public/                 # Logo & favicon assets
├── src/
│   ├── main.tsx            # React bootstrap
│   ├── App.tsx             # Header, hero, sections, footer
│   ├── commerce.tsx        # Catalog, cart, wishlist, checkout
│   ├── pass3.tsx           # Admin panel, dashboards, invoices
│   ├── data.ts             # Product & category data
│   ├── routing.ts          # Base-path routing (GitHub Pages)
│   └── styles.css          # Global styles
└── .github/
    ├── workflows/pages.yml # Auto-deploy to GitHub Pages
    ├── workflows/ci.yml    # CI: typecheck & build on PRs
    └── dependabot.yml      # Weekly dependency updates
```

## 🚀 Deployment

Fully automatic — every push to `main` is built and published to **GitHub Pages** by GitHub Actions. Pull requests are typechecked and built by CI before merging, so broken code never reaches the live site.

## 🗺️ Roadmap

- #1 Add real business contact details
- #2 Add real product & category photos
- #3 Improve SEO meta tags & social sharing

*Maintained by [@aaron-samuvel](https://github.com/aaron-samuvel) · Last updated: 2026*