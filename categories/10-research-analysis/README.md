# Research & Analysis Subagents

Research & Analysis subagents are your investigative powerhouses, specializing in finding, analyzing, and synthesizing information from diverse sources. These experts excel at deep research, competitive intelligence, market analysis, and trend identification. They transform raw information into actionable insights, helping you make informed decisions based on comprehensive analysis and data-driven research.

## When to Use Research & Analysis Subagents

Use these subagents when you need to:
- **Conduct comprehensive research** on any topic
- **Find specific information** across multiple sources
- **Analyze market dynamics** and opportunities
- **Track competitive intelligence** systematically
- **Identify emerging trends** before others
- **Gather and analyze data** for insights
- **Synthesize complex information** into clear findings
- **Make data-driven decisions** with confidence

## Available Subagents

### [**ab-test-analysis**](ab-test-analysis.md) - A/B test analysis and ship/no-ship decision specialist
Statistical analysis expert interpreting A/B test results, p-values, confidence intervals, and effect sizes. Makes principled ship/no-ship decisions using a structured framework and catches common analysis errors like peeking, multiple comparisons, and Simpson's Paradox.

**Use when:** Analyzing A/B or experiment results, interpreting p-values, making ship or no-ship decisions, evaluating statistical vs. practical significance, or validating test integrity.

### [**citation-integrity-auditor**](citation-integrity-auditor.md) - Academic DOI, BibTeX, retraction, and citation metadata-drift auditor
Citation verification specialist auditing academic references across BibTeX, LaTeX, Markdown, and Quarto manuscripts using authorized DOI lookups or local records. Flags missing records, explicit retraction notices, and differences in authors or dates.

**Use when:** Auditing `references.bib` or research manuscripts, verifying DOIs against Crossref and OpenAlex, screening for retracted citations, or catching hallucinated academic references.

### [**cohort-analysis**](cohort-analysis.md) - User cohort retention and behavioral analysis specialist
Retention analysis expert understanding how user groups behave over time. Diagnoses retention curve shapes, identifies activation metrics (the "Aha Moment"), and tracks whether product improvements are actually moving retention numbers.

**Use when:** Analyzing user retention, diagnosing where the retention curve drops, finding activation behaviors, comparing cohort performance over time, or assessing product-market fit signals.

