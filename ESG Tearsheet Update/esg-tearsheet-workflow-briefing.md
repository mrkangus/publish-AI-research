# Project Briefing & AI Instructions: Canadian Equity ESG Tear Sheet System

- **Last Updated:** December 2026
- **Purpose:** This document explains the structure, analytical methodology, formatting standards, and intended workflow for our standardized Canadian equity ESG tear sheet repository. Use this as the governing instruction set when referencing existing files, updating tear sheets, or adding new companies.

---

## 1. Project Overview & Objective
We have built a standardized, institutional-grade ESG assessment library covering **20 Canadian equities** (Consumer Staples, Consumer Discretionary, and Materials). The system is designed to bridge two needs:

1. **Deep Fundamental Research:** Maintaining thorough, up-to-date ESG reference memos grounded in the latest FY2025/FY2026 Annual Reports, AIFs, Management Information Circulars (MICs), Sustainability Reports, and live regulatory/litigation dockets.
2. **Frictionless Tear Sheet Updates:** Translating that research into clean, natural buy-side analyst commentary formatted for one-click copy-pasting directly into our internal PDF/Excel ESG tear sheet templates (aligned to MSCI ESG sub-categories, alongside Sustainalytics and Bloomberg ESG considerations).

---

## 2. Two-Tier File Architecture
Every covered company is maintained in **two distinct Markdown files**:

| File Naming Convention | Role & Intended Use | Format |
| :--- | :--- | :--- |
| `[TICKER]_ESG_Assessment_2026.md` | **Full Reference Memo.** Deep-dive research record containing full proxy/executive-pay audits, comparator-group checks, forensic accounting notes, and complete regulatory/litigation histories. | Structured Markdown with headings, bolding, and bullet points. |
| `[TICKER]_ESG_Tearsheet_CopyPaste.md` | **Production Copy-Paste File.** Mapped 1-to-1 to pertinent tear sheet rows so an analyst can click **Copy** on GitHub (or in a code viewer) and paste plain text straight into Excel/PDF `Analyst Comments` cells. | Plain-text fenced `text` code blocks under each pertinent category heading. Zero Markdown symbols inside the blocks. |

---

## 3. Completed Coverage Universe (20 Tickers)
All 20 tickers below have been completed in both the Full Reference Memo and GitHub Copy-Paste formats as of December 2026:

- **Consumer Staples (7):**
  - `L.TO` — Loblaw Companies Limited
  - `EMP.A.TO` — Empire Company Limited
  - `MRU.TO` — Metro Inc.
  - `ATD.TO` — Alimentation Couche-Tard Inc.
  - `PBH.TO` — Premium Brands Holdings Corporation
  - `MFI.TO` — Maple Leaf Foods Inc.
  - `SAP.TO` — Saputo Inc.
- **Consumer Discretionary (10):**
  - `DOL.TO` — Dollarama Inc.
  - `QSR.TO` — Restaurant Brands International Inc.
  - `CTC.A.TO` — Canadian Tire Corporation, Limited
  - `ATZ.TO` — Aritzia Inc.
  - `GIL.TO` — Gildan Activewear Inc.
  - `LNF.TO` — Leon's Furniture Limited
  - `PET.TO` — Pet Valu Holdings Ltd.
  - `MG.TO` — Magna International Inc.
  - `LNR.TO` — Linamar Corporation
  - `DOO.TO` — BRP Inc.
- **Materials (3):**
  - `WFG.TO` — West Fraser Timber Co. Ltd.
  - `SJ.TO` — Stella-Jones Inc.
  - `CCL.B.TO` — CCL Industries Inc.

Next Planned Addition: `TOY.TO` (Spin Master Corp.).

---

## 4. Analytical Methodology & Vulnerability Lens
Beyond standard ESG disclosure tracking (GHG targets, board independence, Say-on-Pay, modern slavery filings), every assessment explicitly incorporates a **business-model and industry-exposure downside lens**.

**Core Principle:** Capture material structural vulnerabilities even if an adverse event has not yet occurred, solely because the business model is exposed to it and a future incident would negatively impact operations, earnings, or the stock. Key recurring risk vectors include:

