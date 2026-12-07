# Design playbook

How to make an app or site that looks designed rather than generated. This combines two sources:
the **Vibe Coded Websites Report** (what to avoid, in `docs/vibe-coded-websites-report.md`) and
the strongest resources in Codex's **Design tooling**, **Interaction & UI** and **Motion &
animation** tabs (what to build with). Use it on every project, and check the finished page against
the checklist at the bottom.

## 1. The standard (from the report)

Consistency is what makes a site feel premium. Before writing any UI:

- **Spacing:** one 4px or 8px scale for every margin, padding and gap.
- **Type:** one heading font and one body font, with a fixed ramp of sizes and line heights.
- **Colour:** a small palette. No purple gradients, neon or glows unless the brand really is purple.
- **Components:** one radius, one elevation style (a border *or* one shadow) and one button style,
  shared by every component.
- **Motion:** only in response to the person. Hover changes colour or border, never lift, tilt or
  bounce. Nothing moves under `prefers-reduced-motion`.
- **Behaviour:** every control works, every wait has a loading state, and nothing unbuilt is shown
  as a dead control.
- **Copy:** one specific promise, no generic taglines, correct footer, no fake testimonials, no
  social icons that go nowhere.
- **Technical:** a title, meta description, OG image and favicon. The 375px layout is finished
  before desktop polish.
- **Never:** sparkles, emoji as icons or bullets, huge icons beside small text, or translucent
  blurred headers.

## 2. Rules worth adding (Vercel Web Interface Guidelines)

From `vercel-labs/agent-skills` → `web-design-guidelines`. These are the rules the report
doesn't cover, and the ones generated UI fails most:

- `:focus-visible` rings on everything interactive, and never `outline: none` without a replacement.
- `<button>` for actions and `<a>` for navigation. No clickable `div`s.
- Animate only `transform` and `opacity`, never `transition: all`, and keep animations interruptible.
- Typography: `…` not `...`, curly quotes, loading text ends in `…`, `tabular-nums` for numbers
  that line up, `text-wrap: balance` on headings.
- Long content: `min-width: 0` on flex children, and line-clamp or break-words on every text box.
  Design the empty state.
- Images get `width` and `height` (no layout shift). Below the fold gets `loading="lazy"`.
- URL reflects state (filters, tabs, open panels), so every view can be linked.
- Destructive actions get an undo window or a confirmation, never an instant delete.
- Phones: `touch-action: manipulation`, safe-area insets on full-bleed layouts, and a tap or
  keyboard alternative for every swipe.
- Dark mode: `color-scheme` set, `theme-color` matching the background, and explicit colours on
  native `<select>`.
- Copy: active voice, specific button labels ("Save API key", not "Continue"), and error messages
  that say how to fix it.

## 3. Building blocks from the Design tabs

Use these to make a project distinct while keeping it consistent. Licences are as recorded in
the archive. Check them before copying code.

**Give the project its own system first**
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT): 134
  `DESIGN.md` files extracted from real products (Linear, Stripe, Raycast, Vercel, Nintendo
  2001, Dell 1996…). Read two or three that suit the project, then write the project's own
  `DESIGN.md` (tokens, type ramp, components, rules) before building. Use them to study how a
  system is put together, not to clone a brand.
