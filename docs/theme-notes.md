# Theme notes

For whoever maintains this code. Things that are not obvious from reading
it, and traps that have cost time more than once.

Git history carries the reasoning behind individual changes — the commit
messages are written to be read. This file is only for what git can't
tell you.

---

## Themes on the store

Store: `aarm13-i0.myshopify.com`

| Theme | ID | Role |
|---|---|---|
| **Abimra live** | `206202339671` | **live** |
| Tees 3D staging | `205932822871` | where work happens — push here |
| Tees v1 backup | `205932790103` | frozen snapshot of v1 — never push here |
| Tees staging | `204664865111` | the v1 design system, known good |
| Tees dev | `204608307543` | the old live theme, superseded |

**Push to `205932822871`.** Live is a separate id on purpose: every push
this project has made went to the staging one, and leaving that habit
pointed at production is how a half-finished file ends up on the shop.

**Deploying** is a deliberate push to the live id, and the CLI will not
do it without the flag — which is the point:

```bash
# 1. pull live into a scratch dir and diff it, in case the live theme
#    editor has changes the repo does not know about
# 2. then, only if the repo is strictly newer:
shopify theme push --store aarm13-i0.myshopify.com --theme 206202339671 --allow-live --force
# 3. re-pull both themes and diff against the repo - all three identical
```

Both themes are kept in step so the theme editor can be used on staging
while live serves the same thing. Edit on staging, deploy, re-verify.

Rollback ladder, cheapest first: `git checkout` one file → `git checkout
v1-pre-3d` → publish **Tees v1 backup** in the admin (one click, no code).

### Duplicating drops app blocks, and that is sometimes the point

`shopify theme duplicate` does not carry app blocks or embeds across —
they are registered per theme. When Abimra live was made from Tees 3D it
came back missing Customify and SB Product Options, which looked like
data loss and was not: both apps are uninstalled, and what the copy
dropped were dead references. Tees 3D had been printing
`<!-- Failed to render app block ... does not exist -->` into every page
because of them.

Two things follow. **After duplicating, check the app embeds** on the new
theme before publishing — a live app really would be lost this way. And
**a dead app block cannot be removed by pushing**: Shopify strips app
blocks it cannot resolve on the way in, so sending a file that still
contains one changes nothing. Stop sending it instead.

```bash
shopify theme push --store aarm13-i0.myshopify.com --theme <id> --only <path>
shopify theme list --store aarm13-i0.myshopify.com
```

---

## Two push traps

**A full push can strip the app embeds.** `shopify theme push` with no
`--only` sends `config/settings_data.json`, which holds the app embed
blocks — today only `sb-product-designer`. Prefer `--only`, and if you do
push everything, load a product page afterwards and check `pd-boot.js` is
still there.

**`--path` on a pull is unreliable.** `shopify theme pull --path <dir>`
stopped after `assets/` and reported success, twice. Running the pull
from inside the target directory fetched all 405 files. Don't trust a
pull you haven't counted.

**Push a section before the config that uses it.** Shopify parses a
template or section group *before* it knows about a new setting or block
type, so pushing both in one command fails — with a message as unhelpful
as "pushed with errors". Push the section first, then the config. This
bit us on the closing band's alignment setting and again on the footer's
legal blocks.

---

## Previewing

`?preview_theme_id=<id>` sets a cookie that persists for the browsing
session — you only need it on the first URL. The black bar at the bottom
of the screen names the theme you are previewing; no bar means live.

`?view=<suffix>` renders an alternate template without assigning it to
anything: `/products/x?view=studio`. Useful for testing a template before
any product uses it.

Do not judge scroll behaviour in the theme editor. It re-renders sections
constantly and has its own scroll container.

---

## Custom code, and why it exists

