# indexbench (GitHub Pages property)

Property 01 of the Tier 2 stack. Persona: Marcus Hale, backend SEO engineer. Angle: engineering benchmark of eight backlink indexing tools tested on 1,000 URLs.

- Live URL (after deploy): `https://<your-username>.github.io/<repo-name>/`
- Optional custom subdomain via `CNAME` file (recommended for Tier 2 strength).

## Files

- `index.html` &mdash; full article
- `styles.css` &mdash; dark dev-tool styling
- `.nojekyll` &mdash; tells GitHub Pages to skip Jekyll processing
- `assets/` &mdash; hero, OG, favicon set (drop in after running `shared/image-prompts.md`)

## Deploy steps

```bash
# from this folder
cd property-01-github-pages

git init
git add .
git commit -m "initial benchmark publication"
git branch -M main

# create the repo on GitHub first (suggested name: indexing-benchmark or seo-indexer-bench)
# do NOT use a name that gives away that this is a Tier 2 footprint

git remote add origin git@github.com:<your-username>/<repo-name>.git
git push -u origin main
```

Then in the GitHub UI:

1. Repo → Settings → Pages
2. Source: `Deploy from a branch`
3. Branch: `main` / `/ (root)` → Save
4. Wait ~60 seconds, refresh, copy the live URL

## Custom domain (optional but recommended)

If you have a spare domain or subdomain:

1. Add a `CNAME` file in this folder with one line: `your-subdomain.example.com`
2. At your DNS provider, add a `CNAME` record pointing to `<your-username>.github.io`
3. Re-push, then in Settings → Pages set the custom domain and tick "Enforce HTTPS"

## Post-deploy checklist

- [ ] Add live URL to root `README.md` Properties table
- [ ] Submit URL via GSC URL Inspection (if custom domain owned)
- [ ] Submit URL to Rapid Indexer VIP queue
- [ ] One Twitter/X post + one Reddit post (e.g. r/SEO) referencing the benchmark
- [ ] Wait 14-21 days, then make a small content edit (typo fix, paragraph reword) and push a new commit

## Anchor inventory on this page

| Target | Anchor | Count |
|--------|--------|-------|
| Apex blog post | "Apex Marketing's 2026 indexer benchmark" | 2 |
| Rapid Indexer | "Rapid Indexer (winner)" + 1 within table | 2 |
| Other tools | (none linked) | 0 |

Total outbound: 4 (within the 2-3+ link budget &mdash; the second Apex link is in workflow context which reads naturally).
