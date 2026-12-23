# Software requirements specification · Portfolio · Version 1.0

**Owner** — Nasad Mansuri\
**Goal** — Help an internship reviewer assess a real engineering decision and help a prospective client contact Nasad about a project.

Page 7 of the Full Stack Web Development guide links to the [2026 Task 1 brief](https://futureinterns.com/full-stack-web-development-task-1-2026/). Page 4 specifies a public repository named `FUTURE_FS_01`.

## Portfolio direction

| Decision | Agreed direction |
|---|---|
| Purpose | Support software engineering internships, employment, freelance work and collaborations while meeting the Future Interns brief. |
| Identity | Full-Stack Developer & Computer Science Student |
| Design | Minimal and professional, with subtle interactions that respect reduced motion. |
| Navigation | A single scrolling homepage with dedicated, shareable project case study pages. |
| Appearance | Light and dark themes with system preference detection. |

## Website scope

| Homepage order | Purpose |
|---|---|
| 1. Navigation | Personal logo, section links, responsive menu and theme control. |
| 2. Introduction | Name, identity and a short introduction. Actions are View projects and Contact me. |
| 3. Selected projects | Evently, Whispr and LoopAngan, each leading to its own page. |
| 4. About | Personal story, interests and goals. Nasad will supply an optional portrait later. Keep the text complete without it. |
| 5. Technical skills | Categories backed by work examples. |
| 6. Experience | Internships and relevant community work. |
| 7. Education | BSc (Hons) Computer Science, Biratnagar International College. November 2025 to August 2028 (expected). |
| 8. Achievements | Awards with team credit and selected certificates. |
| 9. Contact | A form with email notifications, validation and professional links. |
| 10. Footer | Copyright, professional links and a back-to-top control. |

### Dedicated project pages

| Route | Engineering example |
|---|---|
| `/projects/evently` | What happens if a student tries to register twice? |
| `/projects/whispr` | How can authors retain control of posts when their names are hidden? |
| `/projects/loopangan` | What does the certificate ID lookup actually verify? |

Each case study includes an overview and motivation, problem, personal role and team credit, technologies, screenshot gallery, architecture, technical decisions, challenges and solutions, lessons learned, and live and source links where cleared. Check each link before release.

**LoopAngan exception.** Keep the internal case study accessible. Until record privacy is verified, omit the external demo and repository links, real learner records and certificate IDs. Use a reviewed course screenshot without personal data. Keep the case study text-only if a safe image is unavailable.

## User journeys

1. A recruiter on a phone wants to see Nasad’s role, college, skills and best work, then reach him without an account.
2. An engineer wants to inspect how Evently handles duplicate registrations and reach the relevant source from a project story.
3. A client wants to understand what Nasad built, see an example and know whether an inquiry was delivered.

## Acceptance criteria

| ID | Priority | Behavior | Acceptance check |
|---|---|---|---|
| R1 | Core | Introduce Nasad and guide the visitor to work and contact | Name and role appear on initial view. Both actions reach the correct section by mouse, touch and keyboard. |
| R2 | Core | Show relevant work | Every approved project has a problem, role, technology, decision and working public evidence or an approved explanation of a limitation. Team credit is explicit. |
| R3 | Core | Present an interactive résumé and skills | Keyboard-accessible résumé sections show education, interests and skills tied to real projects. No placeholders or unsupported proficiency ratings. |
| R4 | Core | Make contact possible | Display [nasadmansuri.work@gmail.com](mailto:nasadmansuri.work@gmail.com) as a copyable address and email link alongside GitHub and LinkedIn. Keep it available if the form fails. |
| R5 | Core | Support desktop and mobile | No horizontal page scrolling at 320, 390, 768 or 1440 CSS pixels. Keyboard focus is visible, reading order is logical and motion preferences are respected. |
| R6 | Core | Contact form with email notification | Validate name, email and message. Block duplicate sends while pending. Preserve text on failure. Show success only after a successful response. Verify receipt with a consented test. |
| R7 | Core | Interactivity and discoverability | Keyboard users can open each dedicated case study and return to the projects section. A specific title, description, one main heading and meaningful link text are present. Public routes work after reload. |
| R8 | Approved | PDF résumé and project screenshot galleries | Approved assets have appropriate alternative text. A public-safe résumé opens on mobile and downloads as a readable PDF. Each gallery supports keyboard and touch navigation, descriptive captions and accessible controls. |
| R9 | Delivery | Live site and public repository | A signed-out reviewer can open the deployed URL and source repository. README setup and deployment instructions work from a fresh clone. Keep the separate LinkedIn task post URL ready for submission. |
| R10 | Approved | Light and dark themes | On first visit, follow the system setting. Check contrast and theme controls on every page. A manual choice survives navigation and reload. If storage is unavailable, theme controls still work. |
| R11 | Approved | Smooth scrolling and subtle scroll animations | Section links work by keyboard and touch. Reduced-motion users can access all information without animation. |
| R12 | Approved | Social previews and custom 404 | Each project URL has its own title, description and preview image. A missing page shows a helpful message with working Home and Projects links. |

## Release checks

| ID | Risk | Acceptance check |
|---|---|---|
| R13 | Slow mobile visits | Reserve space for images, serve appropriately sized screenshots and defer off-screen galleries. Check a throttled mobile load and aim for LCP at or below 2.5 s and CLS at or below 0.1. Record the test conditions. |
| R14 | Private data or spam | Review the public PDF and screenshots for personal information, keep credentials out of Git and client code, and enable provider spam controls. Verify a failed send preserves the draft and offers a fallback. |
| R15 | Broken links and inaccessible content | Verify signed-out access, project URL refreshes, clear keyboard focus, reduced motion and readable contrast in both themes. Ensure error text identifies the field and screen readers announce the submission outcome. |

## Boundaries

- No redevelopment of Evently, Whispr or LoopAngan, unrelated repository changes, new photography or banner work in this phase.
- Defer the blog, admin dashboard and testimonials. Only use genuine testimonials with permission. Exclude an AI chatbot. Version one uses local project data and Formspree without a database. CMS, accounts, analytics and a custom domain are outside the current plan.
- No invented metrics, testimonials, awards or availability claims. No publication of third-party data without permission.
- Add future internship projects only when they exist. Avoid empty “coming soon” cards.

## Decision record

| Decision | Current state | Implementation notes |
|---|---|---|
| Assigned version and repository name | Confirmed | 2026 brief and FUTURE_FS_01. Keep personal submission details outside Git. |
| Homepage features and project order | Approved | Maintain shareable project links, gallery navigation, résumé download and theme persistence. |
| Project credits | Confirmed | Credit Nasad for Evently development and management, Team NEXORA for the presentation and AI Horizon for the community award. |
| Public email, quality checks and LoopAngan exception | Approved by Nasad on 23 December 2026 | Apply R2, R4, R7 and R12–R15. Keep the form notification settings private. |
| Assets | Release work pending | Review the replacement résumé and project images before publishing. |
| Navigation structure | Approved | Review mobile and desktop wireframes together. |
| Technical approach | Approved by Nasad on 23 December 2026 | [Architecture](architecture.md) covers page metadata and form delivery. Verify R6, R7, R9 and R12. |
| Visual direction | Option C approved by Nasad on 23 December 2026 | Combine illustrations and typography. Keep the portrait optional. [Layout notes](design.md) cover R1–R8 and R10–R12. |
| Implementation | On hold | Development starts upon separate authorization. |

Record approved changes here with date, owner, reason, impact and affected acceptance checks. Reassess the schedule before adding scope.
