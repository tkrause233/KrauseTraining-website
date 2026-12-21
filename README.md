# krausetraining.net

Website for Krause Training and Consulting. A plain static site (no build step), hosted free on GitHub Pages.

## Files
- `index.html` – home page (text, prices, styles, request form)
- `classes.html` – what each class includes
- `deposit.html` – deposit payment links
- `intake.html` – student intake form (kept out of search)
- `terms.html` – full booking, payment, cancellation and discount terms
- `privacy.html` – what the forms collect and how it is used
- `logo.jpg`, `favicon.png`, `apple-touch-icon.png` – shield logo
- `CNAME` – tells GitHub Pages to serve the site at krausetraining.net
- `.nojekyll` – serve files as-is

## Going live (one time)
GitHub Pages is free only for **public** repositories on a free GitHub account
([GitHub docs](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages)).

1. Repo **Settings → General → Danger Zone → Change visibility → Public**.
2. **Settings → Pages**: Source = "Deploy from a branch", Branch = `main`, folder `/ (root)`. Save.
3. Custom domain should show `krausetraining.net` (from the CNAME file).
4. In **Porkbun → Domain Management → krausetraining.net → DNS**, delete any default parking ALIAS/CNAME records for the root and `www`, then add:

| Type | Host | Answer |
|---|---|---|
| A | (blank) | 185.199.108.153 |
| A | (blank) | 185.199.109.153 |
| A | (blank) | 185.199.110.153 |
| A | (blank) | 185.199.111.153 |
| CNAME | www | tkrause233.github.io |

   Do **not** touch the MX or TXT records you add for Google Workspace.
   IP addresses from [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
5. After DNS updates (minutes to a few hours), go back to **Settings → Pages** and tick **Enforce HTTPS**.
6. Optional but recommended: verify the domain under your GitHub profile **Settings → Pages** so nobody else can claim it.

## Editing
Edit `index.html` on github.com (pencil icon) and commit. The site updates in about a minute.
Prices are written directly in the Lessons & Rates section (`id="svcs"`) and in the Lesson dropdown of the request form in `index.html`. Change both, plus `classes.html` and `deposit.html`, when a price changes.

`robots.txt` and `sitemap.xml` help Google find the pages. Add new pages to `sitemap.xml`.

