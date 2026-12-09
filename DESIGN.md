# Update Required design system (direction B: slick modern app)

## Voice
Friendly, polished app copy that slowly turns passive-aggressive. Sentence case. No "built with" claims.

## Colour
| Token | Hex | Use |
| --- | --- | --- |
| bg | #f5f7fb | page |
| card | #ffffff | dialogs, cards |
| line | #d9deea | borders, tracks |
| ink | #111111 | text |
| muted | #5b6270 | secondary text |
| accent | #2f7bf6 | primary buttons, progress |
| nudge | #ffd23f | promos, "Not now" highlight in assets |
| success | #1a9d55 | goal complete |

Game screens keep their device themes (PC, phone, console, bank) as part of the joke. Site chrome around them uses the tokens above.

## Type
System UI stack (`system-ui, -apple-system, Segoe UI, Roboto`). Weights 400 and 700. Titles 19 to 26px, body 15 to 16px, small print 11 to 12px.

## Shape and spacing
Cards radius 22px, buttons radius 12px, pills fully rounded. 16px page padding, 8 to 12px gaps. No gradients or heavy shadows.

## Components
- Primary button: accent fill, white text, 14px padding, bold.
- "Not now" link: tiny, muted, deliberately hard to hit.
- Progress bar: 8 to 12px track in line colour, accent fill, always stuck at 99% at least once.

## Assets
Icon: accent rounded square, white up-arrow, nudge-yellow progress bar. OG image 1200x630 on bg with a white card.
