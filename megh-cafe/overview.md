# MEGH Café

**Type:** Cinematic restaurant / café website
**Role:** Solo designer & developer
**Live:** https://meghcafe.vercel.app
**Status:** Portfolio flagship — primary proof-of-work for client pitches

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 |
| Animation | Framer Motion, GSAP |
| Scroll | Lenis (smooth scroll) |
| Deployment | Vercel |

## Overview

A cinematic, motion-first web experience built to demonstrate what's possible for hospitality/café brands beyond a standard template site. Designed to feel premium and editorial rather than "small business website" — used as the primary reference point when pitching cafés and restaurants.

## Architecture & Key Decisions

- **Motion layering:** GSAP handles scroll-triggered sequencing; Framer Motion handles micro-interactions (hover states, transitions between sections) — split intentionally to keep animation performance isolated and debuggable.
- **Lenis integration:** Chosen over native scroll to get consistent easing across devices, critical for the cinematic feel to hold up on both desktop and mobile.
- **Performance:** Asset loading optimized for high-resolution imagery without sacrificing load time — lazy-loading strategy applied to below-fold sections.

## Outcome / Use

Serves as the core visual proof when approaching café/restaurant clients (e.g., Olive Street Food Cafe pitch) — used to demonstrate design capability beyond what typical small-business web agencies deliver.