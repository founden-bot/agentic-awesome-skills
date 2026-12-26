---
name: eb1a-niw-o1a-citation-evidence
description: "Verify independent citations (excluding self and co-author citations), 249-subfield career-stage h-index percentiles, ORCID journal-level peer reviews, and 2026 USCIS AAO decision patterns for EB-1A, O-1A, and EB-2 NIW petitions using primary-source OpenAlex, Crossref, and ORCID data via Frontier's keyless read-only MCP server."
category: legal
risk: safe
source: self
source_type: self
date_added: "2026-12-26"
author: Frontier
tags: [eb1a, eb2-niw, o1a, uscis, immigration, citations, openalex, orcid, peer-review, mcp, open-data]
---

# EB-1A, O-1A & EB-2 NIW Citation and Peer-Review Evidence

This skill guides an AI assistant, immigration attorney, or STEM self-petitioner through reproducible, primary-source-verified citation and judging evidence preparation for US extraordinary-ability and national-interest petitions (EB-1A, O-1A, EB-1B, EB-2 NIW).

## When to Use

- Auditing a researcher's publication record before drafting an EB-1A, O-1A, or EB-2 NIW petition letter
- Separating **independent citations** from self-citations and co-author citations (the primary reason USCIS AAO discounts raw Google Scholar totals)
- Contextualizing citations and h-index against **field- and career-stage percentiles** across 249 OpenAlex subfields (CC BY 4.0 dataset, Zenodo DOI `10.5281/zenodo.25645435`)
- Resolving ORCID peer-review records to individual journal names and selectivity data for the USCIS Judging criterion (8 CFR 204.5(h)(3)(iv) / 214.2(o)(3)(iii)(B)(4))
- Answering a citation-related Request for Evidence (RFE) with exact 2026 USCIS AAO appeal decision patterns

## Keyless MCP Server & HTTP Endpoints

Connect Frontier's read-only remote MCP server (no API key required):

- **MCP endpoint:** `https://frontierresearch.co/api/mcp`
- **Core tools:** `check_researcher`, `check_independent_citations`, `get_uscis_field_benchmark`, `get_uscis_rfe_rebuttal_guide`, `paper_citation_benchmark`
- **Zero-auth percentile HTTP API:** `GET https://frontierresearch.co/api/percentile?h=<h_index>&subfield=<name>&years=<career_years>`
- **Interactive web verifiers:**
  - Independent citations & live preview: `https://frontierresearch.co/check/citations`
  - ORCID journal-level peer-review checker: `https://frontierresearch.co/check/peer-reviews`
  - 249-subfield career-stage h-index percentiles (CC BY 4.0): `https://frontierresearch.co/citation-percentiles-2027`

## Workflow

1. **Resolve the researcher record.** Call `check_researcher` with an ORCID iD (preferred) or full name and confirm the exact author profile before running counts.
2. **Separate independent citations.** Call `check_independent_citations` (passing `filing_date` for RFE responses so post-filing citations are segregated per *Matter of Katigbak*). Report total citations, self-citations, co-author citations, and strictly independent citations.
3. **Benchmark against the field and career stage.** Call `get_uscis_field_benchmark` or `paper_citation_benchmark` to place each paper and the overall h-index into OpenAlex field/year percentiles rather than citing raw totals alone.
4. **Verify peer-review judging records.** Resolve ORCID `/peer-reviews` entries to individual journal titles (avoiding collapsed publisher names like SpringerNature or Elsevier) and attach journal selectivity metrics.
5. **Cross-check against 2026 AAO guidance.** Call `get_uscis_rfe_rebuttal_guide` to verify that every exhibit ties quantitative metrics to qualitative adoption (citing sentences and independent international adopters).

## Guardrails

- Never invent citation counts, journal impact factors, percentiles, or USCIS AAO case citations from memory; always pull from live OpenAlex/Crossref/ORCID tool outputs.
- This skill prepares factual bibliometric evidence and does not constitute legal advice.
