# CorrectionsNavigator.com — demo site

A clickable demo of the CorrectionsNavigator.com resource site: New Jersey guide, First 90 Days checklist, Reentry Center, guide store with cart, job board, attorney directory add-on, partner forms and an admin preview.

This is a front-end demo only. No payments are taken, no PDFs are delivered and no forms are sent. Saved items, cart and admin changes are kept in the visitor's own browser.

## Files

- `index.html` — the whole site (HTML, CSS and JavaScript in one file)
- `img/` — artwork and guide covers

## Run it locally

Open `index.html` in a browser. Or, from this folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000

## Publish on GitHub Pages

1. Upload `index.html`, `README.md` and the `img` folder to the root of a repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

Pages are navigated with links like `#nj`, `#store` and `#first-90`, so no server setup is needed.
