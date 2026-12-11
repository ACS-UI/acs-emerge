# Your Project's Title...
Your project's description...

## Environments
- Preview: https://main--acs-emerge--acs-ui.aem.page/
- Live: https://main--acs-emerge--acs-ui.aem.live/

## Documentation

Before using the aem-boilerplate, we recommand you to go through the documentation on https://www.aem.live/docs/ and more specifically:
1. [Developer Tutorial](https://www.aem.live/developer/tutorial)
2. [The Anatomy of a Project](https://www.aem.live/developer/anatomy-of-a-project)
3. [Web Performance](https://www.aem.live/developer/keeping-it-100)
4. [Markup, Sections, Blocks, and Auto Blocking](https://www.aem.live/developer/markup-sections-blocks)

## Installation

```sh
npm i
```

## Linting

```sh
npm run lint
```

## Local development

1. Create a new repository based on the `aem-boilerplate` template
1. Add the [AEM Code Sync GitHub App](https://github.com/apps/aem-code-sync) to the repository
1. Install the [AEM CLI](https://github.com/adobe/helix-cli): `npm install -g @adobe/aem-cli`
1. Start AEM Proxy: `aem up` (opens your browser at `http://localhost:3000`)
1. Open the `{repo}` directory in your favorite IDE and start coding :)

## Profile images and overlays

Profile carousels use square (1:1) image areas by default, including the `overlap` variant; no `square` variation is needed for carousels. Regular profile grids retain consistent 3:4 portrait image areas. For square images in a grid, add the `square` variation to its authored table header: `Profile (square)` or `Profile (overlap, square)` when combined with the existing overlay layout.

Carousel images have no fixed height limit so they remain square at any card width. Images are cropped to fill without distortion. Profile-detail portraits follow the image's natural proportions.

The default profile card shows a hover overlay only when biography text is present. The `overlap` variant keeps its authored biography, name, and role inside the overlay; an overlay with no text is omitted.

## Profile cards per row

All Profile variations, including `overlap`, `square`, and `carousel`, display four cards per row on desktop at widths of 1024px and above. No configuration row or additional variation is needed. Mobile and tablet layouts remain unchanged: one card on mobile (with a partial next card visible in carousels) and two at widths of 768px and above.
