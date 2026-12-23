# Ambrose Aboge — Portfolio

A static portfolio site for an SAP S/4HANA technical consultant (ABAP & Fiori).
No build step, no dependencies — just HTML, CSS and a little vanilla JavaScript,
so it hosts for free on GitHub Pages.

## Structure

```
.
├── index.html                          # The portfolio (hero, about, ABAP case studies, design, stack, contact)
├── assets/
│   ├── css/styles.css                  # Theme + layout, light/dark toggle
│   ├── css/demos.css                   # Shared shell for the enterprise-app demos
│   └── js/main.js                      # Theme toggle + reveal-on-scroll
├── demos/
│   ├── reconciliation-dashboard.html   # M-Pesa & bank reconciliation matching dashboard
│   ├── cash-order-portal.html          # Clean-Core SAP BTP cash-order / wallet portal
│   └── fiori-failed-postings.html      # Fiori Launchpad tile + List Report
├── .nojekyll                           # Tells GitHub Pages to serve files as-is
└── README.md
```

## Before you publish — fill in your real links

Two placeholders appear in `index.html` (search for `TODO`):

- `https://www.linkedin.com/in/ambrose-aboge` → your real LinkedIn URL
- `https://github.com/your-github-username`   → your real GitHub profile URL

They sit in the hero buttons and the Contact section.

## Run it locally

Just open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000     # then visit http://localhost:8000
```

## Deploy free on GitHub Pages

```bash
gh auth login                                   # one-time, if not already logged in
gh repo create ambrose-portfolio --public --source=. --remote=origin --push
```

Then enable Pages:

```bash
gh api -X POST repos/:owner/ambrose-portfolio/pages -f "source[branch]=main" -f "source[path]=/"
```

Your site goes live at `https://<your-username>.github.io/ambrose-portfolio/`
within a minute or two. A custom domain can be added later in **Settings → Pages**.

## Notes

- All business data in the demos is **sanitised / fictional**.
- The case studies describe solutions designed, specified and debugged by the author;
  production code was built by developers under the author's review.
```
