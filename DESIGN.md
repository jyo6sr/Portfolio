# Portfolio Website --- Design Specification

**Status:** Initial design baseline\
**Version:** 1.0\
**Last updated:** 11 December 2026

------------------------------------------------------------------------

## 1. Product vision

Build a multi-page personal portfolio that communicates the owner's
identity, technical capabilities, engineering work, and personal story.

The portfolio is more than a résumé website. It should combine:

-   A personal introduction and story.
-   Clear evidence of technical skills and achievements.
-   Detailed project case studies.
-   A memorable, AI-powered guide that helps visitors explore the
    website.

### Product principles

1.  **Clarity:** Visitors should quickly understand who the owner is and
    what they build.
2.  **Credibility:** Claims should be supported by projects,
    credentials, contributions, or measurable evidence.
3.  **Storytelling:** Explain the reasoning and engineering behind
    projects, not only their final appearance.
4.  **Usability:** Navigation and essential content must work without
    the AI Agent.
5.  **Personality:** The Memory Wall and AI Agent should make the
    experience distinctive without distracting from professional
    content.
6.  **Accessibility:** Maintain readable contrast, keyboard support,
    responsive layouts, and reduced-motion support.

------------------------------------------------------------------------

## 2. Information architecture

### Primary navigation

-   Home
-   Tech
-   Projects
-   Resume
-   AI Agent (persistent assistant entry point)

A Contact link should also be available in the footer and, where
appropriate, the navigation.

### Sitemap

``` text
/
├── Home
│   ├── Hero
│   ├── About Me
│   ├── Education & Experience
│   ├── Focus Areas
│   ├── Memory Wall
│   └── Contact
│
├── /tech
│   ├── Technical Skills
│   ├── Certifications
│   └── Contributions
│
├── /projects
│   ├── Project Gallery
│   ├── Category Filters
│   └── /projects/[slug]
│       └── Project Case Study
│
└── Resume (downloadable document)
```

The AI Agent is a persistent site-wide experience, not a separate
primary content page.

------------------------------------------------------------------------

## 3. Brand and visual direction

### Design direction

**Blue / White Editorial Technology**

The visual identity should combine editorial typography and generous
whitespace with a clean, contemporary technical interface.

The site should feel: - Professional and credible. - Calm and
approachable. - Creative without being visually noisy. - Technical
without relying on generic "hacker" aesthetics.

Avoid excessive gradients, unnecessary glassmorphism, decorative
floating elements, and animation that does not help explain content or
interaction.

### Page colour identities

Use one dominant colour identity per page while retaining shared brand
colours, navigation, buttons, and interaction patterns across the entire
site.

  -----------------------------------------------------------------------
  Page              Dominant colour   Supporting        Intended feeling
                                      colours           
  ----------------- ----------------- ----------------- -----------------
  Home              White `#FFFFFF`   Ice Blue          Personal, open,
                                      `#E3F2FD`, Deep   welcoming
                                      Blue `#0D47A1`    

  Tech              Ice Blue          White `#FFFFFF`,  Structured,
                    `#E3F2FD`         Primary Blue      clear, technical
                                      `#2196F3`         

  Projects          Deep Blue         Primary Blue      Immersive,
                    `#0D47A1`         `#2196F3`, White  focused,
                                      `#FFFFFF`         technical

  AI Agent          White `#FFFFFF`   Primary Blue      Consistent,
                                      `#2196F3`, Deep   approachable,
                                      Blue `#0D47A1`    interactive
  -----------------------------------------------------------------------

### Brand palette

  ------------------------------------------------------------------------
  Token                    Hex                     Intended use
  ------------------------ ----------------------- -----------------------
  `--color-white`          `#FFFFFF`               Main surfaces and text
                                                   on dark backgrounds

  `--color-ice-blue`       `#E3F2FD`               Soft section
                                                   backgrounds and panels

  `--color-sky-blue`       `#90CAF9`               Decorative details,
                                                   subtle borders, visual
                                                   accents

  `--color-primary-blue`   `#2196F3`               Primary actions, links,
                                                   active states

  `--color-deep-blue`      `#0D47A1`               Strong headings, dark
                                                   surfaces, emphasis
  ------------------------------------------------------------------------

Use the palette with restraint. Do not use every colour at equal visual
weight.

