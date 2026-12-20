# Mental Health Survey

An anonymous, multiple-choice online mental health survey built incrementally alongside **The Odin Project — Full Stack JavaScript** curriculum. Every stage is implemented strictly using the concepts covered up to that point in the course, evolving from pure HTML into a full-stack application with a separated frontend and backend.

## How It Works

1. **Overview (`index.html`):** Explains the purpose of the survey, how the multiple-choice format works, and how the anonymous access code lets users retrieve their results without creating an account.
2. **Survey (`quiz.html`):** Displays a randomly generated access code at the start of the test and presents the multiple-choice questions.
3. **Results (`result.html`):** Prompts the user for their access code to fetch and display their calculated score and submitted answers.

## Development Roadmap (The Odin Project Sequence)

- [ ] **Foundations — HTML Foundations:** Semantic structure of all three pages (`index.html`, `quiz.html`, `result.html`) connected via relative links, using headings, paragraphs, and lists (no forms yet)
- [ ] **Foundations — CSS & Flexbox:** Visual styling, typography, spacing, and layout across all three pages
- [ ] **Foundations — JavaScript Basics:** Core logic for random code generation, score calculation, and basic DOM interaction
- [ ] **Intermediate HTML and CSS:** Replace placeholder lists with accessible HTML forms (`<form>`, radio inputs, `<label>`, `<fieldset>`, text input) and refine layouts with CSS Grid
- [ ] **JavaScript:** Client-side form validation, ES6 modules, JSON handling, and asynchronous JS (`fetch`, `async/await`)
- [ ] **Advanced HTML and CSS:** Responsive design and web accessibility improvements
- [ ] **React:** Rebuild the three screens as a standalone frontend application with components, state management, and React Router
- [ ] **Databases (SQL):** Design the relational database schema and SQL queries to store access codes, selected answers, and scores
- [ ] **NodeJS (Express, PostgreSQL, Prisma & APIs):** Build the REST API (`POST` to submit answers and compute scores, `GET` to retrieve results by code) with CORS enabled and connect it to the React frontend

## Planned Stack

- **Frontend:** HTML, CSS, JavaScript → React
- **Backend:** Node.js, Express, Prisma ORM
- **Database:** PostgreSQL

## Current Status

Work in progress — starting **Foundations: HTML Foundations**.