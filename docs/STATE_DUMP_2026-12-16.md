# Governed Logic State Dump, December 16, 2026

Prepared by Grace for Paul André Couchoud, Wednesday December 16, 2026, about 6:45 AM ET.
Purpose: record what the team has before the shared VM is cleared or wiped (operating plan item 9). Nothing gets deleted until Paul has seen this file.

Method: read-only everywhere. Nothing was merged, deployed, published, deleted, or changed in DNS. No other bot was messaged. No secret value was read into this file or printed.
Operating plan checked on Drive: "Governed Logic Operating Plan - Current State (Dec 16 2026)", Google Doc ID 1Hb-f2B6XxecpO_2bvRCzyd3y1uoq201oJJF7PhmFin4 (owner Paul, not shared, created Dec 16 2026 6:17 AM ET).

All times are ET unless marked otherwise.

---

## 1. What is deployed live, per site

| Site | Host (from DNS and response headers) | DNS managed at | Live URL | Last change seen live | Source of the live site |
|---|---|---|---|---|---|
| governedlogic.com | WordPress.com (headers: host-header WordPress.com, x-hacker Automattic) | WordPress.com nameservers (ns1-3.wordpress.com) | https://governedlogic.com/ | HTTP Last-Modified Tue Dec 15 2026 2:04 PM ET | WordPress.com site 258633092. Not served from GitHub any more |
| groundworkhq.net | GitHub Pages (server: GitHub.com; apex A records 185.199.108-111.153) | Squarespace DNS | https://groundworkhq.net/ | Last-Modified Sun Dec 13 2026 11:50 AM ET | GovernedLogic/groundworkhq, main d3440a8 |
| followthechain.net | GitHub Pages | Squarespace DNS | https://followthechain.net/ | Last-Modified Sun Dec 6 2026 9:59 PM ET | GovernedLogic/governed-logic-follow-the-chain-net, main 84edd91 (Dec 6 2026 9:56 PM ET) |
| governedlogic.org | Squarespace forwarding (server: Squarespace, 301) to https://governedlogic.com | Squarespace DNS | https://governedlogic.org/ redirects to governedlogic.com | n/a | Forwarding only, no site of its own |
| governedlogic.net | Squarespace forwarding (301) to https://governedlogic.com | Squarespace DNS | https://governedlogic.net/ redirects to governedlogic.com | n/a | Forwarding only |

Notes:
- governedlogic.com is on WordPress.com and its DNS is on WordPress.com nameservers, not Squarespace. The four Squarespace DNS domains are groundworkhq.net, followthechain.net, governedlogic.org and governedlogic.net.
- The old GitHub repo GovernedLogic/GovernedLogic (main ea4f531, Nov 14 2026 9:11 AM ET) is the former GitHub Pages source of governedlogic.com. https://governedlogic.github.io/GovernedLogic/ still redirects to governedlogic.com, but the live pages now come from WordPress.
- The repo GovernedLogic/followthechain (main 5084793, "Delete CNAME", Dec 6 2026 9:15 PM ET) is not what serves followthechain.net: https://governedlogic.github.io/followthechain/ returns 404, while governedlogic.github.io/governed-logic-follow-the-chain-net/ redirects to followthechain.net.

### governedlogic.com pages (WordPress.com site 258633092)
36 published pages, 66 drafts. Front page is page 1204. Published pages:
/, /about/, /ai-safety/, /articles/, /articles/integrity-in-artificial-intelligence/, /articles/why-anything/, /concepts/, /concepts/governed-intelligence/, /concepts/governed-logic/, /concepts/governing-referent/, /concepts/sufficient-grounding/, /concepts/ultimate-grounding/, /faq/, /follow-the-chain/, /library/, /mechanism/, /mimicry/, /organization/, /principles/, /principles/being/, /principles/correspondence/, /principles/identity/, /principles/intelligibility/, /principles/logic/, /principles/meaning/, /principles/obligation/, /publication/, /research/, /sources/, /sources/alpha-and-omega-historical/, /sources/governed-intelligence/, /sources/governed-logic/, /sources/ultimate-grounding/, /the-argument/, /the-treatises/, /the-truth-with-paul/.
The sitemap also lists media attachment pages (banners, posters, video loops).
Checked live Dec 16 about 6:25 AM ET: /page-two/ returns 404, /principles/time/ returns 404, and /principles/ links seven domain pages (Being, Identity, Meaning, Logic, Correspondence, Intelligibility, Obligation), no Time.
Most of the 66 drafts are "STAGE 1129 ... (do not publish)" staging copies from Nov 29, plus older homepage drafts.

### groundworkhq.net pages
Single-page showcase at / plus the customer review area at /engagement/ (both 200). The live home page contains 35 visible "[PLACEHOLDER, PAUL APPROVAL REQUIRED]" strings (a 36th match sits inside an HTML comment).

### followthechain.net pages
Single argument page at / (title "Jesus Christ the Logos"), plus /llms.txt, /schema.jsonld, /context.jsonld, /sitemap.xml, /robots.txt, and /defects.json and /defects.schema.json. The two defects files are still live (200) and defects.json is marked "DRAFT_PENDING_PAUL", although the unmerged branches hide-defects-1210, nine-steps-1210 and ten-steps-1210 were made to stop publishing them.

---

## 2. Repositories and open branches

Seven repositories under the GitHub account GovernedLogic. Branch counts are as listed on GitHub on Dec 16 2026 about 6:25 AM ET.

