# Development log, 20.11.2026 – 04.12.2026 (verbose record)

Why this file exists: the owner asked for the work to be captured in detail, committed, commented extensively and merged to `main`.
A copy of the same record is in Open Brain (Supabase project `tggqftquioxuxnhdptoy`, table `thoughts`, five rows tagged
`project: raceto_1m`, dated 2026-12-04, ids below). Git is the source of truth for files; Open Brain is the memory other AI sessions read.

## 1. What this repository is
RACETO_1M is the main repository of a personal venture: an expert-signed, AI-accelerated EU-GMP quality practice and the
document/data engine behind it. The goal is €1M profit through gated stages. The standing rules are in `CLAUDE.md`:
clean room (nothing from any employer, public sources only, synthetic data only), non-cannabis market scope, ruthless-mentor
answers with citations, and the owner's ruling of 20.11.2026 that nothing connected to the current employer is touched here.

## 2. Chronology (what was done, in order, and why)
| Step | Deliverable | Why it was done that way |
|---|---|---|
| 1 | `docs/STRATEGY.md`: thesis, stages, gates, model result, kill criteria | The first model reached only €848k pre-tax in year 3, so the plan states plainly that it falls short of €1M. |
| 2 | `docs/interviews/*`: guide, notes template, synthesis grid, target list | Checkpoint 1 of the validate-idea flow: test the riskiest assumption (do these buyers already pay outsiders?) before building. |
| 3 | `docs/OPPORTUNITY_MAP.md` | Built from a review of all 45 of the owner's repositories; scored 12 opportunities; chose D → A + B → C; dropped I, J, K, L; capped H. |
| 4 | `docs/offers/TRAINING_D1.md`, `LINKEDIN_POSTS_D1.md`, `site/index.html` | Training is the fastest cash and the pipeline for the other lines; the pre-sale test comes before any slide is built. |
| 5 | `synthgmp/`: generator, reference reviewer, scorer, packet exporter | A fictional company with 36 planted defects gives a ground truth, so any reviewer (rules or AI) can be scored. No real data, ever. |
| 6 | `docs/ENGINE_SPEC.md` | The clean-room engine is written from a behavioural specification, every rule tied to a public basis. |
| 7 | `docs/REHEARSAL_2026-11-20.md` | Four blind Claude reviewers scored 36/36; the first scoring failed because the answer key was incomplete, not because the AI was wrong. |
| 8 | `synthgmp/render_certs.py`, `extract.py`, `docs/M2_EXTRACTION_2026-11-20.md` | Milestone 2: double-read extraction of synthetic certificate PDFs, with type, master-data and structure controls. |

## 3. Results that matter
- **Rules layer:** the reference reviewer finds 36/36 planted defects with 0 false findings on every seed tested; a limits-only reviewer finds 12/36.
- **Rehearsal 1 (Claude, 4 blind agents):** 36/36, 0 false once 8 justified extras are recognised (the other lot of a duplicate certificate number;
  out-of-specification retest results, EU GMP Part I 6.35). Method was Claude with tools, not eyeballing PDFs.
- **M2 extraction:** 0 undetected errors and 100 % after the human queue on the tuning sample (120 certificates) and on unseen data (100 certificates);
  7.6–9.4 % of fields still go to a person. The first version had 8 undetected errors, including a 1,000-fold microbial-count error
  that both reads shared.

## 4. Lessons recorded (and where they apply)
1. **Test the test first.** The first FAIL was the answer key. Draft Annex 22 treats test data and acceptance criteria as part of what is validated.
2. **A double read is independent only where the reads fail differently.** Shared parsing and shared character confusions fail together;
   type rules, master-data checks and structural facts are what reached zero undetected errors.
3. **The constraint is finishing and selling, not ideas.** The same product had been started 5–6 times; one engine, rebuilt clean, here.
4. **Hygiene:** repositories with employer-confidential material were public, and two private repositories carried `secrets.env` files.
   Revoke and reissue every key, purge history, keep secrets in a password manager. No secret value appears in any file or transcript.

## 5. Decisions of the owner (verbatim intent)
- Checkpoint 1 accepted: non-cannabis ICP, pass ≥ 6/10 paid outsiders, ≥ 4 at or above the low price, ≥ 2 committing money.
- Dropped I, J, K, L; H capped at 5 hours a week.
- 20.11.2026: nothing employer-related is touched or discussed in this project until the owner raises it.

## 6. Open items (for the next session)
- Owner: landing-page dates, booking link, contact email; publish post 1; book the first interviews; revoke keys; confirm repositories are private.
- Engine: reduce the human queue (deskew + third read on queued fields); several laboratory layouts per laboratory; add defect codes
  `IDENTITY_CONFLICT` and `TESTS_MISSING`; M3 (lot review summary and certificate-of-quality draft from a fixed template).

## 7. Open Brain rows (Supabase `thoughts`, project `raceto_1m`)
| Topic | id |
|---|---|
| strategy | 7ebf7b31-406f-42d6-a858-3053034f6f14 |
| go-to-market | 3156442c-d75b-4e7c-8d85-b2cb30077089 |
| synthgmp-rehearsal | 49a4e959-d6b1-4c13-b6bf-2d4bbae3c7c7 |
| engine-m2 | 840e6727-e317-4e70-acbf-8bb506d846e3 |
| secrets-hygiene | fb924f62-4b7d-4b7a-8cb5-619454522f38 |

## References
1. European Commission. EudraLex Vol. 4: EU GMP Part I Ch. 4–6; Annex 11 (2011); Annex 16; 2025 drafts of Chapter 4, Annex 11 and Annex 22. https://health.ec.europa.eu/medicinal-products/eudralex/eudralex-volume-4_en
2. PIC/S PI 041-1 (2021). https://picscheme.org
3. ICH Q9(R1), Q1A(R2), Q1E. https://www.ich.org
4. Regulation (EU) 2024/1689 (AI Act), Art. 4. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
