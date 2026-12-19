# ByteBloom CCC — Study Garden

A bilingual (Hindi + English) CCC practice website with chapter-wise practice, previous-paper recall samples, a daily challenge and mock tests.

## Current question bank — 19 December 2026 · latest challenge — 19 December 2026
- **451 practice questions:** 50 starter syllabus-practice questions, 40 paraphrased third-party September 2026 memory-based recall concepts, and 361 original syllabus-based questions in `question-bank.js`.
- Chapter practice offers separate **Normal / Medium / Hard / All** filters and displays actual available counts. Questions include bilingual explanations.
- Current chapter totals range from **43 to 49**; all 10 chapters remain below the 50-question minimum baseline.
- A date-specific **25-question Daily CCC Challenge** is available for 18 December 2026 (30 minutes, no negative marking). It contains original syllabus practice, not official NIELIT questions or PYQs.
- A **100-question, 90-minute timed MCQ mock** is available. It is not a complete simulation of the NIELIT format because True/False items are not yet included.
- Profile name, avatar, progress and leaderboard are stored locally in the browser. There are no shared accounts or cloud-synchronised scores.

## Chapter-wise coverage
Counts include starter questions, memory-based recall samples and original syllabus-based questions.

| Chapter | Total | Normal | Medium | Hard |
|---|---:|---:|---:|---:|
| 1. Introduction to Computer | 45 | 14 | 16 | 15 |
| 2. Introduction to Operating System | 44 | 14 | 14 | 16 |
| 3. Word Processing | 44 | 14 | 14 | 16 |
| 4. Spreadsheet | 47 | 14 | 18 | 15 |
| 5. Presentation | 43 | 13 | 13 | 17 |
| 6. Introduction to Internet and WWW | 49 | 14 | 20 | 15 |
| 7. Email, Social Networking and e-Governance | 44 | 13 | 14 | 17 |
| 8. Digital Financial Services | 44 | 13 | 14 | 17 |
| 9. Overview of Cyber Security | 46 | 14 | 17 | 15 |
| 10. Future Skills and Artificial Intelligence | 45 | 16 | 14 | 15 |
| **Total** | **451** | **139** | **154** | **158** |

The minimum baseline is 50 questions per chapter (15 Normal, 20 Medium, 15 Hard), or 500 total. The site has 451 questions, 49 below 500 overall. Because several chapters exceed the Hard minimum while Medium is underfilled, **58 additional questions** are needed to satisfy every chapter's minimum difficulty counts (15 Normal, 20 Medium, 15 Hard). The long-term target is 100 per chapter (40 Normal, 35 Medium, 25 Hard).

## Source and labelling policy
- Original questions are labelled **Original syllabus-based practice**. They are not represented as official NIELIT paper text.
- The 40 September 2026 samples are labelled **Memory-based recall · third-party · paraphrased**. They are not official or complete exam papers.
- No question is labelled an official PYQ without a credible primary source confirming it.
- Repeated-concept practice does not claim verified cross-paper frequency counts.

## Official syllabus and exam pattern
The site follows the 10 chapters in NIELIT CCC Revision 4:
1. Introduction to Computer
2. Introduction to Operating System
3. Word Processing
4. Spreadsheet
5. Presentation
6. Introduction to Internet and WWW
7. Email, Social Networking and e-Governance
8. Digital Financial Services
9. Overview of Cyber Security
10. Overview of Future Skills and Artificial Intelligence

NIELIT candidate instructions specify 100 objective questions/marks, 90 minutes, MCQ and True/False types, two sections of 50 and no negative marking. The current mock is MCQ-only and must not be mistaken for a complete format simulation.

Official references:
1. NIELIT CCC Revised Syllabus Revision 4: https://www.nielit.gov.in/sites/default/files/headquarter/pdf/20231006_CCC_Revised_Syllabus.pdf
2. NIELIT CCC candidate instructions: https://www.nielit.gov.in/sites/default/files/InstructionsCCC.pdf
3. NIELIT Virtual Academy CCC course: https://lms.nielit.gov.in/course/view.php?id=21

## September 2026 recall sources
- 11 September recall page: https://cccwifistudy.com/ccc-previous-exam-question-11-sep-2026-with-pdf/
- 15 September recall page: https://cccwifistudy.com/ccc-previous-paper-15-september-2026-ccc-exam-question-answer-with-pdf/
These are third-party memory-based compilations. The site paraphrases selected concepts and does not reproduce full papers or claim official status.

## Prototype limitations and security
This is a static client-side prototype, not a production multi-user exam platform:
- Browser localStorage can be edited; scores and progress are not server-verified.
- There is no login, cloud sync, shared leaderboard, server-side score validation or rate limiting.
- Daily contest timer and scoring run in the browser and are not tamper-proof.
- The 100-question mock currently contains MCQs only; True/False items remain to be added.
- External Google Fonts are loaded from Google Fonts.

Before production use, add a trusted authentication provider, database with row-level security, server-side score validation, rate limiting, backups and a clear retention policy. Never expose service-role secrets in browser code.

## Deployment
Project site: https://shivapaswan369.github.io/bytebloom-ccc/
Repository: https://github.com/shivapaswan369/bytebloom-ccc
Check GitHub Pages deployment and validation status in the Actions tab after each change.
## Latest maintenance — 19 December 2026
- Added nine original bilingual **Medium** questions to `question-bank.js`, one in each of Chapters 1–9. The main bank now contains 451 questions: 361 original bank questions, 50 starter questions and 40 third-party September recall concepts.
- Added `daily-contest-2026-12-19.js`: 25 original bilingual syllabus-practice questions across all 10 chapters, balanced 9 Easy / 8 Moderate / 8 Exam-level.
- Fixed a navigation defect: the Daily Contest section was nested inside Previous Papers, so navigating directly to Contest could leave its parent hidden. The two sections are now siblings.
- Updated the homepage to load the 19 December challenge. The challenge remains original syllabus-based practice, not an official NIELIT paper or PYQ.
- Final GitHub validation status is tracked in Actions; live deployment and full browser interaction tests remain unconfirmed.

- Added the 19 December daily challenge with 25 original bilingual questions (9 Easy, 8 Moderate, 8 Exam-level); difficulty distribution and homepage script reference were checked before completion.