**Contrast rule:** Verify text and interactive-state contrast before
release. Prefer white text on Deep Blue. Avoid small white text on Sky
Blue and avoid small Primary Blue text on white unless the final
contrast ratio is verified.

### Typography

  -----------------------------------------------------------------------
  Typeface                Role                    Usage
  ----------------------- ----------------------- -----------------------
  Instrument Serif        Display                 Hero headings, section
                                                  titles, project titles,
                                                  selected editorial
                                                  statements

  Geist Mono              Interface mono          Navigation details,
                                                  compact labels,
                                                  buttons, metadata, AI
                                                  Agent interface

  JetBrains Mono Variable Technical mono          Code snippets,
                                                  technical annotations,
                                                  terminal-style details
  -----------------------------------------------------------------------

Both Geist Mono and JetBrains Mono are monospace families. Do not use
them interchangeably for all text. Use Geist Mono for selected interface
details and JetBrains Mono for code-oriented content.

A readable sans-serif body face may be introduced if testing shows that
long paragraphs are difficult to read in monospace. This is a deliberate
readability allowance, not a change to the display typography.

### Layout and spacing

Use an 8-point spacing scale as the starting system.

  Element                    Starting value
  ------------------------ ----------------
  Small gap                             8px
  Standard component gap               16px
  Card padding                         24px
  Section spacing                 80--120px
  Maximum content width        1120--1200px
  Mobile side padding                  20px

These are design tokens, not rigid rules. Adjust spacing based on
content density and viewport size.

------------------------------------------------------------------------

## 4. Page specifications

## 4.1 Home

**Purpose:** Introduce the person behind the work and establish a
memorable first impression.

### Section 1 --- Hero

Include: - Name and concise professional positioning. - A short,
specific introduction. - Primary action: View Projects. - Secondary
action: Download Resume. - Links to GitHub, LinkedIn, and email. -
Optional portrait or distinctive visual element.

The headline should communicate the owner's current professional
direction without overstating experience or expertise.

### Section 2 --- About Me

Include: - Background and educational context. - What sparked an
interest in technology. - Interests in software engineering, creativity,
and problem-solving. - What the owner enjoys building. - Current
learning or exploration areas.

Keep the writing personal, specific, and concise.

### Section 3 --- Education & Experience

Use a chronological timeline.

Potential entries: - Degree, institution, and dates. - Relevant academic
achievements. - Internships and work experience. - Technical training. -
Hackathons, competitions, and extracurricular experiences.

Only include verified dates, roles, and achievements.

### Section 4 --- Focus Areas

Show current areas of focus, which may include: - Software
Development. - Generative AI. - Backend Engineering. - Data Structures
and Algorithms. - System Design.

For each focus area, explain what is being learned, built, or explored.
Distinguish current learning from demonstrated professional experience.

### Section 5 --- Memory Wall

**Purpose:** Show the personal journey beyond technical achievements.

Possible content: - College memories. - Hackathons and events. -
Learning milestones. - Achievements. - Behind-the-scenes project
moments. - Personal photographs and short captions.

Use a scrapbook or editorial masonry layout with dates and short
context. Keep this section visually distinct from the technical sections
while maintaining the overall brand palette.

### Section 6 --- Contact

Include: - Email. - LinkedIn. - GitHub. - Resume link. - A concise
invitation to connect.

------------------------------------------------------------------------

## 4.2 Tech

**Purpose:** Demonstrate technical capability with evidence and context.

### Section 1 --- Technical Skills

Organize skills into categories rather than presenting an unstructured
logo wall.

Suggested categories: - Programming Languages. - Frontend Development. -
Backend Development. - Databases. - AI / Machine Learning. - Developer
Tools. - Computer Science Fundamentals.

Each skill entry may include: - Technology name and logo. - Honest
familiarity or proficiency descriptor. - Where it has been used. -
Related project or evidence link.

Avoid arbitrary percentage-based skill bars. Do not list technologies
that cannot be discussed or demonstrated.

### Section 2 --- Certifications

Each certification should show: - Certificate title. - Issuing
organization. - Completion date. - Relevant skills or learning
outcomes. - Credential URL or certificate image, where available.

### Section 3 --- Contributions

