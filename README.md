# @ukf/ikp-tailwind-brand

Wiederverwendbares Brand-Paket auf Basis von Tailwind CSS v4 (CSS-first).
Enthaelt neutrale Design-Tokens (Farben, Typografie, Radii, Spacing) und erzeugt eine gebaute `dist/brand.css`.

## Installation

```bash
npm install @ukf/ikp-tailwind-brand
```

## Usage

### a) Vite + Vue

In deiner globalen CSS-Datei (z. B. `src/main.css`) importieren:

```css
@import "@ukf/ikp-tailwind-brand/theme.css";
```

Danach `src/main.css` wie ueblich in `main.ts`/`main.js` einbinden.

### b) Vanilla (z. B. Python/R App)

Gebautes CSS einbinden:

```html
<link rel="stylesheet" href="/dist/brand.css" />
```

Bei diesem Repo liegt die gebaute Datei fuer den Webserver unter `public/dist/brand.css`.
Das Package liefert zusaetzlich `dist/brand.css` fuer npm-Konsumenten.

## Scripts

```bash
npm run dev
npm run build
npm run preview
```

- `dev`: Watch-Build nach `dist/brand.css`
- `build`: Minified Build nach `public/dist/brand.css` und `dist/brand.css`
- `preview`: Baut CSS und startet eine lokale Testseite unter Vite (Root `public/index.html`)

## Release (GitHub Packages)

Release ueber Tag:

```bash
git tag v0.1.0
git push --tags
```

Der Workflow `.github/workflows/release.yml` publisht bei Tags `v*` nach `https://npm.pkg.github.com` mit `GITHUB_TOKEN`.

## Package Exports

- `@ukf/ikp-tailwind-brand` -> `dist/brand.css`
- `@ukf/ikp-tailwind-brand/brand.css` -> `dist/brand.css`
- `@ukf/ikp-tailwind-brand/theme.css` -> `src/theme.css`
