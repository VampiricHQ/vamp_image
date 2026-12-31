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

Each active logical name has the form `vamp-image/coast.jpg/640-427.webp`. Its file field holds the fingerprinted filename. To use the package without the starter, construct `vamp_image.Image.new("coast.jpg")`, call `image.add(item.logical, item.file)` for each active entry and use `image.render(alt, sizes, priority)`.

Run `blood check`, `blood lint` and `blood test` here. Build integration lives in [Vamp CLI](https://github.com/VampiricHQ/cli).

## Connecting a generated static app

For the pages-in-code starter, add `std.sys.Fs` to the needs of `main` in `config/static.blood`. Read the staged manifest once before the page loop

```blood
let text = std.sys.Fs.read_text("tmp/vamp-static/site/assets/manifest.json") ?? return 1
let assets = vamp_web.read_asset_manifest(text) ?? return 1
```

Pass `assets` as the third argument to the existing render_site_page call. In `app/pages/pages.blood`, add `assets: vamp_web.AssetManifest = .{}` as the third parameter of render_site_page. Replace the illustration assignment with

```blood
let illustration = extension_image(assets, "coast.jpg", page.caption, "100vw", true) ?? headland(page.caption)?
```

Run `vamp build` and inspect `dist/index.html`. The fallback keeps the original illustration when the manifest lacks the photo. For the server route, forward `config.assets.manifest` as the third argument in the site handler as well.

## Server actions and private storage

Use Web and CLI 0.0.6 with Blood 0.0.24. For an existing install update the vendored Web runtime first and merge the new starter from a fresh application, preserving your customizations. In a new HTML server app named portraits run

```sh
vamp add image
vamp generate storage
vamp generate variants
vamp db migrate
mkdir -p tmp/bin storage
blood build portraits.worker.main -o tmp/bin/vamp-variants
vamp jobs work
```

After checking write permission, use a trusted record ID and a field declared in application code. The editable starter supplies save_image.

```blood
let avatar = vamp_image.Field { slot: "avatar" }
let id = save_image(avatar, owner, upload, now)?
```

Use `many: true` for a gallery. The default rejects a second different file in the same slot. Detach the old blob explicitly for replacement. The owner is the framework's positive attachment owner ID, checked by the download policy. Do not substitute an arbitrary submitted record ID. For a new record call `vamp_server.stage_blob` before the transaction and `vamp_server.attach_image(tx, blob, owner, field.slot, field.many, mut changes)?` inside the record transaction. Dispatch changes after commit and run normal staged blob reclamation for abandoned uploads.

Configure the private storage and download policy in the generated app. Supply `vamp_server.VariantAccess.Native(".")` for save and read operations. The Linux job process needs the same private storage, the worker executable, a private storage directory and /usr/bin/prlimit. Private uploads support PNG up to 4 MiB and 1,048,576 pixels. The worker uses Blood's image package to produce 128 and 512 px longest-edge PNGs. A malformed file may fail decoding asynchronously. Wait for ready variants before using `vamp_image.attachment(id, width, height, alt, sizes)` with the verified source dimensions. The generated routes deny downloads until application identity and access policies are configured.

For S3, run `vamp add s3` and bind the generated S3Storage provider instead of local disk for uploads, downloads, workers and purge. Keep credentials server-side. The [offline integration test](examples/server_images.blood.in) runs in portraits with both generators, the compiled worker and a real 840 by 420 PNG at tmp/test.png. Copy it into test/server_images.blood and run `blood test --engine native test/server_images.blood`. It checks each uploaded body through the HTTP stub.

## Hemocortex and static publications

Install the extension on a generated Studio publication. Assign a Studio asset to posts.cover_id or post_images.asset_id with the corresponding post_id, alt text and position. Run vamp build. The CLI processes the digest-named media exported by the publication, including feed builds. The generated article uses a high-priority cover and lazy gallery candidates. Original public media remains available as the fallback, including its metadata. Review files before publishing. Draft-only media is excluded by the publication query. This is independent of the always-public app/images folder.

The [record fixture](examples/publication_images.blood.in) targets a disposable seeded journalpics app. Supply tmp/cover.png, tmp/portrait.png and tmp/draft.png under the Studio 512 KiB limit. Run it once as a native test before building the site.