Potential evidence: - GitHub contributions. - Open-source pull
requests. - Issues resolved. - Technical articles. - Community
participation. - Hackathons and competitions.

Distinguish personal projects from external contributions. Do not imply
that a contribution graph alone proves engineering proficiency.

------------------------------------------------------------------------

## 4.3 Projects

**Purpose:** Make engineering ability visible through complete project
stories.

### Project gallery

Each project card should show: - Project title. - One- or two-sentence
summary. - Project thumbnail or product screenshot. - Category. -
Technologies used. - Date or timeframe. - Status, where useful. - Link
to the case study.

### Filters

Suggested filters: - All Projects. - Software Development. - Generative
AI. - Machine Learning. - Web Development. - Other.

Optional sorting: - Featured. - Newest. - Project type.

### Project case study template

Every substantial project should have a dedicated route, such as
`/projects/[slug]`.

1.  **Project Overview**
    -   Name, summary, date, role, duration, team size, status.
2.  **Problem**
    -   What problem was identified?
    -   Who experiences it?
    -   Why does it matter?
    -   What limitations exist in current solutions?
3.  **Idea and Proposed Solution**
    -   Initial idea.
    -   Proposed approach.
    -   Target users.
    -   Main objectives.
4.  **Research and Planning**
    -   Research performed.
    -   Requirements.
    -   Existing solution analysis.
    -   Technical feasibility.
    -   Design decisions.
5.  **Features**
    -   Major features.
    -   User value.
    -   Screenshots or short demonstrations.
    -   Implementation notes.
6.  **Technical Architecture**
    -   Architecture diagram.
    -   Frontend and backend.
    -   Database and APIs.
    -   AI/ML components, where applicable.
    -   Data flow.
7.  **Technology Choices**
    -   Technologies used.
    -   Why each important technology was selected.
8.  **Challenges and Solutions**
    -   Significant engineering challenges.
    -   Debugging and trade-offs.
    -   How the challenges were resolved.
9.  **Achievements and Results**
    -   Measured performance.
    -   Evaluation metrics and methodology.
    -   Real usage or adoption, if available.
    -   Competition results or awards.
    -   Verified technical outcomes.
10. **Learnings and Future Scope**
    -   What was learned.
    -   Known limitations.
    -   Next improvements.
11. **Project Links**
    -   GitHub repository.
    -   Live demo.
    -   Documentation, where relevant.

Do not invent metrics or claim outcomes that were not measured. If
quantitative results are unavailable, explain verified technical
achievements and limitations.

------------------------------------------------------------------------

## 5. AI Portfolio Agent

### Product concept

A site-wide AI guide that helps visitors understand and navigate the
portfolio. It should be more than a generic chatbot: it should
understand portfolio content and perform a limited set of useful,
visible website actions.

### Primary capabilities

1.  Answer questions about the portfolio owner.
2.  Explain skills, education, experience, and projects.
3.  Find projects based on a visitor's interests.
4.  Navigate to relevant pages and sections.
5.  Highlight relevant content on screen.
6.  Open a selected project case study.
7.  Offer a guided portfolio tour.
8.  Share approved fun facts from the Memory Wall.
9.  Provide a recruiter-focused tour.

### Interaction modes

**Friendly Guide** - Helps visitors explore. - Answers general portfolio
questions. - Shares approved personal facts. - Suggests relevant
sections.

**Recruiter Mode** - Gives a concise professional introduction. -
Highlights relevant technical skills. - Finds projects matching a
recruiter's interests. - Shows education, experience, achievements, and
resume. - Provides contact links.

Use one consistent agent identity with different interaction modes.

### Example interaction

Visitor: "Show me a project about LLMs."

Expected flow: 1. Interpret the request. 2. Search structured project
data for relevant tags and descriptions. 3. Select the best matching
project or present multiple relevant matches. 4. Explain briefly why the
project matches. 5. Navigate to the Projects page. 6. Highlight the
matching project card. 7. Offer to open its case study.

### Agent architecture

``` text
Visitor
  |
  v
Next.js Agent Interface
  |
  v
FastAPI Agent Orchestrator
  |
  +--> LLM API
  |      |
  |      +--> Intent understanding
  |      +--> Tool selection
  |
  +--> Portfolio Data
  |      |
  |      +--> Projects
  |      +--> Skills
  |      +--> Education
  |      +--> Experience
  |      +--> Approved Memory Wall facts
  |
  v
Validated Website Actions
  |
  +--> Navigate
  +--> Scroll to section
  +--> Highlight project
  +--> Open case study
  +--> Show recruiter summary
```

