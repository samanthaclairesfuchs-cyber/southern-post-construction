# Wright & Taylor — Painting Company Website

A static website inspired by the [Wix Painting Company (Earthy Tones)](https://www.wix.com/website-template/view/html/wh-1135) template. Built with plain HTML, CSS, and JavaScript — no build step required.

## Features

- Earthy, warm color palette with serif typography
- Responsive layout with mobile navigation
- Hero section with paint swatch accent
- Services, project gallery, and contact form sections
- Ready for [GitHub Pages](https://pages.github.com/) deployment

## Preview locally

Open `index.html` in your browser, or run a local server:

```bash
npx serve .
```

Then visit http://localhost:3000

## Publish to GitHub Pages

1. Create a new repository on GitHub (e.g. `painting-company-website`).
2. Push this project to the repository:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: painting company website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

3. In your GitHub repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.
5. After the workflow runs, your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

## Customize

| File | Purpose |
|------|---------|
| `index.html` | Page content, sections, and copy |
| `styles.css` | Colors, typography, and layout |
| `script.js` | Mobile menu, smooth scroll, form handling |

Update the company name, phone number, email, and images in `index.html` to match your brand.

## Structure

```
.
├── index.html
├── styles.css
├── script.js
├── .github/workflows/pages.yml
└── README.md
```

## License

Free to use and modify for personal or commercial projects.
