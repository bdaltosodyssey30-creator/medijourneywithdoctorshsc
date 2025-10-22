# Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `medijourneywithdoctors-site`).
2. Clone the repo locally or upload files via GitHub web UI.
3. Copy the files from this package (index.html, README.md).
4. Commit and push to the `main` branch.

### Enable GitHub Pages
5. In the GitHub repository, go to **Settings → Pages** (or **Settings → Code and automation → Pages**).
6. Under **Source**, choose the `main` branch and folder `/ (root)`. Save.
7. After a minute or two, your site will be available at:
   `https://<your-github-username>.github.io/<repo-name>/`

### Custom domain (optional)
- If you have a custom domain, add a file `CNAME` with your domain name and set DNS `A`/`CNAME` records as per GitHub Pages guide.

### Formspree
- To receive form submissions, sign up at https://formspree.io and copy your form endpoint into the form `action` attribute in `index.html`.