| File | Does |
|---|---|
| `assets/abmira.css` | The whole design system. Namespaced `ab-`. |
| `assets/abmira.js` | Reveal-on-scroll, hero headline mask, review deck, mobile drawer, size-chart dialog, carousel swipe/count. |
| `assets/pt-product-options.js` | No-preselect variant flow, deselect, colour-filtered gallery, Customify bridge. |
| `assets/pt-gallery-carousel.js` | Dot indicators for the dots carousel only. |
| `assets/abimra-story.*` | The brand story. **Supplied, byte-identical, do not edit.** |
| `assets/abmira-story-extras.js` | Collapse-on-completion and Watch again, layered on the story without touching it. |
| `assets/abmira-cart.css` | The cart page. Namespaced `ab-cart-`. |
| `assets/abmira-cart.js` | Cart preview dialog, undo toast, phone checkout bar, ticket. |
| `assets/abmira-search.js` | Opens and closes the header search panel. Nothing else. |
| `assets/abmira-about.css` | The About page. Namespaced `ab-about-`. |
| `assets/abmira-about.js` | Two-ink slide and the process rail. Reveals are the theme's. |
| `assets/abmira-lightbox.js` | The gallery lightbox: one image, arrows, counter. Gated by `pt_lightbox` per template, with Dawn's Image zoom set to none alongside. |

### Dawn files that were modified

`product-info.js`, `global.js`, `media-gallery.js`, `main-product.liquid`,
`product-media-gallery.liquid`, `buy-buttons.liquid`,
`product-variant-picker.liquid`, `product-variant-options.liquid`,
`related-products.liquid`, `theme.liquid`. Each change is marked with an
`[abmira]` or `[custom]` comment. Search for those before upgrading Dawn.

---

## Patterns worth knowing before you change anything

**Dawn states colours directly; inheriting from a parent loses.** Dawn
sets `color` on `h1`–`h5` and on `a`, so a component that only sets a
colour on its container gets overridden. This has caused invisible
footer headings, ink-on-red button labels and grey product titles. If
text is the wrong colour, look for a Dawn rule naming the element.

**`--font-heading-family` is reset after `abmira.css` loads.** The
`:root` block in `theme.liquid` has to come last for the colour scheme
overrides, which means any heading that doesn't state
`font-family: var(--ab-f)` falls back to Dawn's font — and Dawn's font
has no variable axes, so `font-variation-settings` silently does nothing.

**Sticky needs the right parent.** A sticky element can only travel
inside its own parent's box. The header sticks from
`.shopify-section-group-header-group`, not from `.ab-nav`, for exactly
this reason.

**`--ab-nav-h` is 76px, not 75.** The brand story's offset setting moves
in steps of two and the header is 75px of content plus a 1px rule. The
header gives up a pixel so the two line up; a mismatch shows a sliver of
the wrong colour under the header on the story's red chapters.

**Deferred scripts run while `readyState` is `"interactive"`.** The usual
`if (readyState === 'loading')` guard therefore falls through to running
immediately, which is *before* other deferred scripts. If order matters,
wait for `DOMContentLoaded`.

**The print texture is painted by the band, not by a child.** The closing
bands carry their dots on `.ab-band.ab-closer`, deliberately two classes:
`.ab-band` sets `background` as a *shorthand*, which resets
`background-image` to `none`, and a single-class rule cannot reliably beat
it. `background-color` and `background-image` are also set separately for
the same reason. An earlier version put the texture on a
`.ab-closer-dots` child and it never appeared, with nothing in the
cascade explaining why — that div is still in the markup, now empty. One
token, `--ab-dots`, drives both the bands and the mobile menu; the menu's
own hardcoded copy is pointed at it from `abmira.css` rather than edited
in the supplied file.

**`drop-shadow`, not `box-shadow`.** The contact shadow follows the
image's alpha channel, which is the whole point on a cut-out. It is built
in `snippets/abmira-shadow.liquid` and emitted as `--ab-shadow`, so zero
produces the literal keyword `none` and the browser skips compositing.

---

## The cascade

Backdrop and shadow resolve most-specific-first:

