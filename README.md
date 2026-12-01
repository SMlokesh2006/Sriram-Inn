# Sriram Inn — Website

A single-page website for **Sriram Inn**, a family-run guest house near VIT
University, Vellore. Built with plain HTML, CSS, and vanilla JavaScript — no
build step, no frameworks.

## File structure

```
├── index.html              ← Main page (all sections)
├── privacy.html            ← Privacy policy
├── 404.html                ← Custom 404 page
├── robots.txt
├── sitemap.xml
├── README.md               ← This file
├── css/
│   └── styles.css          ← All styles, design tokens at the top
├── js/
│   └── main.js             ← Menu, lightbox, form handler, animations
└── assets/
    ├── favicon.svg
    └── images/
        ├── hero.jpg         ← Hero banner (exterior or wide shot, ~1200×600)
        ├── room-1.jpg       ← Daily room photo (~800×600)
        ├── room-2.jpg       ← Monthly room photo (~800×600)
        ├── exterior.jpg     ← Building exterior (~800×600)
        ├── entrance.jpg     ← Entrance / reception (~800×600)
        └── bathroom.jpg     ← Bathroom (~800×600)
```

## How to edit content

All business information (phone, prices, address, etc.) is marked with
`<!-- EDITABLE: ... -->` comments in `index.html`. Open the file in any text
editor and search for `EDITABLE` to find every spot.

Key things you will want to update:

| What                  | Where to find it                          |
|-----------------------|-------------------------------------------|
| Phone number          | Search `EDITABLE: phone`                  |
| Room prices           | Search `EDITABLE: price`                  |
| Address               | Search `EDITABLE: address`                |
| Email                 | Search `EDITABLE: email`                  |
| Google Maps coords    | Search `EDITABLE: coordinates`            |
| Social media links    | Search `EDITABLE: social`                 |
| Domain / canonical    | Search `EDITABLE: domain`                 |
| Images                | Replace files in `assets/images/`         |

Design tokens (colours, fonts, spacing) are CSS custom properties at the top
of `css/styles.css`.

## Adding your photos

1. Prepare photos as JPG, ideally under 200 KB each (use a tool like
   [Squoosh](https://squoosh.app/) to compress).
2. Name them exactly as listed above and drop them into `assets/images/`.
3. The grey placeholders will disappear once real images are in place.

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages** and set the source to the `main` branch, root
   folder.
3. Your site will be live at `https://<username>.github.io/<repo>/`.
4. To use a custom domain, add a `CNAME` file with your domain and configure
   DNS.

## Deploy to Netlify

1. Push this folder to a GitHub or GitLab repository.
2. Log in to [Netlify](https://netlify.com), click **Add new site → Import
   from Git**, and select the repository.
3. No build command is needed — leave it blank. Set the publish directory to
   `/` (root).
4. Click **Deploy**. Your site will be live in under a minute.
5. Set up a custom domain in Netlify's **Domain settings**.

## After deploying

- Update the domain in `sitemap.xml`, `robots.txt`, and the `<link
  rel="canonical">` tag in `index.html`. Search for `sriraminn.com` and
  replace with your actual domain.
- Add real Google reviews or testimonials.
- Add social media profile URLs (search `EDITABLE: social`).
- Test with [Google PageSpeed Insights](https://pagespeed.web.dev/) and
  [Google Rich Results Test](https://search.google.com/test/rich-results).

## Licence

This website is built for Sriram Inn. All rights reserved.
