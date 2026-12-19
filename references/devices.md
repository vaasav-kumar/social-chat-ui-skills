# Device frames

Use CSS only (no image assets) so the output stays a single offline HTML file. Dimensions are approximate and tuned for a clean screen-recording.

## iPhone (default) — latest iPhone design

- Body: rounded rectangle, about 320 x 660 px, corner radius about 44 px.
- Bezel: thin dark frame with a light metallic edge.
- Dynamic Island: black pill at top center, about 110 x 26 px, 8 px from the top.
- Status bar: time at left, signal and battery icons at right.
- Home indicator: short light bar at the bottom center.

## Android — latest Samsung Galaxy design

- Body: rounded rectangle, about 320 x 680 px, corner radius about 36 px.
- Bezel: slim frame, black or titanium gray.
- Punch-hole camera: small black circle at top center, about 14 px.
- Status bar: time at left, icons at right.
- Gesture bar: short light bar at the bottom center.

## Laptop — latest MacBook design

- Lid: rounded rectangle, about 760 x 480 px, corner radius about 18 px, dark aluminum edge.
- Screen: inner area with a small camera notch at top center.
- Base: thin slab below the lid, slightly wider than the lid, with a subtle highlight.
- Chat UI sits inside the screen area and must fit without scrolling the page.

## Shared rules

- **3D depth is required.** A tilt on a single flat panel looks 2D. Every device frame must have:
  - `.device { position: relative; transform-style: preserve-3d; }`
  - a back plate with `::before` at `translateZ(-18px)` (darker, same shape and radius as the frame)
  - a light sweep with `::after` at `translateZ(22px)` that moves slowly across the glass
  - the screen wrapper at `translateZ(12px)` so the tilt shows parallax
- Float animation: rotate about 24 degrees around Y (about 10 degrees around X), moving up and down by about 16 px. Do not reduce it to 8 to 14 degrees.
- Keep the 3D float unless the user turns it off in the footer or the animation step.
- The chat area must scroll internally; the device frame must not move.
- Ensure text is readable when the page is recorded at 1080p.
