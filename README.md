# Mikhael Hilaly — personal portfolio

Live site: https://mhilaly.github.io/Mikhael-Hilaly-Website/

A professional portfolio focused on data analytics, applied AI, and opportunities across industries. Sports research is one application area alongside business forecasting, nonprofit analysis, and professional work in AI evaluation and data quality. The static HTML, CSS, and JavaScript site is hosted at the existing GitHub Pages address. No Cursor account, paid development service, framework, or package installation is needed to maintain it.

## Files

- `index.html`: all public content, navigation, project links, resume links, and social/search metadata.
- `styles.css`: warm ivory surfaces, wine/gold/teal/blue accents, a connected work-experience timeline and education cards, responsive layout, focus states, and reduced-motion support.
- `script.js`: accessible mobile navigation, active section indication, and Formspree submission handling.
- `assets/Mikhael_Hilaly_Resume.pdf`: the current public resume, used by every resume button.
- `Mikhael_Hilaly_Resume.docx.pdf`: compatibility copy of the current resume for previously shared links.
- `assets/profile.webp`: optimized copy of the original portrait; the original JPEG remains available.
- `assets/wbb-team-strength-trend.png`: cardinal-and-gold historical team-strength chart used as the WBB project cover.
- `assets/wbb-contender-projections.png`: previous WBB cover, retained for existing links.
- `assets/social-preview-data-ai.png`: current social sharing image for the data and AI positioning.
- `assets/social-preview.png`: retained previous sharing image for existing links.
- `assets/favicon.svg`: MH favicon.
- `scripts/validate.py`: dependency-free content and asset checks.
- `.github/workflows/validate.yml`: validation on pushes to main and pull requests.

All four root-level resume PDF paths are compatibility copies of the current approved resume, retained for existing links. Original photographs remain available. New resume links should always use the canonical PDF in `assets/`, with the same version query on every button to refresh browser caches after an update.

## Local development

From this repository directory:

```sh
python -m http.server 4173 --bind 127.0.0.1
```

Open http://127.0.0.1:4173. Edit the source and refresh the page. All site assets use relative paths so the GitHub Pages repository subpath continues to work.

Validate before publishing:

```sh
python scripts/validate.py
node --check script.js
node --test scripts/contact-form.test.cjs
```

The checks cover HTML structure, unique anchors, linked local files, PDF signatures, form labels, image dimensions, social metadata, JavaScript syntax, and contact form failure handling. They do not submit a real contact message. Visual browser checks and end-to-end delivery require separate manual review.

## Updating content

1. Preserve the cross-industry career positioning: lead with data analytics, applied AI, business problem-solving, and transferable skills. Keep sports as a project domain and personal interest. Use a timeline only for work experience: Scoop, PlanYear, and Galileo. COOP is education/training, alongside USC and Sports Business Classroom in Education & professional development. Present those programs and the separate Chess Club leadership role as ordinary cards. Use dates from the approved source or the user's explicit correction. Verify new facts against the latest resume or project source. Do not invent results, employment dates, or links. The user confirmed the website should show COOP completed in December 2026 on December 10, superseding the supplied PDF's expected-completion wording.
2. Keep WBB inside the Sports analytics & simulation section, with all sports projects above Business, transit & nonprofit analytics. GM Universe has a full-width playable project card immediately below WBB and above the four other sports research cards. The IVY capstone leads the business/transit/nonprofit section, followed by COOP's CTA study, hotel, and nonprofit cards. Keep the total portfolio-project count consistent: ten projects. Include the question, contribution, findings, and methods. Link supporting work only when visitors can access it and public sharing is authorized. State model and research limitations next to performance metrics.
3. Keep all five public resume PDF paths synchronized with the same approved file, as requested by the user on December 10, 2026. Verify byte-for-byte hashes, refresh the version query on all resume buttons, and verify the public URLs after deployment. Check experience, education, skills, and contact details against the source; do not infer graduation from an expected completion date.
4. Preserve section IDs (`home`, `projects`, `about`, `experience`, `education`, `leadership`, `resume`, `contact`) and the GitHub Pages address. Keep personal contact details intentional and avoid adding analytics/tracking services without a request.
5. Run validation, review the diff, commit, and push to `main`. GitHub Pages publishes the updated branch through the existing configuration. Check the public page and PDF after deployment; a successful push alone is not evidence that Pages has finished.
6. If a release needs to be undone, revert its commit and publish the revert. Do not force-push shared history.