- **Consumer & Health Data Scale:** Massive loyalty databases (e.g., PC Optimum, Scene+, Triangle, Inner Circle), e-commerce PII, and pharmacy Personal Health Information (PHI) under PIPEDA, Quebec Law 25, and provincial health-privacy laws.
- **Cyber-Physical & Logistics Chokepoints:** Ransomware or IT outage risks at centralized/automated distribution centres (WMS/ERP), cold-chain refrigeration hubs, POS/fuel-pump payment networks, or just-in-time (JIT) automotive/industrial plants.
- **Labour & Union Bottlenecks:** Heavily unionized regional distribution centres or plants where a single work stoppage can halt shelf replenishment or OEM deliveries.
- **Product & Food Safety Contagion:** High private-label/control-brand penetration, decentralized food prep, co-manufacturing, or safety-critical industrial/auto/powersports components.
- **Franchise, Dealer & Roll-Up Governance:** Decentralized compliance, pricing, privacy, and labour-oversight risks across franchised/Associate-owned networks and serial-acquirer M&A integrations.
- **Executive Pay & Accounting Hygiene:** Comparator-group inflation (e.g., U.S. mega-cap drift on domestic Canadian names), STIP/LTIP metric alignment (ROIC/EPS vs. single-metric EBITDA or pull-forward revenue corridors), related-party leases/loans, and GAAP-to-Adjusted earnings spreads.

---

## 5. Strict Style, Tone & Formatting Rules
When updating existing files or creating new tickers, **always adhere to these rules**:

1. **Natural Buy-Side Analyst Voice (No AI Cadence):**
   - Write like an experienced buy-side equity analyst who actively covers the name—direct, specific, and willing to state a clear judgment.
   - **Avoid robotic LLM phrasing:** Do not use repetitive template lead-ins like "Inherent Business-Model Risk:", "Active 2026 controversies:", or "Key active overhangs: (1)... (2)..." inside the copy-paste tear sheet blocks. State the point directly.
   - **Vary Depth by Materiality:** Do not make every cell the same length. Keep routine/low-impact rows to **1–2 crisp sentences**; put real depth (**4–7 sentences with specific numbers and a clear verdict**) into the 3–5 rows that actually matter to the stock.
2. **Populate Only Pertinent Categories:**
   - Do **not** force text into every row of the tear sheet template. Omit non-material rows (e.g., Water Stress or Biodiversity for a pure-play domestic retailer) so the tear sheet stays focused.
3. **Never Use the Dollar Sign Symbol (Currency Codes Only):**
   - **CRITICAL TECHNICAL RULE:** Never use the currency symbol `$` anywhere in any Markdown file. Two dollar signs on the same line trigger LaTeX/math-mode rendering in Markdown viewers, corrupting text into unwanted italics and breaking copy-paste.
   - Always use explicit currency codes instead: `CAD 500M`, `USD 1.4B`, `GBP 988M`, `AUD 259M`, `EUR 1.5B`.
4. **Clean Copy-Paste Blocks:**
   - Inside `[TICKER]_ESG_Tearsheet_CopyPaste.md`, every category comment must sit inside a plain-text fenced code block (` ```text ... ``` `) with **zero Markdown formatting** (no `**bold**`, no `*italics*`, no bullet dashes) so it pastes cleanly into Excel/PDF cells without extra symbols or broken line wraps.

---

## 6. How to Use This System Going Forward
When assisting the analyst with this repository, you should be ready to:

- **Add New Tickers:** Build both the full `[TICKER]_ESG_Assessment_2026.md` memo and the `[TICKER]_ESG_Tearsheet_CopyPaste.md` file using the latest proxy circular, annual report/AIF, sustainability report, and recent news/litigation, following all rules in Sections 4 and 5.
- **Refresh Existing Tickers:** Update specific cells when new proxy circulars, annual reports, earnings calls, or ESG controversies (breaches, recalls, strikes, regulatory fines) drop, preserving the natural buy-side tone and exact copy-paste format.
- **Cross-Portfolio Comparisons:** Compare governance, pay alignment, cyber exposure, or environmental progress across the 20 covered Canadian names to support investment committee memos or proxy-voting decisions.
