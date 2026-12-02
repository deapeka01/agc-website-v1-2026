# AGC website

Website for the Albanian Gaming Community (AGC), a grassroots community started in 2023 that brings together players, developers, artists, and aspiring creators to learn, make games, and grow the games scene in Albania. The design uses pixel art inspired by traditional Albanian qilim (rug) patterns and a few game-like touches, and the site presents AGC's programs: Game Jam Albania, GameON: From Players to Creators, and Community that Matters by One.

**Live demo:** https://deapeka01.github.io/agc-website-v1-2026/

## Status

MVP prototype for team review. It is a single static page (`index.html`) with no build step and no backend yet. Open it in a browser or serve the folder with any static host.

## What's in the prototype (v2, "We weave it together")

- Pixel-art Tirana hero scene (Pyramid, clock tower, Dajti, painted facades) that turns to night in dark mode
- Community qilim: one pixel per member, coloured by class, with hover names and a filter
- Programs as game cartridges; program pages styled like the back of a game box (specs, how to play, achievements)
- Game Jam page: edition level select, game shelf with itch.io links, player quotes
- Event photos shown as pixel art that turns to full colour on hover
- Ticket-style events with countdowns, credits roll in the footer, pixel page transitions, optional 8-bit sounds

### Earlier v1 features

- Homepage: hero, Coming Up (with countdowns), short About, program cards, Get Involved form, footer
- About page
- Program pages from one shared template: Game Jam Albania, GameON: From Players to Creators, Community that Matters by One
- GameON application form (demo, saves nothing)
- Light and dark mode, pixel qilim pattern, XP scroll bar, animated Discord button, Konami code easter egg

Pages are switched with the URL hash: `#home`, `#about`, `#game-jam`, `#gameon`, `#community`, `#apply-gameon`.

## Brand

| Role | Color |
| --- | --- |
| Cobalt (brand) | `#124BD8` |
| Cyan (motion, links on dark) | `#00DDEB` |
| Lime (power-up, main buttons) | `#A5F500` |
| Navy (text, dark base) | `#111A3A` |

Fonts: Unbounded (headings), Space Grotesk (text), Silkscreen (small pixel badges).

## To do before launch

- Add real links for Discord, Instagram, LinkedIn, and AGC email (`LINKS` at the top of the script)
- Albanian version, switched on after the team reviews the text
- Backend for the Get Involved form and program applications (planned in Lovable with a database)
