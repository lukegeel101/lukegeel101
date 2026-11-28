# Handoff: profile-readme-refresh

Updated: 2026-11-28 on mac16
Branch: profile-readme-refresh at 6a79254 (before this handoff commit), base main
Claim: none (released after PR open)   PR: https://github.com/lukegeel101/lukegeel101/pull/1 (MERGED 2026-11-28T21:02:38Z, merge commit 509b8f3)

## Environment traps

- raw.githubusercontent.com caches assets for several minutes after a push, so a just-changed SVG can look unfixed.
Verify changed assets from the local file instead: `npx -y playwright screenshot --viewport-size 900,330 file://$PWD/assets/blackjack-edge.svg out.png`.
- Third-party stats images can render with zero size (see `docs/gotchas.md`); keep visuals repository-owned or on stable hosts such as shields.io and devicons.

## Done and verified

- README now has badge social links for LinkedIn, X (`x.com/lukegeel101`), Kaggle, and Instagram.
The X handle comes from Luke's own LinkedIn post in the personalAGENTS SocialMediaBot archive, and `https://x.com/lukegeel101` returned HTTP 200.
- New sections: Tools for AI agents (Agent Desk, Ramble, Weather MCP, Agent Handoff Skill), Blackjack Intelligence Lab, and Research and experiments.
- New asset `assets/blackjack-edge.svg` charts per-agent edge using numbers copied from the BlackJack-Q-Learning-RL README (-0.642, +1.201, +0.808, +1.335, paired +0.134 with 95% CI +0.021 to +0.247).
- `assets/profile-stack.svg` was redrawn as four grouped skill rows, and the devicon row grew from 8 to 18 icons.
- Evidence: all 52 README URLs returned HTTP 200 via curl, all SVGs passed `xmllint --noout`, and a full-page headless screenshot of the branch README on GitHub showed every image rendering.
- One defect found and fixed: the -0.642% label overlapped the Flat-bet Basic row label; it now sits inside the bar, confirmed by a local render.

## Not verified or in flight

- The merged README was not re-screenshotted on the live profile page (github.com/lukegeel101) after merge.
- Luke's message mentioned "more blackjack projects" and "I added more images" but was cut off.
Only one blackjack repo exists (`BlackJack-Q-Learning-RL`), and no new images were found in the profile repo.

## Regression controls

- `for f in assets/*.svg; do xmllint --noout "$f"; done` prints nothing.
- Every `src`/`href` URL in README.md returns 200 with `curl -s -o /dev/null -w '%{http_code}' -L`.

## Next step

Ask Luke where any additional blackjack projects or uploaded images live, then add them on a new branch from main.

## Open questions

- Are there private or differently named blackjack repos to feature?
Ruled out: none on lukegeel101's GitHub (searched all 42 repos) and none under ~/dev, ~/Desktop, or ~/Documents to depth 4.
- Which images did Luke mean by "I added more images"?
