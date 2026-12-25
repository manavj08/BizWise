# BizWise – SIH 2026 (SIH26091) – Project Handoff Report

**Prepared:** 26 September 2026
**Purpose of this file:** Everything decided, built and still pending in the previous chat, so work can continue in a new chat or account with no other context.

> **For the assistant reading this in a new chat:** Treat this file as the full project history. The user is a student team preparing a Smart India Hackathon 2026 idea submission (deadline **30 September 2026**). Continue from the "Next steps" section unless the user asks for something else. The user wants honest, direct feedback, simple explanations, and designs that do **not** look AI-generated. Attached files (if uploaded with this report): `bizwise-app.zip` (working prototype), `SIH26091_BizWise_Idea.pptx` / `.pdf` (submission deck).

---

## 1. Team and background

| Item | Detail |
|---|---|
| Institution | Pimpri Chinchwad University (PCU), School of Engineering & Technology, Dept. of Computer Science & Engineering |
| Year / semester | Academic Year 2026–27, Semester V |
| Seminar group | B3 |
| Members | Manav Joshi, Eeshan Palrecha, Saanvi Parate |
| Guide | Prof. Nirmala Mahesh Thorwe |
| Location | Pune, Maharashtra |
| SIH Team ID / registered team name | **Not yet provided.** Left blank on the deck title slide; the user must fill them in |

### Original seminar project ("BizWise")
The team had already presented a technical seminar titled **"BizWise – Feasibility & Global-to-Local Competitive Intelligence Platform"** (file: `Omni_Tier_Technical_Seminar_Final_with_images.pptx`). Key ideas from it:
- **Module 1:** local business mapping and 5–8 km analysis. It builds a de-duplicated business list from OSM, field survey, FSSAI/FDA records and Google as a live check, then measures competition with DBSCAN.
- **Module 2:** tracking global companies, apps and projects entering India (GDELT news → entry, launch, acquisition or new facility → linked to Indian competitors via SBERT + FAISS).
- **Chat assistant** answering from verified data (English, Hindi, Marathi), with analysis adjusted by RBI population tiers (Tier 1–6).
- Scheme recommender (PMEGP, MUDRA, Startup India) and a feasibility score (demand + competition + budget fit + scheme support).
- Every output labelled Official / Verified / Estimated / Unconfirmed.
- References included Huff (1964), Fellegi–Sunter (1969), Ester et al. DBSCAN (1996), Chao (1987), Reimers & Gurevych SBERT (2019), Leetaru & Schrodt GDELT (2013), IBM IBV (2017, "90%+ Indian startups fail within 5 years"), and a Ministry of MSME 2026 Lok Sabha reply (0.17% Udyam closures since 2020).

This seminar project was **adapted** to the SIH problem statement below.

---

## 2. The SIH problem statement

| Field | Value |
|---|---|
| PS ID | **SIH26091** (portal ID 26091) |
| Title | AI-Driven Hyper-Local Business Advisory and Financial Structuring Assistant for Rural Micro-Entrepreneurs |
| Organization | Ministry of Social Justice and Empowerment (MoSJE), Department of Social Justice and Empowerment |
| Category | Software |
| Theme | Agriculture, FoodTech & Rural Development |
| Idea submission deadline | **30 September 2026** |
| Ideas submitted at time of chat | 153 / 500 |

**Background:** The beneficiary pays 10% margin money and the SCA/CA (State Channelising Agency / Channelising Agency) lends 90% as a concessional loan. Many first-time rural entrepreneurs fail because they choose a business based on stories rather than local market data, and because they don't understand loan structuring, margin or repayment.

**Required inputs:** location (village/block/district), available margin capital, and proposed business category. The solution must be an NLP-powered, multilingual AI assistant.

**Module 1, Hyper-local feasibility report:**
1. Market reach (consumers within 5–10 km, distribution channels)
2. Opportunity analysis (underserved niches)
3. SWOT
4. Threats (supply chain, seasonality, single-buyer dependency)
5. Competitor mapping (density of similar businesses in the block)
6. Product market value (pricing strategy, local price)

