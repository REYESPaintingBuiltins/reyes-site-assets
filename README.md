# reyes-site-assets

Public image assets for www.reyespb-ins.com (REYES Painting & Built-ins, Milton, VT).

`fly/` holds the 74 scroll fly-through sprite sheets (WebP) used by the website's hidden smoothing preview:

- `fly-m-s01..14.webp`: 3240x1782 (phone tier)
- `fly-d-s01..30.webp`: 3840x2112 (desktop tier)
- `fly-w-s01..30.webp`: 4096x2252 (large / high-DPI tier)

Served with CORS through jsDelivr, pinned to tag `v1`:
`https://cdn.jsdelivr.net/gh/REYESPaintingBuiltins/reyes-site-assets@v1/fly/<file>`

Backup: GitHub Pages, `https://reyespaintingbuiltins.github.io/reyes-site-assets/fly/<file>`

Project & photo: REYES LLC

`fly-m/` and `fly-d/` (tag `v5`): the same 120 fly-through frames as separate WebP images,
for the smooth hero preview.

- `fly-m/fly-m-f000..f119.webp`: 720x396 (phone tier)
- `fly-d/fly-d-f000..f119.webp`: 1280x704 (desktop tier)

`https://cdn.jsdelivr.net/gh/REYESPaintingBuiltins/reyes-site-assets@v5/fly-m/fly-m-f000.webp`

Tag `v1` is unchanged and still serves the live homepage sprite sheets.

## Layout on main (since v11, Dec 28, 2026)

Legacy preview folders fly/, cine/, builtin/, fly-m/, fly-d/ and scroll3d/ were removed from main
to keep the repository under jsDelivr's 50 MB package limit. They remain available at their pinned tags
(v1-v5), which are unchanged.

Folders kept on main:
- smooth/ (live homepage hero, served at @v6)
- built-ins-3d/ (live /custom-built-ins, served at @v8)
- kitchen-bath-3d/ (live /kitchen-bathroom-cabinets, served at @v8)
- painting-before-after/ (live /residential-interior-exterior, served at @v9)
- historic-restoration/ (/historical-renovation-restoration, served at @v11)
- remodeling/ (/remodeling-renovation, served at @v12)
