# TailorKit - Product Requirements Document

## Product Name
TailorKit

## One-Liner
Upload your master resume once. Paste a job posting. Get a targeted resume + custom cover letter + saved version in a gallery. No lies, no hallucinations, no rework.

## Core Differentiator
This isn't "rewrite my resume." It's structured facts → constrained rewrites → versioned outputs.

## Goals
- Generate a targeted resume and cover letter from a single master resume
- Never invent facts; only rephrase/reorder
- Save every output as a version in a gallery with tags + search
- Fast, clean UI that feels like a friendly chatbot + editor

## Non-Goals (V1)
- Full multi-template design engine (keep formatting simple)
- Auto-apply to jobs
- Browser extension
- Deep ATS parsing with 3rd-party vendors

## Users
- Job seekers applying to multiple roles
- Hybrid creative/tech candidates
- Anyone who wants repeatable versions for each application

## Key User Flows

### A) First-time setup
1. Sign in
2. Upload master resume (PDF/DOCX/text)
3. Confirm/edit extracted text (optional in V1)
4. Save as Master Profile

### B) Generate tailored outputs (core loop)
1. Paste job description text
2. Enter company + role title (optional)
3. Choose mode: ATS-safe / Balanced / Bold
4. Generate → edit in split view → export → save version

### C) Gallery
- View all saved versions
- Open any version, export again, duplicate

## MVP Scope

### Must Have (V1)
- Auth (Supabase)
- Upload resume → store master text
- Paste job posting → generate targeted resume + cover letter
- Save version to DB
- Gallery list + open version
- Export PDF (basic, clean)

### Nice (V1.1)
- In-editor revisions + "regenerate this section"
- Keyword scorecard + missing keywords
- Change log (before/after bullet edits)
- DOCX export

### Future (V2)
- Bullet tagging UI + structured resume parsing
- Chrome extension to grab job post text
- Job tracker pipeline

## Design Direction
- Layout: Chat + Editor hybrid
- Tone: "I've got you" not "AI is magic"
- Energy: Confident, quiet, capable
- Feel: Calm, smart, professional, slightly warm

## Core Screens (MVP Only)
1. Welcome / Chat Start
2. Master Resume Setup
3. Job Input + Mode Selection
4. Generation Results (Split View)
5. Gallery (Saved Versions)

See `/design/screens/` for visual designs.
