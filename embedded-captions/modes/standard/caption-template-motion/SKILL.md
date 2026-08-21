---
name: caption-template-motion
description: "Named flow + climax entrance/exit recipes (GSAP, seek-safe) and motion numerics (ease palette, exit=75% entry, climax dwell, restraint, mood-to-motion). Every template picks FLOW_IN/OUT and CLIMAX_IN/OUT from this catalog."
metadata:
  tags: [gsap, easing, entrance, exit, timing, restraint, mood-matching, captions]
  mode: standard
  parent: embedded-captions
---

# Caption Template — Motion Language

This skill defines the **motion vocabulary** for standard caption templates in HyperFrames' embedded-captions system.

## Purpose

Motion defines the named animation recipes that templates pick from:

- **FLOW_IN** — per-word entrance (fade-up, pop, whip, glitch, type, blur-in, karaoke)
- **FLOW_OUT** — per-word exit (fade-up-out, horror smear)
- **CLIMAX_IN** — hero headline entrance (deblur, rise, expose, breathe, slam, glitch, etc.)
- **CLIMAX_OUT** — hero headline exit

## Key Numerics

| Parameter | Value |
|-----------|-------|
| Flow word enter | 0.30–0.50s |
| Climax entrance | 0.6–1.6s |
| Exit duration | ~75% of entry |
| Stagger | 50–150ms/word |
| Climax dwell | >= 1s after entrance finishes |

## Mood to Motion

| Mood | Entrances |
|------|-----------|
| premium | deblur, rise, expose, breathe, flip |
| epic | slam, monument, fly, grandrise |
| cyber | glitch, type, scan, boot |
| creator | boxpop, slideup, flip, shimmer |
| ultra | volt, hyper, liquid, prism, shatter, extrude |

## Full Reference

Read `_motion.md` in the parent directory for the complete recipe catalog.

## Source

Part of the `embedded-captions` skill — standard mode templates.
