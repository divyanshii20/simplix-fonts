# Simplix Fonts

The **Simplixart** brand type system — self-hosted, customized webfonts.

| Family | Role | Weights |
|--------|------|---------|
| **Simplix Display** | Wordmark + headings | 500, 600, 700, 800 |
| **Simplix Sans**    | Body / UI           | 400, 500, 600, 700, 800 |

## Use it anywhere (one line)

Once this repo is on GitHub, jsDelivr serves it as a free global CDN. Add:

```html
<link rel="stylesheet"
      href="https://cdn.jsdelivr.net/gh/USERNAME/simplix-fonts@v1.0.0/simplix.css">
```

Then:

```css
h1, h2, h3 { font-family: 'Simplix Display', sans-serif; }
body        { font-family: 'Simplix Sans', sans-serif; }
```

Replace `USERNAME` with your GitHub username. Pin a tag (e.g. `@v1.0.0`) for a
stable, cached URL; use `@latest` to always get the newest.

## Self-host instead

Copy this whole folder into any project's static assets and link the local file:

```html
<link rel="stylesheet" href="/fonts/simplix.css">
```

`simplix.css` references the `.woff2` files with relative paths, so it works from
any folder or domain.

## Customizations

These are **not** stock fonts. Built with `fontTools`:

- Renamed internally to `Simplix Display` / `Simplix Sans`.
- Simplix Display: custom optical-size cut (`opsz = 36`) from Bricolage Grotesque.
- Simplix Sans: signature **slashed zero** baked in as default.
- Subset to Latin + punctuation + currency, compressed to woff2 (~25 KB/weight).

## License

Built on open-source typefaces under the **SIL Open Font License v1.1**, which
permits modification, renaming and redistribution:

- **Simplix Display** ← Bricolage Grotesque — see `OFL-BricolageGrotesque.txt`
- **Simplix Sans** ← Schibsted Grotesk — see `OFL-SchibstedGrotesk.txt`
