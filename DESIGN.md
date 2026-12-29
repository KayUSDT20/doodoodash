# DooDoo Dash — retheme notes

BNBDash (`~/workspace/squeekdash-hackathon/index.html`) rethemed to the
Doo Doo NFT project (@hey_its_doodoo, by Doohambba studio) on
29 December 2026, at Kwesi's request. The original BNBDash files are
untouched; this folder is a separate copy.

Files in this folder:
- `index.html` — the rethemed game, single self-contained file
- `reference/` — official character art from doodoo.world used as drawing
  reference only (not embedded in the game)
- `DESIGN.md` — this file

**Nothing here has been pushed, deployed, published or transacted, and no
wallet was connected.** It is a local fan-made tribute game. The footer
says so explicitly: not affiliated with Doo Doo, Doohambba or OpenSea,
no token, no rewards, no earn promises.

## Project facts used (official site doodoo.world, checked 29 Dec 2026)

Doo Doo is ONE original character by Doohambba studio — a lop bunny, a
peach hamster and a white duck formed into one chubby character — with
200K+ TikTok followers, coming to Ethereum via the OpenSea launchpad.
1,550 total, every one a unique 1/1: 40 Legendary, 80 Rare, 1,430
Common. Mint date/price TBA. (An earlier draft wrongly split the supply
into three animal groups plus hybrids; corrected 29 Dec 2026 after
Kwesi flagged the character did not match.)
Links: https://x.com/hey_its_doodoo and https://doodoo.world — the only
two external URLs in the file.

## Character and colours (corrected 29 Dec 2026)

Drawn in canvas to match the official reference art
(`reference/doodoo-v4.png`, `reference/pfp-v4.png`): one chubby rounded
body, thick black outline, long drooping lop ears and head cap in peach
`#FCCC9B`, white lower face/body with a soft wavy boundary (white rises
in the middle around the nose), two black dot eyes, tiny yellow oval
nose, small black "w" mouth, stubby white arms, bright yellow webbed
duck feet `#FFDD5F` (sampled from the reference PNG). Animated waddle,
bob, ear sway, arm swing and alternating feet; same hitbox/mechanics.

Project colours site-wide: page background pale cozy yellow `#FEEF9E`,
white cards with thick black rounded borders, peach `#FCCC9B`
accents/buttons, black text, duck-yellow highlights. Canvas day sky is
pale yellow with marshmallow clouds and soft green hills; night is a
deep navy variant with the character colours unchanged. The earlier
pink-dominant pastel scheme was removed.

The 4-animal picker was replaced with a Doo Doo colourway picker (both
locations): Classic (peach/white, default), Lavender Plush, Fire Spirit
and Water Spirit — identical silhouette/face/feet, only ear/cap colour
(and feet tint) changes, inspired by the collection's gallery names.

## What changed (theme only)

- **Name: DooDoo Dash** — title, overlay, headings, about card, facts and
  footer rewritten. No BNB / BNB Chain / Agent ID / hackathon / BscScan /
  Binance mentions anywhere (grep-verified, zero hits).
- **Palette: project colours** — pale yellow page (`#FEEF9E`), white
  rounded cards with thick black borders, peach (`#FCCC9B`) accents,
  black ink text, duck-yellow (`#FFDD5F`) highlights. No external
  assets; rounded system-font fallback.
- **Colourway picker** replaces the agent colour picker, in both the
  strip under the stage and the side card (see Character and colours
  above). Swatches are split cap/white circles with black outlines.
- **Pickups: treats** — carrot (10 pts) and rare golden egg (50 pts,
  +1 combo). HUD label is now "Treats". Values and combo rules unchanged.
- **Obstacles: cute hazards** — mud puddle, thorny bush, rolling stone,
  same three-kind rotation and collision rules.
- **Track: meadow path** — sandy path with white lane dashes, green grass
  edges with scrolling flowers, smiling sun with rays (or moon), drifting
  clouds, and a white black-bordered "DOO DOO / meadow path" sign replacing the chain
  ring. Day/night sky picker kept (Auto follows local time).
- **Removed entirely:** live BNB price status bar and price feeds, wallet
  connect, Agent ID leaderboard, score submission, all contract/RPC code
  and `fetch` calls. The status bar is now a project info pill
  ("1,550 on Ethereum · OpenSea · mint TBA", supply split) plus the
  next-speed-up and game-speed pills, and link pills to X and
  doodoo.world.
- **Best score** is now kept in `localStorage` on the player's device
  (was session-only), labelled "Best (this device)". Nothing leaves the
  browser.
- **Copy:** about card covers the single character, the 1,550 unique
  1/1 supply split (40 Legendary / 80 Rare / 1,430 Common) and mint TBA;
  how-to-play and facts rewritten for treats, hazards and colourways.

## What was kept (mechanics identical)

3 lanes, arrow-key / A-D / touch steering, guaranteed-open-lane obstacle
rows (open lane moves at most one lane per row), speed 1× + 0.2× per
250 points capped at 5×, 3 lives, 1,400 ms post-hit invincibility, combo
up to ×5, distance scoring, pause/restart, the 128 BPM in-browser music
loop and sound effects, day/night sky, 900×620 playfield at 2× backing
store, and the standing 100%-fit requirement (sticky stage, canvas
`max-height: calc(100vh - 400px)` on desktop).

## Verification done

- **JS syntax:** extracted the script and ran `node --check` — passes.
- **Forbidden strings:** grep for BNB / Agent ID / BscScan / hackathon /
  Binance — zero hits. (Ethereum/OpenSea appear only in the project
  facts; "no wallet" appears only as a reassurance.)
- **Element IDs:** every `getElementById` reference resolves to an ID in
  the HTML (checked programmatically); 4 runner buttons ×2 pickers and
  3 sky buttons ×2 present.
- **Standalone:** the only external URLs in the file are the two project
  links; no fonts, images, scripts or fetches.
- **Mechanics constants** spot-checked present and unchanged (lanes,
  PLAYER_Y, 900×620, 250-pt steps, 5× cap, 1,400 ms, 3 lives, ×5 combo,
  sticky stage + max-height rule).

## Visual verification (29 Dec 2026 correction)

Rendered headlessly (Chromium) and eyeballed: menu, in-play Classic
Doo Doo, and Lavender Plush at night. After a first pass where the ears
covered the eyes and the feet were hidden, proportions were adjusted —
ears moved out beside the cheeks, eyes clear on the peach, yellow webbed
feet visible below the body. The runner now reads as the reference
character at game size. Still worth Kwesi's own eyeball at 100% zoom
before any decision to share or deploy — neither has been done.
