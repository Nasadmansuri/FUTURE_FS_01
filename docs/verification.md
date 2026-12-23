# Verification and submission plan

No application tests have run. Replace each unchecked item with the date, outcome and evidence after testing. Keep private correspondence and personal data out of shared evidence.

## Before implementation

- [x] Confirm assigned 2026 version, portal and public repository naming rule.
- [ ] Confirm individual cutoff privately and plan backward from it.
- [x] Record the five approved Round 1 choices.
- [x] Record Round 2 homepage order, project pages and features.
- [x] Confirm the Round 4 stack, form provider and hosting.
- [x] Confirm credits, the public email, LoopAngan fallback and quality checks R13–R15.
- [x] Verify the local clone, main branch, clean status and origin from terminal output.
- [ ] Review the first documentation diff.
- [x] Record option C and defer the portrait until Nasad supplies it.
- [ ] Check the proposed layout against the approved scope before implementation.
- [ ] Record separate permission to start implementation.

## Acceptance passes

- [ ] **About** At 320, 390 and 1440 px, verify that the text fills its column without an empty photo box, a broken request or a placeholder. When a portrait is supplied, verify the crop, alternative text and privacy of the web copy.

- [ ] **R1–R3** Ask a first-time visitor to identify Nasad’s role, find a project, explain his contribution and locate contact details without coaching. Check every claim against approved evidence.
- [ ] **R4, R6** Test empty inputs, an invalid email, a network failure, a double click and successful delivery. Use mocks first. Send one approved test to the owner, confirm inbox receipt and check the fallback. Never log message bodies.
- [ ] **R5** Test at 320, 390, 768 and 1440 CSS pixels plus 200% zoom. Check keyboard navigation, visible focus, contrast, labeled controls, alternative text, reduced motion and direct case study links and navigation back to the homepage.
- [ ] **R7** Check page title, description, headings, accessible links, section anchors, refresh, optimized assets and console errors. Save a mobile performance report and address material issues.
- [ ] **R8** Open the public résumé on a phone and desktop. Verify version, download, privacy and image rights. Remove sample content.
- [ ] **R9** Follow the README from a fresh clone. Confirm dependency installation, production build and host settings. Open the production site and repository while signed out. Check every published link.

- [ ] **R10** Test first visit under both system preferences, keyboard theme switching, text contrast on all pages and reduced motion.

- [ ] **R10–R12** Switch themes, refresh and verify the choice persists. With reduced motion enabled, use the mobile menu and back-to-top control. Open each project from a copied URL. Check social metadata in the returned HTML and verify that a missing route offers a way back.
- [ ] **Galleries** Check each image with touch and keyboard. If enlarged in a dialog, Escape closes it and focus returns to the trigger.
- [ ] **R13–R15** Record mobile load results and check that the public résumé, screenshots, form responses and browser bundle contain only approved data. Verify announced errors with a screen reader.

- [ ] **R2, R14** Open the internal LoopAngan case study. Before privacy clearance, check that external demo and source links, learner names and certificate IDs are absent from HTML, client data, screenshots and sharing metadata.
- [ ] **R4** Verify the visible email and its mail link both use `nasadmansuri.work@gmail.com` when the form is unavailable.
- [ ] **R7, R12** Verify canonical URLs, unique titles and descriptions, social images and a real HTTP 404 on unknown project paths.
- [ ] **R9** Add the stable live URL, screenshots, prerequisites, setup, environment names without values, build, testing, deployment steps and credits to the README. Verify with a clean clone.
- [ ] Review the current internship dates and semester, replace the old résumé and remove private information from all assets.

## Release and handover

| Evidence | Status |
|---|---|
| Approved brief, owner and scope | Confirmed on 23 December 2026 |
| Release commit and tested deployment | Pending |
| Stable portfolio URL | Pending |
| Public GitHub repository URL with final README | Pending |
| LinkedIn task post URL | Pending |
| Submission receipt retained privately by Nasad | Pending |

Stop release for data exposure, missing mandatory work, broken navigation, an unreachable production link or failed required contact delivery. For regressions, restore the last verified deployment if available, record the affected check and retest before resubmitting.
