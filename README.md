# A One-Button Logger for Position-Tagged RF Sweeps

![status](https://img.shields.io/badge/status-active%20research-brightgreen)
![topic](https://img.shields.io/badge/topic-RF%20%2F%20instrumentation-blue)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

**Press one button, get a vector-network-analyzer sweep tagged with exactly where it was taken.** This ties a NanoVNA / LiteVNA to a GNSS receiver so scattered RF measurements become position-stamped data you can actually analyze.

<p align="center">
  <img src="assets/vna_sweep.png" width="80%" alt="A logged VNA sweep, S11 and S21 versus frequency">
</p>

One logged sweep above: reflection (S11) and isolation (S21) across the band, taken as the median of 142 repeat captures so the noise floor is visible rather than guessed at.

## The need

A VNA gives you a sweep. It does not tell you where you were standing, how steady the capture was, or how to line up a dozen runs afterward. Doing that by hand is slow and error-prone. This logger makes the capture one button, records the position with it, and stores repeat sweeps so a median and spread fall out automatically.

## The toolkit

A NanoVNA-H / LiteVNA for the sweep, a u-blox GNSS receiver for position, and a small Python capture tool that fires the sweep, reads the fix, repeats N times, and writes one tidy record. Hardware and the capture workflow are laid out in the notebook.

## Read the full notebook

`index.html` is the complete write-up: the need, the toolkit, the one-button capture flow, the file format, and the sweep data behind the figure.

Live once Pages is on: **https://eodymy.github.io/RF-Logger/**

## Status

Active, hands-on work in progress. Working files stay in a private repository; this is the clean write-up.

---

*By Eodymy / [Korent](https://github.com/Eodymy). Work in progress, feedback welcome.*
