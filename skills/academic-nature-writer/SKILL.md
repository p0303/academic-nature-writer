---
name: academic-nature-writer
description: Draft, restructure, and polish Chinese or English academic papers, literature reviews, research reports, and manuscript sections (title, abstract, introduction, methods, results, discussion) in rigorous Nature-style continuous academic prose. Use when the user asks to write or refine an academic paper, literature survey, research report, or thesis chapter, especially when they need deep literature synthesis, strict claim-evidence binding, integrated mathematical formulas and three-line tables, or publication-ready LaTeX output.
---

# Academic Nature Writer

## Summary

This skill combines Nature-style claim-evidence manuscript drafting with rigorous academic prose standards for both English and Chinese research writing. It transforms rough notes, experimental results, or outline-style drafts into cohesive, verifiable, publication-ready academic text.

## When to Use

- Drafting or restructuring academic papers, literature reviews, course research reports, or thesis chapters.
- Rewriting bullet-heavy or AI-sounding drafts into continuous, top-journal academic prose.
- Polishing abstracts, introductions, methods, results, or discussion sections while strictly preserving numerical values and conclusion boundaries.
- Preparing LaTeX manuscripts (`ctexart` for Chinese academic reports or standard journal templates for English).

## Core Writing Workflow

1. **Establish the Claim-Evidence Spine**

   - Identify the core scientific question, main claims, and supporting evidence (literature, equations, or empirical data) before drafting.
   - Bind every factual assertion, mechanism claim, or methodological critique to a verified reference or concrete quantitative metric. Avoid empty modifiers such as "groundbreaking", "extremely important", or "significant breakthrough".
   - Preserve exact numerical values, statistical thresholds, and conclusion boundaries from the user's source material. Never extrapolate beyond what the data supports.

2. Structure Literature Reviews by Evolution, Schools, and Bottlenecks**

   - Avoid summarizing papers one by one in a flat list.
   - Organize background and related work along three consecutive arcs: historical and conceptual evolution, horizontal comparison of major research schools or methodological paradigms, and shared bottlenecks that naturally motivate the current study.
   - For comprehensive literature surveys or research reports, ground the synthesis in broad, verifiable peer-reviewed literature (typically 20 or more real citations for a full survey). Verify references via search rather than fabricating citations.

3. Write Continuous Academic Prose (De-bulleting)**

   - Eliminate bulleted lists and non-structural inline bolding inside body paragraphs. Bullet lists make academic writing read like slide decks and hide weak logical transitions.
   - Build each paragraph around a clear topic sentence, mechanistic explanation, evidence or citation support, and a smooth transition to the next paragraph.
   - Maintain a cautious, objective tone. Explicitly distinguish statistical correlation from physical or causal mechanisms, and candidly state methodological assumptions, sample limitations, and applicability boundaries.

4. Integrate Equations and Three-Line Tables into the Narrative**

   - Embed formal mathematical definitions (using LaTeX math) directly into the methodological derivation rather than dumping formulas without context.
   - Present key empirical results in compact academic three-line tables (`booktabs`: `\toprule`, `\midrule`, `\bottomrule`).
   - Follow every table and equation with prose that interprets the physical or scientific meaning of the key numbers rather than merely repeating table cells.

5. Format for Output (Markdown or LaTeX)**

   - Default to clean Markdown with numbered section headings and standard academic citations (such as GB/T 7714 for Chinese or Nature/author-year style for English) unless the user requests a specific format.
   - When the user requests Chinese LaTeX output for course reports or theses, use `ctexart` compiled with XeLaTeX, setting `zihao=-4` (小四号宋体) and `\setstretch{1.5}` (1.5x line spacing) with `booktabs`, `amsmath`, and `hyperref` loaded last in the preamble.

## Gotchas

- **Fabricated Citations**: Never invent DOIs, authors, or publication years. Always verify references or flag placeholders clearly if a citation cannot be confirmed.
- **Over-claiming Causality**: When discussing correlation matrices, feature selection, or observational statistics, explicitly guard against conflating statistical significance with physical causality.
- **Residual Outline Formatting**: Before finalizing, scan the body text to ensure no stray bullet points, numbered checklists, or bolded lead-ins remain in prose sections.
