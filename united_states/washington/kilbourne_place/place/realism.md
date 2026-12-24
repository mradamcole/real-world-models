# How real is Kilbourne Place?

What was measured when the street was built, so that a later change can be compared with it. `check_world.py --place washington-kilbourne` checks that nothing is broken;
the numbers here say how close the model comes. Nobody has compared the fronts with photos yet, as no open street photos of this street were found.

## 23 December 2026: the first build

| What | Result |
|---|---|
| Buildings with a height from LiDAR | 362 of 379 |
| Roofs against the LiDAR points | typically 0.11 m off, nine of ten below 0.24 m |
| Heights against the District's own height rasters | typically 0.12 m lower |
| Front walls of the material in the tax records | 278 of 278 |
| Height of houses with 2 recorded storeys | typically 10.6 m |
| of those with 3 | typically 12.7 m |
| House numbers known | 97 buildings; the map has no more |

- **Seen from above it is the same street.** Houses, garages, alleys and trees stand where the aerial photo has them, and so do the odd red and the odd blue roof.
- **White roofs look grey-green.** Most roofs here are white and flat; the model draws many of them as light shingles.
- **Gardens are guesses.** The photo was taken in early spring, when brown gardens under bare trees have the colours of asphalt. At first every front garden came out as asphalt.
  Now only light paving is taken from it (`leaves = false` in `place.toml`), so dark patios and paved backyards are missing instead.
- **House styles are borrowed.** The rows have the recorded walls, but bays, porches and windows follow guesses made for Toronto's houses. A look at real fronts would help most.