**Module 2, Smart financial calculator and scheme router:**
- Project cost = margin ÷ 10%; loan = 90% of project cost.
- Project cost ≤ ₹1.40 lakh → **Micro Finance Scheme**: up to 90% (max ₹1.25 lakh), 6.5% p.a., 3 years including a 3-month moratorium.
- ₹1.40 lakh < cost ≤ ₹50 lakh → **Term Loan Scheme**: up to 90% (max ₹45 lakh), 8% p.a., 7 years including a 6-month moratorium.
- Quarterly repayment schedule with the moratorium, operational costs and working capital.

**Impact goals:** reduce the failure rate of funded micro-enterprises, remove financial confusion, and empower marginalized youth.

**To verify:** these loan terms look like the schemes of the national finance corporations under MoSJE (e.g. NSFDC for Scheduled Castes, NBCFDC for backward classes). This has not been confirmed yet. Confirming it and naming it in the deck would strengthen the submission.

### Who the user is (agreed in chat)
- **Primary user:** the rural first-time entrepreneur, a 20–30 year old from a marginalized community with ₹10,000 to ₹1,00,000 saved. They often have a basic Android phone and low literacy in English. They use the tool **before** applying to the SCA/CA.
- **Implied stakeholders:** SCA/CA officers (receive better-prepared applications and may assist users) and MoSJE (wants fewer failures).
- The extra roles (survey officer, help desk, data entry) are **not in the PS**. They are supporting roles that explain where the data comes from. Don't lead the pitch with them.

---

## 3. Deliverable 1: SIH idea deck (DONE)

**Files:** `SIH26091_BizWise_Idea.pptx` and `SIH26091_BizWise_Idea.pdf`. The SIH portal accepts **PDF only**.

**How it was built:**
- Made with python-pptx on the official template `SIH2026-IDEA-Presentation-Format.pptx`.
- The template's slide 7 ("Important instructions") was deleted, as the template allows. 6 slides total (the SIH maximum).
- The template header (team oval, title, SIH logo) and blue footer are kept.
- The template's oval "logo" slot contains the text "BizWise".

**Palette:** navy `1F3864`, SIH blue `0070C0`, saffron `D9631E`, green `2E7D32`. Light tints: `DEEBF7`, `FCE9DA`, `E3F1E0`, `F3F7FC`. Fonts: Calibri body, Times New Roman titles (from the template). Icons are react-icons rendered to PNG.

### Slide contents
1. **Title page:**
   - PS ID SIH26091, the full PS title, theme, and PS category Software.
   - **Team ID and Team Name are blank**; the user must fill them in.
