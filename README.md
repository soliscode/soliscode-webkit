# soliscode-webkit

The SolisCode design system for Astro sites: design tokens, styles, components, a shared page layout and the logo files. Every SolisCode site (the homepage and each project's site) installs it, so a brand change is made once.

## Install

Install it straight from GitHub at a release tag:

```sh
npm install github:soliscode/soliscode-webkit#v1.0.0
```

## Use

Wrap every page in `BaseLayout`. It loads the fonts, styles and favicon, and sets the light or dark theme before the page paints. Give the page's main content `id="main"` so the skip link works.

```astro
---
import BaseLayout from '@soliscode/webkit/layouts/BaseLayout.astro';
import Header from '@soliscode/webkit/components/Header.astro';
import Hero from '@soliscode/webkit/components/Hero.astro';
import Button from '@soliscode/webkit/components/Button.astro';
import Footer from '@soliscode/webkit/components/Footer.astro';
---
<BaseLayout title="Sunbeam" description="Supervise AI coding sessions in VS Code.">
  <Header links={[{ label: 'Features', href: '#features', active: true }]} />
  <main id="main">
    <Hero title="Supervise every AI coding session from one place.">
      <Button slot="actions" href="https://github.com/soliscode/sunbeam" arrow size="lg">Get Sunbeam</Button>
    </Hero>
  </main>
  <Footer columns={[{ title: 'Sunbeam', links: [{ label: 'GitHub', href: 'https://github.com/soliscode/sunbeam' }] }]} />
</BaseLayout>
```

A site that lives under a path, such as soliscode.com/sunbeam, sets `base: '/sunbeam'` in its `astro.config.mjs`. Pass `homeHref="https://soliscode.com"` to `Header` and `Footer` so the logo links back to the homepage.

## What's included

| Path | What it is |
| --- | --- |
| `layouts/BaseLayout.astro` | Page shell: head, fonts, favicon, styles, theme script, skip link |
| `components/Header.astro` | Sticky header with logo, navigation, `actions` slot and theme toggle; folds into a menu under 768px |
| `components/Hero.astro` | Page opening: eyebrow, headline, lead, `actions` and `aside` slots |
| `components/Section.astro` | Section with heading block and an optional 2–4 column grid |
| `components/FeatureCard.astro` | Card for a capability or project; the whole card links with `href` |
| `components/Button.astro` | Primary, secondary and ghost buttons in three sizes |
| `components/TextLink.astro` | Inline link; `external` opens a new tab |
| `components/Tag.astro` | Status and category labels |
| `components/Callout.astro` | Info, success, warning and error notes |
| `components/Stat.astro` | A figure with a label |
| `components/CodeBlock.astro` | Code sample with a copy button |
| `components/TextField.astro` | Labeled input or textarea with hint and error |
| `components/DocsNav.astro` | Documentation sidebar |
| `components/Footer.astro` | Footer with link columns |
| `components/Logo.astro` | The supplied SolisCode artwork, switching files by theme |
| `components/ThemeToggle.astro` | Light and dark switch, remembered per visitor |
| `components/Icon.astro` | Lucide-style line icons |
| `styles/tokens.css` | Colors for both themes, type, spacing, radius, shadows (`--color-*`, `--brand-*`, `--space-*`, ...) |
| `styles/components.css` | Component styles; every class starts with `sc-` |
| `tokens.json` | The same tokens as data |
| `assets/` | Logo, symbol, app icon and favicon files |

The source of truth for these values is the SolisCode design system in Claude. The brand rules (logo use, color contrast, voice) are written down there.

## Releasing a new version

1. Make the change and update `CHANGELOG.md`.
2. Raise `version` in `package.json`, commit, then tag and push: `git tag v1.1.0 && git push --follow-tags`.
3. In each site, install the new tag (`npm install github:soliscode/soliscode-webkit#v1.1.0`), check it and redeploy. Sites move to a new version only when you choose.

## License

Apache License 2.0. See `LICENSE`.