## Content sources for the September 2026 update

- WBB project: https://github.com/MHilaly/usc-womens-basketball-analytics
- WBB article: https://usc-2027-title-case.mikhael-hilaly.chatgpt.site/
- WBB model: 3,607 Division I team-seasons, 22 preseason features, Ridge regression, rolling validation on 1,990 held-out observations, MAE 4.63 SRS points, USC projection 35.53 SRS. This is a team-strength estimate, not a title probability.
- WBB cover chart: `figures/usc-srs-trend.png` from project commit `494a71235346459d0a2fe941839a2cb072e81263`, by Mikhael Hilaly. Shows historical SRS for 2022–23 through 2025–26, highlighting Watkins’ active seasons. This descriptive comparison does not isolate her causal impact; rosters and schedules changed.
- NFL project: https://github.com/MHilaly/QB-Mobility-Analysis
- Previous resume: `Mikhael_Hilaly_Resume_Final_Polished_Linked.pdf`, user-supplied August 2026 version. Superseded by the November 2026 PDF documented below.
- Other project summaries and older leadership experience: retained from the previous website.
- LinkedIn profile: https://www.linkedin.com/in/mhilaly — public profile reviewed September 2026 for six Dean's List honors, volunteering, the karate credential, and the NBA CBA, field-goal, and Peregrine project dates.
- LinkedIn graduation post: https://www.linkedin.com/posts/mhilaly_in-january-of-2023-i-moved-across-the-country-activity-7462223524947013632-GdLs — degree wording, two intramural football championships, and team leadership.
- USC Chess Club sports website: https://mhilaly.github.io/Chess-Club-IM-Sports/ — linked from the profile and confirmed available.
- The approved resume takes priority when dates differ: the quarterback and NBA position-prediction projects retain the resume's dates. Public LinkedIn did not expose the Palo Alto Investors title, dates, or responsibilities, so no role was inferred from the employer name. The supplied resume PDF remains unchanged.

The portfolio narrative leads with AI/data experience. The project collection presents Sports analytics & simulation first, with WBB as its featured article, the playable GM Universe card, and the other four sports research projects; the IVY capstone, COOP CTA study, hotel, and nonprofit projects follow in Business, transit & nonprofit analytics. Career interests reflect the user’s explicit direction; professional claims and project results retain their verified sources. The approved resume PDF has not been rewritten. The visual refresh uses warmer surfaces and connected, dated role cards. The work-experience timeline contains Scoop, PlanYear, and Galileo. USC, COOP, SBC, and Google certificates appear as education/development cards; Chess Club is a separate leadership card. COOP is not employment.

## GM Universe addition — October 2026

- Public beta: https://gm-universe-playtest.mikhael-hilaly.chatgpt.site/ (HTTP 200 verified October 13, 2026).
- Added under Sports analytics & simulation at `#gm-universe-project`, with a direct Play GM Universe button, Real/Fantasy/Expansion modes, multi-season roster decisions, and browser save/backup information.
- Facts and React/TypeScript stack verified against the GM Game task and `outputs/nfl-gm-universe/README.md` and `package.json` in its local project. The game was created in September 2026 and is still being developed. Credit OpenAI Codex as the development tool; do not imply the scripted in-game assistant calls a generative AI service.
- The portfolio advertises the public browser edition; local Windows server addresses are not public game links. The addition originally brought the portfolio to eight projects; subsequent COOP projects bring the current count to ten.

## COOP midcycle addition — October 2026