```
card block  →  section setting  →  theme setting  →  cycling palette
```

Each level defaults to "use the level above". Section overrides work by
redeclaring the custom property on `#shopify-section-<id>`, which beats
`:root` by specificity — no extra classes, no JavaScript.

A per-card colour needs its **checkbox** switched on to count. A colour
picker has no empty state, so without the toggle an untouched default
would silently beat a section-wide colour.

Collection pages and the catalogue have no blocks, so they can only use
the theme setting.

---

## The brand story

Supplied as a finished package in
`design-guides/scroll-animation-handoff-correct/`. The section, its CSS
and its JS are copied in unchanged and should stay that way.

`abmira-story-extras.js` adds the collapse and replay from outside. It
reaches into two internals, and both would fail safely:

- `sec.__asDestroy()` — documented by the section's own unload handler.
- `sec.__as` — the double-init guard, cleared to allow a replay. If it is
  renamed upstream, Watch again breaks and nothing else does.

It reuses `is-static`, the section's own reduced-motion state, rather
than inventing a collapsed layout.

An earlier version also skipped the animation for the rest of the
browsing session, by answering `matchMedia` `true` for the
reduced-motion query while the section booted. It froze whatever frame
was current instead of the finale and the story never played. It was
removed; don't reach for it again.

`overflow-anchor` is off on the section. Collapsing removes six screens
from the page and browsers correct for that on their own, which fought
the correction in the script.

**The collapse: what it is, and the one defect that is accepted.**
When the runway has been fully scrolled and the page has provably
stopped (scrollend, or a 160ms timer plus a same-position-across-frames
check — iOS stops firing scroll events before a glide truly ends), the
section freezes, `is-static` lands, and the scroll is corrected by
measuring the same edge before and after — never by arithmetic on
heights — then held for ten frames against Safari's own late
adjustment, releasing the instant the visitor touches anything.

Positioning is exact: probed headless at four stop positions, 0px
drift at all of them.

**The collapse runs everywhere, iOS included, and the one-frame iOS
flash is accepted — by the owner, who tried both trade-offs on a real
iPhone.** WebKit presents one frame of the collapse before its
compositor catches up; a flash that survived six distinct fixes. An
iOS-only no-collapse build was shipped and lived for one day: no
flash, but scrolling back up crossed six screens of frozen runway,
and the owner judged the dead scrolling worse than the blink. Don't
quietly reinstate either extreme — this exact choice was made twice.
(*Scroll length on phones*, 6 → 4, in the Brand story settings is
still the free way to shrink both the flash's operation and the
runway.)

The compound operation was the flash risk, and it was Removing ~4000px of document and correcting the scroll is
one compound operation, and iOS presents one frame of it before its
compositor catches up. Every targeted fix was tried and filmed failing:

- keeping the stage `position: sticky` through the collapse — flash
  unchanged (the sticky-height override in abmira.css stays, because it
  also stops the finale nudging up 76px on desktop);
- a GSAP-style "jump to the runway start, then collapse below the
  viewport" path — the jump collided with fresh flicks and threw
  visitors down the page; worse than the flash;
- collapsing in 600px steps — nine corrections, nine momentum
  collisions; much worse;
- deferring the half-past case — left the runway six screens tall;
- `position: fixed` on the header, `translateZ(0)` on the nav,
  dissolving the story's seven `will-change` layers a frame early —
  flash unchanged, all reverted.

A `?nocollapse=1` isolation build proved the collapse is the trigger
and the rest of the page is clean. Do not retry the list above on
iOS; it is complete.

**Step images reserve space with a width, not only a cap.** The base
breakpoint sets `width: 186px` on `.ab-step-img` so the lazy-image box
exists before the file arrives; the 401px+ layouts must set
`width: auto` back, because their image column is a fixed 124px/168px
grid track and a 186px box overflows it into the text. That overlap
shipped once.

