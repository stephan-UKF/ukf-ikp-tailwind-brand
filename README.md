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
<link rel="stylesheet" href="dist/brand.css" />
```

Typischerweise kopierst du dafuer `node_modules/@ukf/ikp-tailwind-brand/dist/brand.css` in deinen statischen Asset-Ordner.

## Scripts

```bash
npm run dev
npm run build
```

- `dev`: Watch-Build nach `dist/brand.css`
- `build`: Minified Build nach `dist/brand.css`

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
