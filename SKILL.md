---
name: is-legal-mcp-skill
description: Official Iceland (IS) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.1
author: JurisAtlas
license: MIT
---

# Iceland Legal Research & Multi-Tier Case Law Skill (`is-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Iceland (IS)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `Hrd. 12/2024 or Lög nr. 90/2018`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** 8 Héraðsdómstólar (District Courts: Reykjavík, Reykjanes, Vesturland, Vestfirðir, Norðurland vestra, Norðurland eystra, Austurland, Suðurland)
   - **Tier 2 — Court of Appeal (Landsréttur):** Landsréttur (Court of Appeal of Iceland — landsrettur.is)
   - **Tier 3 — Supreme & Constitutional:** Hæstiréttur Íslands (Supreme Court of Iceland — haestirettur.is) & EFTA Court
   - **Primary Tiered Database:** Dómstólar Íslands Unified Portal (domstolar.is — Héraðsdómstólar, Landsréttur & Hæstiréttur) (`https://www.domstolar.is`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
