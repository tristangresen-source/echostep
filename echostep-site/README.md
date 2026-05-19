# EchoStep landing page

Static site. No build step. Just two files that need to live next to each other:

```
index.html
assets/shoe-hero.png
```

## Deploying to GitHub Pages

1. Create a new repository on GitHub (e.g. `echostep-site` or `echostep.github.io`).
2. Upload `index.html` and the `assets/` folder to the repo root.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, pick **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Click **Save**.
6. Wait ~1 minute. Your site URL will appear at the top of the Pages settings — something like `https://<your-username>.github.io/echostep-site/`.

## Custom domain (optional)

If you buy `echostep.com` or similar:
- Add a file called `CNAME` in the repo root containing just `echostep.com`
- In your domain registrar, point an A record at GitHub's Pages IPs (instructions in GitHub's docs)

## Notes

- The form posts to Formspree (`mgoqovjj`). Tristan currently owns the form; submissions go to his Gmail. Set up a Gmail filter to auto-forward to Hannah.
- Tailwind, React, and Google Fonts load from CDNs — needs internet, but GitHub Pages always has internet, so this is fine.
- To edit the page, just edit `index.html` and re-commit.
