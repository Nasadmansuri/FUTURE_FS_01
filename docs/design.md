# Portfolio design review

**Round 5 · Option C selected by Nasad on 23 December 2026**\
A visitor should be able to answer three questions from the first screen and the work below it. Who is Nasad? What problem did he solve? Where can I see what he built?

## The opening

Lead with Nasad Mansuri, his full-stack role, his studies and Biratnagar. Tell the short story about finding events in scattered messages. Save the Class 8 story for About. The first button takes visitors directly to the projects. The second leads to contact.

Use a small smiling computer beside “Nasad” in the header and a larger drawing on desktop. The hand-drawn style suggests those first experiments with HTML. Keep functional controls simple. Use real product screenshots in the galleries as soon as safe examples are available.

## Optional portrait

The opening keeps the illustrated computer. The proposed portrait placement is in About, beside the Class 8 story on desktop and after the first paragraph on mobile. Until Nasad supplies a photo, use a simple text layout with a readable line length. Omit the image element and its column entirely. A photo is optional for launch.

When the photo arrives, confirm the crop and public use with Nasad. Keep the original private, remove location metadata from the web copy, reserve the image dimensions and check the crop in both themes. Use “Nasad Mansuri” as the alternative text if the photo identifies him, or empty alternative text if it duplicates a nearby caption.

## Page layout

| Desktop, up to 1120 px of content | Mobile, including 320 px |
|---|---|
| Home mark on the left. Projects, About, Résumé, Contact and theme switch on the right. | Home mark, theme switch and Menu. Open links below the header in document order. |
| Name, role, story and actions on the left. Computer illustration on the right. | Text and actions first. Wrap buttons when needed. Shorten or hide the drawing on short displays. |
| Three project links across, each with a drawing, title, purpose and selected tools. | Stack Evently, Whispr and LoopAngan in that order. Each has one descriptive link covering the whole entry. |
| About in one readable column. Add the portrait alongside later if approved. | Keep this to two short paragraphs. |
| Résumé anchor starts at Skills. Show skill groups with links to the most relevant decisions. Place the approved PDF link beside this heading. | Use a vertical list with visible project links. Put the PDF link under the heading once ready. |
| Experience, education and achievements use dates on the left and details on the right. | Put dates above each entry. Keep roles, dates and award recipients visible. Offer expandable supporting detail. |
| Contact introduction, fallback email and profiles on the left. Labeled form on the right. | Contact options before the form. Name, email, message and Send in one column. |
| Footer with copyright, GitHub, LinkedIn and Back to top. | Allow links to wrap with comfortable touch spacing. |

Use 20 px side margins at 390 px and 16 px at 320 px. When the columns get too narrow for the content, switch to one column. Test at 768 px and 200% zoom. Use a single main heading per page.

## Project page layout

1. Shared header, then “All projects” linking back to the homepage project list. Give the project name, purpose, role, dates when known, team credit, technologies and approved links. On phones, keep the links above any large image.
2. Pose one question. Show a short explanation beside a concrete example, stacked on phones. Link the example to the relevant code where cleared.
3. Explain the problem in the user’s words. Walk through one interaction from interface to data and back. Show the related product screens with captions and alternative text. Provide labeled Previous and Next buttons and a current image count. No automatic playback.
4. Explain a trade-off, a failure mode and a test or improvement worth doing. Finish with a link to the next project and a contact link.

| Project | Example to show | Boundary to explain |
|---|---|---|
| Evently | A successful registration returns 201. A later attempt by the same student while the event is still open returns 409. | Simultaneous requests require a separate test. Nasad built the app and managed the project. Team NEXORA presented it. |
| Whispr | A post can hide the author’s name while Django retains ownership for deletion. | Explain who can still see the author. Use fictional posts in the demo. |
| LoopAngan | Explain the steps of a static certificate lookup. | Explain the limits of a client-side lookup. Omit external links and real records until the data review is complete. |

## Type and color

Space Grotesk bold for headings and DM Sans for body copy and controls. Target 16–19 px body copy with 1.5–1.65 line spacing and 55–70 characters per line. Scale the name from about 38 px at 320 px to 84 px on desktop. Allow wrapping at larger text sizes. Use local fonts with their licenses if adopted.

| Use | Light | Dark |
|---|---|---|
| Background | `#FCFBF8` | `#191723` |
| Primary text | `#201D2B` · 15.95∶1 | `#FAF8FF` · 16.78∶1 |
| Secondary text | `#555264` · 7.31∶1 | `#C7C2D7` · 10.21∶1 |
| Links and primary button | `#6241BC` · 6.76∶1 | `#C3AEFF` · 9.11∶1 |

Ratios use WCAG relative luminance against the respective page background. Reverse that pairing for the primary button label. These calculations cover solid colors only. Verify focus, controls, error messages and link states in the implementation. Reserve pale dividers for decoration.

## Interaction notes

- Offer a skip link, visible focus rings, underlined inline links and 44 px targets where practical. Label icon-only buttons. Hide decorative drawings from assistive technology.
- Open the mobile navigation with a disclosure button. Escape closes it and restores focus. Choosing a section closes the menu and moves focus to that section. On project pages, use homepage destinations.
- Start with the device theme. Let visitors change or reset their choice. Persist the choice where possible. A brief arrow movement on focus or hover is enough. Disable animated scrolling and movement with reduced motion.
- Keep the current résumé readable on the page. Hide the download until the replacement is ready. A missing PDF remains an open release item.
- Show specific field errors and describe the correction. While sending, prevent repeat clicks. If the provider fails, keep the draft and keep the public email visible and copyable. Announce the result. Show a short note about Formspree and its handling of contact data.
- A missing project should show a 404 with clear Home and Projects links.

## References reviewed

- [Brittany Chiang](https://brittanychiang.com/) groups work by readable sections with direct navigation. Put projects first here because Nasad has a concrete campus example to show.
- [Josh W. Comeau](https://www.joshwcomeau.com/) gives readers a short explanation before each longer article. Give each case study a specific question and an example a reviewer can follow.
- [W3C form notifications](https://www.w3.org/WAI/tutorials/forms/notifications/) covers overall outcomes and field-level feedback. Plan for both before wiring up Formspree.

## Review before implementation

Ask a reader to find Evently, identify who wrote the code and who presented it, then locate contact details. Check that a second reader can reach the same information from a shared project link. These checks are planned. The sketches are static and show the opening sections only.
