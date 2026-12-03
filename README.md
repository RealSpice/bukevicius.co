# bukevicius.co

Personal site of Virgil Bukevičius — writing on nervous-system work, and the tools I built: [Parts Map](https://parts.bukevicius.co) and [The Mirror](https://mirror.bukevicius.co).

Static, no build step. `index.html` plus `assets/`.

## Local preview

```bash
python3 -m http.server 4173
```

## Deploy

Pushing to `main` publishes via GitHub Pages. The custom domain is pinned by `CNAME`.

## /inner

`/inner/` holds password-protected research pages. They are encrypted before they are committed, so this public repo only contains ciphertext and an unlock form. The readable sources and the build script live outside the repo, in `../inner-src/` (see its README).
