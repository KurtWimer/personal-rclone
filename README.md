# personal-rclone

A small site for a personal Google application (a personal rclone instance accessing Google
Drive). The application is for personal use only and is not shared with anyone.

## Structure

```
.
├── index.html      # Homepage — states personal use only
├── privacy.html    # Privacy policy for the Google application
├── terms.html      # Terms of service — no license granted except to the owner
├── css/
│   └── style.css   # Styles
└── README.md
```

## Live site

https://kurtwimer.github.io/personal-rclone/

## Updating

Edit the files and push:

```bash
git add .
git commit -m "Update site"
git push
```

GitHub Pages redeploys automatically within a minute or two.

## Notes

- The site contains no contact information, no analytics, and no cookies.
- This project is not affiliated with Google or the rclone project (https://rclone.org).