- Final team presentation: https://docs.google.com/presentation/d/12Ejv_3VpvwvkiCUz3K-WH3WA_q3yYDZ-1jqGCinHbPI/edit?usp=drivesdk — `C686 Pod 3 Midcycle Project Slides - FINAL`, modified October 15, 2026. Read through the Drive connector; anonymous HTTP access returned the deck title and slide content on October 20, 2026. Sharing permissions were not changed.
- Project title: Security & Sentiment — How to Improve CTA Ridership. Card at `#coop-midcycle-project`, labeled as an October 2026 COOP team project. Credit Mikhael's own security-increase comparison and recommendations, while linking the team's presentation.
- Personal analysis source: `outputs/cta_security/findings_and_methods.txt` in the Coop midcycle project workspace. Validated 78,624 station-day records; 2,592 station-month aggregates reconciled with the official monthly dataset without differences. April–June reported rail crime fell from 743 to 524 (29.5%) year over year, while the Red-only growth advantage over comparison stations narrowed. These are descriptive findings, sensitive to station/comparison choices; do not claim a causal security or ridership effect.
- Python is grounded in the personal analysis script/notebook; Google Sheets, data preparation, and visualization are also documented in the team methodology. No client engagement with CTA or implemented policy impact is claimed.

## IVY capstone and resume update — November 25, 2026

- Previously approved source: `COOP Resume Final.pdf`, supplied by the user on November 25, 2026. Byte-for-byte identical to the December 10 approved file documented below: 98,204 bytes, SHA-256 `e9adc643ce29b718c2a8a860572ff746fce10342d4706e38e11704e5a97b3d01`. Rendered and checked as a one-page PDF with its embedded links retained.
- Aligned Scoop's role title and May–August 2025 dates, PlanYear's title and work descriptions, and COOP's education summary with this resume. Added the Google AI Professional Certificate and Google Data Analytics Professional Certificate under education. COOP was described as in progress at that time; the user subsequently confirmed completed status on December 10.
- IVY project at `#ivy-project`: a COOP capstone simulation, October–November 2026. The cohort compared four product lines; Mikhael's five-person pod focused on Premium Membership. His verified contribution covers Fitbit competitor research and synthesis of 50 reviews (25 per app store), feature and price comparisons, and recommendations. The team's broader IVY evidence comprised 1,000 Wellness Coach reviews. Do not attribute that entire dataset to Mikhael alone.
- Sources read from the user's Drive: `C686 Final Capstone Presentation` (modified November 24), `Cohort_ProductInvestmentMemo_v2` (November 23), and `IVY Improvement — Mikhael’s Fitbit Research & Presentation Brief` (November 16). The final direction is to defer Premium R&D while retaining existing coaching, then revisit after app reliability and verified paid-cohort measures are available. Earlier “Improve” drafts do not override the final recommendation.
- This was a learning simulation using public evidence, not a commissioned IVY engagement. Reviews are self-selected and do not establish paid status, churn, willingness to pay, clinical performance, or business impact. Conflicting score totals and unverified market/product claims are deliberately excluded from the portfolio summary.
- Final team presentation: https://docs.google.com/presentation/d/1gYA5kw4ZjN9cN5qXgk3YliMGUp4m-C8lVpz96Gwu0iw/edit?usp=drivesdk. Linked at the user's request, with a note that Google access may be required. Drive sharing remains unchanged; the deck has collaborator access rather than public sharing. IVY photographs can be added when supplied.
- Expanded analysis was verified against the final deck, `Pod3_IvyReviewTracker_v1` (spreadsheet ID `1fIHq1l5zwpP8od8FXA2Gw9ur_XHYytmDgerS2TvJfkI`), `[C686] [Pod 3] AI Disclosure Statement`, and `gemini_review_theme_prompts.txt`. The team used Gemini in Google Sheets to assign one primary theme and a Like, Mixed, or Dislike label, prioritizing review text over star ratings. Do not attribute a teammate's tagging implementation to Mikhael or imply measured classification accuracy.
- The workbook's `Data – 1,000 reviews!Q2:Q1001` contains 459 Dislike (45.9%), 224 Mixed (22.4%), and 317 Like (31.7%) labels. These are text-sentiment categories, distinct from the 619 reviews rated 1–3 stars (61.9%, rounded to 62%).
- Of those 619 low-rated reviews, tracking/sync accounts for 239 and bugs/data loss 149: 388/619 = 62.68%, rounded to 63%. Subscription/price accounts for 25/619, about 4%. Across all ratings, coaching/content averages 4.39/5 (41 reviews), versus tracking/sync 2.27/5 (298 reviews). Among 86 reviews mentioning subscriptions, 31 concern tracking and 23 price; subscription mentions do not verify paid status. These are descriptive, self-selected 2015–2026 reviews, not causal evidence or measured business outcomes.
- Removed the homepage's three metric counters at the user's request. Work-experience evidence remains in its relevant roles; no hero project count needs maintaining.
- The stylesheet URL includes a version query to refresh cached CSS for returning visitors. Bump it when changing styles so new HTML does not render with an older cached layout.