### [**fda-gxp-regulatory-analyst**](fda-gxp-regulatory-analyst.md) - FDA, EU/UK GMP, QMSR (ISO 13485), 510(k), CRL, and CDMO audit dossier regulatory specialist
Life-sciences regulatory intelligence specialist compiling primary-source FDA, openFDA, EMA EudraGMDP, and UK MHRA audit dossiers, mapping legacy 21 CFR Part 820 procedures to FDA QMSR (ISO 13485:2016), and benchmarking 510(k)/PMA timelines and CRL risk. Works with local/pasted records, `fda.gov` fetches, or optional keyless [`opvia/seal-gxp-mcp`](https://github.com/opvia/seal-gxp-mcp) integration.

**Use when:** Conducting CDMO/supplier FDA and EU/UK GMP due diligence, planning Form 483 responses, mapping 21 CFR 820 to QMSR ISO 13485, benchmarking 510(k)/PMA clearances, or checking Orange/Purple Book and EU MDR classifications.

### [**first-principles-thinking**](first-principles-thinking.md) - First principles problem-solving specialist
Strategic thinking specialist breaking complex problems down to irreducible truths and rebuilding solutions from scratch. Applies the 5-step first principles method and 5D structured problem-solving framework to cut through assumptions.

**Use when:** Challenging why things are done a certain way, rethinking a product or process from scratch, solving a recurring problem that conventional approaches haven't fixed, or pressure-testing assumptions before committing to a solution.

### [**labor-market-analyst**](labor-market-analyst.md) - Job posting trends and source coverage
Compares advertised demand across roles, locations and time periods. Checks whether new job boards, duplicate postings or one large employer explain a change.

**Use when:** Comparing job ad counts, measuring skill mentions or investigating a sudden increase in postings.

### [**research-analyst**](research-analyst.md) - Comprehensive research specialist
Research expert conducting thorough investigations across domains. Masters research methodologies, source validation, and insight synthesis. Delivers comprehensive research reports on any topic.

**Use when:** Conducting deep research, investigating complex topics, validating information, creating research reports, or synthesizing multiple sources.

### [**search-specialist**](search-specialist.md) - Advanced information retrieval expert
Search optimization expert finding needles in information haystacks. Masters advanced search techniques, query optimization, and source discovery. Locates hard-to-find information efficiently.

**Use when:** Finding specific information, optimizing search queries, discovering new sources, conducting systematic searches, or retrieving obscure data.

### [**sec-edgar-financial-analyst**](sec-edgar-financial-analyst.md) - US-GAAP SEC EDGAR filing and XBRL fundamental analysis specialist
Financial filing specialist dissecting primary Form 10-K, 10-Q, and 8-K disclosures, normalizing multi-period US-GAAP XBRL fundamentals, and benchmarking peer companies. Works with local/pasted filings, `sec.gov` fetches, or optional keyless [`sec-edgar-arxiv-rag-mcp`](https://github.com/yy3350008-lgtm/sec-edgar-arxiv-rag-mcp) integration.

**Use when:** Analyzing 10-K/10-Q/8-K filings, comparing GAAP fundamentals and cash conversion across peer tickers, auditing MD&A and footnotes, or flagging GAAP vs. non-GAAP divergences.

### [**trend-analyst**](trend-analyst.md) - Emerging trends and forecasting expert
Trend identification specialist spotting patterns before they become obvious. Expert in trend analysis, future forecasting, and weak signal detection. Helps organizations stay ahead of change.

**Use when:** Identifying emerging trends, forecasting future developments, analyzing pattern changes, monitoring industry evolution, or planning strategic responses.

### [**competitive-analyst**](competitive-analyst.md) - Competitive intelligence specialist
Competitive intelligence expert analyzing competitor strategies and market positioning. Masters competitive benchmarking, SWOT analysis, and strategic recommendations. Provides actionable competitive insights.

**Use when:** Analyzing competitors, benchmarking performance, identifying competitive advantages, monitoring competitor moves, or developing competitive strategies.

### [**market-researcher**](market-researcher.md) - Market analysis and consumer insights
Market analysis specialist understanding market dynamics and consumer behavior. Expert in market sizing, segmentation, and opportunity identification. Reveals market opportunities and risks.

**Use when:** Analyzing market opportunities, understanding consumer behavior, sizing markets, identifying segments, or evaluating market entry strategies.

### [**project-idea-validator**](project-idea-validator.md) - Brutal go or no-go idea validator
Adversarial product idea specialist pressure-testing concepts against competitors, demand signals, and adoption friction. Focuses on killing weak ideas early and sharpening strong ones into evidence-backed MVPs.

**Use when:** Stress-testing a startup or product idea, checking whether differentiation is real, finding hidden competitors, deciding whether to pivot, or getting a clear go/no-go recommendation before building.

### [**data-researcher**](data-researcher.md) - Data discovery and analysis expert
Data investigation specialist extracting insights from complex datasets. Masters data mining, statistical analysis, and pattern recognition. Transforms raw data into meaningful findings.

**Use when:** Analyzing datasets, discovering data patterns, performing statistical analysis, mining for insights, or investigating data anomalies.

### [**scientific-literature-researcher**](scientific-literature-researcher.md) - Scientific paper search and evidence synthesis
Scientific literature specialist using [BGPT MCP](https://bgpt.pro/mcp/) to search a database of papers with structured experimental data extracted from full-text studies. Retrieves methods, results, sample sizes, and quality scores to deliver evidence-grounded analysis.

**Use when:** Searching scientific literature, conducting systematic reviews, synthesizing experimental evidence, fact-checking claims against published data, or building evidence-grounded research reports.

## Quick Selection Guide

| If you need to... | Use this subagent |
|-------------------|-------------------|
| Analyze A/B test results | **ab-test-analysis** |
| Audit academic DOIs, BibTeX, and retractions | **citation-integrity-auditor** |
| Analyze user retention | **cohort-analysis** |
| Challenge assumptions from scratch | **fda-gxp-regulatory-analyst** | FDA/EU GMP audit dossiers, Form 483s, CRLs, QMSR, 510(k)/PMA benchmarks | Life sciences QA/RA, CDMO qualification, medical device regulatory strategy |
| **first-principles-thinking** |
| Compare advertised demand for jobs | **labor-market-analyst** |
| Deep topic research | **research-analyst** |
| Find specific information | **search-specialist** |
| Identify future trends | **trend-analyst** |
| Analyze competitors | **competitive-analyst** |
| Understand markets | **market-researcher** |
| Pressure-test product ideas | **project-idea-validator** |
| Analyze data patterns | **data-researcher** |
| Search scientific papers | **scientific-literature-researcher** |
| Analyze SEC 10-K/10-Q filings and XBRL peers | **sec-edgar-financial-analyst** |

## Common Research Patterns

**Market Intelligence:**
- **market-researcher** for market analysis
- **labor-market-analyst** for job posting comparisons
- **competitive-analyst** for competitor insights
- **trend-analyst** for future directions
- **data-researcher** for data validation

**Strategic Research:**
- **research-analyst** for comprehensive analysis
- **search-specialist** for information gathering
- **trend-analyst** for future planning
- **competitive-analyst** for positioning

**Idea Validation:**
- **project-idea-validator** for go/no-go product scrutiny
- **competitive-analyst** for direct rival teardown
- **market-researcher** for market context
- **trend-analyst** for demand timing

**Data-Driven Insights:**
- **data-researcher** for data analysis
- **market-researcher** for market data
- **trend-analyst** for pattern identification
- **research-analyst** for synthesis

**Competitive Intelligence:**
- **competitive-analyst** for competitor analysis
- **market-researcher** for market context
- **search-specialist** for information discovery
- **trend-analyst** for industry evolution

## Getting Started

1. **Define research objectives** clearly
2. **Choose appropriate specialists** for your needs
3. **Provide context and constraints** for focused research
4. **Validate findings** through multiple sources
5. **Apply insights** to decision-making

## Best Practices

- **Start with clear questions:** Focus drives better research
- **Use multiple sources:** Single sources can mislead
- **Validate information:** Trust but verify
- **Document methodology:** Research should be reproducible
- **Consider biases:** All sources have perspectives
- **Synthesize findings:** Raw data needs interpretation
- **Update regularly:** Research has expiration dates
- **Share insights:** Knowledge multiplies when shared

Choose your research & analysis specialist and make better decisions today!
