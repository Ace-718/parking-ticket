# Parking Ticket

An editable NYC DOT parking receipt for the browser. Every value — and every printed
label — is click-to-edit, and whatever you type keeps the original typeface, ink colour
and dot-matrix weight.

- **Live:** https://parking-ticket.zlauder.dev
- **GitHub Pages:** https://ace-718.github.io/parking-ticket

## What it does

- Tap any word on the ticket to retype it; the fonts and colours are locked by CSS so
  edits can never drift from the original look.
- Pasted text is stripped to plain text, so no outside font or colour can sneak in.
- Long values shrink slightly instead of breaking the printed layout.
- Edits save to the device automatically; **Share** copies a link that carries the edits,
  **Print** produces a 3.35in ticket, **Reset** returns to the original.

## Files

- `index.html` — the whole app (markup, styles, behaviour, inline).
- `fonts/` — self-hosted DotGothic16, Special Elite and Oswald (SIL OFL).
- `Dockerfile` / `default.conf` — static nginx image for the zlauder.dev deploy.
