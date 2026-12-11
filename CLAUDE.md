# CLAUDE.md — Portfolio Project Instructions

These instructions apply to every session in this repository. Read them before doing anything else.

---

## 1. Read these files at the start of EVERY session

Before planning, writing code, or answering a question about the project, read in this order:

1. `PROJECT.md` — scope, website structure, phases, stack, quality requirements, definition of done.
2. `design.md` — brand identity, colour, typography, spacing, page specifications, AI Agent design.
3. `README.md` — setup instructions, if it exists.
4. Any files directly relevant to the current task.

Then, before writing any code, state in 2–3 lines:
- Which phase we are in (see Section 8).
- What the current task is.
- Which sections of PROJECT.md and design.md apply to it.

If `PROJECT.md` or `design.md` is missing, stop and tell the user. Do not proceed from memory.

---

## 2. Source of truth

- `design.md` governs visual design, UX, page content structure, and agent behaviour.
- `PROJECT.md` governs scope, phases, the technology stack, and the definition of done.
- If the two files conflict, stop and ask the user. Do not silently choose one.
- Do not edit `PROJECT.md` or `design.md` unless the user explicitly asks. If you think they should change, propose the change and wait.

### Known conflicts and gaps to resolve with the user

Raise these with the user before building the affected part:

| # | Topic | Conflict or gap |
|---|---|---|
| 1 | Resume | `design.md` lists Resume in primary navigation. `PROJECT.md` navigation does not. Resume is a downloadable document, not a page. |
| 2 | Body typeface | `PROJECT.md` specifies a readable sans-serif for body text. `design.md` treats it as an allowance pending readability testing. Ask which to use. |
| 3 | Contact placement | `design.md` places Contact in the footer and, where appropriate, the nav. `PROJECT.md` lists Contact as a Home section. Build it as a Home section and also in the footer unless told otherwise. |
| 4 | Agent name, avatar, animation | Not decided. Use neutral placeholders and ask before finalising. |
| 5 | Content management | Undecided: static files or database. Default to static, typed data files (see Section 4). |
| 6 | Hosting and domain | Undecided. |
| 7 | Logo or wordmark | Not provided. Use a text placeholder. |

---

## 3. Non-negotiable rules

### Content integrity
- Never invent names, dates, roles, employers, degrees, grades, certifications, contributions, metrics, users, or achievements.
- If a real value is missing, use a visible placeholder in the form `TODO(content): <what is needed>`. Never fill it with plausible-sounding text.
- Project metrics are shown only when a measurement method exists. Otherwise, present verified technical achievements and stated limitations.
- Separate current learning from professional experience in every section that touches both.
- Keep a clear distinction between personal projects and external contributions.

### Design system
- Use only these brand colours, as CSS tokens:
  - `--color-white: #FFFFFF`
  - `--color-ice-blue: #E3F2FD`
  - `--color-sky-blue: #90CAF9`
  - `--color-primary-blue: #2196F3`
  - `--color-deep-blue: #0D47A1`
- Do not introduce any other colour without asking. Derived neutrals for text may be added only if contrast is verified.
- Use one dominant colour per page, as specified in `design.md` Section 3:
  - Home: White
  - Tech: Ice Blue
  - Projects: Deep Blue
  - AI Agent: White and Primary Blue, consistent across all pages
- Typefaces and their roles:
  - Instrument Serif — display headings, section titles, project titles.
  - Geist Mono — navigation details, labels, buttons, metadata, agent interface.
  - JetBrains Mono Variable — code and technical annotations only.
  - Do not use the two monospace families interchangeably.
- Spacing uses the 8-point scale: 8 / 16 / 24 px, section spacing 80–120 px, max content width 1120–1200 px, mobile side padding 20 px.
- Contrast: prefer white text on Deep Blue. Do not use small white text on Sky Blue. Do not use small Primary Blue text on white unless the contrast ratio is verified and meets WCAG AA.
- Avoid heavy gradients, glassmorphism, decorative floating elements, and animation that does not explain content or interaction.

### Website architecture
- Navigation, content, and all project case studies must work with the AI Agent disabled or unreachable.
- AI failures show a clear, non-blocking fallback state. They must never break page rendering or navigation.

### AI Agent safety
- The frontend never contains API keys or LLM credentials. All model calls go through the FastAPI backend.
- The model may only request actions from this allowlist:
  - `navigate` — page: `home` | `tech` | `projects`
  - `scroll_to` — sectionId (must exist in the page registry)
  - `highlight_project` — projectSlug (must exist in the project data)
  - `open_case_study` — projectSlug (must exist in the project data)
  - `show_recruiter_summary`