**Lazy images must reserve their boxes.** A pending `loading="lazy"`
image measures 0×0 whatever its width/height attributes say. The step
illustrations and category garments reserved nothing and grew the page
by ~394px right below the story, mid-scroll — found because the probes
kept reporting it as "noise". The step image's container now carries
the image's real aspect-ratio inline plus a definite width, and
`.ab-cat-img` has `min-height` equal to its 148px image cap. A full
scroll-through now changes document height by 0px. Keep it that way.

**Never force a synchronous layout here.** A `void document.body.offsetHeight`
immediately after taking ~4800px out of the page made iOS blank and
re-rasterise for a frame.

---

## The cart

Everything a shopper sees is rendered by `sections/main-cart-items.liquid`.
`main-cart-footer.liquid` is a near-empty stub. The design is a two-column
grid with a sticky ticket, and two sibling Shopify sections cannot be made
into one grid without wrapping them from the layout.

**Both sections have to exist.** Dawn's `assets/cart.js` lists
`main-cart-items` and `main-cart-footer` in `getSectionsToRender` and
swaps each one's `.js-contents` on every quantity change. Delete the
footer and the update throws part way through — the cart stops responding
with nothing in the console that points at the cause.

The hooks Dawn's script reaches for, all reproduced in the rewrite:
`#main-cart-items`, `#main-cart-footer`, `.js-contents`, `<cart-items>`,
`.cart-item`, `.cart-item__name`, `.cart-item__error-text`,
`#cart-live-region-text`, `#shopping-cart-line-item-status`, `#cart-errors`,
`<quantity-input>`, `<cart-remove-button>`, `CartNote`. Restyled, not
replaced — Dawn still does all the talking to the Cart AJAX API.

### The designer app's line item properties

SB Product Designer appends `?ffuyg/uploads/Click here` to the preview
URL before writing it as a property. Dawn's property renderer treats a
value containing `/uploads/` as an uploaded file and prints a link, which
is where `Preview Personalization Image: Click here` came from. `Jp(e,t)`
in `pd-designer.js` builds it.

The real URL is everything before that marker. We match on the property
**value**, not its name, because the label is configurable inside the app
and keying off it breaks the day someone renames it.

`pd_personalization_id`, `product_id` and `_personalization_id` are
suppressed from the printed list.

Design images are hosted by the app, not Shopify. They can 404, so every
one carries a `data-ab-fallback` to the product photo.

### abmira-cart.js

Delegated from `document`, because Dawn replaces the whole `.js-contents`
subtree and any listener bound inside it is lost. A `MutationObserver` on
that subtree re-runs the per-render setup.

Namespaced `ab-cart-*`. The supplied reference used bare `.item`, `.price`
and `.cart` — all three already mean something in Dawn.

### Untested

Written and pushed, but only the empty state has been seen rendered. The
line item card, the preview dialog, the undo toast and the ticket need a
bag with a personalised item in it.

---

## Search

`sections/abmira-search.liquid` is the results page and is deliberately a
copy of `abmira-collection.liquid`: same grid, same facets, same card.
Someone who searches and someone who browses a collection are doing the
same thing. Dawn's `main-search.liquid` is still in the theme, unused.

`snippets/abmira-search-form.liquid` is the form, rendered three times.

**Only one form may be predictive.** Dawn's `sections/predictive-search.liquid`
hardcodes `id="predictive-search-results"`, and the input points at it
with `aria-owns`. A second live instance puts a duplicate id in the
document and the two inputs fight over it. The header panel is the
predictive one; the menu and the results page use plain `<search-form>`.

**`search-form.js` must load before `predictive-search.js`.** The latter
opens with `class PredictiveSearch extends SearchForm`, which throws on
parse if the base class is not defined. Both are deferred, which
preserves document order.

**`options[prefix]=last` is not optional.** Without that hidden input
Shopify matches whole words only, so "hood" finds nothing and the live
panel looks broken.