2. **Idea title: "BizWise: Hyper-Local AI Business Advisor & Smart Loan Planner".**
   - **Proposed solution:** a voice-first, multilingual AI advisor that turns 3 inputs into a hyper-local feasibility report and a scheme-ready loan plan before the user approaches the SCA/CA.
   - **How it addresses the problem:** data instead of anecdotes; no financial confusion; faster sanction.
   - **Innovations:**
     - Village business census through multi-source fusion and duplicate matching.
     - Right-sized (not max-sized) loans with a DSCR check.
     - A cap-aware scheme router that handles the ₹1.25 L / ₹45 L caps and the ₹50 L ceiling.
     - A threat radar (repurposed from the seminar's global-entry tracking).
     - Built for basic phones.
   - **Diagram:** 3 inputs → BizWise AI Engine → Module 1 card + Module 2 card → output (local-language PDF, WhatsApp share, SCA-ready project report).
3. **Technical approach:**
   - **Tech stack:** React PWA, Tailwind, WhatsApp Business API, IVR; FastAPI, Celery, Redis, PostgreSQL; an open LLM (Llama 3.1 / Gemma) with RAG; Bhashini and AI4Bharat (IndicTrans2, ASR, TTS); PostGIS, GeoPandas, OSM Overpass, scikit-learn DBSCAN and the Huff model; SBERT + FAISS and Fellegi–Sunter; Docker, NIC MeghRaj, GitHub Actions.
   - **6-step flow:** Capture → Locate (LGD code, 5–10 km) → Fuse → Analyse → Advise (grounded LLM) → Finance.
   - A scheme router logic panel.
   - A worked-example table.
4. **Feasibility and viability:**
   - **Table of 5 rows** (feasibility / challenge / mitigation):
     - Technical: LLM hallucination.
     - Data: sparse village data.
     - Access: low literacy and weak internet.
     - Financial: rules change.
     - Trust & privacy: DPDP Act 2023.
   - **3 viability cards:** economically viable, scalable nationwide (~6.4 lakh villages via LGD codes), operationally practical.
5. **Impact and benefits:**
   - 4 audience cards: first-time rural entrepreneurs, SCAs/CAs, MoSJE and policymakers, and the village economy.
   - A benefits table covering Social, Economic, Environmental and Governance.
   - Pilot success metrics:
     - Default rate at 12 and 24 months vs. a comparison block.
     - Share of loans in non-saturated categories.
     - Users who can state their EMI and moratorium before applying.
6. **Research and references:**
   - **References [1]–[7]:** Huff 1964, Fellegi & Sunter 1969, Ester 1996, Chao 1987, Reimers & Gurevych 2019, Gala et al. 2023 (IndicTrans2, TMLR), IBM IBV 2017.
   - **Data sources:** Census 2011 Village Directory, LGD, OSM, FSSAI FoSCoS, Udyam, Agmarknet, Bhashini, NABARD PLPs.
   - **Comparison table** (BizWise vs AI chatbots, online maps and EMI calculators) rated Yes / Partial / No. These ratings are the team's judgment, not tested.
   - A 7-step research-flow chevron row.
   - A "Gap found" callout.

### Key numbers (verified in code)
| Case | Result |
|---|---|
| Margin ₹1,00,000 | Project ₹10,00,000, loan ₹9,00,000, **Term Loan 8%**. Q1–Q2 interest only, **₹18,000/qtr**. Q3–Q28: **26 EMIs of ₹44,729**. Total interest ≈ ₹2,98,962 |
| Margin ₹12,000 (dairy) | Project ₹1,20,000, loan ₹1,08,000, **Micro Finance 6.5%**. Q1 interest ₹1,755, then **11 EMIs of ₹10,801**. Total interest ≈ ₹12,568 |
| Margin ₹14,000 (cap edge) | 10× = ₹1.40 L, but 90% (₹1.26 L) exceeds the ₹1.25 L cap, so the project is set to **₹1,39,000** (₹14,000 + ₹1,25,000) |
| Margin ₹6,00,000 (ceiling) | 10× = ₹60 L exceeds ₹50 L, so project is **₹50 L**, loan ₹45 L, margin needed ₹5 L, and ₹1 L stays free as working capital |

**Assumption:** during the moratorium, interest is paid quarterly. Capitalisation is a configurable alternative. This should be confirmed against actual SCA practice.

---

## 4. Deliverable 2: Prototype history

### v1 (REJECTED by the user)
- A single-page calculator and sample report, published as a Claude artifact (`https://claude.ai/artifact/UAqbq2TNMkmXfCZ4U8s442`, private).
- The user said the UI "feels like AI" (rounded cards, pills, soft tints).
- It also had no map. **Superseded; do not reuse its style.**

### v2 (CURRENT): `bizwise-app.zip`
- A static web app: HTML, CSS and vanilla JS with no build step.
- Intended hosting: **GitHub Pages** (free).
- It is not a Claude artifact, because artifacts block external map tiles.

**Design direction:**
- A map-first, plain "government field tool" look: white panels, 1px borders, 2–4px radius and tables instead of cards.
- IBM Plex Sans / IBM Plex Sans Devanagari fonts, with blue accent `#0A58A8`.
- Avoid rounded pill UIs, gradients, card grids and big hero numbers.

**Map:**
- Leaflet 1.9.4 from the cdnjs CDN, with OpenStreetMap tiles and an Esri World Imagery satellite layer (layer switcher).
- No API key needed.
- PapaParse 5.4.1 is used for CSV parsing.

**Languages:** English, Hindi and Marathi for the entrepreneur-facing screens and the login page. Staff screens are in English.

### The four roles (FINAL, decided by the user)
| # | Role | Demo login | Screens / abilities |
|---|---|---|---|
| 1 | Entrepreneur | `user` / `user123` | **Business advisor:** choose a village, click or drag the site pin, set a 5–10 km radius, pick the business type, enter margin money, business cost (pre-filled), monthly profit and running cost, and the moratorium interest option. Gets a feasibility score with its breakdown, a 7-section report and a loan plan. **Help & support:** report a problem (current plan attached) and see replies |
| 2 | Survey officer | `officer` / `officer123` | **Approval queue:** edit any field or drag the pin before approving; reject with a required remark; approve or reject whole CSV files (preview plus duplicate check); correct already-approved records; handle data problems forwarded by the help desk. **Records map:** records coloured by source; click a business to mark it closed (with a reason) or restore it. **Data files:** download each dataset in use, see scheme rules, reset demo records |
| 3 | Help desk | `helpdesk` / `help123` | Ticket list with filters; reply; set status (open / in progress / with survey officer / resolved); forward data problems to the survey officer |
| 4 | Data entry operator | `dataentry` / `data123` | **Enter data:** Business, Village, Price, Risk (threat) forms, each with a source and reference; GPS button or map tap; duplicate warning within 100 m; CSV upload tab (template download, column validation, bad rows skipped and listed, preview, max 3,000 rows). **My entries:** status plus the officer's remark; withdraw pending entries |

Rule: **nothing from data entry reaches the entrepreneur until the survey officer approves it.**

### Demo script for judges (about 3 minutes)
1. Log in as `dataentry` and add a kirana store near Village A (tap the map), or upload a CSV file.
2. Log in as `officer`, correct the entry and approve it. Then open the Records map and mark a business closed.
3. Log in as `user` and choose Kirana store: the competitor count has changed. In testing it went 37 → 40, from +1 manual entry, +2 CSV rows, +1 demo OSM file and −1 closed.
4. As `user`, report a wrong record. The `helpdesk` forwards it, the `officer` fixes it and marks it resolved, and the user sees the reply.

### File structure
```
index.html          page shell (loads Leaflet + PapaParse from cdnjs, Google Fonts)
css/style.css       all styles
js/i18n.js          I18N = { en, hi, mr } strings
js/store.js         demo data layer (localStorage key "bizwise-db-v3"; seeded users, submissions S1001–S1005, ticket T1001; seq starts at 1100)
js/engine.js        DATASETS spec, Data (load/parse/merge/view/toCSV/template), distKm, RULES, structure/schedule/maxPlan/buildPlan, analyse()
js/app.js           all screens: login, advisor (report + loan), support, data entry, officer queue/batch/records map/data files, help desk
js/sample-data.js   fallback copy of data/*.csv (used only when opened via file://)
data/*.csv          the data (currently PLACEHOLDER)
README.md           roles, data format, how to run/deploy, limits
```

### Data files (the user will replace these with real gathered data)
| File | Columns (required in **bold**) |
|---|---|
| `villages.csv` | **village**, block, district, **lat**, **lng**, **population**, **households** |
| `businesses.csv` | **name**, **category**, **lat**, **lng**, **source**, verified (yes/no), ref |
| `categories.csv` | **category**, **label_en**, label_hi, label_mr, **households_per_unit**, **setup_cost_min**, **setup_cost_typical**, **monthly_profit_typical**, **monthly_running_cost**, channels, strength, weakness (use `;` to separate multiple values) |
| `prices.csv` | **category**, **item**, **unit**, **low**, **high**, source |
| `threats.csv` | **category**, **threat**, months (e.g. `4;5;6`, empty = any time), source |

**About the current placeholder data:**
- 14 villages named "Village A–N" in "Sample Block", Pune district, positioned around 18.905, 73.905 (Khed taluka area). The positions are synthetic.
- 621 generated businesses across 8 categories: dairy, kirana, tailoring, flour_mill, mobile_repair, poultry, tea_stall, medical.
- The prices and threats are also made up.
- The "Placeholder data" label disappears once no village has block = "Sample Block".

**The data the app uses** = base CSV rows + approved single entries + approved CSV batches − businesses marked closed. It is cached in `Data.view()`, and the cache is cleared on every `Store.save()`.

### How the feasibility report is calculated (`analyse()` in engine.js)
- **Market reach:** villages whose centre is within 2 km, 5 km and R km (a simple cut-off). The Huff decay model is **not** implemented yet.
- **Competitors:**
  - Same-category businesses within R km and within 1 km, plus the distance to the nearest one.
  - The records' sources and how many are verified.
- **Supply ratio** = existing units in R ÷ (households in R ÷ households_per_unit). Below 0.7 = Underserved, 0.7–1.2 = Balanced, above 1.2 = Saturated.
- **Opportunities:** all categories sorted by supply ratio.
- **SWOT:** rule-based, built from the metrics plus the strength/weakness/threat text in the CSVs (no LLM).
- **Seasonal risks:** a 12-month grid from threats.csv. **Prices** come from prices.csv.
- **Score out of 100:**
  - Demand vs. supply, 40 points: 40 if ratio ≤ 0.6, 0 if ≥ 1.6, linear in between.
  - Competition within 1 km, 20 points: 20 − 4 per competitor.
  - Budget fit, 25 points: 25 if the maximum fundable project ≥ typical setup cost; 12–25 if between the minimum and typical cost; otherwise 0.
  - Repayment capacity, 15 points: DSCR = monthly profit × 3 ÷ quarterly EMI. 15 if ≥ 1.5, 8 if ≥ 1.2, otherwise 0.
  - Levels: ≥ 70 Viable, 50–69 Viable with care, below 50 High risk.
  - The weights are the team's judgment and are **not validated**.
- **Loan plan:** `buildPlan(margin, businessCost, capitalise)`.
  - It uses the actual business cost if affordable, and notes the interest saved compared with the maximum loan.
  - If the business costs more than the user can fund, it explains the shortfall and falls back to the maximum plan.
  - Working-capital note = 3 months of running cost compared with the money left over.
  - Quarterly ledger table.

### How to run / deploy
- **Locally:** in the unzipped folder, run `python -m http.server 8000`, then open `http://localhost:8000`.
  - Don't double-click `index.html`: OpenStreetMap may block tiles for `file://` pages.
- **Online:** push to a GitHub repo, then Settings → Pages → deploy from `main` / root. The link will be `https://<user>.github.io/<repo>/`.
- The GPS button needs https or localhost.

### Testing status
- All four role flows were tested end to end in headless Chromium with no JavaScript errors.
- **Bugs found and fixed:**
  - New entries could get the same IDs as seeded ones (the counter now starts at 1100).
  - Empty CSV coordinates were read as 0 (they are now rejected).
  - Approved CSV files falsely warned about duplicates.
  - Mobile header overflow.
  - "1 rows" grammar.
- **Not yet verified:** real map tiles, the satellite layer and GPS. The test sandbox blocked the internet, so maps appeared grey behind the markers. **The user must test on GitHub Pages on a real phone.**

---

## 5. Honest assessment given to the user (still valid)
Estimated chances: only a few teams per PS reach the finale, with 150+ ideas on this PS, so the base rate is low. It is competitive only if the gaps below are fixed.

**Biggest weaknesses, in order:**
1. **No AI/NLP in the demo** (no chat, voice or LLM), yet the PS explicitly asks for an NLP-powered, multilingual AI assistant.
2. **Fake placeholder data** is obvious ("Village A" and dot clusters). The default dairy example scores 40 "High risk", which is a bad first impression.
3. **The deck claims more than the demo does:** Huff, DBSCAN, SBERT, Fellegi–Sunter, Bhashini, voice and offline use are not implemented. The fix is to split the deck into "Built in prototype" and "Planned".
4. **`households_per_unit` benchmarks and score weights are guesses.** Judges may ask "why 45 households per dairy?"
5. **The UI is too complex for the real user** (coordinates, supply ratios, long tables). A simple mode is needed.
6. **The login is demo-only:** localStorage, per-device data and plain-text demo passwords. Production would use Firebase Auth + Firestore (free tier) by replacing `js/store.js`.
7. The map has not been seen working yet (see testing status above).

**Strengths:**
- Covers every PS point.
- The cap-aware router and right-sized loan ideas are real differentiators.
- Real Indian data sources are named.
- A clear data-governance workflow (data entry → officer approval → reports; help desk loop).

---

## 6. Next steps (priority order, deadline 30 Sep 2026)
1. **Fill in the Team ID and registered Team Name** on the deck title slide, then export the PDF.
2. **Deploy the app to GitHub Pages**, test the map, satellite layer and GPS on a phone, and make the repo public.
3. **Replace the placeholder CSVs with real data for one block:** Census 2011 village population and households, plus 50–100 real businesses from OSM, the team's field survey, FSSAI and Udyam. Also fix the `households_per_unit` values from the survey, or label them clearly as assumptions to calibrate in a pilot.
4. **Add the missing "AI" layer** (offered to the user, not started):
   - The cheapest honest option is voice input in Hindi and Marathi via the browser Web Speech API (Chrome Android), to fill in village, business and money.
   - Better: an "Ask BizWise" box that explains the report with an LLM, grounded only on the computed numbers. This needs a small backend or serverless function so no API key is exposed.
5. **Add a simple mode for the entrepreneur:** 3 questions, then one clear verdict (Good choice / Risky / Choose something else), the scheme and the quarterly instalment. Keep the full report behind "See details".
6. **Update the deck:**
   - Add the GitHub and demo links to slides 3 and 6.
   - Split the technical slide into "Built in prototype" and "Planned".
   - Optionally add a screenshot of the working demo.
   - Confirm the scheme source (NSFDC/NBCFDC?) and mention it.
7. **Add one line of user validation** to slide 5 (e.g. a talk with 1–2 SCA or bank officers or a few village shop owners).
8. **Pitch order:** lead with the entrepreneur flow, then the data workflow (data entry → officer → reports) as the data-quality layer.

---

## 7. User preferences and working style
- Wants **harsh, honest feedback**, not flattery.
- Prefers **simple language**; English is not the user's first language (they wrote informally, with typos).
- Dislikes UI that "feels like AI". Wants a real, practical, government-tool look.
- Wants a **free map** integrated (done: Leaflet + OSM).
- The team will **gather all field data themselves** and provide it in the CSV format above.
- The four roles above are **final for the demo**. Don't add more unless asked.

---

## 8. Ready-to-paste prompt for a new chat
> I'm continuing a Smart India Hackathon 2026 project. I've attached a handoff report (`BizWise_SIH26091_Handoff_Report.md`) that explains everything decided and built so far, plus the prototype code (`bizwise-app.zip`) and our idea deck (`SIH26091_BizWise_Idea.pptx`). Please read the report fully first, then continue from "Next steps". Be honest and direct with feedback, keep explanations simple, and don't make the UI look AI-generated. My first request: [write your request here]
