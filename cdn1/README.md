# OpenVGAL Virtual Gallery (CDN-first)

Your virtual 3D art gallery is ready to deploy!

## Quick Start

1. Extract this ZIP to your web server folder
2. Open `index.html` in a browser

## How it works

This gallery uses **CDN-first deployment**. All viewer code (babylon.js,
templates, materials, overlay) loads from `cdn.openvgal.com`. Your deployment
only contains content and configuration:

```
your-gallery/
  index.html          <- viewer (loads scripts from CDN)
  building_v2.json    <- gallery configuration
  ANDRESITO2/               <- your images
```

## Updating

Code updates happen automatically via CDN. To update your gallery content,
just replace `building_v2.json` and your image folders.

## Customization

- **Custom logo**: Add `materials/logo.png` next to index.html. White artwork
  on black background, 1024x512 px recommended. The viewer checks for a local
  logo first, then falls back to the CDN default.
- **Custom overlay**: Add `overlay.js` next to index.html to override the
  default CDN overlay behavior.

## Need the self-contained version?

Visit https://openvgal.com/create/ for a ZIP that includes all code and
works offline (no CDN dependency).

## Need Help?

Visit https://openvgal.com for documentation and support.

Generated with OpenVGAL Generator (CDN-first mode)
