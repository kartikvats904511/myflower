# A Little Something for You — Flower Website

## Files
- `index.html` — the warm, candlelit flower-and-diary welcome screen.
- `lilies.html` — your original animated WebGL lily flower experience, kept intact.

The welcome screen's button opens `lilies.html`.

## Deploy on Render
1. Extract this ZIP.
2. Push the contents of the `lily-website` folder to a GitHub repository (the files should be at the repository root).
3. In Render, choose **New + → Static Site** and connect that repository.
4. Set **Build Command** to blank (or leave the default if Render accepts it) and **Publish Directory** to `.`.
5. Click **Create Static Site**. Render will publish `index.html` as the homepage.

No server, build step, environment variables, or paid API is required.

## Note
The welcome page loads its photographic backgrounds from Unsplash and its fonts from Google Fonts, so those decorative images/fonts need an internet connection. The original flower animation is local and remains in `lilies.html`.
