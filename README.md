# rclone-github-pages

A personal GitHub Pages site describing my rclone setup, with a homepage and privacy policy.

## Structure

```
.
├── index.html      # Homepage
├── privacy.html    # Privacy policy
├── css/
│   └── style.css   # Shared styles
└── README.md
```

## Deploying to GitHub Pages

### Option A — User/Organization site (username.github.io)

1. Create a repository named `<your-username>.github.io` on GitHub.
2. Push these files to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin git@github.com:<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

3. The site will be live at `https://<your-username>.github.io` within a minute or two.

### Option B — Project site (username.github.io/repo-name)

1. Create any repository, e.g. `rclone-github-pages`.
2. Push these files to the `main` branch.
3. In the repo: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / root**.
4. The site will be live at `https://<your-username>.github.io/rclone-github-pages`.

## Local preview

Open `index.html` directly in a browser, or serve locally:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Notes

- The site is static HTML/CSS only — no build step, no JavaScript dependencies.
- The privacy policy states that no analytics or cookies are used; keep it that way if you extend the site.
- This project is not affiliated with the official rclone project (https://rclone.org).