# Vampiric Image

Responsive local images for Vampiric Web, using Blood 0.0.24. The CLI handles conversion at build time. Rendering typed HTML and the pure resize API need no filesystem or process access. The generated Linux worker uses filesystem and process grants for AVIF.

## Install

Use [Vamp CLI 0.0.10](https://github.com/VampiricHQ/cli/releases/tag/v0.0.10) with Web 0.0.10. Install ImageMagick 7 on the build host for stills. For AVIF, also install the libavif command-line tools `avifdec` and `avifenc`. From a Web app run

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

All supported files in the folder are public. Use trusted images with lowercase .jpg, .jpeg, .png, .webp or .avif extensions and ordinary asset paths. Hidden entries are ignored and links refused. Keep originals out of the asset declaration. The CLI applies orientation and emits responsive images at 320, 640, 960, 1280 and 1920 pixels, stopping at the display width. JPEG, PNG and still WebP use ImageMagick to convert to sRGB, strip metadata and write quality 80 WebP. Each still source can be up to 32 MiB. The Web bundle allows 256 entries, 4 MiB per output and 16 MiB total.

Animated WebP uses the same Blood processor for public assets, Studio exports and private attachments. It composites each frame before resizing, preserves transparency, frame delays and loop count, and writes lossless frames. Partial frames use their original offsets, blending and disposal. The canvas and cleared rectangles start transparent. The processor retains the animation background hint. Limits are 4 MiB input, 1,048,576 canvas pixels, 64 frames, 16,777,216 canvas pixels across all frames and 1,024 chunks. Invalid or oversized animations fail conversion instead of becoming stills.

Still AVIF sources produce AVIF at every width. The CLI requires `avifdec` and `avifenc` on PATH and uses ImageMagick's PNG support between those steps. No ImageMagick AVIF delegate is required. The build accepts up to 33,554,432 pixels per AVIF source. Output uses 8-bit color, quality 60 and lossless alpha. Display sizes account for container crop, rotation and mirroring. Sequences are rejected. Use an AVIF-capable browser for these assets.

Each active logical name has the form `vamp-image/coast.jpg/640-427.webp` or `vamp-image/coast.avif/640-427.avif`. Its file field holds the fingerprinted filename. To use the package without the starter, construct `vamp_image.Image.new("coast.jpg")`, call `image.add(item.logical, item.file)` for each active entry and use `image.render(alt, sizes, priority)`.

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

Use Web and CLI 0.0.10 with Blood 0.0.24. In a new HTML server app named portraits run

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

For private AVIF variants, install libavif tools at `/usr/bin/avifdec` and `/usr/bin/avifenc` on the Linux job host. Both run single-threaded in the worker's private directory. The worker decodes to 8-bit PNG, resizes in Blood and re-encodes AVIF at quality 60 with lossless alpha. No ImageMagick installation is needed on that host. Other private formats use only Blood. The original AVIF retains its metadata. Derived variants omit EXIF, XMP and ICC data.

Use `many: true` for a gallery. The default rejects a second different file in the same slot. Detach the old blob explicitly for replacement. The owner is the framework's positive attachment owner ID, checked by the download policy. Do not substitute an arbitrary submitted record ID. For a new record call `vamp_server.stage_blob` before the transaction and `vamp_server.attach_image(tx, blob, owner, field.slot, field.many, mut changes)?` inside the record transaction. Dispatch changes after commit and run normal staged blob reclamation for abandoned uploads.

Use the same private storage and download policy for JPEG (`image/jpeg`), PNG (`image/png`), still or animated WebP (`image/webp`) and still AVIF (`image/avif`). The server checks the container against the declared MIME type before storage. A filename extension alone is insufficient. Supply `vamp_server.VariantAccess.Native(".")` for save and read operations. The Linux jobs process needs the same storage, the worker binary, a private storage directory and /usr/bin/prlimit.

The worker accepts up to 4 MiB of input and 1,048,576 canvas pixels. It re-encodes each size in the source format, with quality 82 for JPEG and lossless WebP encoding for WebP. PNG, WebP and AVIF keep transparency. The thumbnail and preview have longest edges of at most 128 and 512 pixels. Each output must fit in 1,100,000 bytes. Malformed streams and expensive animations can fail asynchronously under the worker's CPU, memory and time limits.

The worker applies all eight JPEG, PNG and WebP EXIF orientations to the pixels and removes the tag. It leaves the original untouched. Missing or invalid orientation defaults to upright. After both variants are ready, call `attachment_image(id, original, alt, sizes)` with the authorized original bytes. For a gallery, store the encoded dimensions from `vamp_web.image_header` and the result of `vamp_image.orientation(original)` with the record. Pass those values to `vamp_image.attachment(id, width, height, alt, sizes, direction)` to render accurate display widths without reading the original again. Downloads stay disabled until application identity and access policies are configured.

Run `vamp add s3` to use the generated S3Storage provider for uploads, downloads, jobs and purge. Keep credentials server-side. To try the [offline integration test](examples/server_images.blood.in), generate the portraits app above, add S3, compile the worker and put three upright 840 by 420 stills at `tmp/test.jpg`, `tmp/test.png` and `tmp/test.webp`. Add an 840 by 420 photo with EXIF orientation 6 as `tmp/rotated.jpg`, a three-frame 480 by 240 animation as `tmp/moving.webp` and a portrait AVIF as `tmp/photo.avif` (create it with `avifenc -j 1 tmp/rotated.jpg tmp/photo.avif`). Copy the example to `test/server_images.blood` and run `blood test --engine native test/server_images.blood`. The HTTP stub captures each object write without accessing a bucket.

### Upgrading a PNG-only app

For any previous processor, drain pending jobs first. Review `vamp web update --dry-run`, then run `vamp web update` to upgrade Web and Server to 0.0.10. Pin `vamp_image` to `v0.0.7`, add `caps: [.Fs, .Process]` to its `Dep` declaration and run `blood pkg lock`. Merge the editable starter with a fresh generated app. Use `vamp_web.variant_source` in the save helper, `vamp_image.resize_for_worker` with `std.sys.Process` in the worker and `vamp_web.image_type(bytes)` in the variant response. Rebuild the worker and redeploy it with the server. The pure `resize` API still supports JPEG, PNG and WebP without external tools. The legacy `resize_png` function accepts only PNG. Processor version 3 remains unchanged for existing formats. Existing originals need no migration.

## Hemocortex and static publications

Install the extension on a generated Studio publication. Assign a Studio asset to posts.cover_id or post_images.asset_id with the corresponding post_id, alt text and position. Run vamp build. The CLI processes the digest-named media exported by the publication, including feed builds. The generated article uses a high-priority cover and lazy gallery candidates. Original public media remains available as the fallback, including its metadata. Review files before publishing. Draft-only media is excluded by the publication query. This is independent of the always-public app/images folder.

The [record fixture](examples/publication_images.blood.in) targets a disposable seeded journalpics app. Supply `tmp/moving.webp`, `tmp/rotated.jpg`, `tmp/photo.avif` and `tmp/draft.png` under the Studio 512 KiB limit. Run it once as a native test before building the site.
