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

Profile cards default to consistent 3:4 portrait image areas. For square (1:1) images in a specific block, add the `square` variation to its authored table header: `Profile (square)` or `Profile (overlap, square)` when combined with the existing overlay layout. The variation also works with `carousel`; blocks without `square` retain their portrait sizing.

Desktop profile carousels retain a 560px height limit. Images are cropped to fill without distortion. Profile-detail portraits follow the image's natural proportions.

The default profile card shows a hover overlay only when biography text is present. The `overlap` variant keeps its authored biography, name, and role inside the overlay; an overlay with no text is omitted.
