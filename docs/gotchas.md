# Profile README Gotchas

## Third-party statistics images can fail silently

The original profile used a third-party GitHub language statistics image.
During visual verification, that service returned a completed image with zero rendered dimensions.
This left the profile preview visually incomplete and made the review surface wait indefinitely for stable layout.

Option A uses a repository-owned builder-stack SVG instead.
The local card preserves the visual technical summary without depending on a third-party rendering service.
The fix was verified by rendering the selected README in the review browser and confirming that every image had nonzero dimensions.

## Local profile artwork must be committed with the README

Option A references `assets/profile-hero.svg` and `assets/profile-stack.svg`.
Both assets must exist on the profile repository's default branch for GitHub to render them.
The assets were committed alongside the README and validated as well-formed SVG files.