### Controlled action interface

The model must not execute arbitrary JavaScript or manipulate arbitrary
page elements. It should request a small set of predefined actions. The
frontend validates each action and its arguments before execution.

Illustrative actions:

``` ts
type PortfolioAction =
  | { type: "navigate"; page: "home" | "tech" | "projects" }
  | { type: "scroll_to"; sectionId: string }
  | { type: "highlight_project"; projectSlug: string }
  | { type: "open_case_study"; projectSlug: string }
  | { type: "show_recruiter_summary" };
```

Only known page IDs, section IDs, and project slugs should be accepted.

### Privacy and reliability

-   Do not expose API keys in frontend code.
-   Validate and rate-limit public AI endpoints.
-   Do not allow the agent to invent personal details, credentials,
    project results, or achievements.
-   Use approved portfolio data as the source of truth.
-   Keep essential navigation usable if the AI service is unavailable.
-   Provide clear loading, error, and fallback states.
-   Respect keyboard accessibility and reduced-motion preferences.
-   Avoid storing visitor conversations unless there is a clear need and
    an appropriate privacy notice.

### Retrieval strategy

Start with structured portfolio data and tool calling. The initial
portfolio is small enough that a vector database and RAG pipeline are
not necessary.

Consider retrieval augmentation only when the content volume or document
complexity justifies it.

------------------------------------------------------------------------

## 6. Technology stack

### Frontend

  Technology                        Responsibility
  --------------------------------- -------------------------------------------------
  Next.js                           Multi-page application, routing, rendering, SEO
  TypeScript                        Type safety and maintainability
  Tailwind CSS                      Styling and responsive design
  Motion (formerly Framer Motion)   UI transitions and animations
  shadcn/ui                         Reusable accessible UI primitives
  Lucide React                      Icons
  Zod                               Runtime validation of data and action payloads

### Backend

  Technology   Responsibility
  ------------ ----------------------------------
  Python       Backend and AI development
  FastAPI      REST API and agent orchestration
  Pydantic     Request and response validation

### Data and AI

  -----------------------------------------------------------------------
  Technology                          Responsibility
  ----------------------------------- -----------------------------------
  PostgreSQL                          Structured portfolio content, if
                                      dynamic storage is needed

  LLM API                             Natural-language understanding and
                                      responses

  Tool calling                        Requesting approved portfolio
                                      actions

  Redis (optional)                    Caching or conversation state if
                                      justified
  -----------------------------------------------------------------------

### Deployment and supporting services

  Service                 Responsibility
  ----------------------- ----------------------------
  Vercel                  Frontend deployment
  Render or Railway       FastAPI deployment
  GitHub                  Version control and CI/CD
  Cloudinary (optional)   Image storage and delivery

### Implementation principle

Do not introduce every dependency at the beginning. Build the static and
responsive portfolio first, then add dynamic data, backend APIs, and the
AI Agent.

The website must remain useful even when the backend or LLM service is
unavailable.

------------------------------------------------------------------------

## 7. Repository structure

``` text
portfolio/
├── frontend/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── tech/
│   │   ├── projects/
│   │   ├── projects/[slug]/
│   │   └── layout.tsx
│   ├── components/
│   │   ├── navigation/
│   │   ├── home/
│   │   ├── tech/
│   │   ├── projects/
│   │   ├── agent/
│   │   └── ui/
│   ├── hooks/
│   ├── lib/
│   ├── public/
│   └── styles/
│
├── backend/
│   └── app/
│       ├── routers/
│       ├── services/
│       ├── agents/
│       ├── models/
│       ├── schemas/
│       └── main.py
│
├── design.md
└── README.md
```

Adjust the structure as implementation requirements become clearer.
Avoid creating empty abstractions before they are needed.

------------------------------------------------------------------------

## 8. Quality requirements

### Responsive design

-   Support mobile, tablet, laptop, and large desktop layouts.
-   Design mobile navigation and cards intentionally.
-   Prevent horizontal overflow.
-   Keep project case studies readable on narrow screens.

