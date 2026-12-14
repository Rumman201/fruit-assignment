# Fruit Burst

A fruit storefront prototype with a catalog, delivery information and a brand story.

[Page markup](index.html) · [Styles](styles/input.css) · [Images](images/)

## Preview

Open `index.html` in a browser, or run the following command from the repository root with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost:8000](http://127.0.0.1:8000/) and resize the browser to review the layout.

## What to explore

Navigate from the home page to the [catalog](catalog.html), [delivery guide](delivery.html) and [about page](about.html). [Page interactions](scripts/pages.js) respect reduced-motion preferences.

## Rebuild the stylesheet

The compiled [site.css](styles/site.css) is included for preview. For development, install Node.js and run the following commands.

```sh
npm ci
npm run build:css
```

Use `npm run watch:css` while editing Tailwind classes. Keep custom page rules in [pages.css](styles/pages.css) and review the [Tailwind configuration](tailwind.config.js) when adding new templates.
