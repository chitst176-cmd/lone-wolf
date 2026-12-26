# Lone Wolf — TV artwork handoff

The TV display is prepared for artwork, but still uses emoji/CSS placeholders until the approved images are supplied. The game logic does not depend on the artwork.

## Visual continuity rule

Use one shared moonlit forest clearing for every stage. Keep the tree line, ground, camera angle, perspective, lighting and palette unchanged. The clearing is a single background asset; wolf characters are separate transparent foreground assets. This prevents the location from changing as the pack evolves.

## Planned assets

| Asset | TV slot | Use |
|---|---|---|
| `forest-clearing.webp` | `forest-clearing` | One fixed background used throughout the game |
| `mother-wolf.webp` | `mother-wolf` | Alpha with the cubs in the opening/family stage |
| `pup-sleepy.webp` | `pup-sleepy` | Contestant has not submitted an answer |
| `pup-alert.webp` | `pup-alert` | Same pup, awake and looking up after answer submission |
| `adolescent-wolf.webp` | `adolescent-wolf` | Competitive, independent adolescent pack; no cuddling/playful poses |
| `adult-rival-left.webp` | `adult-rival` | Finalist on the left |
| `adult-rival-right.webp` | `adult-rival` | Finalist on the right |
| `champion-wolf.webp` | `champion-wolf` | Single surviving adult wolf |

## Artwork requirements

- Character images should have transparent backgrounds and be delivered as high-resolution PNG or WebP with alpha.
- Keep each wolf fully inside its image bounds, with enough clear space around ears, tail and paws to avoid clipping when scaled.
- Keep character scale and ground contact consistent. The two adult rivals should feel evenly matched and face inward toward one another.
- The alert pup must clearly be the same individual as the sleepy pup; only posture and expression change.
- The adolescent wolves should look alert, independent and competitive, not affectionate or playful.
- The champion should read as the same adult wolf type as the finalists, now alone and dominant.
- The clearing background should be a clean plate with no wolves, text, logos or UI. The TV interface supplies all wording.

## Existing code hooks

The TV page already exposes `data-art-background="forest-clearing"` on the pack, plus `data-art-slot` values for the mother, sleepy/alert pups, adolescent wolf, adult rivals and champion. It also exposes `data-answer-state` and `data-wolf-stage` on contestant positions. Artwork can therefore be added without changing answer, elimination or final-round logic.

## Stage behaviour

- Family (6–20 alive): mother wolf and cubs.
- Competition (3–5 alive): mother leaves; adolescent pack remains.
- Final (2 alive): two adult rivals face one another.
- Champion (1 alive): one adult wolf is centred; the winner title is shown.

The current stage thresholds and TV transitions are implemented in `tv.html`. The final artwork still needs visual review on the actual television before being treated as complete.


## Generated production asset package

A matching optimized WebP package has been prepared. Extract the ZIP into the repository root so the eight files land in `assets/` with their exact names. The TV page now references these relative paths and renders the appropriate character art by stage and answer state. The package must be added to the repository before the artwork appears on the live GitHub Pages site.
