### Project Overview

- Pair programming session on GTM content marketing tool
- Focus on podcast content automation and LinkedIn distribution
- Target: AI industry initially, expandable to other verticals

### Core Product Features

- RSS feed ingestion for YouTube/podcast content from vertical-specific shows
- Entity extraction from episodes:
  - Books mentioned
  - People mentioned
  - Companies mentioned
  - Events mentioned
- Automated blog post generation about episodes
  - Entity map displayed at bottom
- Distribution to LinkedIn and Substack
- Tagging system for audiences with LLM-generated opinions/analysis

### Technical Architecture

- Database storage for entities and relationships
- UI for RSS feed management
  - Paste Apple Podcasts, YouTube, Spotify links
  - Select/deselect episodes for processing
- Railway server listening for new episodes
- Entity verification system to avoid tagging wrong people
- Future: Full industry visualization tool

### Distribution Strategy

- LinkedIn automation via Post Bridge ($30 subscription + $5 API)
- Alternative: Browser automation with Puppeteer/computer use
- Substack integration for newsletter content
- Goal: Generate engagement from tagged entities to boost algorithm visibility
- Infographic generation for social media timeline presence

### Next Steps

- Saturday session after yikes noon class
- Start with podcast ingestion and entity extraction
- Build accuracy evals before social automation
- Use Modal credits for transcription (Whisper)
- TypeScript/Python stack with SQLite initially
- Deploy on Hetzner servers with Coolify if needed

### MVP PRD Recommendations

- First user: podcast hosts or content marketers in the AI industry
- Primary pain: distribution after podcast publication, especially turning episodes into LinkedIn/Substack/blog content
- MVP input: podcast RSS feed URL, with support for selecting one episode at a time from a feed
- Transcription: include as a backend fallback when no transcript exists, using Whisper/Modal if needed
- Core artifact: entity database/map plus generated content drafts
- First output to prioritize: entity extraction plus LinkedIn draft generation
- Blog post should include episode summary, key entities, short context/analysis, and an entity map/list at the bottom
- MVP-critical entities: people, companies, books, events, industry news, and regulation
- Entity fields should include name, type, mention context, source episode, confidence score, candidate URL/LinkedIn profile, verification status, and short LLM-generated description
- Human review should be required before tagging or publishing, prioritizing high precision over recall for people and organizations
- LinkedIn MVP should generate drafts first rather than auto-posting
- Tagged-person engagement loop is central to the thesis but should be validated manually before automation
- First LinkedIn templates: entity-mentioned post, episode announcement, book/tool/company highlight, and "why this matters" industry analysis post
- Ideal MVP flow: paste feed URL → list episodes → select episode → fetch audio/transcript → extract entities → review/verify entities → generate LinkedIn draft and optional blog draft → copy/export/publish manually
- Editable before publishing: entity names/types, LinkedIn tags, post copy, blog copy, and episode metadata
- Approval states: Draft → Reviewed → Exported/Published
- Two-week success criteria: process 5–10 AI podcast episodes end-to-end, extract useful entities, produce usable LinkedIn drafts, require minimal cleanup, and get some engagement from tagged-entity posts
- Out of scope for MVP: full auto-posting, full industry visualizer, multi-platform scheduling, infographic generation, large-scale feed monitoring, and complex CRM/intelligence tooling