Dawn's `component-predictive-search.css` is overridden in `abmira.css`,
the same arrangement the facets use. It owns the open/closed display
switch (`predictive-search[open] .predictive-search`), the loading states
and the keyboard-selected row; ours owns everything visible. It is loaded
by `layout/theme.liquid`, not by the header — under the same
`predictive_search_enabled` condition, and asynchronously. The header
loaded a second, render-blocking copy for a while; don't add it back.

**The story's finale buttons need `.as__end` in the selector.**
`assets/abimra-story.css` is loaded by its section, which is to say after
`abmira.css`. A bare `.as__ctas` rule ties on specificity and loses on
order. Verified from the served page: the story's stylesheet is the last
of nine.

### Shopify pads empty searches

A word search that matches nothing can still come back with products —
recommendations Shopify substitutes — so `search.results_count` is
non-zero and the theme's empty state never runs. There is no way to tell
them apart from Liquid. The `_ss=r` marker on the product URLs looks like
a discriminator and is not: real matches carry it too. Verified, so don't
build on it. A numeric query (`7777777`) does return nothing, which is
how to test the empty state.

### Known, pre-existing

`snippets/abmira-symbols.liquid` renders its `<symbol>` definitions once
per section that asks for it, so `#ab-tee`, `#ab-hood`, `#ab-regmark`,
`#ab-mark` and `#ab-tick` appear four times in the homepage document.
`<use>` resolves to the first, so nothing is broken, but the ids are
duplicated.

---

## The About page

`sections/abmira-about-*.liquid` (five), `assets/abmira-about.css`,
`assets/abmira-about.js`, `templates/page.about.json`.

It arrived as a finished handoff in `design-guides/abimra-handoff-about/`
with its own `abt-` namespace, tokens, reveal system and breakpoints.
**It was rebuilt on the theme's system rather than installed**, on the
instruction that it should follow the site. The handoff is kept as the
design reference; none of its files are in the theme.

What that decision bought, concretely: the handoff's headings would have
inherited Dawn's `h1–h5 { font-family: var(--font-heading-family) }`,
which `theme.liquid` resets *after* `abmira.css` to Dawn's own font — one
with no width axis. `.abt-d` sets `font-variation-settings: 'wdth' 76`
but not `font-family`, so every giant headline on the page would have
rendered uncompressed. Using `.ab-d1`/`.ab-d2`/`.ab-d3` avoids it,
because those already state the family. See the typography note above.

### Where it differs from the reference

- **The process band is a rounded card inside `.ab-wrap`**, not a
  full-bleed strip. Every other dark band in the theme is.
- **There is no sixth section.** The design's red closing panel is
  `sections/abmira-closer.liquid`, whose default copy was already "What
  will you make?".
- **Labels are sentence case in graphite**, not tracked-out mono. Mono
  survives only on `STEP 01`, where it is carrying a number.
- Reveals are the theme's `.ab-rv`, not a second observer.

### Two things to leave alone

**The process heading is `position: sticky`.** Nothing above it may take
`overflow: hidden | auto | scroll`. The band itself uses `overflow: clip`,
which does not break sticky — don't "fix" it to `hidden`.

**The facts are sized in container query units.** `container-type:
inline-size` on `.ab-about-facts`, `font-size: clamp(26px, 11cqw, 54px)`
on the word. That is what keeps all four the same size and stops the
longest one overflowing its cell. Swapping `cqw` for `vw` reintroduces
the "1fr will not shrink below content" bug the design guide warns about.

### Known and accepted

Each of the five sections emits its own `<link>` to `abmira-about.css`,
so the page carries five identical tags. That is Shopify's own idiom —
a section has to be self-sufficient because a merchant can add one on
its own — and the browser fetches once. The JS is emitted three times
and guards on `window.__abAbout`, so the later copies only refresh.

---

## Product templates

