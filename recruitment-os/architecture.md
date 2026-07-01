# Recruitment OS

**Type:** Recruitment automation operating system (sellable product)
**Role:** Solo architect & builder
**Status:** Built as a productized offering for staffing/recruitment agencies

## Stack

| Layer | Technology |
|---|---|
| Automation engine | n8n |
| Modules | 10 interconnected workflow modules |

## Overview

A complete operating system for recruitment/staffing agencies, built as a modular n8n workflow system rather than a single automation — designed to be sold or licensed as a product to agencies rather than delivered as one-off client work.

## Architecture & Key Decisions

- **Modular design:** Built as 10 discrete modules rather than one monolithic workflow — allows individual modules (e.g., candidate sourcing, client communication, follow-up scheduling) to be sold, customized, or swapped independently per client need.
- **Positioning as a product, not a service:** Structured so it can be pitched as a repeatable system with a defined scope, rather than custom development — supports productized pricing instead of hourly billing.

## Module Breakdown

> _Expand this section with each of the 10 modules — name, trigger, function, output. Recommended next step before using this as a client-facing case study._

## Outcome / Use

Positioned as a differentiated offering for recruitment agencies — demonstrates systems-level thinking (full operational pipeline) rather than a single automation task, supporting higher-value B2B pricing.

## Module 1: Candidate Sourcing

Trigger: New job requisition added (manual entry or form submission)
Function: Scrapes/pulls candidate profiles from configured sources (job boards, LinkedIn search parameters, referral forms) matching role criteria
Output: Raw candidate list pushed to a staging sheet/database, tagged by requisition ID

## Module 2: Resume Parsing & Structuring

Trigger: New resume/CV received (upload, email attachment, or scraped profile)
Function: Extracts structured data — name, contact, experience, skills, education — using AI parsing (LLM-based extraction) into a normalized schema
Output: Clean, structured candidate record ready for scoring

## Module 3: Candidate Scoring & Ranking

Trigger: New structured candidate record created
Function: AI-based scoring against job requirements (skills match, experience relevance, seniority fit) — outputs a ranked score, not just pass/fail
Output: Candidates ranked and routed into tiers (Strong Fit / Review / Reject)

## Module 4: Automated Candidate Outreach

Trigger: Candidate marked "Strong Fit" or "Review" by scoring module
Function: Sends personalized initial outreach (email/WhatsApp) referencing the specific role, using templated-but-personalized copy generation
Output: Outreach logged, candidate status updated to "Contacted"

## Module 5: Response Handling & Follow-Up Scheduler

Trigger: Time elapsed since outreach with no response (e.g., 3/7-day intervals) — mirrors your existing cold outreach follow-up logic
Function: Automated follow-up sequence, escalating tone/CTA across attempts; stops sequence on reply detection
Output: Response status tracked; non-responders archived after final attempt

## Module 6: Interview Scheduling

Trigger: Candidate confirms interest / replies positively
Function: Sends available slots (calendar integration), handles confirmation, sends reminders before interview time
Output: Interview booked, calendar event created, reminder sequence activated

## Module 7: Client Communication & Shortlist Delivery

Trigger: Candidate passes interview stage / shortlist finalized
Function: Compiles shortlisted candidate profiles into a client-ready summary (formatted document/email) and sends to hiring client
Output: Client receives structured shortlist with scoring rationale, reducing agency's manual reporting work

## Module 8: Feedback Loop & Status Sync

Trigger: Client responds with feedback (select/reject/hold)
Function: Updates candidate status across the system, triggers next action (offer stage, rejection notice, or hold queue)
Output: Central status board stays synced without manual updates across sheets/tools

## Module 9: Candidate Ledger / Pipeline Database

Trigger: Continuous — every module writes/updates here
Function: Acts as the persistent memory layer (Google Sheets or lightweight DB) tracking every candidate's full lifecycle: sourced → contacted → interviewed → placed/rejected
Output: Single source of truth for agency reporting and pipeline visibility

## Module 10: Placement & Reporting Dashboard

Trigger: Candidate marked "Placed"
Function: Logs placement details (role, client, date, fee if applicable), aggregates data for periodic reporting
Output: Auto-generated placement reports — agency's proof of throughput, usable for client retention and case studies