# Vampiric Image

Responsive local images for Vampiric Web, using Blood 0.0.24. The CLI handles conversion at build time. This package renders typed HTML and needs no filesystem or process grants.

## Install

Use a Vamp CLI build that lists image in `vamp docs extensions`. Install ImageMagick 7 with WebP support on the build host. From a Web app run

```sh
vamp add image
mkdir -p app/images
# Place a photo at app/images/coast.jpg
vamp assets build
```

The editable starter in `app/pages/vamp_image.blood` takes the active asset manifest. Pass the name relative to `app/images` including any subdirectories. For example, in a page with a manifest in scope

```blood
let photo = extension_image(manifest, "coast.jpg", "Cliffs above the bay",
    "(max-width: 720px) 100vw, 720px", true) ?? html.Html.empty()
```

Interpolate `photo` into your HTML. Match sizes to the CSS layout and use `max-width: 100%; height: auto` to keep the aspect ratio. Omit the last two arguments for a lazy full-width image. Use priority for the main visible image only. Missing sources return None. A decorative image still needs an empty alt string.

Use the published server bundle's `config.assets.manifest`. Source-only development mode bypasses compiled assets. Static exporters can read the staged manifest at `tmp/vamp-static/site/assets/manifest.json` from the app root with `vamp_web.read_asset_manifest` before rendering. Pass it through your page renderer. The extension does not rewrite existing HTML or database uploads.

## Build contract

All supported files in the folder are public. Use trusted still images with lowercase .jpg, .jpeg, .png or .webp extensions and ordinary asset paths. Hidden entries are ignored and links refused. Keep originals out of the asset declaration. The CLI rotates according to EXIF, converts to sRGB, strips metadata and writes quality 80 WebP at 320, 640, 960, 1280 and 1920 pixels, stopping at the original width. Only frame zero is used. The build limits each source to 32 MiB and shares the Web bundle limits of 256 entries, 4 MiB per output and 16 MiB total. Use a WebP-capable browser.

Each active logical name has the form `vamp-image/coast.jpg/640-427.webp`. Its file field holds the fingerprinted filename. To use the package without the starter, construct `vamp_image.Image { source: "coast.jpg" }`, call `image.add(item.logical, item.file)` for each active entry and use `image.render(alt, sizes, priority)`.

Run `blood check`, `blood lint` and `blood test` here. Build integration lives in [Vamp CLI](https://github.com/VampiricHQ/cli).