Four: Default, `studio`, `studio-variant-filtering` (studio plus the
colour-filtered gallery switched on - the only difference is
`pt_filter_gallery_by_color: true`), and `sb-product-designer` (studio
plus the order-note block). The customify / plain / sb-product-options /
testing leftovers were deleted once probing showed nothing used them.

Worth knowing: a product's template assignment (`template_suffix`) is
store-level, not per-theme. Delete a template and any product still on
it silently falls back to Default - no error anywhere. That is how the
one product still on customify was found: its gallery went stacked on
staging the moment the file was gone.

---

## The cart's section rendering

`assets/cart.js` rebuilds a fixed list of regions after every change and
has **no null check**: `document.getElementById(id).querySelector(...)`.
Dawn's list includes `#cart-icon-bubble`, its own header counter, which
this theme does not render — so every cart update threw there, inside a
`.then()`, surfacing as nothing at all. The line items updated because
they are first in the list; every region after them silently did not.
That is why the order ticket showed stale totals.

`abmira-cart.js` patches `getSectionsToRender` on the `cart-items`
prototype (reached through `customElements.get`, because cart.js is a
classic script and the class is not on `window`) to **filter out regions
whose element is missing**, then append the ticket:
`{ id: 'ab-cart-side', section: <same section id>, selector: '.js-ticket' }`.
Same section id, so Dawn reuses the HTML it already fetched.

Two things this requires, both easy to break:

- **`#ab-cart-side` and `.js-ticket` must render even when the cart is
  empty**, with only their contents conditional. Dawn calls
  `querySelector(selector).innerHTML` on the fetched section and throws
  on null, which is exactly what emptying the cart would cause if the
  wrapper sat inside the `{% if cart != empty %}`.
- **The header bag counter is ours to update.** Dawn kept its own fresh
  through the region we filter out, so `bagCount()` reads the new count
  off the re-rendered ticket.

---

## The cart notification

Dawn renders `<cart-notification>` from its own `sections/header.liquid`,
which this theme does not use. Without that element on the page,
`product-form.js` falls back to `window.location = cart_url` — so every
add-to-cart was a full navigation and the **Cart type** setting did
nothing at all. It is rendered from `abmira-header.liquid` now, behind
the same `settings.cart_type == 'notification'` condition.

`abmira-cart-notification.js` patches two things on the element:

- `renderContents` rebuilds three regions with no null check, one of
  them `#cart-icon-bubble` — the same trap as `cart.js`. It threw before
  reaching `open()`, so nothing appeared. Missing regions are filtered
  out for the duration of that call only.
- The bag counter is updated by asking `/cart.js`. The add response is
  the **line item**, not the cart, so it carries no `item_count` — don't
  try to read one off it.

**Every notification rule needs to outrank Dawn by specificity.**
`component-cart-notification.css` is loaded by the header section, so it
lands *after* `abmira.css`, and its rules are single-class — a bare
`.cart-notification` here loses every conflict. Two of its defaults did
real damage before this was understood:

- `.cart-notification { position: absolute; z-index: -1 }` — absolute
  adds no height to a wrapper, so a clipping wrapper collapsed to zero
  and hid the panel entirely. It rendered and animated perfectly,
  invisible.
- `.cart-notification-wrapper { position: relative }` — one class, same
  as ours, loaded later, so it won: the wrapper sat in normal flow and
  painted its decoration across the top of **every page in the shop**.

Hence `cart-notification .cart-notification-wrapper`, which is (0,1,1).

**It is a plain toast, and it should stay one.** A version in between
built a printer head — a dark bar that faded in with the panel sliding
out from under it, to match the cart page's order ticket. On screen it
read as a glitch: a black block appearing, then a panel. The owner's
actual request was "a simple toast", and that is what is there now.
Don't re-litigate it without watching the old one move first.

**Leave visibility to Dawn.** It hides the panel by default and shows it
on `.active` with a `0s` transition. That is what stops a
zero-opacity panel from swallowing clicks over the page behind it.