### Midcycle presentation media

- The user supplied `IMG_5199.HEIC` and `IMG_5182.MOV` for the CTA midcycle project on November 25, 2026. These belong under `#coop-midcycle-project`, not the IVY project.
- Photo: `assets/coop-midcycle-presentation.webp`, 1600 × 1200, 154,660 bytes. Preserves the complete composition and orientation.
- Video: `assets/coop-midcycle-presentation.mp4`, 1280 × 720, about 18 seconds, 3,440,435 bytes. Converted from iPhone HEVC/HLG to browser-compatible H.264/AAC with SDR tone mapping and fast-start metadata. Source files remain untouched.
- The player uses native controls, inline playback, a still poster, and `preload="none"`; no autoplay. The nearby caption describes the presentation topic. Media files omit original device metadata. Photos for the separate IVY project can be added when supplied.

## Resume verification — December 10, 2026

- Current user-approved source: `Mikhael Hilaly - COOP Resume with CTA (3).pdf`. One page, 98,000 bytes, SHA-256 `63174277e4b4383256d857cd8790bf48f43db95f98bad86909b71ec79915e2bc`. This corrected file supersedes the earlier `(1).pdf` and November resume. It removes “Expected” from COOP's December 2026 date and retains all five embedded links. All five public resume copies are byte-for-byte copies of the new file; no PDF content or links were rewritten.
- Updated the three remaining legacy URLs to serve the same approved PDF: `Hilaly_Mikhael_Spring_2026_Resume.docx.pdf`, `Hilaly_Mikhael_Spring_2026_Resume (2).pdf`, and `Hilaly, Mikhael Resume.pdf`. All five public resume paths now match. Preserve the old paths so previously shared links continue to work.
- All three site PDF buttons use `assets/Mikhael_Hilaly_Resume.pdf?v=20261210-corrected` to refresh caches for the replacement. The navigation's Resume anchor continues to lead to the resume section. The visible note records verification in December 2026.
- The user explicitly requested completed COOP status and the stronger CTA findings on the website, then supplied the corrected PDF. Both education and the on-page resume summary say “Completed December 2026,” and the PDF's date now agrees. The resume includes WBB and CTA projects rather than IVY.
- Added the resume's CTA findings to the project card: Sunday rail crime per trip was 61% higher than on weekdays, and 15 high-risk stations accounted for 42% of station crime. These support recommendations for Sunday patrols and prioritized staffing, not claims of implemented policy or causal effects. Existing data-validation, year-over-year findings, presentation link, media, and causality note remain.

## Contact form

The existing endpoint is `https://formspree.io/f/xanjbojz`. Native POST works without JavaScript. JavaScript adds an in-page status, duplicate-send prevention, and a timeout. A successful HTTP response is required before showing success or clearing the form. On failure, entered text stays available and the visitor can use the email link. Changes to the Formspree account or email delivery must be verified in that service; local validation does not prove inbox delivery.

## Future maintenance

This repository is the source of truth for continued development in Codex or any editor. Automated validation runs when code changes. It does not autonomously monitor new projects or revise career claims; future content updates should be grounded in the user's supplied material.
