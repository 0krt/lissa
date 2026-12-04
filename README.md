# lissa

A parametric figure generator in a single dependency-free HTML file. Two
oscillators drive the X and Y of a point; their ratio, phase, waveforms and
modulation decide the figure, and the same waves can be heard as audio.

Open `index.html` in a browser, or use the GitHub Pages site deployed from
`main` by `.github/workflows/jekyll-gh-pages.yml`. There is no build step.

## Panel

The controls are split into five tabs.

- **Shape** — geometry (lateral 2D/3D, currents (con-current or
  counter-current), rose, torus knot, waves/waterfall), per-axis amplitude and
  frequency, damping and ratio presets. The waterfall has flat, isometric and
  circle views (Width and Recede set line length and lean separately; circle
  rings grow outwards or inwards from the newest without crossing), and exports its lines as a wavetable for Ableton Live's
  Wavetable (mono WAV, 1024 samples per frame, one frame per line, up to 256).
  Switching from a 3D mode to a flat one puts the orbit back to its default.
- **Sound** — waveforms, synthesis (FM/AM, sub oscillator),
  audio output and input source. The waveform display heads the tab and stays
  under the tab bar while the rest scrolls; its ☆ pins it above the figure, and the figure shrinks to sit below it.
- **Look** — view, colour (the gradient end has its own hue, saturation and
  lightness), stroke, symmetry, trail, 3D lift, construction view
  and column view.
- **Motion** — LFOs and evolve. Each LFO target can take its own range: the
  LFO then sweeps that range instead of riding on the control's value.
- **Setup** — note input (manual or MIDI), MIDI input and CC mapping, wave out,
  video recording, patch files, wavetable export and image export.

`/` opens a search over every control. Parameters can be locked (🔒) so
randomizing leaves them alone, pinned (☆) for quick access, and mapped to a
MIDI CC with their **CC** button (click it, then move a control).

Typing `intro` in the search starts a guided introduction that unlocks the app
one synthesis stage at a time; progress is kept per browser.

## Interface colour

Click the **lissa** title to cycle the interface highlight: Teal (the
default), Tangerine and Orchid. The ☀ / ☾ button beside the search switches
dark and light; ↺ beside it resets every parameter (click again within 8 s to
undo).

Typing `/vapor` in the search (then Enter, or a pause) switches to a hidden
alternative look: an amber electroluminescent panel with bitmap type, square
outlined panels, solid inverse bars for headings and active switches, and a
fine dot pitch. Typing `/vapor` again turns it off. Six variations:

- `/vapor grid`: the base look.
- `/vapor bit`: 1-bit pixel art. Every pixel is either ink or amber, nothing
  between; the figure is drawn at half resolution and scaled up unsmoothed.
- `/vapor neg`: amber backlight, dark ink.
- `/vapor list`: file-manager screen. Text rows under rules, no boxes;
  sliders as rows of blocks.
- `/vapor dot`: coarse dot-matrix panel with a little bloom.
- `/vapor crt`: a tube: phosphor bloom, red/blue fringing, scanlines, rounded
  vignette, and a flicker and roll bar when motion is allowed.

While the look is on, clicking the title cycles them. A figure still drawn in
the old colours follows; colours you picked yourself stay. Both are kept per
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
