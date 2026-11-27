# Michelle Carmel Massage

Static HTML, CSS, and JavaScript website. There is no build step.

## Hosting and publishing

- Production website: https://michellecarmelmassage.com/
- Hosting provider: Netlify.
- Source repository: https://github.com/kidconcept/michellecarmelmassage
- Production branch: `main`.

Commit the intended changes and push to `origin main` to trigger Netlify's production deployment. This workflow was verified on November 26, 2026.

After deployment, verify the updated content on the live Home (`/`), About (`/about/`), and Transformation (`/full-body-transformation/`) pages.

Netlify applies the routing rules in `_redirects`, including redirects from retired treatment URLs to the Transformation page.

## Local preview

Run from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000/ and refresh after editing HTML, CSS, or JavaScript. Stop the server with Ctrl+C.

The Python preview server does not apply `_redirects`, so retired treatment URLs show their original HTML locally.
