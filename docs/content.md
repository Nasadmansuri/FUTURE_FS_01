# Portfolio content and project credits

## Introduction

**Nasad Mansuri · Full-Stack Developer & Computer Science Student**

Biratnagar, Nepal

I used to dig through class chats and emails to find campus events. So I built Evently, a place for students to find an event, sign up and leave feedback.

**Actions** — View projects · Contact me

## 1. Evently · Campus event management

**Full-Stack Developer & Project Manager** · August–September 2026

I managed the project and built Evently on my own, from the React interface to the Express API and MySQL database. Students can find events, register and leave feedback in one place. Faculty can manage events and generate PDF reports.

Team NEXORA presented Evently at Biratnagar International College’s Summer Enrichment Programme Project Showcase 2026, where it won in the **People’s Choice Project** category.

**Engineering decision.** A disabled button can prevent a second click on one page, but a student might also have the event open in another tab. The server checks for a previous registration and uses Nepal time when deciding whether the event date has passed. For a code review, I’d also want to test what happens when two requests arrive at the same time.

React · Node.js · Express · MySQL

[Open Evently](https://evently-tau-nine.vercel.app/) · [Repository](https://github.com/Nasadmansuri/Evently) · [Registration checks](https://github.com/Nasadmansuri/Evently/blob/main/backend/src/features/registrations/registrations.controller.js)

Suggested image — an event detail screen with fictional attendee data.

## 2. Whispr · Community discussions

I wanted people to be able to hide their name on a post and still delete it later. I kept the author relationship in Django and gave the writer a choice about displaying their username. Administrators can still identify the author.

**Engineering decision.** The trending feed considers the past 48 hours. An upvote adds two points and a comment adds one. Three votes and four comments give the same score as five votes alone. I’d like to measure how many database queries that ranking takes as the number of posts grows.

Python · Django · SQLite · Tailwind CSS

[Open Whispr](https://whisprapp.pythonanywhere.com/) · [Repository](https://github.com/Nasadmansuri/whispr) · [Ranking logic](https://github.com/Nasadmansuri/whispr/blob/main/wall/views.py#L66-L75)

Suggested image — the trending feed populated with sample posts.

## 3. LoopAngan · Programming education

I built LoopAngan for a beginner Python course I wanted to teach. In Nepali, *angan* means courtyard. I liked the idea of a shared place to learn. I built the site independently with assistance from Antigravity.

**Engineering decision.** I connected the inquiry form to Formspree. For certificate checks, visitors enter an ID and compare the returned details with their document. The first version uses a static dataset, so changing a record requires a new deployment. A future server-side lookup could limit how much data reaches the browser.

React · Vite · Tailwind CSS · Formspree

Publication rule — Keep this case study. Omit external links and real certificate records until the privacy review is complete. Use only a cleared course image.

## Technical skills

**Frontend** · HTML, CSS, JavaScript, React, React Router, Tailwind CSS and Vite\
**Backend** · Node.js, Express, Python and Django\
**Databases** · MySQL and SQLite\
**Tools and deployment** · Git, GitHub, VS Code, Postman, Figma, Vercel and PythonAnywhere\
**Additional skills** · PHP, TypeScript and MongoDB

### Where I used these skills

- **Evently** — I wrote the Express registration endpoint and used a parameterized MySQL query to check whether a student had already signed up. I also used PDFKit to generate reports and Brevo for email.
- **Whispr** — I used Django’s ORM to select discussions from the past 48 hours, then ranked them in Python. I used Cloudinary for video uploads and Gmail SMTP for verification emails.
- **LoopAngan** — I connected a React inquiry form to Formspree. If the submission fails, the form keeps the learner’s answers so they can try again.

## Experience

**Full Stack Web Development Intern · Future Interns**

For my first assignment, I planned this portfolio around three projects. I chose a separate page for each one so I could share a specific engineering decision with a reviewer.


**Steering Committee Member · BIC AI Horizon**\
February 2026 – Present · Biratnagar, Nepal · On-site

I visit classes across different departments to introduce upcoming AI workshops and invite students to take part. I also volunteer at workshops and events, helping with on-site logistics and crowd management.

## Education

**BSc (Hons) Computer Science**\
Biratnagar International College · Biratnagar, Nepal\
Awarding university — University of Wolverhampton, United Kingdom\
Started November 2025 · Expected graduation August 2028\
Year 2 · Level 5 · Semester 3

I’m particularly interested in software engineering, database systems and web development. In Whispr, those interests come together in a question I’d like to test. How many database queries does it take to rank a growing feed of discussions?

## Selected achievements

- **People’s Choice Project · September 2026** — I built and managed Evently, which won this category at Biratnagar International College’s Summer Enrichment Programme Project Showcase 2026.
- **Community of the Year · BIC DevFest 2026** — I represented BIC AI Horizon when it received the award for its events, workshops and work supporting members.
- **Brand Blitz winner · April 2026** — I won the Brand Blitz category at BIC NEXT GEN 2026, organized by Biratnagar International College.

## About and contact

I started making HTML pages in Class 8. These days I’m interested in what happens after someone clicks Register, especially if they click twice.

Away from my laptop, I play cricket and table tennis, and I’m learning Arabic.

If you have an internship opening or a web project in mind, tell me what you’re working on and how I can help.

[nasadmansuri.work@gmail.com](mailto:nasadmansuri.work@gmail.com) · [GitHub](https://github.com/Nasadmansuri) · [LinkedIn](https://www.linkedin.com/in/nasadmansuri/)
