# Deploying this portfolio (GitHub Pages)

Quick steps to publish on GitHub Pages (static site):

1. Create a GitHub repository and push this project.

2. In the repository Settings → Pages, set the source to the `main` branch and `/ (root)` folder.

3. Wait a minute; your site will be available at `https://<your-username>.github.io/<repo-name>/`.

Local preview:

```bash
# serve locally from project root
python -m http.server 8000
# open http://localhost:8000/index.html
```

Notes:
- For better performance, compress images and convert large JPG/PNG to WebP.
- Use a CDN or static host (Vercel, Netlify) for faster global delivery.
- If using Vercel, simply `vercel` in the project root and follow prompts.
