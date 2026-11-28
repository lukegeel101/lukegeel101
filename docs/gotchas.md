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

## Profile animations should demonstrate owned work

The profile previously used a generic third-party coding GIF beside the About section.
That animation did not show Luke's projects and added another external media dependency.
The verified fix replaces it with repository-owned grocery and finance evaluation GIFs whose displayed metrics come from committed fictional fixtures and regression-tested evaluators.

## Keep internal evaluation language out of portfolio copy

The profile README described demos with implementation-facing phrases such as "committed fictional fixtures," "checked in CI," "zero external actions," and "recurring candidates."
Those details are useful in technical documentation, but they read like internal evaluation output in a public portfolio.
The verified fix keeps the supported results while rewriting the profile around what each project does and moving fixture, CI, and safety-control details out of the public-facing copy.

## Negative bar labels can collide with row labels in hand-drawn SVG charts

The blackjack edge chart first placed the `-0.642%` value to the left of the negative bar, where it overlapped the `Flat-bet Basic` row label.
The verified fix draws that value inside the bar in dark text, confirmed by rendering the SVG headlessly.
GitHub's raw CDN keeps serving the old SVG for several minutes after a push, so verify a just-changed asset from the local file rather than the raw URL.
