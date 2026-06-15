# Monil Soni — Power BI Resume (Static Website)

A single-page, self-contained static website built from the resume HTML.
All styling is inline, so there are no external dependencies.

- `index.html` — the page served at the site root (copy of the resume).
- `MonilSoni_PowerBI_Resume_2.html` — the original uploaded source.

## How it's published

A GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) deploys the
site to **GitHub Pages** on every push to `main` or the development branch.

### One-time setup (required)

GitHub Pages must be switched to the "GitHub Actions" source once:

1. Open the repository on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.

After that, every push triggers a deploy and the site is available at:

```
https://krunal046.github.io/monil-resume/
```

(The workflow run summary also prints the exact published URL.)

## Local preview

Just open `index.html` in any browser, or run a simple server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
