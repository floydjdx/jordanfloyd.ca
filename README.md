# jordanfloyd.ca

Source for the placeholder site at [jordanfloyd.ca](https://jordanfloyd.ca), served with GitHub Pages.

`www.jordanfloyd.ca` 301-redirects to the apex domain.

Plain static HTML and CSS — no build step. Files:

- `index.html` — the page
- `style.css` — styling (light/dark via `prefers-color-scheme`)
- `favicon.svg` — icon
- `CNAME` — custom domain for GitHub Pages (`jordanfloyd.ca`)

## Deployment

Push to `main`. GitHub Pages publishes the repository root.

DNS (managed at Porkbun):

- Apex `jordanfloyd.ca` → A `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- Apex `jordanfloyd.ca` → AAAA `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- `www.jordanfloyd.ca` → CNAME `floydjdx.github.io`

## Domain verification

GitHub Pages domain verification for the `floydjdx` account uses this TXT record:

- `_github-pages-challenge-floydjdx.jordanfloyd.ca` → `9276860c680495d1c69a3e019e2d08`