**The panel must use a `transition`, not an `animation`.** Dawn's
`open()` waits for `transitionend` before it moves focus into the
dialog; with an animation that event never fires and keyboard focus
silently breaks. That is also why the reduced-motion rule shortens the
duration to 0.01s rather than removing it.

---

## Gallery colour filtering

Filename first, alt text as fallback — never alt text alone, because alt
text belongs to screen readers and search engines, not to us.

`Colour_rest.png`: everything before the **first underscore** is the
colour. A delimiter rather than a substring search, because "Red" would
otherwise match `faded-red-tee.png`. No underscore means the file makes
no claim, and alt text gets its turn.

Alt text is matched as a **word**, hyphen-wrapped so "black" does not
hit "blackberry" — an exact match would mean `alt="Black"`, which is the
hijacking this exists to avoid.

`data-pt-file` carries the plain filename; the underscore rule lives in
`mediaIsColor()` in `pt-product-options.js`. Don't move it back into
Liquid: an earlier version split on `_` there, so a hyphenated filename
emitted the whole name, which is always truthy, and the alt fallback
could never fire.

---

## Linting

`.theme-check.yml` ignores `design-guides/**`, `test-files/**` and
`docs/**`. Shopify never uploads those — the CLI only sends recognised
theme directories — but theme-check walks every `.liquid` it finds, and
the handoff packages contain sections referencing assets that are
deliberately not in `assets/`.

Baseline is **13 warnings, 0 errors**. If a run reports more, check
whether the new offences are in an ignored folder before chasing them.

---

## Still outstanding

Rewritten 2026-11-28. The three bullets that stood here were written in
September and every one of them had since become false — search now renders
`abmira-product-card`, only one app embed is left (`sb-product-designer`) after
`e215529` removed Customify and SB Product Options, and live was brought level
in `aea52bd` and verified level again on 2026-11-28. Recorded because a stale
list in this file is worse than no list: sessions trust it.

What is actually left:

- **Dawn's CI fails on every push to `origin`.** `.github/workflows/ci.yml`,
  `cla.yml`, `stale.yml` and `.github/dependabot.yaml` came with the fork.
  Nothing here is built or tested, so the failure mail is noise, and dependabot
  has opened two branches on `origin`. Trim `ci.yml` to its theme-check job and
  delete the rest.
- **`initDrawer` (`assets/abmira.js`) is dead code** — markup behind
  `{%- if false -%}`, and the entry selector `[data-abmira-drawer-open]` exists
  nowhere in the repo.
- **Cart and lightbox strings are English literals in JS**, outside
  `locales/` — including the `item`/`items` pluralisation at
  `assets/abmira-cart.js:212`, and the `'item'` fallbacks at `:314` and `:460`.
  A second language would miss all of them.
- **Cart money uses `Intl.NumberFormat`, not the shop's money format.**
  `assets/abmira-cart.js:45` falls back to a hard-coded `'GBP'`, and `:47`
  formats with `document.documentElement.lang`. A merchant who sets a custom
  money format gets cart totals that disagree with Liquid's `| money`.
- **One duration lives in two files.** `assets/abmira-cart.js:97` waits
  `1350`ms; `assets/abmira-cart.css:664` animates for `1.3s`. Change one and
  the toast desynchronises from its own animation.
- **The iOS flash on brand-story collapse is accepted, not fixed.** See the
  collapse section above for why the compound scroll correction is the cause.
- **Shop content placeholders** — company number, registered address, VAT
  number, the four blank social links and the About page's `[bracket]` lines.
  The owner's job, not a code task; `docs/running-your-store.md` covers each.

`shopify theme pull` is also **not deterministic**: two pulls of live minutes
apart returned 387 and 402 files, each missing a different random subset of
stock Dawn assets, with zero content differences. The three-step "pull live and
diff it" procedure above is still right, but check the file count before
trusting a diff, or pull the files you care about with `--only`.