- [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract),
  [dembrandt/dembrandt](https://github.com/dembrandt/dembrandt) (MIT): pull a reference site's
  tokens in one command, for studying how a site you admire is put together.

**Colour**
- [adobe/leonardo](https://github.com/adobe/leonardo) (Apache-2.0): you choose a contrast ratio
  and it produces the colour, so light and dark themes pass contrast by construction.
- [meodai/poline](https://github.com/meodai/poline) (MIT): palettes drawn as lines through
  colour space, which give a small, related palette that isn't a stock Tailwind set.
- [carpdiem/ember](https://github.com/carpdiem/ember) (MIT): palettes that stay legible under
  night-shift displays. Use it for dark themes.

**Type**
- [ubuwaits/beautiful-web-type](https://github.com/ubuwaits/beautiful-web-type) (MIT):
  curated open-licence typefaces with specimens (Alegreya, Archivo, Literata, Recursive, Commit
  Mono, Playfair and more). Pick the pair here instead of defaulting to Inter, Poppins or
  Montserrat, the fonts the report flags.
- [opentypejs/opentype.js](https://github.com/opentypejs/opentype.js) (MIT),
  [bradley/Blotter](https://github.com/bradley/Blotter): glyph outlines and text effects, for
  one signature type moment (a title or a score), never body text.

**Icons**
- [lucide-icons/lucide](https://github.com/lucide-icons/lucide) (ISC): one strict 24px stroke
  set. A single consistent icon family replaces emoji-as-icons.

**Interaction that feels physical (used sparingly)**
- [pmndrs/use-gesture](https://github.com/pmndrs/use-gesture) (MIT): drag, swipe and pinch
  with momentum, for cards, sheets and decks (REX, Baby Name and Reign style swipes).
- [tldraw/tldraw](https://github.com/tldraw/tldraw): the reference for how direct manipulation
  should feel (snapping, binding arrows). Its licence needs a key in production, so study it
  rather than ship it.
- [shuding/cobe](https://github.com/shuding/cobe) (MIT): a 5KB draggable globe, for one hero
  moment on a geography project like Globalio.
- [Momciloo/fun-with-clip-path](https://github.com/Momciloo/fun-with-clip-path) (MIT): a small
  HTML and CSS reveal that's easy to study.

**Motion, tied to what the person did**
- [juliangarnier/anime](https://github.com/juliangarnier/anime) (MIT),
  [greensock/GSAP](https://github.com/greensock/GSAP): timelines and staggers for a
  result reveal or a level-complete moment. One designed moment per screen, not motion on
  everything.
- [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) (MIT),
  [barbajs/barba](https://github.com/barbajs/barba) (MIT): smooth scroll and page transitions.
  Only on story or marketing pages, never on tools people use daily.
- [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft) (MIT): a skill for
  immersive scroll sites that holds contrast and phone layout to a standard. Use it for a launch
  page, not an app.

**Review tools**
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) →
  `web-design-guidelines`: the rule set in section 2, as a reviewer.
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (MIT): an anti-generic skill
  for company websites, with real photographs, one system and a browser check gate. **Where it
  disagrees with this playbook, this playbook wins.** Its hover rule lifts cards 2px and it puts
  shader scenes on tech pages; the report rules out lift, and our apps use motion only in
  response to the person.
- [vorpus/performativeUI](https://github.com/vorpus/performativeUI) (MIT): a satirical kit of
  every startup design trope. It's a list of what not to ship (and the spirit of Friendspace).

**What to leave alone**
- [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits): ready-made flashy
  components. Fine for studying one effect; dropping several in is exactly the vibe-coded look.
- Lottie animations that don't match the brand (`airbnb/lottie-web`), which the report flags by
  name.

## 4. Making it unique, not just clean

Clean and consistent stops a project looking generated. It doesn't make it memorable. Do one
thing per project that only that project would do, drawn from its subject:

- Globalio: flags and maps as the material itself (cobe globe, map scans, flag colours as the palette).
- Reign: vellum, heraldry and one serif with real old-style figures.
- Sled and Friendspace: the notebook paper and the deliberately hostile UI.

Pick the signature, write it into the project's `DESIGN.md`, and keep everything around it quiet.

## 5. Pre-ship checklist

From the report: five or more checked means it looks vibe coded.

- [ ] Purple gradient, neon or glow · sparkles · emoji as icons or in headings
- [ ] Hover lift, tilt or bounce · animation not tied to a user action
- [ ] More than one radius, shadow style or button style
- [ ] Spacing off the 4/8px scale · more than one font pair · containers of different widths
- [ ] Any control that does nothing · async with no loading state · social icon to nowhere
- [ ] Generic tagline · fake testimonial or user count · wrong footer text · placeholder text left in
- [ ] Missing title, description, OG image or favicon · broken at 375px
- [ ] No visible focus ring · clickable `div`s · `transition: all`