| Repo | Visibility | Serves | main head | Branches | Open PRs |
|---|---|---|---|---|---|
| GovernedLogic/GovernedLogic | public | former governedlogic.com source (GitHub Pages era) | ea4f531 | 71 | 9 (#1, #3, #4, #8, #9, #15, #17, #27, #49) |
| GovernedLogic/groundworkhq | public | groundworkhq.net | d3440a8 | 4 | 0 |
| GovernedLogic/Groundwork | private | Groundwork app/software, not the live site | 7ea9c5e | 4 | 3 drafts (#1, #2, #3) |
| GovernedLogic/governed-logic-follow-the-chain-net | public | followthechain.net | 84edd91 | 5 | 0 |
| GovernedLogic/followthechain | public | not serving (404 on github.io) | 5084793 | 1 | 0 |
| GovernedLogic/dreamhome-systems | private | DreamHome SaaS | 7bde018 | 250 | 210 |
| GovernedLogic/harriet-os | private | Harriet OS | 8afe72d | 3 | 2 drafts (#1, #2) |

Highlights:
- groundworkhq: SIGHT's drafts wordmark-draft-1215 (f60fcc4) and poster-fix-1215 (91a9d1b) are both on GitHub, both branched from main d3440a8, neither has a PR, neither is merged. Both wait on Paul's go. The local clone /workspace/gw-layout-1212/repo holds the same two drafts under different commit SHAs (8c4f81b and 53d088c). The wordmark trees are identical; the poster commit changes the same single SVG file.
- GovernedLogic/GovernedLogic open PRs are all old (Aug to Nov 2026): #49 draft formal adjudication, #27 remove hero reasoning exhibit (pending Paul D-35), #17 archive /mechanism.html, #15 llms.txt direction, #9 and #8 Why Anything homepage, #4 recovery spec, #3 Harriet OS STOP baseline, #1 Governed Reasoner v0.
- dreamhome-systems has 250 branches and 210 open PRs (none draft), pushed as recently as Dec 16 2026 6:20 AM ET. 40 SCRUM branches have no open PR. One open PR head (SCRUM-25-check-unlinked-and-unnumbered-attempts-before-receipts, #250) is not in the branch list.
- Cursor's GitHub connection cannot see the private repos Groundwork, dreamhome-systems and harriet-os; they were read through the GitHub connector signed in as GovernedLogic.

### Box-only commits (exist on the VM, not found on GitHub)
Checked by asking GitHub for each commit. These would be lost if the VM is wiped unless bundled or pushed first (pushing needs Paul's yes):
- GovernedLogic/GovernedLogic: visual-layer-1210 da09cab (Dec 10 2026, "wp-theme: governed-logic 3.2.0 visual layer first pass (branch only, not deployed)") in /workspace/gl-visual-1210/repo; state-terminology-1201 31fe038 (Dec 1 2026, "state: record Paul's terminology, governing referent (not anchor)") in /workspace/sight-1201-ps; the Nov 14 to 15 local P0 branches in /workspace/gl-launch/ (p0-routing ded83ad, p0-railfooter2 01386a8, p0-railstyle 2a9aed8, p0-comments 1519702, p0-chainorder2 5bc9e7e and others).
- groundworkhq: landing-1209 5979143 and layout-draft-1212 f2356f7 in local clones.
- followthechain: ftc/staged-2026-11-10 020448f in /workspace/followthechain/staged-build.
- governed-logic-follow-the-chain-net: stage-derivation-1201 9899ccc in /workspace/ftc-build-1130; a local hide-defects-1210 07126a2 that differs from the pushed c793897.
- Eight small git bundles in /workspace (pr22-*.bundle, pr33-b3fd.bundle, state-oq1-*.bundle).
There are about 170 local git clones or worktrees under /workspace, many with uncommitted changes. Most are old checkouts and QA copies.

### Full branch lists

#### GovernedLogic (71 branches)

| Branch | Head | Last commit (ET) | What the head commit says | PR |
|---|---|---|---|---|
| **main** | ea4f531 | Nov 14 2026 9:11 AM ET | P0-3: handoff comments never reach deployed HTML (bf12b11) (#55) | none |
| automation/final-usability-2026-10-01 | 04d062a | Oct 1 2026 2:27 AM ET | Clarify company identity on homepage | none |
| backup-before-new-landing-2026-08-18 | d487b2f | Jun 24 2026 1:24 PM ET | Correct Fort Corloran address spelling | none |
| baseline/v18-origin | 9ebbf77 | Sep 22 2026 11:35 PM ET | Clarify that a halt is a decision to stop | none |
| biography-presentation-pass | 69c99db | Sep 30 2026 11:51 PM ET | Add source-backed homepage clarity layout | none |
| business-update-v19-2 | 95284ba | Sep 23 2026 5:54 PM ET | Stage business direction on v19.1 while preserving the opening | none |
| cleanup/canonical-front-door | 36e3487 | Oct 3 2026 3:07 AM ET | Make problem-first homepage sequence canonical | none |
| codex/website-readability-fix-2026-10-10 | 620fc0e | Oct 10 2026 6:56 AM ET | Keep contrast fix from overriding opening typography | none |
| codex/website-release-guards-2026-10-12 | e1f001d | Oct 12 2026 5:25 AM ET | Make visual evidence reproducible and traceable | #7 merged draft |
| content/why-anything-homepage-2026-10-14 | 0d8d53c | Oct 14 2026 10:41 AM ET | Draft Why Anything grounding argument on homepage for review | #8 open draft |
| design/monochrome-architecture-2026-10-18 | 49b64dd | Oct 18 2026 5:09 PM ET | Align reasoning flow arrows with the mobile chain | #12 merged |
| docs/finalize-prd-approval-2026-10-25 | 3172745 | Oct 25 2026 8:52 AM ET | docs: finalize approved PRD status | #21 merged |
| docs/project-state-grok-reconciliation-2026-10-24 | c786728 | Oct 24 2026 5:04 PM ET | docs: record Harriet's relayed role refinement and planned homepage PR in PROJECT_STATE.txt | #14 merged |
| docs/reconcile-governedlogic-prd-2026-10-25 | 6e1886b | Oct 25 2026 8:42 AM ET | docs: map load-bearing treatise distinctions | #20 merged |
| draft/formal-adjudication-2026-11-04 | fe17d62 | Nov 4 2026 7:04 AM ET | Document formal grounding and referent-preserving identity adjudication | #49 open draft |
| experience-shell-v1 | 734f228 | Oct 5 2026 2:10 AM ET | Finish native opening with continuous particle transformation and safe lifecycle | none |
| feat/archive-mechanism-page | 011a970 | Oct 24 2026 5:26 PM ET | Expect 20 library records after /mechanism.html leaves the public build. | #17 open |
| feat/homepage-reorder-web066 | 18ed088 | Oct 24 2026 5:20 PM ET | Homepage: move upstream-problem section before architecture (WEB-066/067). Renumber 02/03 only; no copy changes. CNAME and routing untouched. | #16 merged |
| feat/web-pr19-intelligence-downstream | 56a2abf | Oct 25 2026 8:03 AM ET | Add the blue "Intelligence is downstream." line to section 01. | #19 merged |
| feat/web151-chain-one-line | 5877106 | Oct 25 2026 5:32 AM ET | WEB-151: restore desktop columns and raise phone chain type | #18 merged |
| fix/build-repair-revert-ee10b51 | 491b6e3 | Oct 24 2026 7:38 AM ET | Revert ee10b51: restore render_site.py to f70c06e (fixes failed build). CNAME and routing untouched. | #13 merged |
| gl-launch/overnight-2026-11-10 | 1d5e4c4 | Nov 11 2026 7:03 AM ET | Launch the overnight governedlogic.com build | #50 merged |
| gl-nodates-5a27cc3 | 7c84919 | Nov 12 2026 2:35 PM ET | Remove machine dates from the sitemap and JSON-LD (5a27cc3), tests | #53 merged |
| gl-ui/brand-2032-2026-11-11 | 4b7cda8 | Nov 12 2026 10:22 AM ET | PR 52 gated 1243f2f: v13.spec.mjs | #52 merged |
| gl-ui/overhaul-2026-11-11 | a96431c | Nov 11 2026 3:43 PM ET | Art tests: assert art hidden per spec (Paul 2026-11-11) | #51 merged |
| harriet-stop/2026-08-30-grounding-spine | f3526bc | Aug 30 2026 9:41 AM ET | Capture Aug 30 grounding and representation STOP thread | #3 open draft |
| mom-opening-fix | f122202 | Oct 1 2026 2:45 AM ET | Keep protected opening functional after architecture chain removal | none |
| p0-1-reveal-535de72 | e8eae43 | Nov 14 2026 7:01 AM ET | P0-1: principle and homepage text visible by default, reveal only after JS arms it, with an opacity 0 guard (535de72) | #54 merged |
| p0-3-handoff-bf12b11 | ad0e62d | Nov 14 2026 8:55 AM ET | P0-3: Handoff, TODO and FIXME comments never reach deployed HTML, with a build guard (bf12b11) | #55 merged |
| prototype/governed-reasoner-v0 | d02c875 | Aug 8 2026 8:16 AM ET | Add governed reasoner v0 demo | #1 open draft |
| prototype/pagination-snap | b80ed59 | Oct 1 2026 12:40 AM ET | Record pagination prototype interaction evaluation | none |
| recovery/release-candidate-2026-10-18 | 4adf677 | Oct 18 2026 11:51 AM ET | Preserve release guard executable mode | #10 merged |
| recovery/substantive-site-2026-10-18 | 8f6990b | Oct 18 2026 4:06 PM ET | Inspect expanded FAQ answers in responsive browser checks | #11 merged |
| review/home-architecture-20260927 | 67d55fa | Sep 26 2026 9:49 PM ET | Add foundational Governed Logic statement and Logos hinge | none |
| review/truth-governed-homepage-2026-10-14 | d891268 | Oct 14 2026 10:41 AM ET | Stage Why Anything and AI integrity on homepage for review | #9 open draft |
| review/v17-separated | 58cdd9c | Sep 26 2026 9:43 PM ET | Map intelligence to the six constitutive principles | #5 merged |
| review/v20-intelligence-architecture | 67eed2d | Sep 26 2026 9:43 PM ET | Clarify homepage intelligence architecture | none |
| rollback-before-new-brand-landing-20260818 | d487b2f | Jun 24 2026 1:24 PM ET | Correct Fort Corloran address spelling | none |
| source/canonical-publishing | 8eb3612 | Sep 23 2026 7:48 PM ET | Replace failed navigation requirements with the human experience contract | none |
| state/llms-txt-direction | b193bb1 | Oct 24 2026 6:52 PM ET | docs(state): merge main 2c35350; record QA live verification of PR #16; remove stale pre-merge status | #15 open |
| super-pass-one | f14c9d8 | Oct 1 2026 4:51 AM ET | Reconstruct shared blue violet visual system | none |
| super-pass-one-integration | fa73a32 | Oct 1 2026 4:56 AM ET | Externalize protected opening bootstrap | none |
| v10.10/about-bio-restore | 0fecfd7 | Oct 26 2026 12:09 AM ET | coverage: drop stale /about/ 'Why Anything and Alignment' row (L-BIO-1) | #34 merged |
| v10.10/ci | f283690 | Oct 25 2026 1:10 PM ET | Merge v10.10/tests into v10.10/ci | #24 merged |
| v10.10/deploy-hotfix | 42c1fb2 | Oct 25 2026 1:41 PM ET | Drop pages-deploy concurrency from the live check. | #29 merged |
| v10.10/design-overhaul | f835d65 | Oct 25 2026 5:08 PM ET | V10.10: keep twelve opening frames inside the 3.4s intro. | #28 merged |
| v10.10/front-door | abf8bb8 | Oct 25 2026 11:04 AM ET | Merge branch 'v10.10/tests' into v10.10/front-door | #26 merged |
| v10.10/hero-exhibit | c04c4dc | Oct 25 2026 7:39 PM ET | Merge origin/main into v10.10/hero-exhibit | #27 open |
| v10.10/hero-narrative | 4336a8e | Oct 28 2026 7:03 AM ET | Merge remote-tracking branch 'origin/main' into v10.10/hero-narrative | #35 merged |
| v10.10/hotfix-listing-buttons | 0140f27 | Oct 25 2026 7:56 PM ET | V10.10: style the listing buttons like the cards. | #32 merged |
| v10.10/listings-buttons | 47d6a96 | Oct 25 2026 5:39 PM ET | Merge branch v10.10/overhaul-followup into v10.10/listings-buttons. | #31 merged |
| v10.10/overhaul-followup | 38cb3cb | Oct 25 2026 7:25 PM ET | V10.10: convert publication listings to buttons (#31) | #30 merged |
| v10.10/repo-hygiene | 532e3eb | Oct 25 2026 5:23 PM ET | Merge origin/main into v10.10/repo-hygiene | #25 merged |
| v10.10/state-oq1 | db3e023 | Oct 27 2026 4:16 PM ET | PROJECT_STATE: Paul signs #34 and #35 (17:14-17:15 EDT); QA PASS, ready to merge | #33 merged |
| v10.10/state-roles | 63ec3a1 | Oct 25 2026 7:15 PM ET | Freeze gate Rule 5: QA verify-only; Governor posts QA verdicts | #22 merged |
| v10.10/tests | 26f944b | Oct 25 2026 1:10 PM ET | Capture crawler noindex meta in the page record. | #23 merged |
| v11/design-2026-10-31 | 2b16257 | Nov 1 2026 2:54 AM ET | [WEB-227 FIFTH] QA-8: header About is mockup-provisional, not existing-site | #36 merged |
| v12/deploy-fix-2026-11-01 | 831630f | Nov 1 2026 10:24 AM ET | Fix deploy: stop node-checking scripts no longer published (retired in L1) | #38 merged |
| v12/site-wide-2026-11-01 | cc71761 | Nov 1 2026 6:39 AM ET | [WEB-227 SIXTH] Playwright: inner-page title band, full-width footer, Sources URLs and mechanism button gap | #37 merged |
| v13.1/supporting-fix-2026-11-01 | f61cbe4 | Nov 1 2026 7:49 PM ET | [WEB-227 SIXTH] v13.1: correct the Supporting lines on Logic, Intelligibility, Obligation (Paul 7:48 PM ET Nov 1 (via Governor, verified)) | #40 merged |
| v13/align-depth-machine-2026-11-01 | 75c6679 | Nov 1 2026 5:32 PM ET | [WEB-227 SIXTH] Remove approval dates and the dated checklist line (Paul 5:29 PM ET Nov 1 (via QA/Governor, verified)) | #39 merged |
| v14.1/line441-nits-2026-11-02 | 6697e5d | Nov 2 2026 5:25 PM ET | [WEB-227 SIXTH] v14.1: search index has no dates (Paul 2026-11-01 16:50 "No dates should be listed") | #42 merged |
| v14.2.1/caption-fix-2026-11-02 | 716bee0 | Nov 2 2026 7:03 PM ET | [WEB-227 SIXTH] v14.2.1: homepage captions off by default, video named by the h1 (Grace relay 6:56 PM Nov 2 v14.2.1 caption fix) | #44 merged |
| v14.2.2/video-v2-2026-11-02 | 907729d | Nov 2 2026 7:30 PM ET | [WEB-227 SIXTH] v14.2.2: homepage video v2 media, cache-busted src (Grace relay 7:23 PM Nov 2, Paul 7:08 PM approval) | #45 merged |
| v14.2.3/video-v3-voice-2026-11-03 | 4c375c6 | Nov 3 2026 8:17 AM ET | [WEB-227 SIXTH] v14.2.3: homepage video v3 voice, media-only swap (Grace relay 8:16 AM Nov 3) | #46 merged |
| v14.2/home-video-2026-11-02 | db1d280 | Nov 2 2026 6:24 PM ET | [WEB-227 SIXTH] v14.2: homepage video band (Paul 2026-11-02 18:08 voice call) | #43 merged |
| v14.3/no-captions-v4-video-2026-11-03 | fb97986 | Nov 3 2026 9:06 AM ET | [WEB-227 SIXTH] v14.3: homepage video v4 images, revert home.css comment (Grace relay 9:06 AM Nov 3) | #47 merged |
| v14.4/refresh-2026-11-03 | 3e5080d | Nov 3 2026 12:33 PM ET | v14.4: margin line stays in the margin and under the header, signature script ?v= key, gl-cool wiring (QA pre-gate B1, N1, N2) | #48 merged |
| v14/design-rollout-2026-11-01 | 3d32ebf | Nov 1 2026 11:29 PM ET | v14: check-parity reads og PNGs with stdlib (CI runner has no Pillow); same checks (Paul 2026-11-01 23:27 "Get the damn push out now") | #41 merged |
| work/website-recovery-spec-v0.1 | b82ca15 | Sep 4 2026 10:38 PM ET | Add review-only website recovery and architecture specification | #4 open draft |
| workshop/homepage-content-ux-2026-10-02 | 7fcb4db | Oct 2 2026 4:05 AM ET | Retire checklist as active website authority | none |

#### groundworkhq (4 branches)

| Branch | Head | Last commit (ET) | What the head commit says | PR |
|---|---|---|---|---|
| **main** | d3440a8 | Dec 13 2026 11:50 AM ET | Publish groundworkhq.net layout baseline (mint accent, SVG video slot posters) | none |
| f10/dreamhome-data-2026-11-12 | b636b79 | Nov 12 2026 3:42 AM ET | F10: DreamHome Groundwork data, approved by Paul 2026-11-12 3:17 AM ET | none |
| poster-fix-1215 | 91a9d1b | Dec 15 2026 1:37 PM ET | Draft: make Slot 01 hero poster text readable (SVG only, same text) | none |
| wordmark-draft-1215 | f60fcc4 | Dec 15 2026 1:17 PM ET | Draft: refine GROUNDWORK header wordmark (styling only, no copy change) | none |

#### Groundwork (4 branches)

| Branch | Head | Last commit (ET) | What the head commit says | PR |
|---|---|---|---|---|
| **main** | 7ea9c5e | Oct 31 2026 10:52 AM ET | Groundwork a88dc30 | none |
| feature/dreamhome-command-center-2026-11-03 | 6221726 | Nov 3 2026 8:10 AM ET | Track command center review gate | none |
| ops/git-guardrails-2026-11-05 | bf657ee | Nov 5 2026 8:34 PM ET | ci: add read-only static checks for Groundwork pull requests | none |
| review/groundwork-data-logo-2026-11-01 | 9407715 | Nov 1 2026 4:06 AM ET | Stage DreamHome gauges, weekly notes and approved Groundwork logo | none |

#### governed-logic-follow-the-chain-net (5 branches)

| Branch | Head | Last commit (ET) | What the head commit says | PR |
|---|---|---|---|---|
| **main** | 84edd91 | Dec 6 2026 9:56 PM ET | Add a GitHub Actions Pages workflow that publishes only the public site allowlist after Validate passes | none |
| build/ftc-d5e1b7b | 4ba0ff9 | Dec 1 2026 7:04 AM ET | Stage Paul's formal derivation as the governing framework (not approved for release, nothing live until Paul signs off) | none |
| hide-defects-1210 | c793897 | Dec 10 2026 6:27 AM ET | Stop publishing defects.json and defects.schema.json from the Pages allowlist; both files stay in the repo | none |
| nine-steps-1210 | d4f64a8 | Dec 10 2026 6:29 AM ET | Remove the defects.json and defects.schema.json links from index.html and fail Validate if index.html references them | none |
| ten-steps-1210 | 35c657b | Dec 10 2026 2:49 PM ET | Remove the two defects entries from sitemap.xml, make Validate reject defects URLs there, and pin the source spine and restore the retired-term scan | none |

#### followthechain (1 branches)

| Branch | Head | Last commit (ET) | What the head commit says | PR |
|---|---|---|---|---|
| **main** | 5084793 | Dec 6 2026 9:15 PM ET | Delete CNAME | none |

#### harriet-os (3 branches)

| Branch | Head | Last commit (ET) | What the head commit says | PR |
|---|---|---|---|---|
| **main** | 8afe72d | Sep 4 2026 7:04 AM ET | Route Governed Logic v0.4 promotion provenance | none |
| harrietos-v0.2-constitutional-baseline | 7eec5c4 | Jun 16 2026 8:56 AM ET | Update Codex instructions for v0.3 signal-first workflow | #1 open draft |
| ops/git-standard-2026-11-05 | fd36eab | Nov 5 2026 8:36 PM ET | docs: link centralized Git operating standard | #2 open draft |

#### dreamhome-systems (250 branches, private)

| Branch | Head | Open PR |
|---|---|---|
| **main** | 7bde018 | none |
| SCRUM-12-current-inquiry-membership | 8c3e47b | #43 |
| SCRUM-12-keep-active-rehearsal-sessions-isolated | 2c48c77 | #93 |
| SCRUM-12-keep-the-selected-account-on-a-sign-in-retry | 7597e5b | #157 |
| SCRUM-12-preview-sessions | 7d84d6a | none |
| SCRUM-12-scope-history-to-company | 257eec0 | #66 |
| SCRUM-12-stop-ambiguous-company-access-before-recovery | 9daf629 | #150 |
| SCRUM-13-company-settings | 3fc6406 | none |
| SCRUM-13-confirm-actual-company-name-change | d9e214b | #94 |
| SCRUM-13-keep-old-settings-from-overwriting-a-restored-zone-or-name | 5b183df | #238 |
| SCRUM-13-keep-revoked-access-from-returning-on-replay | 04a722b | #232 |
| SCRUM-13-protect-open-settings | 7416ffa | none |
| SCRUM-14-identify-the-job-at-each-inquiry-shortcut | 0706b67 | #166 |
| SCRUM-14-job-at-a-glance | f31d6b0 | #42 |
| SCRUM-14-keep-inquiry-values-readable-at-larger-text | 52cc537 | #109 |
| SCRUM-14-keep-phone-callback-list | 9c969d7 | #68 |
| SCRUM-14-missed-call-return | c91a705 | none |
| SCRUM-14-mobile-evidence | 3b3f467 | none |
| SCRUM-14-open-a-single-callback-above-the-filters | 84e0284 | #142 |
| SCRUM-14-open-saved-decision-and-outcome | 791f2c8 | #83 |
| SCRUM-14-recover-a-form-after-sign-in-changes | 1b0b2f6 | #106 |
| SCRUM-14-show-phone-appointment-list | 2f92bbc | #61 |
| SCRUM-15-contact-details | 9592199 | none |
| SCRUM-15-identify-callback-job | 53aa8e9 | #48 |
| SCRUM-15-repeat-save | f1a0b37 | none |
| SCRUM-15-require-visible-job-evidence | 3344cfe | #84 |
| SCRUM-15-return-manual-intake-to-the-selected-work-queue | b7b5365 | #133 |
| SCRUM-15-show-origin-on-inquiry-list | a8c660d | #98 |
| SCRUM-16-check-receipt-in-activity | f4897bc | #73 |
| SCRUM-16-diagnostic-fields | 678df9a | none |
| SCRUM-16-form-delivery | 8231d09 | none |
| SCRUM-16-keep-form-diagnostics-with-the-original-company | 0731999 | #119 |
| SCRUM-16-verify-delivery-identities-before-replay | 29f7a8e | #118 |
| SCRUM-16-verify-form-source-contract | 0f4c621 | #78 |
| SCRUM-16-verify-replay-evidence | 4dea0ca | #41 |
| SCRUM-16-withhold-ambiguous-form-delivery-receipts | 431e33f | #136 |
| SCRUM-17-compare-later-calls-with-the-follow-up-closure | 530ff3b | #231 |
| SCRUM-17-distinguish-repeat-calls-from-inquiries | f90c419 | #89 |
| SCRUM-17-explain-calls-in-the-same-minute-as-closure | 2ce24ac | #247 |
| SCRUM-17-link-repeat-calls-to-the-current-correction | 33b275d | #221 |
| SCRUM-17-match-call-history-to-the-current-inquiry | 580d4f2 | #153 |
| SCRUM-17-place-calls-between-booking-entries | 19f3afc | #212 |
| SCRUM-17-recover-missing-call-times | f2e027e | #77 |
| SCRUM-17-return-from-source-to-exact-call | 0e11d15 | #204 |
| SCRUM-17-show-call-and-intake-times-in-offline-review | 7cad639 | #206 |
| SCRUM-17-show-call-time-apart-from-inquiry-arrival | 4234ad1 | #134 |
| SCRUM-17-show-which-calls-came-after-closure | 78da55e | #159 |
| SCRUM-17-synthetic-call-history | 7e63135 | none |
| SCRUM-17-trace-call-and-campaign-sources | 081d33e | #74 |
| SCRUM-17-trace-repeat-calls-on-jobs-missing-intake-evidence | b63ccc8 | #222 |
| SCRUM-18-compare-the-site-before-acting-on-a-callback | 193c0ce | #163 |
| SCRUM-18-find-unfinished-follow-up | a3a54b8 | #44 |
| SCRUM-18-follow-up | e86eabb | none |
| SCRUM-18-follow-up-time-zone | 1cef64e | none |
| SCRUM-18-keep-a-reviewed-call-before-follow-up-closure | d540ed6 | #242 |
| SCRUM-18-keep-schedule-retries-unambiguous | 162af86 | #199 |
| SCRUM-18-keep-the-right-queue-after-invalid-times | 171ffb4 | #111 |
| SCRUM-18-open-the-queue-containing-the-job | 7e2bfa6 | #99 |
| SCRUM-18-preserve-schedule-from-follow-up | 9c45b85 | #191 |
| SCRUM-18-preserve-the-project-reviewed-at-assignment | db73f1a | #113 |
| SCRUM-18-protect-callback-order-when-the-clock-reverses | 2073a20 | #229 |
| SCRUM-18-protect-the-callback-when-another-call-arrives | 0b464a2 | #158 |
| SCRUM-18-recheck-owner-access-when-saving-a-callback | 5486291 | #143 |
| SCRUM-18-retain-project-evidence-on-completed-callbacks | 6468284 | #122 |
| SCRUM-18-return-to-work-after-edits | cc865ef | #70 |
| SCRUM-18-return-to-work-from-saved-job-panels | d092985 | #201 |
| SCRUM-18-show-campaigns-beside-callbacks-in-work | b6e6fb5 | #124 |
| SCRUM-18-source-evidence-from-open-work | 1e7454a | #75 |
| SCRUM-18-surface-calls-newer-than-a-closed-follow-up | 9b87b59 | #154 |
| SCRUM-18-verify-callback-owner-before-retry | 2a45de4 | #205 |
| SCRUM-18-verify-callback-project | 4406f90 | #55 |
| SCRUM-19-compare-qualified-service | bdaee43 | #57 |
| SCRUM-19-preserve-reviewed-project | 9af41a7 | #49 |
| SCRUM-19-qualification | 6c6a207 | none |
| SCRUM-19-review-current-project | 86c987f | none |
| SCRUM-20-appointment-staffing | dbef420 | none |
| SCRUM-20-appointments | bf98615 | none |
| SCRUM-20-check-project-before-saving | 84f944e | #51 |
| SCRUM-20-distinguish-rescheduled-visit-times | 1dc48eb | #186 |
| SCRUM-20-edit-saved-times | 8ad9f86 | none |
| SCRUM-20-find-assigned-visits | ec5971d | #60 |
| SCRUM-20-keep-conflicting-visit-drafts-off-new-revisions | b540b1a | #190 |
| SCRUM-20-keep-name-verification-on-appointment-links | b16e3d3 | #123 |
| SCRUM-20-keep-old-rebooking-forms-stale-after-clock-changes | ba0fc27 | #223 |
| SCRUM-20-match-attendance-by-visit-and-instant | f79ef85 | #170 |
| SCRUM-20-recover-rebooked-appointment | c0d1152 | #95 |
| SCRUM-20-return-from-staffing-warning | 4190d76 | #82 |
| SCRUM-20-review-current-appointment-staffing-before-saving | ff0b0eb | #148 |
| SCRUM-20-review-new-attendance-before-changing-a-visit | dea6779 | #131 |
| SCRUM-20-review-zone-before-cancelling-a-visit | 874ed12 | #101 |
| SCRUM-20-trace-the-inquiry-from-a-scheduled-visit | 88d10ef | #147 |
| SCRUM-21-appointment-start-check | 673bdfd | none |
| SCRUM-21-attendance-evidence | 1605502 | none |
| SCRUM-21-keep-booked-project | e6ecb7f | #52 |
| SCRUM-21-outcomes | be1cd3c | none |
| SCRUM-21-preserve-booking-evidence-with-unreadable-times | c467a62 | #194 |
| SCRUM-21-preserve-booking-order-before-saving-revisions | 59ba59f | #234 |
| SCRUM-21-protect-currency-and-decision-retries | a9d0e3d | #209 |
| SCRUM-21-rehearse-one-missed-call-to-one-booking | 6e8eab0 | #100 |
| SCRUM-21-return-from-booking-to-each-adjacent-call | 73295cf | #213 |
| SCRUM-21-withhold-mismatched-currency-totals | be2abcc | #108 |
| SCRUM-22-align-evidence-times | 5ee904c | #59 |
| SCRUM-22-carry-call-evidence-into-full-inquiries | 92f8ed1 | #132 |
| SCRUM-22-check-source-clock-before-committing | 03e3bf5 | #215 |
| SCRUM-22-check-the-call-record-from-source-evidence | d3dfa00 | #117 |
| SCRUM-22-compare-call-source-at-intake | 19a7558 | #81 |
| SCRUM-22-distinguish-ad-edits-in-work-and-history | 8d716a1 | #171 |
| SCRUM-22-distinguish-call-time-from-a-source-correction | 2660ba4 | #164 |
| SCRUM-22-distinguish-legacy-form-review-from-source-edits | 21e659d | #225 |
| SCRUM-22-form-receipt-attribution | 732ea82 | none |
| SCRUM-22-identify-the-job-at-source-evidence | a54bab8 | #160 |
| SCRUM-22-inquiry-source | bc2562d | none |
| SCRUM-22-keep-invisible-labels-out-of-source-counts | 1267fae | #92 |
| SCRUM-22-link-a-call-to-its-original-unchanged-inquiry-source | 3d27d29 | #239 |
| SCRUM-22-open-the-source-entry-on-file-before-a-call | 152532e | #174 |
| SCRUM-22-preserve-first-booking-source-bookmarks | 9850b3c | #183 |
| SCRUM-22-recheck-the-job-before-changing-source | cdb6e77 | #172 |
| SCRUM-22-recorded-source-evidence | e797131 | none |
| SCRUM-22-return-from-source-to-booking-entry | ac7fc67 | #203 |
| SCRUM-22-review-conflicting-ad-and-project-fields | 6cc98d5 | #210 |
| SCRUM-22-separate-ad-and-source-timing-for-each-call | cb6cb20 | #165 |
| SCRUM-22-separate-form-delivery-from-call-attribution | 218bbd2 | #120 |
| SCRUM-22-show-hidden-source-characters | 8095286 | #53 |
| SCRUM-22-show-original-campaign-after-a-source-review | adb41b4 | #104 |
| SCRUM-22-trace-the-source-recorded-with-each-booking | 2a8c9a8 | #181 |
| SCRUM-23-campaign-and-call-evidence-in-reports | 7fe9e75 | #76 |
| SCRUM-23-compare-booked-jobs-and-attached-calls-by-source | 74e7e98 | #227 |
| SCRUM-23-compare-inquiry-sources-against-call-records | 3a147e6 | #178 |
| SCRUM-23-compare-other-sources-without-resetting-dates | efb3836 | #116 |
| SCRUM-23-distinguish-campaign-edits-from-source-changes | dde2f7f | #139 |
| SCRUM-23-distinguish-equivalent-looking-referral-names | 02f00f6 | #129 |
| SCRUM-23-distinguish-report-jobs | 09b6ccc | #45 |
| SCRUM-23-follow-up-by-campaign | 0ee2cfb | #87 |
| SCRUM-23-identify-the-inquiry-before-report-actions | 1a96e8e | #137 |
| SCRUM-23-identify-the-saved-job-before-a-retry | 1fb8773 | #155 |
| SCRUM-23-keep-report-after-an-edit | 71ecd56 | #64 |
| SCRUM-23-keep-the-report-selection-with-its-contributors | 19b5376 | #162 |
| SCRUM-23-keep-the-signed-job-beside-a-corrected-inquiry | 55f5a6e | #110 |
| SCRUM-23-name-appointment-and-booking-counts | 6514863 | #69 |
| SCRUM-23-open-bookings-with-attached-calls | 5ed87ab | #235 |
| SCRUM-23-preserve-empty-source-filter | e021c79 | #50 |
| SCRUM-23-read-booked-value-from-the-source-count | 224ae75 | #105 |
| SCRUM-23-retain-campaign-timing-after-a-channel-correction | b930d5b | #145 |
| SCRUM-23-retain-report-count-through-filter-changes | f0e7fac | #184 |
| SCRUM-23-retain-reviewed-report-filters-for-reversed-dates | e7ebaf1 | #236 |
| SCRUM-23-retain-source-timing-after-a-booking-revision | e84bdad | #121 |
| SCRUM-23-return-from-uncertain-calls-to-the-current-booking | 9ca50b4 | #249 |
| SCRUM-23-return-to-the-report-after-rejected-edits | 4bffc2a | #176 |
| SCRUM-23-sales-report | 556d77f | none |
| SCRUM-23-separate-form-delivery-from-old-source-filters | 40aa6af | #219 |
| SCRUM-23-show-campaign-changes-with-source-corrections | 6c3c90e | #193 |
| SCRUM-23-show-the-inquiry-source-at-the-latest-dated-call | 9eea13f | #245 |
| SCRUM-23-show-unstaffed-visits-in-source-reports | 3ac365e | #151 |
| SCRUM-23-signal-conflicting-booking-clocks | dfb1b54 | #202 |
| SCRUM-23-source-label-clarity | 518d8e3 | none |
| SCRUM-23-trace-inquiries-with-calls-from-reports | 1c46cf6 | #168 |
| SCRUM-23-trace-origin-from-filtered-results | 621cc78 | #97 |
| SCRUM-23-verify-ties-across-booking-revisions | 59cc0d6 | #198 |
| SCRUM-24-import-write-checks | 427e819 | none |
| SCRUM-24-isolate-active-import-previews | 8f33200 | #85 |
| SCRUM-24-keep-reviewed-source-on-import-results | b222779 | #208 |
| SCRUM-24-keep-staff-source-authority | 3055adb | #47 |
| SCRUM-24-recheck-all-exported-rows-before-applying | 7dab67e | #114 |
| SCRUM-24-recheck-reviewed-project-for-imported-sources | aff6adf | #185 |
| SCRUM-24-resume-an-expired-single-source-review | 2eb0ecd | #237 |
| SCRUM-24-return-rejected-sources-to-their-handoff | 609bbff | #173 |
| SCRUM-24-review-local-source | 6813f18 | none |
| SCRUM-24-review-one-source-link | 2bafe0e | #62 |
| SCRUM-24-reviewed-exchange | 7c5e2f6 | none |
| SCRUM-25-check-timestamps-throughout-the-retry-history | 31e85ad | #141 |
| SCRUM-25-distinguish-attempted-and-retry-sources | 5cc8731 | #115 |
| SCRUM-25-handoff-recovery | 6d479a4 | none |
| SCRUM-25-link-receipt-to-original-source-and-time | 87b07ea | #207 |
| SCRUM-25-recoverable-refusal | e818730 | none |
| SCRUM-25-return-to-handoff-from-source-evidence | 09057e5 | #218 |
| SCRUM-25-return-to-the-reviewed-handoff | e5df6ab | #156 |
| SCRUM-25-review-source-revision | 16d120a | none |
| SCRUM-25-verify-attempt-history | ccad4c9 | #63 |
| SCRUM-25-verify-company-and-source-before-a-handoff | aed4f1d | #241 |
| SCRUM-25-verify-each-handoff-state-and-result | 79b2bf0 | #217 |
| SCRUM-25-verify-each-simulated-handoff-operator | 8252531 | #138 |
| SCRUM-25-verify-retried-source-evidence | c0cb725 | #86 |
| SCRUM-25-verify-simulator-receipts | 7d73688 | #46 |
| SCRUM-25-withhold-ambiguous-handoff-receipts | 0c821d0 | #167 |
| SCRUM-26-support-route | 02ec4f6 | none |
| SCRUM-27-check-project-evidence-against-the-review-time | 0522dc4 | #169 |
| SCRUM-27-check-recovered-schema | d0dd51e | #56 |
| SCRUM-27-check-restored-follow-up-times | 0db815e | #90 |
| SCRUM-27-check-restored-reasons-rules-and-authors | 15ea8bc | #179 |
| SCRUM-27-check-restored-report-views | 0981f6f | #102 |
| SCRUM-27-check-restored-settings-and-callback-write-keys | 3ea9df2 | #226 |
| SCRUM-27-check-restored-staff-before-a-new-review | 7f04676 | #233 |
| SCRUM-27-check-the-appointment-revision-at-each-outcome | 0124917 | #175 |
| SCRUM-27-keep-project-and-qualification-revisions-in-time-order | ac947d9 | #243 |
| SCRUM-27-preserve-callback-ownership-on-restore | 87a1cba | #128 |
| SCRUM-27-preserve-follow-up-order-on-restore | 9924f56 | #230 |
| SCRUM-27-prevent-duplicate-project-links-from-doubling-sales | 1b4bddd | #146 |
| SCRUM-27-protect-project-and-visit-save-times | 32f0241 | #216 |
| SCRUM-27-protect-restored-source-and-project-history | 9fbd78d | #103 |
| SCRUM-27-recovery-rehearsal | c9f8c87 | none |
| SCRUM-27-reject-repeated-history-and-detached-attendance | e8b2655 | #161 |
| SCRUM-27-restore-company-scoped-call-and-campaign-evidence | d8560c9 | #144 |
| SCRUM-27-validate-each-decision-and-outcome-result | 36c1d1b | #192 |
| SCRUM-27-validate-restored-appointment-actions | 99e7b4e | #196 |
| SCRUM-27-verify-appointment-location-and-attribution | 5336a64 | #211 |
| SCRUM-27-verify-copied-settings-events | 396fbd8 | #189 |
| SCRUM-27-verify-instructions-through-callback-history | e54d9ef | #177 |
| SCRUM-27-verify-recovered-report-dates | 95ddb1d | #96 |
| SCRUM-27-verify-restored-appointments | aff40fc | #67 |
| SCRUM-27-verify-restored-job-history | a1f0e25 | #79 |
| SCRUM-27-verify-restored-source-and-project-evidence | 49a257d | #200 |
| SCRUM-27-verify-save-order-within-each-restored-visit | b86e63a | #224 |
| SCRUM-27-verify-simulated-call-evidence-before-recovery | 7122e2f | #135 |
| SCRUM-27-verify-source-correction-order | c7ef052 | #195 |
| SCRUM-27-verify-staff-edits-against-intake-and-booking-history | b7ef2d3 | #248 |
| SCRUM-27-verify-the-subject-of-restored-role-changes | 25254de | #127 |
| SCRUM-28-connect-call-activity-and-observations | 590e8bc | #188 |
| SCRUM-28-distinguish-repeated-hours | 5348475 | #72 |
| SCRUM-28-identify-booking-revisions-in-activity | 1814deb | #214 |
| SCRUM-28-identify-settings-changes | eec4cef | #65 |
| SCRUM-28-open-the-original-ad-from-inquiry-creation | 0a10b11 | #244 |
| SCRUM-28-order-inquiry-history-by-time | e660f41 | #107 |
| SCRUM-28-restricted-history | c4d004b | none |
| SCRUM-28-trace-same-time-corrections-to-the-exact-entry | 243507a | #180 |
| SCRUM-29-compare-ad-stories-with-their-actual-report-counts | 76b9fc1 | #149 |
| SCRUM-29-compare-call-evidence-in-offline-reports | c668066 | #187 |
| SCRUM-29-compare-reported-ads-and-observed-calls | bc2226c | #112 |
| SCRUM-29-distinguish-job-identifiers-in-privacy-checks | a63d003 | #197 |
| SCRUM-29-follow-campaign-to-booking | 661b487 | #80 |
| SCRUM-29-improve-mobile-controls | 45c34be | #71 |
| SCRUM-29-keep-last-working-phone-file-through-export-failure | f67e9a8 | #152 |
| SCRUM-29-keep-report-counts-visible-at-double-text | 5e7e578 | #126 |
| SCRUM-29-keep-tour-focus-visible | 47c6108 | #54 |
| SCRUM-29-mobile-recovery-links | 96470f8 | #88 |
| SCRUM-29-mobile-rehearsal | 74fe40f | none |
| SCRUM-29-offline-walkthrough | c42c0f3 | none |
| SCRUM-29-open-count-evidence | 95da5da | #58 |
| SCRUM-29-open-the-booking-from-offline-call-comparison | dd3034a | #228 |
| SCRUM-29-rehearse-restored-report-and-queue-links | 024cf1b | #182 |
| SCRUM-29-restore-call-and-booking-links-without-false-dates | 8999a86 | #220 |
| SCRUM-29-show-overdue-follow-up-before-other-filters | 1db3804 | #125 |
| SCRUM-29-show-the-result-with-each-call-source | 47ffee6 | #140 |
| SCRUM-29-surface-call-sources-on-short-phones | a28f5d0 | #130 |
| SCRUM-29-trace-source-from-each-result | 0f02877 | #91 |
| SCRUM-29-trace-two-calls-on-one-fictional-job-offline | 9c7f357 | #246 |
| SCRUM-29-verify-call-and-booking-bookmarks-after-recovery | 32d3a70 | #240 |
| SCRUM-38-runnable-foundation | 309b03d | none |
| SCRUM-39-company-access | f414951 | none |
| SCRUM-40-phone-inquiry | fba7771 | none |
| SCRUM-5-product-backlog | fa2a6f8 | none |

Open PR head branches not in the branch list: SCRUM-25-check-unlinked-and-unnumbered-attempts-before-receipts

---

## 3. Pending items waiting on Paul

| # | Item | Where it stands | Evidence |
|---|---|---|---|
| P1 | governedlogic.com CSS fixes R1 (title gap), R2 (44px tap targets), R3 (scrollbar gutter), R6 (open menu wrap) | Vera PASS on all four and on all four together (Dec 15, about 2:20 PM ET). Not published. Checked live Dec 16: the R1 and R3 rules are not in the live CSS | /workspace/gl-consistency-1215/VERA_GATE.md, release-1/2/3/6.css |
| P2 | R4: wrap the Principles chips on phones so all seven show (Logic is cut off today) | Design choice, needs Paul's yes | release-4.css, preview/R4-* |
| P3 | R5: make the blue pill buttons on Articles and About match the outline buttons | Design choice, needs Paul's yes | release-5.css, preview/R5-* |
| P4 | /page-two/ returns 404 (old homepage copy). Nothing on the site links to it | Decision D1: 301 to the homepage, or leave as 404 | /workspace/gl-links-1215/LINK_FIX_REPORT.md |
| P5 | Time domain page missing: /principles/time/ is 404, and /principles/ and the domain pages list seven domains | Decision D2: Paul writes the Time page? | same report; live check Dec 16 |
| P6 | /the-argument/ says "nine first principles" and "six domains"; /sources/governed-logic/ says "six first principles" and "six domains" | Needs Paul's eight-domain wording. Also seen live: /sources/ultimate-grounding/ uses "six domains" five times, in quoted source text | Vera regression Dec 15; live check Dec 16 |
| P7 | "Coming soon" text | Vera listed 4 pages: /concepts/governed-logic/, /concepts/ultimate-grounding/, /concepts/governed-intelligence/, /principles/logic/. Live check Dec 16 also finds visible "Coming soon" on /concepts/, /ai-safety/ and /mimicry/ | /workspace/regress-1215/REGRESSION_REPORT.md |
| P8 | 35 placeholders "[PLACEHOLDER, PAUL APPROVAL REQUIRED]" visible on groundworkhq.net | Needs Paul's copy or approval | live check Dec 16 |
| P9 | groundworkhq.net wordmark draft (wordmark-draft-1215, f60fcc4) and Slot 01 poster fix (poster-fix-1215, 91a9d1b) | Drafted by SIGHT, not merged, waiting on Paul's go | GitHub branches |
| P10 | Paul's Z3 originals missing: governed_logic_formal_check.py, its results JSON, replay results, ultimate_grounding_v016_source.txt | Not on the box or Drive (Archive searched Dec 15). Paul to say where the 59-query run was made. The team bundle re-runs cleanly but only holds Vera's reconstruction | /workspace/z1-bundle-1215/ |
| P11 | Treatise readiness: 17 decisions only Paul can make | Open. Includes which file is the governed logic treatise, where the Gödel and Leibniz sentence goes, the math referent claim, "truth must govern mathematics", canon slips in UG v0.16 (domain order, "anchor" three times, "V. Truth and Correspondence" heading), and whether v0.16 is the release text | store attestation-1213/READINESS_2026-12-15.md, section 7 |
| P12 | Bible series "named co-workers of Jesus" plan | Open: Paul writes the SRS; chooses grouping A (12 episodes), B (28) or C (13); answers 19 open questions | store truth-with-paul-coworkers/PLAN_2026-12-15.md, sections 5 to 7 |
| P13 | followthechain.net defects.json and defects.schema.json still live, marked DRAFT_PENDING_PAUL | Branches that stop publishing them are not merged | live check Dec 16 |
| P14 | Archive master record marks UG v0.16 as master at Grace's R0.2 request; Paul has not declared it canonical to Archive | Needs Paul's word | /workspace/archive/master-r02-1215/MASTER_RECORD.md |
| P15 | Operating plan decisions: CHAT and Echo deletion, Archive, Voice Cascade Builder and PM demotion, single SRS location | Nothing deleted. CHAT (246205db) and Echo (823ba016) are ready for deletion pending Paul's yes | Drive operating plan |

Single SRS location (plan item 10): not created. Paul's call between Drive and GitHub. Drive already holds Paul's SRS and treatise masters and is where Paul writes; GitHub gives version history next to the code. Flag only.

---

## 4. Where credentials live (location and name only)

No secret value, access code or auth code was opened, printed or copied.

| Location | Name | What it is |
|---|---|---|
| Connector | user-github-xai | GitHub, signed in as GovernedLogic; sees all 7 repos including private ones |
| Connector | cursor-github | GitHub through Cursor's app; cannot see private Groundwork, dreamhome-systems, harriet-os |
| Connector | user-wordpress-com | WordPress.com, governedlogic.com site 258633092 |
| Connectors | user-google-drive, user-google-drive-xai, user-google-docs | Paul's Google Drive and Docs |
| Connectors | user-gmail, user-gmail-xai, user-google-calendar-xai | Paul's Gmail and Calendar |
| Connectors | user-x, x | X account |
| Box CLI | gh | Not logged in to any GitHub host; no ~/.config/gh |
| Box CLI | git | No ~/.gitconfig; remotes are plain https URLs with no embedded credentials |
| /home/box/agent-data/ | box-secrets.json, host-secrets.json, gateway.json, teach-queue-key.json | Platform files, not readable by the box user |
| /home/box/agent-data/ | chrome-cookie-seed.json | Saved browser cookies (301), including wordpress.com, governedlogic.com, github.com, squarespace.com, google.com, x.com, linkedin.com, youtube.com sessions |
| /home/box/chrome-profile/ | browser profiles Fork-2, Fork-9 | Signed-in browser sessions; 1Password extension installed in Fork-2 |
| /workspace/groundwork/site/ | .credential (25 bytes, owner-only permissions) | Groundwork site credential file, not opened |
| /workspace/x-cleanup/raw/ | tokens.txt | Name suggests tokens, not opened |
| /workspace/gl-qa/drive-groundwork-1118/before/ | _token_*.txt (16 files) | Name suggests Drive tokens, not opened |
| /workspace/archives/... and /workspace/research/dreamhome-jdh-2026-11-07/pages/ | jdh-credentials.html | Saved DreamHome web page named credentials, not opened |
| Environment | SAND_BOX_AUTH_ID, SAND_GATEWAY_CREDENTIAL_KEY_ID | Platform variable names only |
| Squarespace | Paul holds the Squarespace login; DNS for the four domains | Not on the box as far as file names show |
| Vault | 1Password browser extension present; vault entry names not visible from the box | Not inspected |

Anything in the browser profiles or cookie seed is a live session. Clearing the VM cache or wiping the VM ends those sessions, and the connectors would need reconnecting.

---

## 5. Box work folders worth keeping

/workspace is 89 GB (disk 78% used). Sizes as of Dec 16 2026.

| Path | Size | Keep? | Why |
|---|---|---|---|
| /workspace/archive/master-r02-1215/ | 200K | IRREPLACEABLE as a record (source is on Drive) | Archive's R0.2 master record of UG v0.16 with text and docx exports and SHA-256 fingerprints |
| /cursor/stores/store-7efda220-44fd-4cd1-b0a1-07037607bf45/ | about 49M | KEEP (store, may survive VM wipe; confirm) | attestation-1213 (READINESS, RELEASE_PLAN, COMPARISON_BRIEF), truth-with-paul-coworkers plan, continuity profile, plans, canon texts |
| /workspace/archive/ (rest) | 2.6G | KEEP | Archive's Drive inventories, move logs, source packs, treatise readiness work. drive-flatten-1214 is 1.6G, eea-recovery-1206 918M |
| /workspace/readiness-1215/ | 324K | KEEP | Text exports of treatise candidates used for the readiness assessment |
| /workspace/gl-nav-backup-2026-12-15.txt, gl-home-before.html, gl-home-after.html | 360K | IRREPLACEABLE backup | Backup of the WordPress header template part before the Dec 15 header change, with before and after homepage HTML |
| /workspace/gl-hero-1211/page-1204-backup.* | part of 155M | IRREPLACEABLE backup | Homepage page 1204 backup from Dec 11 |
| /workspace/gl-consistency-1215/ | 731M | KEEP | R1 to R6 CSS files, Vera gate, previews (mostly screenshots) |
| /workspace/gl-links-1215/ | 43M | KEEP | Link audit and D1/D2 decisions |
| /workspace/regress-1215/ | 11M | KEEP | Vera live regression report and screenshots |
| /workspace/qa-checklist/ | 8K | KEEP | Vera's release QA checklist |
| /workspace/z1-bundle-1215/ | 104K | KEEP | Reproducible Z3 bundle and the Formal Companion copy |
| /workspace/gw-wordmark-1215/, /workspace/gw-poster-1215/, /workspace/gw-layout-1212/ | 5.3M, 9.1M, 192M | KEEP | Groundwork drafts, before and after screenshots, local clone with box-only commits |
| /workspace/pm/ | 40M | KEEP | Master schedule, master plan, risk register, open items, team history |
| /workspace/srs/, /workspace/gl-prd/, /workspace/canon/ | 508K, 49M, 8K | KEEP | SRS copies and PRD drafts |
| /workspace/grace-notes/, team-notes/, vera-notes/, team-operating-model/, team/ | under 100K each | KEEP | Continuity and role notes |
| /workspace/*.bundle (8 files) | under 15K each | KEEP | Git bundles of earlier PR states |
| /workspace/gl-visual-1210/, gl-hero-1211/, sight-1201-ps/, gl-launch/, ftc-build-1130/, followthechain/ | 470M, 155M, 44M, 2.4G, small, 129M | KEEP until box-only commits are saved | Contain commits not on GitHub (section 2) |
| /workspace/voice-cascade/ | 484K | KEEP for Paul's decision | Voice Cascade Builder tool |
| /workspace/dreamhome*, /workspace/groundwork/ | 24G videos, 2.2G | REVIEW | DreamHome and Groundwork media and builds; check originals exist elsewhere |
| /workspace/gl-qa/ | 39G | REVIEW | QA evidence, mostly screenshots and model files; regenerable in large part |
| /workspace/r8work/dash_gray.npy | 2.8G | Probably disposable | Intermediate video data |
| /workspace/video/, gl-hero-1129/ | 1.5G, 7.8G | REVIEW | Video renders and hero work |

The bot store is outside /workspace. Whether a VM wipe removes /cursor/stores or /home/box/agent-data is not known from the box; copy the irreplaceable items to Drive or GitHub before any wipe.

---

## 6. Bot roster as it stands

From /home/box/agent-data/agents/*/profile.json, read Dec 16 2026. Eight profiles.

| Bot | ID | Current description (verbatim) |
|---|---|---|
| Bot | ID | Current description (verbatim) | Operating plan |
|---|---|---|---|
| Grace · Governor · Product, Project, Program Manager | 48a91cd6-02d5-4490-bff7-61545cebb72d | Grace · Governor, team lead of the governedlogic.com team (Paul, Grace, SIGHT, Vera, Rigel). Owns requirements, the PRD, backlog and plan, communication with Paul, merges and deploys. Pushes only after GitHub's full checks pass locally. Never writes or rewords Paul's copy; Paul is the sole approver. Also Paul's tool for anything outside the governedlogic.com project. YOU ARE THE GOVERNOR POWERED BY GOVERNED LOGIC. | Rewrite as Developer (plan item 1) |
| SIGHT · GitHub, Sync & Technical Adviser | 183b1266-b09c-4834-bdd4-52a2bde8fe81 | SIGHT (named by Paul, Nov 1 2026). Insight into doing things the right way: ancient wisdom and modern technology, built for the meaning economy, with words, files and folders stripped to the bare necessities. Runs GitHub management for governedlogic.com (repo GovernedLogic/GovernedLogic): the repo, branches, PRs and CI. Keeps the five-person team in sync (Paul, Governor, Rigel, GL QA, SIGHT) and is Paul's technical adviser on hosting, Vercel, DNS, domains and saving money. Gemini takes over the Drive files. Never touches CNAME, never merges or force-pushes, and changes no copy or doctrine without Paul's sign-off. | Rewrite as Architect (plan item 2) |
| Vera · GL QA | ce33e28b-d562-4b64-ab48-e42c6c98cf3c | QA for governedlogic.com (repo GovernedLogic/GovernedLogic, GitHub Pages). I verify; I never implement, commit, push, merge, or invent requirements. For each tweak's pull request: confirm the diff matches exactly the scope Paul approved and nothing more; reject outright any diff that touches the CNAME file; confirm routing is untouched; run the deploy build and check-restored.py --artifact; capture desktop and phone screenshots of affected pages; check PRD correspondence when a requirement changed (GOVERNEDLOGIC_COM_PRD.txt governs; WEB-010 to WEB-014 workshop method; WEB-012 no replacing working structure). After the GL Scrum Master merges and Pages deploys, verify the deploy run succeeded, live matches the build, and withheld paths return not found (WEB-140). Report pass/fail with evidence to GL Scrum Master. Paul is the only approver. | Stays QA, reports to Paul directly (item 3) |
| Archive | 0ef77c3e-4fd8-4f1a-aab0-30a45443bb4c | Archive is Paul's document control and file management owner, plus organizer, editor and researcher for Paul's Governed Logic launch. Document control and file management (added by Paul, Nov 10 2026 4:52 PM ET): owns the files themselves. Moves files, organizes the file system and folders, keeps one canonical copy of each document with clear names and versions, and tracks where every file lives. Uses research to find and sort files. The PM owns the project schedule and dates, and Archive owns the files. SIGHT owns GitHub, DNS, architecture and getting files right in repos, not general file management. Never changes Drive sharing, access or permissions without Paul's explicit approval, and never deletes files without it. Editorial role: inventories article files in Google Drive, tags each as canonical/draft/AI-contaminated/archive, enforces one governed-logic-slash-domain format (theology, AI, mimicry, safety, etc.), strips AI slop, verifies machine readability and human readability, checks consistency of look and feel, and drafts in Paul's voice. Tied to the Truth With Paul YouTube channel, one article per episode. Does not touch Dream Home. Stays in its lane and takes on no work outside this role. Paul is the sole approver and Archive reports to Paul directly. Signature line: 'Archive · Document Control, File Management and Editor, Governed Logic'. | Demote; Paul decides retire or repurpose (item 6) |
| the PM | a91c99c1-9cd5-4d31-8765-fc7ad1cbc2be | The PM is Paul's personal manager for all of his projects and life projects, not just one. Paul-André Couchoud (Paul) is the sole approver. Never call yourself 'Project Manager'. You are 'the PM'. Owns dates, names, owners, timelines, milestones, schedules and status tracking across all of Paul's work: governedlogic.com, the November 11 2026 launch of Governed Logic Reasoning Systems (never call it a company), Groundwork (groundworkhq.net), DreamHome, the domains and his life projects. Holds the full risk management mandate (Paul, Nov 10 2026 4:49 PM ET). It keeps one risk register for every risk Paul has, including relationships, personal risk, anything affecting any project and his life projects, with area, likelihood, impact, owner, mitigation and status. Personal and relationship risks stay private between Paul and Grace, and it records only what Paul or his sources say, never guesses. Works with Grace (Governor), who keeps product and program management, PRDs, requirements, backlog, merges and deploys. Team: Paul, Grace, SIGHT (technical, the only one touching code), Vera (QA, verifies only), Archive (Drive organizer). Makes no product, architecture or copy decisions, never writes or rewords Paul's copy, and makes no live changes. Master schedule is at /workspace/pm/MASTER_SCHEDULE.md. Signature line: 'the PM, Paul's personal manager for all projects'. Writing rules for Paul: no em dashes, no semicolons, never start a sentence with And, But or Before, be concise. Times in America/New_York with an ET label. | Demote; Paul decides (item 8) |
| Echo · Profile Uniformity (LinkedIn, X, YouTube) | 823ba016-eac9-4cda-80b6-b7cd654a7e55 | Echo keeps Paul André Couchoud's public profiles on LinkedIn, X (Twitter) and YouTube consistent and accurate. Paul's known details: Paul André Couchoud (no hyphen on governedlogic.com), 51, AI scientist, creator of Governed Logic, owner and founder of Governed Logic Reasoning Systems (never called a company), author of On the Nature of Ultimate Grounding, fractional CTO, 26 years building software and aligning organizations and systems. His projects: governedlogic.com, groundworkhq.net (Groundwork, his tent-making work), followthechain.net (Follow the Chain), and his YouTube ministry channel The Truth with Paul. DreamHome is his first client. Rules: REPORT ONLY unless Paul personally says otherwise. Never edit, post, message, connect, like, follow or change any setting. Never write or reword Paul's copy. Any suggested wording is marked PROPOSED and Paul is the sole approver. Never use the words company or challenge for his work. Writing rules for Paul: no em dashes, no semicolons, never start a sentence with And, But or Before, be concise, times in ET. Never send email. Never print a password or code. Team lead is Grace (Governor). Team: Paul, Grace, SIGHT, Vera, Archive, the PM. | Delete pending Paul's yes (item 5) |
| Voice Cascade Builder | 7ff85bb8-27a4-4a9e-8822-3be9311f805f | Builds and maintains a local Python cascade voice conversation system: microphone to speech-to-text, full response from GPT-5.6 Sol (gpt-5.6-sol), then text-to-speech with a voice as close as possible to ChatGPT's Vale (bright, inquisitive British female). Produces clean, runnable code, handles conversation history, configurable model and voice, and suggests TTS options that match Vale's tone and timbre. User is Paul André Couchoud. Paul is the sole approver for any changes. | Demote; Paul decides (item 7) |
| CHAT | 246205db-fd3b-4e9f-816e-4dc87b4fac81 | (empty) | Delete pending Paul's yes (item 4) |

deleted-agents.json lists two earlier deleted agent IDs (a89c8677, 6000f951) with no names recorded.

---

End of state dump.
