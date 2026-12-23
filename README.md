# BRAIN-OncoNAM website

Public website of BRAIN-OncoNAM, a Horizon Europe Research and Innovation Action (grant agreement No 101344074) coordinated by the German Cancer Research Center (DKFZ).

It is a static, single-page site: plain HTML and CSS with no build step, no JavaScript, no cookies, no tracking and no requests to third-party servers (fonts are self-hosted).

## Structure

```
index.html              the page
legal-notice.html       legal notice (Impressum)
privacy.html            privacy policy
accessibility.html      accessibility statement
favicon.svg             site icon (BRAIN-OncoNAM logo)
assets/css/style.css    styles
assets/fonts/           Inter and Space Grotesk (SIL Open Font License, licence texts included)
assets/img/logos/       partner logos
assets/img/eu/          "Funded by the European Union" emblem (positive and negative)
assets/img/             world map and background pattern
.nojekyll               tells GitHub Pages to serve files as they are
```

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. In the repository, open Settings → Pages.
2. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
3. For a custom domain (for example brain-onconam.eu), enter it under "Custom domain" and set the DNS records as described in GitHub's guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site. Then tick "Enforce HTTPS".

## Editing content

All text is in `index.html`. Each section has an id (`about`, `consortium`, `workpackages`, `news`, `contact`). To add a news item, copy the `<article>` block in the `news` section.

## Before going live

- [ ] Legal notice (`legal-notice.html`): replace the text highlighted in yellow with the details of the German company that operates the site (name, address, managing director, commercial register, VAT ID if any, email, phone). The privacy policy and accessibility page refer to the legal notice, so nothing else needs filling in.
- [ ] "All news" link in the News section: remove it or point it to a news archive once there is more than one item.
- [ ] Domain registered (a .eu domain needs an EU/EEA-based registrant) and connected (see above).
