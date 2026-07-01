# YOVA Studio

**Type:** Agency site + automation systems (own venture)
**Role:** Founder, solo builder
**Live:** https://yova-studio.vercel.app
**Status:** Active — client acquisition phase

## Stack

| Layer | Technology |
|---|---|
| Website | Next.js, dark premium UI |
| Automation | n8n, Make.com |
| Lead pipeline | Tally → Airtable → OpenRouter → Router → Gmail |
| Outreach infra | n8n follow-up scheduler (Google Sheets as persistent memory) |

## Overview

YOVA Studio is a web design and AI automation agency built and operated solo, targeting cafés, restaurants, small businesses, and B2B clients (recruitment agencies, real estate, clinics). The brand system is intentionally minimal: `#0D0D0D` background, white/`#F5F2EC` text, no gradients or shadows on client-facing surfaces.

Tagline: *"We build systems that work while you sleep."*

## Architecture & Key Decisions

- **Lead qualification pipeline (Make.com):** Tally form intake → Airtable storage → OpenRouter (LLM) scoring/classification → conditional router → Gmail notification. Built to qualify inbound leads without manual triage.
- **Cold outreach system (n8n):**
  - 7-day automated follow-up scheduler using Google Sheets as a lightweight, inspectable memory layer (no separate DB needed for this scale)
  - AI email generation prompt tuned for plain-text, under 80 words, personalized by business type — optimized against spam filters and low-effort AI-detection
  - Business classifier prompt with normalized label output, feeding personalization logic
- **Lead sourcing:** Google Maps scraper built with crash-resume checkpointing, scaled to 100+ Bengaluru recruitment agency leads without manual restart on failure.

## Outcome / Use

Positioned as YOVA's primary differentiator in outreach — the automation infrastructure itself (not just the website output) is the pitch, since most competing freelancers offer static sites without a backing system.