- Validate every action on the frontend with Zod before executing it. Reject unknown types, unknown IDs, and unknown slugs.
- Never execute model output as JavaScript. Never manipulate arbitrary DOM elements. Never use `eval`, `new Function`, or `dangerouslySetInnerHTML` for model output.
- Answers come only from approved portfolio data. The agent must not invent personal details, credentials, project results, or achievements. If the data does not contain the answer, say so.
- Validate and rate-limit all public AI endpoints in FastAPI.
- Do not store visitor conversations unless the user explicitly asks for it and a privacy notice is added.
- Use structured data and tool calling. Do not add a vector database or RAG pipeline in the initial version.

### Scope control
- Build the static, responsive site first. Add backend and agent work only in the phase order in Section 8.
- Do not add analytics, a CMS, advanced agent memory, Redis, or any "future enhancement" from `PROJECT.md` Section 11 until the initial version is stable and the user asks.
- Do not create empty folders or placeholder abstractions before they are needed.

---

## 4. Data and typing

- All portfolio content (projects, skills, certifications, education, experience, focus areas, memory wall entries) lives in typed data files under `frontend/lib/` for the static phase.
- Define a Zod schema for each content type. Infer TypeScript types from the schemas.
- The backend mirrors the same content in Pydantic models under `backend/app/schemas/` or `backend/app/models/`, so the API contract stays consistent.
- Every project entry must carry: `slug`, `title`, `summary`, `category`, `technologies`, `dates`, `status`, `links` (github, demo), and a `caseStudy` object with the sections listed in `PROJECT.md` Section 3. Sections without verified content are marked as `TODO(content)`, never filled.
- Keep one source of truth for the slugs and section IDs used by both the UI and the agent action validator.

---

## 5. Frontend standards

- Next.js App Router, TypeScript in strict mode, Tailwind CSS, shadcn/ui, Lucide React, Motion, Zod.
- Use semantic HTML: one `h1` per page, logical heading order, `nav`, `main`, `footer`, `section` with labels.
- Every interactive element is reachable by keyboard and shows a visible focus state.
- Every meaningful image has alt text. Decorative images use `alt=""`.
- Respect `prefers-reduced-motion`. Disable or reduce non-essential motion when it is set.
- No horizontal overflow at any width. Case study content must remain readable on narrow screens.
- Use `next/image` with sized images. Lazy-load non-critical media.
- Each page has its own `title`, `description`, and Open Graph metadata.
- Keep client components small. Prefer server components unless interactivity requires otherwise.

---

## 6. Backend standards

- FastAPI with Pydantic v2 models for every request and response.
- Return consistent error shapes. Never return stack traces to the client.
- Read secrets from environment variables. Provide a `.env.example` with placeholder names only.
- Add input length limits to any text the agent receives.
- Log errors server-side without logging visitor message content by default.

---

## 7. How to work

- Work in small, reviewable changes. One feature or one section per change.
- Before starting a task, confirm the phase and the relevant spec sections (Section 1).
- Before finishing a task, report:
  1. Files created or changed.
  2. What was verified and how (build, lint, manual check, responsive check).
  3. Any `TODO(content)` items introduced.
  4. Any conflict or gap from Section 2 that was encountered.
- Do not claim the site is accessible, performant, or secure without running the relevant check.
- If a requirement in these files is unclear, ask one focused question instead of guessing.

---

## 8. Phases

Track the current phase here. Update it when a phase is complete.

**Current phase:** 1 — Planning and design

| Phase | Name | Status |
|---|---|---|
| 1 | Planning and design: content, wireframes, tokens | In progress |
| 2 | Frontend foundation: Next.js, fonts, tokens, nav, footer, Home, Tech, Projects gallery | Not started |
| 3 | Project case studies: template, content, diagrams, link verification | Not started |
| 4 | Backend and data: FastAPI, schemas, APIs, PostgreSQL only if needed | Not started |
| 5 | AI Agent: UI, LLM integration, tool calling, validated actions, Recruiter Mode, fallbacks | Not started |
| 6 | Quality and deployment: responsive, accessibility, performance, SEO, security, deploy, domain | Not started |

Do not begin a phase before the previous phase is complete, unless the user says otherwise.

---

## 9. Definition of done (summary)

The initial release is ready only when:

- Home, Tech, and Projects are complete, responsive pages.
- Project cards open dedicated case studies with accurate content.
- Skills, certifications, contributions, and project claims are verified.
- GitHub, demo, resume, and contact links work.
- The design system is consistent across pages.
- The site is fully navigable with the agent offline.
- The agent answers only from approved data and performs only allowlisted actions.
- Recruiter Mode works.
- Accessibility, performance, SEO, and security checks are complete.
- Frontend and backend are deployed, and the README contains setup instructions.

Full checklists: `PROJECT.md` Section 10 and `design.md` Section 11.
