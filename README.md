# Time Since website

Three static pages, no build step:
- `index.html`: home page (Marketing URL)
- `support.html`: Support URL for App Store Connect
- `privacy.html`: Privacy Policy URL for App Store Connect

## Before you publish
- The contact links go to the repository's Issues page. To use an email instead, replace the link in `support.html` and `privacy.html` with `mailto:you@example.com`.
- After approval, set the "App Store" button's link in `index.html` to your App Store link.

## Put it online for free with GitHub Pages
1. Create a free account at github.com, then a new public repository called `timesince`.
2. On the repository page, choose **Add file → Upload files** and drag in everything in this folder.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute your site is at `https://<your-username>.github.io/timesince/`.
   - Support URL: `https://<your-username>.github.io/timesince/support.html`
   - Privacy Policy URL: `https://<your-username>.github.io/timesince/privacy.html`

Netlify Drop (app.netlify.com/drop) also works: drag this folder onto the page.
