# Art Brawl character-select portrait overrides

## Current repository behavior

`icons-extra/character-select/<character>.png` is the authoritative VLViewer
override layer for this variant. During extraction, `tools/extract.mjs` first
decompiles `pack.vpk.zip`, then copies these PNGs over the matching extracted
files. The VPK does not need to be rewritten for the website.

The source archive supplied for this update contains 38 flattened portrait
composites. Every existing character-select image in the VPK decompiles to
120x200. After removing transparent padding and confirmed opaque template
frames, an image is eligible for an override only when both its width and height
exceed 120x200. Candidates that do not provide a meaningful visual improvement
over the VPK artwork are also omitted. The checked-in override directory
contains the 12 selected portraits that are not currently excluded by
`pack.json`. These four remain behind the existing consent gate and must not be
added to a published build unless the pack metadata is deliberately updated:

- `astro.png`
- `hornet.png`
- `nano.png`
- `priest.png`

`astro.png`, `hornet.png`, and `priest.png` otherwise pass the size test.
`nano.png` remains excluded but also fails the size test.
`drifter.png` passes the numerical size test but is omitted because its cropped
source is effectively the same as the existing VPK portrait.

## PNG normalization

- Preserve the PSD or PNG composite and its alpha channel.
- Crop fully transparent outer rows and columns before measuring or resizing.
- Crop confirmed flat opaque template frames without cropping ordinary artwork
  backgrounds.
- Preserve the original aspect ratio.
- Downscale only when the source is taller than 1080 pixels, using a
  high-quality Lanczos filter.
- Do not upscale smaller sources. Remove any candidate that is not larger than
  the VPK's 120x200 image in both dimensions after transparent trimming. The
  small PSDs contain no larger embedded smart objects, so upscaling would
  increase file size without recovering detail.
- Write optimized, lossless PNGs without carrying PSD metadata or layers.

Four supplied composites require downscaling:

| Character | Source | Output |
| --- | ---: | ---: |
| Bookworm | 1967x1967, with transparent sides | 652x1080 |
| The Doorman | 2480x3508, with an opaque frame | 633x979 |
| McGinnis (`engineer`) | 1001x1666, with an opaque frame | 547x910 |
| Victor (`frank`) | 2000x3329 | 649x1080 |

## In-game VPK follow-up plan

For an in-game mod, build a small overlay VPK instead of modifying Deadlock's
base VPK or destructively editing the existing Art Brawl archive.

1. Create a separate worktree and a staging tree rooted at
   `panorama/images/heroes/`.
2. Name each source so its compiled resource matches the existing Art Brawl
   entry: `<character>_vertical_psd.vtex_c`. The current VPK contains exactly
   38 such resources under that path.
3. Compile the normalized PNGs with a Source 2 resource compiler. Install the
   appropriate Deadlock/CSDK toolchain if the compiler is unavailable. Preserve
   alpha and UI texture sampling settings.
4. Package only the replacement `vtex_c` resources into an overlay named with
   Deadlock's `pak##_dir.vpk` convention. Keeping this as a separate overlay
   makes the change reversible and lets it win through mod load order.
5. Use the highest-priority available number (lower numbers load with higher
   priority), place the overlay in `game/citadel/addons`, and test every hero in
   character select at multiple UI scales.
6. Decompile the completed overlay with Source2Viewer and verify that all 12
   selected replacement paths exist, no unrelated assets are present, alpha is
   intact, and no output exceeds 1080 pixels tall.
7. Only after that validation, either distribute the overlay alongside Art
   Brawl or merge the compiled replacements into a rebuilt copy of the Art
   Brawl VPK. Never edit the installed game VPK in place.

The four consent-gated portraits above can be included in a private local test
overlay, but should remain out of a published VLViewer or redistributed Art
Brawl artifact until their status is explicitly cleared.
