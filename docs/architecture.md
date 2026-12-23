# Portfolio architecture

**Status** — Stack approved by Nasad in Round 4 on 23 December 2026. The folder tree is a proposal. This is a design document. No packages have been installed and no application code is included.

## What matters for this portfolio

A recruiter may open a link to Evently directly from LinkedIn. The page must load on a fresh visit, survive refresh and supply the correct title, summary and preview image to link readers. All three projects are known when the site is built. The only visitor input that needs to reach a service is the contact form.

## Options

| Criterion | React with Vite and React Router | Next.js App Router with React |
|---|---|---|
| Existing experience | Familiar from LoopAngan. | Reuses React. File-based routing and server/client boundaries are new concepts to learn if unfamiliar. |
| Project URLs and previews | A client-only SPA typically serves one HTML shell. Use pre-rendering or separate HTML entries for project-specific metadata. | Generate all three paths and their metadata during the build using the framework’s routing conventions. |
| Refresh and error handling | Configure host routes for valid URLs and check that missing URLs return a 404. | Use generated routes and a custom not-found page. Verify the HTTP status on the host. |
| Contact and storage | Formspree and local content work. | Same. No separate application server or database needed. |

**Decision** — Next.js with React, TypeScript, Tailwind CSS and Vercel. The original Vite suggestion favored familiarity. The approved case study URLs and social previews now make build-time pages a strong fit. Revisit Vite with pre-rendering only if a constraint changes. TypeScript helps enforce one project record format. Use shared CSS variables for accessible light and dark colors.

Use npm and commit its lockfile. Use ESLint for static checks and Lucide React for interface icons. Store source on GitHub. Plan for a production build on Vercel with build-time pages and no custom application server or database. Use a dedicated Formspree form for messages.

## Planned flow

1. Define one public record per project. Store slug, title, summary, role, engineering decision, stack, screenshots, alternative text, approved links and sharing image. Keep private review notes outside the application.
2. Generate the homepage and three project pages at build time. Use the same records for cards and pages. Give each route unique metadata, an absolute preview image URL and a canonical URL after the production domain is confirmed.
3. Use browser-side interaction for the menu, theme preference, gallery and contact form. Default to the system theme and remember manual changes. Respect reduced motion.
4. Send name, email and message to a dedicated portfolio Formspree endpoint over HTTPS. Configure notifications to an approved inbox and enable spam protection. Treat the endpoint ID as public. Keep credentials out of the browser. The provider may retain submissions, so review retention and disclose the service before launch.
5. Prevent repeat clicks while sending. Only report acceptance after a successful provider response. Preserve input on failure and offer a contact fallback. Confirm inbox delivery separately with an approved test.
6. Use Vercel’s Next.js integration, a stable production URL and a separate preview for review. A content edit triggers a rebuild. Revisit storage only if future requirements include managing submissions or editing content through an admin interface.

## First documentation commit

```text
FUTURE_FS_01/
├── README.md
└── docs/
    ├── requirements.md
    ├── content.md
    ├── architecture.md
    ├── design.md
    └── verification.md
```

## Proposed future layout

```text
FUTURE_FS_01/
├── README.md
├── docs/
├── public/
│   ├── images/                    approved project and social images
│   └── resume/                    public PDF once ready
├── src/
│   ├── app/
│   │   ├── layout.tsx             shared navigation, footer and metadata defaults
│   │   ├── page.tsx               homepage
│   │   ├── projects/[slug]/page.tsx
│   │   ├── not-found.tsx
│   │   └── globals.css
│   ├── components/                theme, gallery, form and navigation
│   ├── sections/                  homepage sections
│   └── data/                      profile and typed project records
├── tests/                         critical journeys
├── .gitignore
├── package.json
├── package-lock.json
└── tsconfig.json
```

This tree is illustrative. Keep the existing README and reviewed documentation when scaffolding later.

## Implementation checks

- Directly open and refresh `/projects/evently`, `/projects/whispr` and `/projects/loopangan`. Inspect the original HTML for project-specific titles and sharing metadata. A nonexistent slug should return a real 404 with recovery links.
- Keep the LoopAngan case study accessible and omit its external links until record privacy is verified. Keep private documents and unapproved images out of the deployed bundle.
- Verify keyboard access, theme persistence, gallery focus, slow-network behavior and contact delivery before release. See the [verification plan](verification.md).
- Review [mobile and desktop wireframes](design.md). Wait for Nasad’s explicit go-ahead before implementation.
