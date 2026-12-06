# Jacob Muir's personal site

Plain HTML, CSS and JS served by GitHub Pages from `main` (https://jtmuir06-cpu.github.io). No build step and no framework. Keep it that way unless Jacob asks.

## Layout
- `index.html`: the whole home page, with its CSS in one `<style>` block at the top
- `404.html`: the not-found page, styled to match
- `drone-sim/`: the ENGR 321 drone simulator (a single large file; don't reformat it)
- `fonts/`: self-hosted Inter with its OFL license. Don't add remote font or script links.
- `images/`, `headshot.jpg`, `Jacob_Muir_Resume.pdf`

## Hard rules
- Work on a branch and open a PR. Never commit straight to `main`, because `main` is the live site.
- The public résumé PDF must never show Jacob's phone number.
- Don't add third-party scripts, trackers or analytics without asking. If analytics is ever added, add a privacy note.
- Proof before done: open the page (browser-qa or a screenshot) at desktop and mobile widths, in light and dark mode, before saying a change works.

## Design rules
- Use the existing CSS variables (`--bg`, `--surface`, `--text`, `--muted`, `--line`, `--accent`, `--accent-soft`) and add any new color to both the light and dark sets. No one-off hex values in components.
- Text must meet WCAG AA contrast (4.5:1 body, 3:1 large text) in both themes.
- Nested rounded corners: inner radius = outer radius minus the padding between them.
- Dark mode shows depth with lighter surfaces, not shadows.
- Full-height sections use `100dvh`, not `100vh` (which breaks in Safari).
- New palettes or gradients: define them in OKLCH, and write gradients as `linear-gradient(90deg in oklch, ...)` so they don't turn grey in the middle.
- Icons: match the stroke weight to the text next to them.
- Product shots on white: `mix-blend-mode: multiply` so the white disappears.

## UX rules
- Keep UI animations under 300ms, ease in and out (never linear), and respect `prefers-reduced-motion`.
- The page should respond within 400ms (the Doherty threshold). Keep images compressed and sized.
- Bigger, closer targets are faster to hit (Fitts's law): tap targets at least 44px.
- Fewer choices mean faster decisions (Hick's law): keep the nav short.
- Chunk information into groups of about 7 or fewer (Miller's law).
- Work like the sites people already know (Jakob's law): standard nav, a visible contact link.
- Keep accessibility intact: skip link, visible focus outlines, `lang`, descriptive alt text, a logical heading order, and everything usable with the keyboard alone.
