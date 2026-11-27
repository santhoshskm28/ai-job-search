# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary (your market's job boards - scaffold one with `/add-portal` or copy from `community-portals`):
- **linkedin.com/jobs** - LinkedIn job listings (filter: Bengaluru / Mysuru / Remote India; also covered by `linkedin-search` CLI once installed)
- **naukri.com** - India's largest general tech job board
- **wellfound.com** - Startup & product/AI company roles
- **cutshort.io** - Startup and tech product roles in India
- **instahyre.com** - Curated tech & product engineering roles in India
- **in.indeed.com** - Broad tech & software engineering listings across India
- **hirist.tech** - Dedicated tech engineering job board in India

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for target SaaS, AI, FinTech, EdTech, and travel-tech companies

## Query Categories

Queries are grouped by priority. Search language is **English** (primary working & CV language; Kannada, Tamil, and Hindi are also declared in CLAUDE.md's Languages table, though Indian software engineering job postings are overwhelmingly in English).

Each priority has two kinds of block. **Plain terms** blocks are what the portal CLIs consume: one term per line, one CLI call per term, no `OR`, no `site:` prefix, and no location (the CLI's location flag, or the city in `--query` where that portal's SKILL.md says so, carries it). **WebSearch-only** blocks are Google syntax (`site:`, quotes, `OR`) for the fallback path and are never passed to a CLI.

### Priority 1: Full-Stack & MERN Engineering

These match your strongest and most desired career direction.

#### Plain terms (portal CLIs)

```
Full Stack Developer
MERN Stack Developer
Software Engineer
Next.js Developer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("Full Stack Developer" OR "MERN Stack Developer") (Bengaluru OR Mysore OR Remote) India
site:naukri.com ("Full Stack Developer" OR "MERN") (Bengaluru OR Mysore OR Remote)
site:wellfound.com ("Full Stack" OR "MERN" OR "Next.js") (Bengaluru OR India OR Remote)
site:cutshort.io ("Full Stack Developer" OR "Software Engineer") (Bengaluru OR Remote)
site:instahyre.com ("Full Stack" OR "Software Engineer") (Bengaluru OR Remote)
site:hirist.tech ("MERN" OR "Full Stack" OR "Next.js") (Bengaluru OR Mysore OR Remote)
```

### Priority 2: Frontend & React / TypeScript Engineering

These match your core UI/SPA specialization (React.js, Next.js, TypeScript, Tailwind CSS).

#### Plain terms (portal CLIs)

```
Frontend Developer
React Developer
Next.js TypeScript Developer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("Frontend Developer" OR "React Developer") (React OR Next.js) (Bengaluru OR Mysore OR Remote) India
site:naukri.com ("Frontend Developer" OR "React.js Developer") (Bengaluru OR Mysore OR Remote)
site:wellfound.com ("Frontend Engineer" OR "React") (Bengaluru OR Remote)
site:in.indeed.com ("React Developer" OR "Next.js Developer") (Bengaluru OR Mysore OR Remote)
```

### Priority 3: AI / GenAI Application Engineering

Adjacent high-growth roles matching your GenAI Course Platform, MCP, RAG, LLM APIs, Claude Code, and Cursor experience.

#### Plain terms (portal CLIs)

```
AI Application Developer
GenAI Engineer
AI Systems Developer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("AI Application Developer" OR "GenAI" OR "LLM") ("React" OR "Node.js" OR "Next.js") (Bengaluru OR Remote) India
site:wellfound.com ("AI Engineer" OR "GenAI" OR "LLM") ("Full Stack" OR "TypeScript" OR "Next.js") (Bengaluru OR Remote)
site:cutshort.io ("GenAI" OR "AI Developer" OR "LLM") (Bengaluru OR Remote)
```

### Priority 4: Associate / Java Full Stack & Entry-Level Roles

Wider net for entry-level product engineering and Core Java / SQL full-stack roles.

#### Plain terms (portal CLIs)

```
Associate Software Engineer
Java Full Stack Developer
Junior Software Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("Associate Software Engineer" OR "Junior Software Engineer") (Bengaluru OR Mysore OR Remote) India
site:naukri.com ("Associate Software Engineer" OR "Java Full Stack Developer") (Bengaluru OR Mysore OR Chennai OR Hyderabad)
site:in.indeed.com ("Java Full Stack" OR "Associate Software Engineer") (Bengaluru OR Mysore OR Remote)
```

## Location Filter

When evaluating results, verify the job location matches your mobility and remote preferences:
- **Ideal:** Bengaluru (open to relocating immediately), Mysuru / Mysore, Remote (India)
- **Acceptable:** Chennai, Hyderabad, Pune, or international remote/relocation roles with visa sponsorship (e.g., Dubai / UAE)
- **Borderline:** Other metro tech hubs (evaluate role quality, learning curve, and 6 LPA target)
- **Too far / Deal-breaker:** Mandatory relocation to non-tech locations without a remote option

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