### Accessibility

-   Semantic HTML.
-   Keyboard-accessible navigation and agent controls.
-   Visible focus states.
-   Meaningful image alt text.
-   Sufficient colour contrast.
-   Reduced-motion support.

### Performance

-   Optimize and appropriately size images.
-   Lazy-load non-critical media.
-   Avoid unnecessary client-side JavaScript.
-   Keep animations lightweight.
-   Monitor Core Web Vitals.

### SEO

-   Page-specific titles and descriptions.
-   Open Graph metadata.
-   Descriptive URLs.
-   Sitemap and robots configuration.
-   Structured data where appropriate.

### Security

-   Keep secrets on the server.
-   Validate API inputs.
-   Rate-limit public endpoints.
-   Restrict agent actions to an allowlist.
-   Sanitize user-provided content before rendering.

------------------------------------------------------------------------

## 9. Development phases

### Phase 1 --- Planning and design

-   Finalize personal brand and content.
-   Confirm page structure.
-   Create wireframes.
-   Establish colour, typography, spacing, and component tokens.
-   Define the AI Agent interaction flows.

### Phase 2 --- Frontend foundation

-   Initialize Next.js and TypeScript.
-   Configure fonts and design tokens.
-   Build navigation and footer.
-   Implement responsive Home, Tech, and Projects pages.
-   Create reusable components.

### Phase 3 --- Project case studies

-   Build a reusable case study template.
-   Add project content and screenshots.
-   Add architecture diagrams and technical explanations.
-   Verify repository and demo links.

### Phase 4 --- Backend and data

-   Set up FastAPI.
-   Define portfolio data schemas.
-   Add PostgreSQL if dynamic content management is needed.
-   Implement required APIs.

### Phase 5 --- AI Agent

-   Build the agent interface.
-   Connect the LLM through FastAPI.
-   Implement structured portfolio lookup and tool calling.
-   Add validated navigation and highlighting actions.
-   Add Recruiter Mode.
-   Test fallback and failure states.

### Phase 6 --- Quality and deployment

-   Test responsive layouts.
-   Test accessibility and keyboard navigation.
-   Optimize performance and SEO.
-   Test AI safety and rate limits.
-   Deploy frontend and backend.
-   Connect the custom domain.

------------------------------------------------------------------------

## 10. Decisions and open questions

### Confirmed decisions

-   Multi-page portfolio: Home, Tech, and Projects.
-   Individual project case study pages.
-   Home includes About, Education & Experience, Focus Areas, and Memory
    Wall.
-   Tech includes Skills, Certifications, and Contributions.
-   Projects include problem, idea, features, technology, dates,
    achievements, metrics where available, GitHub, and live demo.
-   A persistent AI Portfolio Agent will assist visitors with navigation
    and portfolio discovery.
-   Typography: Instrument Serif, Geist Mono, and JetBrains Mono
    Variable.
-   Brand palette: White, `#E3F2FD`, `#90CAF9`, `#2196F3`, `#0D47A1`.
-   Page colour emphasis: Home---White; Tech---Ice Blue; Projects---Deep
    Blue.
-   AI Agent retains a consistent blue-and-white appearance.
-   Proposed stack: Next.js, TypeScript, Tailwind CSS, Motion, FastAPI,
    PostgreSQL when needed, and an LLM API.

### To finalize before implementation

-   Exact personal headline and About Me content.
-   Final logo or wordmark.
-   Whether a separate sans-serif body font will be used.
-   Exact agent name, avatar style, and animation approach.
-   Initial project list and verified project details.
-   Whether portfolio content should be managed through static files or
    a database.
-   Hosting provider and custom domain.
-   Resume and contact details.

------------------------------------------------------------------------

## 11. Definition of done

The initial portfolio release is ready when:

-   Home, Tech, and Projects work as complete responsive pages.
-   Project cards open dedicated case studies.
-   Skills, certifications, contributions, and project claims are
    accurate.
-   GitHub, demo, resume, and contact links work.
-   The design system is consistent across pages.
-   The AI Agent can answer from approved portfolio information.
-   The AI Agent can navigate and highlight content using validated
    actions.
-   The website remains fully navigable if the AI backend is offline.
-   Accessibility, performance, SEO, and security checks have been
    completed.
