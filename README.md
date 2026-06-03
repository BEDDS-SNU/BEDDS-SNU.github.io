# BEDDS Lab Website

Static website for the Bioengineering & Drug Delivery Systems (BEDDS) Lab,
SNU College of Pharmacy.

## Structure

```
index.html          Home
members.html        Current members
alumni.html         Alumni
publications.html   Publications
news.html           News
contact.html        Contact
pi.html             PI profile
site_styles.css     Layout + components (imports colors_and_type.css)
colors_and_type.css Design tokens + Google Fonts import
assets/             Logo and member/alumni photos
```

## Run locally

It's a plain static site — open `index.html` in a browser, or serve the
folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Push these files to the root of a GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*,
   pick the `main` branch and the `/ (root)` folder, then **Save**.
4. The site will be published at
   `https://<username>.github.io/<repository>/`.

No build step is required.
