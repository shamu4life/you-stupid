<div align="center">

<img src=".github/social-preview.svg#gh-dark-mode-only"       alt="YOU ARE AN IDIOT — inspired by youareanidiot.cc, on a Cloudflare Worker" width="820">
<img src=".github/social-preview-light.svg#gh-light-mode-only" alt="YOU ARE AN IDIOT — inspired by youareanidiot.cc, on a Cloudflare Worker" width="820">

[![Cloudflare Workers](https://img.shields.io/badge/Deployed_on-Cloudflare_Workers-f38020?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-22c55e.svg)]()
[![Maturity](https://img.shields.io/badge/maturity-deeply_unserious-ff2d2d.svg)]()

</div>

<p align="center"><strong>Inspired by the infamous <a href="https://en.wikipedia.org/wiki/You_Are_an_Idiot">YouAreAnIdiot.org</a> JS trojan, hiding behind five different disguises on a single Cloudflare Worker.</strong></p>

The hostname decides which disguise you get. They all end the same way: a flashing figure, voice clips that loop and stack, and popup windows bouncing around the screen.

| Host | Disguise | What sets it off |
|---|---|---|
| `uwutoowo.com` | "Pootreon", a Patreon-style creator page for Uwos Lab | Join, the locked posts and nearly every other button |
| `plush.uwutoowo.com` | A clone of a youtooz plush product page | Any click outside the photo gallery |
| `casino.uwutoowo.com` | "This Website Has Been Seized", with your real IP, location and ISP on it | Any click, tap or key press |
| `sorryifuckedyour.mom` | MatureMingle, a fake dating site | Everything except the quiz and the chat popup's × |
| `hotsinglesnear.you` | A "hot singles in your area" site | Same as MatureMingle |

Each one has its own link preview. The casino link unfurls as a crypto-casino promo, so people who click it expecting slots get the FBI.

> ⚠️ This is an obnoxious prank toy. Deploy it somewhere you're allowed to, and point it only at people who'll forgive you.

---

## What happens

### `uwutoowo.com`: Pootreon

The page looks like a creator's Patreon before you've joined: banner, member count, locked posts and three tiers (Slab Rat is free, Lab Assistant is $5, Mad Scientist is $69). You can scroll, flip through the carousels, open the membership screen and compare yearly prices. The YouTube, Twitch and X links go to his real profiles. Pick a tier and it goes off. So does clicking a locked post, a tab or the avatar.

There are no form fields anywhere on it, so nobody can type in a real email or card number.

### `plush.uwutoowo.com`: the plush store

First-time visitors get a "spin to win" wheel, then a product page with a 90-second countdown. Photos in the gallery are safe to click. Anything else sets it off. If the countdown runs out first, the button flips to "Sold out" and the flashing figure appears on its own, silently, until the next click brings the sound and popups.

### The `casino.` subdomain — the seizure page

1. **The bait.** A serious-looking federal seizure page (real seals over a dark backdrop) reads back the visitor's actual `IP · city, region, country · ISP` — pulled live from Cloudflare — with a blinking "connection logged & monitored" line. It behaves like a normal page.
2. **The detonation.** *Any* gesture — click **Return to Safety**, tap, or press any key — flips to **YOU ARE AN IDIOT!** and the same chaos engine takes over.

---

## Caveats

A.k.a. things browsers no longer let a prank do — none of these are bugs, they're the modern web:

- **Nothing starts with zero interaction.** Browsers only allow sound after a click, tap or key press, so every page waits for one. The casino page takes any of them, even the Alt in alt-tab; the others wait for a click in the wrong place. Someone who looks and closes the tab gets away.
- **The pop-up blocker caps the swarm.** Chrome/Edge open ~1 popup per click unless the visitor allows pop-ups for the site; Firefox opens several. The code asks for more — the browser decides.
- **Audio lives in the windows you've clicked.** A freshly-spawned pop-up can't autoplay, so each window starts its own voice only once *it* is clicked.
- **The close prompt is generic.** Browsers hardcode the "Leave site?" text and ignore custom messages, so it can't say "Are you an idiot?".

---

## How it works

<details>
<summary><strong>Architecture</strong></summary>

It's a [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) site with a Worker in front of *every* request (`assets.run_worker_first`):

- **Host routing**: the Worker picks a page by hostname, as in the table above. Unknown hosts get Pootreon, and a mistyped path falls back to that host's page. Add `?preview=plush`, `casino`, `milf` or `singles` to any URL to force one while testing.
- **`GET /whoami`** — the Worker reads `CF-Connecting-IP` and `request.cf` (city/region/country/ISP) and returns them as JSON. This is the only dynamic endpoint; it's what makes the seizure page's "we're tracking you" details real.
- **Embed hand-off** — `sorryifuckedyour.mom` and `hotsinglesnear.you` also work as [mbedfx](https://github.com/shamu4life/mbedfx) embed domains: swap `x.com` (or another supported site) for one of them in a post link and Discord unfurls the real post. Put `d.` in front of the host (`d.hotsinglesnear.you/…`) to get the post's media file instead of a card, as on `d.mbedfx.app`. Any path on those hosts with no file in `public/` is offered to the `mbedfx` Worker through a service binding, and only answers it marks `x-mbedfx-guest: served` are used; everything else (the dating page at `/`, `/whoami`, typos) behaves exactly as before.
- **The link-preview rewrite** — for HTML pages, the Worker runs an `HTMLRewriter` pass that turns each page's root-relative `og:`/`twitter:` image and URL meta into absolute ones using the host that was actually requested, so the unfurl works on `*.workers.dev` or any custom domain with nothing hardcoded.
- **Everything else** is served from `public/` via the `ASSETS` binding.

**Wiring the domains.** Every hostname is listed under `[[routes]]` in `wrangler.toml` as a custom domain, and Cloudflare creates the DNS record and certificate on deploy. Add new ones there; a domain attached only in the dashboard can be dropped by the next deploy.

</details>

<details>
<summary><strong>The interesting bits</strong></summary>

- **Random, stacking audio (Web Audio).** Two custom voice clips are decoded separately and silence-trimmed. Each repeat picks one at random (coin flip — so the same clip can play twice in a row). Each click stacks another voice through a limiter, with staggered start times so they build into a cacophony rather than doubling in unison.
- **CSS flash figure.** The "you are an idiot" text and emote images sit inside a `filter:invert()` animation toggling at ~1.5fps via `step-end` keyframes — the same black-and-white strobing effect as the original, no SVG frames needed.
- **Bouncing popups.** Script-opened windows are moved with `window.moveTo` on a random walk (both axes), bouncing off the current screen's bounds (`availLeft`/`availTop`), so it behaves on multi-monitor desktops.
- **It doesn't leak.** Sound, the right-click block and the anti-`Alt+F4` alert wait until after the reveal. On Pootreon the "Leave site?" prompt waits too; the older pages turn it on from the start.

</details>

---

## Run it locally

Requires [Node.js](https://nodejs.org/) (v18+). The only dependency is Wrangler (dev-only).

```bash
npm install
npm run dev        # local Worker at http://localhost:8787
```

## Deploy

```bash
npx wrangler login   # one-time
npm run deploy       # ship it to Cloudflare
```

This repo is wired to Cloudflare's Git integration, so pushes deploy automatically. The Worker name comes from `wrangler.toml` (`you-stupid`).

> **Want strangers to actually see it — and the link to unfurl?** A `*.workers.dev` URL behind **Cloudflare Access** (a login wall) returns a redirect to the Access login for *every* request, including link-preview crawlers (Discord, X, Slack, Facebook) — so the card never renders and the FB Sharing Debugger reports a 403. Remove the Access app under **Zero Trust → Access → Applications** (or **Workers & Pages → you-stupid → Settings → Domains & Routes**), or attach a custom domain, then re-scrape.

---

## Project layout

```
src/index.js              Worker: picks the page for each host, GET /whoami (visitor IP + geo)
wrangler.toml             Cloudflare Workers (static assets) config
public/
  index.html              uwutoowo.com: Pootreon (names, posts and tiers are in its DATA block)
  plush.html              plush.uwutoowo.com: youtooz product-page clone
  seized.html             casino.uwutoowo.com: FBI seizure page
  milf.html               sorryifuckedyour.mom: MatureMingle
  singles.html            hotsinglesnear.you: hot singles
  media/voice1.mp3        custom voice clip 1
  media/voice2.mp3        custom voice clip 2
  images/                 emote.png; pootreon/ (Pootreon art + card); uwo1-5.png + uwo_og.png (clone product + card); FBI_SEAL/DOJ_SEAL/background/og.png (seizure page + casino card)
  favicon.ico             the emote (swapped in on detonation)
.github/
  social-preview.svg      README header cards (dark) ...
  social-preview-light.svg ... and light
```

No bundler, no build step, no `node_modules` folder silently judging you.

---

## License &amp; assets

The original code here is free to use however you want. The **bundled assets are not mine to license**: the FBI/DOJ seals and the "seized" background belong to their respective owners and are included purely for parody. So are the Patreon logo and icons, and the Uwos Lab art and thumbnails on Pootreon. Instrument Sans is under the SIL Open Font License (`public/fonts/instrument-sans-OFL.txt`). This is a joke; treat it like one.

---

## Credits

Built by **Claude** (Anthropic). The original [YouAreAnIdiot.org](https://en.wikipedia.org/wiki/You_Are_an_Idiot) JS trojan is the work of unknown internet history; [youareanidiot.cc](https://youareanidiot.cc) is the official HTML5 port by [Endermanch](https://github.com/Endermanch).
