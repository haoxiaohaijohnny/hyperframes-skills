---
name: caption-template-anatomy
description: "Standard caption template anatomy — wires four hooks (FLOW_IN, FLOW_OUT, CLIMAX_IN, CLIMAX_OUT) onto a paused GSAP timeline. Every standard caption template references this structural scaffold."
metadata:
  tags: [gsap, captions, animation, templates, standard-mode]
  mode: standard
  parent: embedded-captions
---

# Caption Template — Anatomy

This skill defines the **structural scaffold** for standard caption templates in HyperFrames' embedded-captions system.

## Purpose

Anatomy wires four hooks onto one paused GSAP timeline:

| Hook | Purpose |
|------|---------|
| `FLOW_IN` | Per-word entrance from the transcript (word-by-word reveal) |
| `FLOW_OUT` | Clean exit of the flow group |
| `CLIMAX_IN` | Hero headline entrance — the beat moment |
| `CLIMAX_OUT` | Headline exit |

## Key Rules

- **Every recipe is seek-safe** — placed at absolute time on a paused GSAP timeline
- **Multi-stage looks** use `gsap.keyframes:{}` (still seek-safe), never CSS keyframes
- **Restraint**: FLOW stays clean (reveal + active-word accent only). The big mood move happens **only at CLIMAX**, then clears
- **Climax dwell >= 1s** after the entrance finishes

## Full Reference

Read `_anatomy.md` in the parent directory for the complete recipe catalog.

## Source

Part of the `embedded-captions` skill — standard mode templates.
