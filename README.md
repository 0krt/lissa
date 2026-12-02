# lissa

A parametric figure generator in a single dependency-free HTML file. Two
oscillators drive the X and Y of a point; their ratio, phase, waveforms and
modulation decide the figure, and the same waves can be heard as audio.

Open `index.html` in a browser, or use the GitHub Pages site deployed from
`main` by `.github/workflows/jekyll-gh-pages.yml`. There is no build step.

## Panel

The controls are split into five tabs.

- **Shape** — geometry (lateral, con-current, counter-current, rose, torus
  knot, raw waves), per-axis amplitude and frequency, damping and ratio
  presets.
- **Sound** — waveforms, synthesis (FM/AM, sub oscillator),
  audio output and input source. The waveform display heads the tab and stays
  under the tab bar while the rest scrolls; its ☆ pins it above the figure, and the figure shrinks to sit below it.
- **Look** — view, colour, stroke, symmetry, trail, 3D lift, construction view
  and column view.
- **Motion** — LFOs and evolve.
- **Setup** — note input (manual or MIDI), MIDI input and CC mapping, wave out,
  video recording, patch files, wavetable export and image export.

`/` opens a search over every control. Parameters can be locked (🔒) so
randomizing leaves them alone, and pinned (☆) for quick access.

Typing `intro` in the search starts a guided introduction that unlocks the app
one synthesis stage at a time; progress is kept per browser.

## Interface colour

Click the **lissa** title to cycle the interface highlight: Teal (the
default), Tangerine and Orchid. The ☀ / ☾ button beside the search switches
dark and light. A figure still drawn in the old highlight or on the old
background follows; colours you picked yourself stay. Both are kept per
browser.

## Mobile

On a phone or tablet, the first tap asks the browser for full screen, which
hides its toolbars and tabs; the ⛶ button brings it back after you leave it.
iPhone Safari has no full-screen API: add lissa to the home screen there
(Share → Add to Home Screen) and it opens without the browser around it, as it
does from any home-screen icon (`manifest.webmanifest`).

## Storage

UI state, locks, the readout toggle, the interface colour, dark/light and intro progress are kept in
`localStorage`. Nothing leaves the browser.
