# Galileo's Pendulum

An interactive 2D simulator of Galileo's pendulum experiment, built as a single self-contained HTML file. Two pendulums swing side by side, each with its own drop angle, weight, and string length, driven by the real nonlinear pendulum equation (θ&Prime; = &minus;(g/L)sinθ, plus mass-dependent air-drag damping) rather than a canned animation.

## Features

- **Real physics.** Each pendulum is an independent bob on a string. The equation of motion is solved directly (not the small-angle approximation), so large-amplitude swings genuinely run slower than the textbook formula predicts &mdash; the same real-world deviation Galileo's simple theory misses.
- **Galileo's own setup by default.** Equal string length, very different weight (0.2 kg vs. 1.5 kg), different starting angle (20&deg; vs. 45&deg;). Hit "Drop both" and the two keep time together anyway &mdash; weight and (modest) amplitude don't change the period.
- **Weight affects damping, not period.** Bob size is derived from mass at a fixed density; air-drag damping scales inversely with bob radius, so the lighter bob's swings visibly shrink faster while the beat itself stays the same &mdash; mirroring Galileo's lead-vs-cork comparison.
- **Live-measured period.** Each pendulum's period is measured directly from its own zero-crossings every cycle, shown alongside the small-angle theoretical value (T = 2π√(L/g)) for comparison.
- **Mouse, trackpad, and touch.** Drag either bob to set its angle by hand (clamped to ±65°) and let go.
- **Shared gravity control** with quick-jump ticks for Moon / Earth / Jupiter, plus independent weight and string-length sliders per pendulum.

## Usage

Open `index.html` in any modern browser. No build step, no dependencies.

## License

MIT
