# Project.md — Personal Portfolio & AI Portfolio Agent

## 1. Project Overview

**Project Name:** Personal Portfolio  
**Project Type:** Multi-page Portfolio Website with an AI-powered Portfolio Agent

### Vision
Build a modern, interactive personal portfolio that presents professional identity, technical skills, projects, education, and achievements. Integrate an AI Portfolio Agent that helps visitors explore the portfolio through natural-language conversations.

### Primary Objectives
- Establish a strong professional online presence.
- Showcase technical skills and projects with detailed case studies.
- Demonstrate frontend, backend, and AI engineering capabilities.
- Build a functional AI agent with controlled website interactions.
- Keep the portfolio usable even when the AI service is unavailable.

## 2. Target Audience

- Technical recruiters
- Hiring managers
- Software engineers
- Potential collaborators
- Other developers

## 3. Website Structure

### Home (`/`)
- Hero section
- About Me
- Education & Experience
- Focus Areas
- Memory Wall
- Contact

### Tech (`/tech`)
- Technical Skills
- Certifications
- Contributions

### Projects (`/projects`)
- Project gallery
- Category filters
- Search and discovery
- Individual project case studies

### Project Case Study (`/projects/[slug]`)
Each project should include:
1. Overview
2. Problem Statement
3. Idea & Proposed Solution
4. Research & Planning
5. Key Features
6. System Architecture
7. Technology Stack
8. Challenges & Solutions
9. Results & Achievements
10. Learnings & Future Scope
11. GitHub Repository
12. Live Demo

Only include measured results and genuine achievements.

## 4. Signature Feature — AI Portfolio Agent

A persistent AI assistant available throughout the website.

### Core Capabilities
- Answer questions using approved portfolio information.
- Recommend relevant projects.
- Navigate visitors to website sections.
- Highlight relevant project cards.
- Open project case studies.
- Share approved personal and professional facts.

### Recruiter Mode
Guide recruiters through:
1. Professional introduction
2. Technical skills
3. Relevant projects
4. Education and experience
5. Achievements
6. Resume and contact information

### Example Interaction
**Visitor:** Show me a project involving LLMs.

**Agent:**
- Searches approved project information.
- Navigates to the Projects page.
- Highlights the relevant project.
- Offers to open its case study.

### Safety & Reliability
- Use predefined, allowlisted website actions.
- Never allow arbitrary JavaScript or DOM manipulation.
- Restrict answers to approved portfolio information.
- Provide graceful fallback when the AI backend is unavailable.
- Keep normal website navigation functional without AI.

## 5. Design System

### Design Identity
**Blue / White Editorial Technology**

### Colour Palette

| Colour | Hex |
|---|---|
| White | `#FFFFFF` |
| Ice Blue | `#E3F2FD` |
| Sky Blue | `#90CAF9` |
| Primary Blue | `#2196F3` |
| Deep Blue | `#0D47A1` |

### Typography
- Instrument Serif — display headings
- Geist Mono — interface elements and metadata
- JetBrains Mono Variable — code and technical annotations
- A readable sans-serif — long-form body text

### Page Emphasis
- Home: White dominant
- Tech: Ice Blue dominant
- Projects: Deep Blue dominant
- AI Agent: Consistent white and blue identity

Maintain consistent navigation, buttons, spacing, and agent identity across pages.

## 6. Technology Stack

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- Motion
- shadcn/ui
- Lucide React
- Zod

### Backend
- Python
- FastAPI
- Pydantic

### Data & AI
- Structured portfolio data
- LLM API with tool calling
- PostgreSQL when dynamic storage is required
- Redis only if a concrete requirement emerges

### Deployment & Tools
- Git and GitHub
- Vercel — frontend
- Render or Railway — backend
- Cloudinary — optional media management

### Architecture Decision
Start with structured portfolio data and controlled tool calling. A vector database or RAG pipeline is not required for the initial version.

## 7. Repository Structure

```text
portfolio/
├── frontend/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── tech/
│   │   ├── projects/
│   │   ├── projects/[slug]/
│   │   └── layout.tsx
│   ├── components/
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
├── PROJECT.md
├── README.md
└── .gitignore
```

## 8. Development Roadmap

### Phase 1 — Foundation
- Local environment setup
- GitHub repository setup
- Frontend and backend initialization
- Base project structure
- Design system configuration

### Phase 2 — Frontend Development
- Shared layout and navigation
- Home page
- Tech page
- Projects gallery
- Project case study pages
- Responsive design and accessibility

### Phase 3 — Backend Development
- FastAPI application setup
- Portfolio data schemas
- API endpoints
- Input validation
- Error handling

### Phase 4 — AI Portfolio Agent
- Portfolio knowledge source
- LLM integration
- Tool-calling implementation
- Allowlisted navigation actions
- Recruiter Mode
- Fallback behavior

### Phase 5 — Integration & Testing
- Frontend/backend integration
- Agent interaction testing
- Responsive testing
- Performance and accessibility checks
- Security validation

### Phase 6 — Deployment
- GitHub version control
- Frontend deployment
- Backend deployment
- Environment variable configuration
- Production verification

## 9. Quality Requirements

- Responsive across mobile, tablet, and desktop.
- Accessible navigation and interactions.
- Consistent visual design.
- Reusable frontend components.
- Typed API contracts.
- Secure environment variable handling.
- Validated API inputs.
- Graceful error handling.
- No fabricated project metrics or achievements.
- Core functionality independent of AI availability.

## 10. Definition of Done

The project is complete when:

- All planned pages are implemented.
- Project case studies display complete, accurate information.
- Visitors can navigate without the AI agent.
- The AI agent answers using approved portfolio data.
- Recruiter Mode works correctly.
- Website actions are restricted to approved operations.
- Frontend and backend are deployed.
- The website works across common screen sizes.
- GitHub repository contains documented setup instructions.

## 11. Scope Control

### Initial Version
Prioritize:
- Portfolio pages
- Project case studies
- Responsive UI
- FastAPI backend
- AI Portfolio Agent
- Recruiter Mode

### Future Enhancements
- Analytics dashboard
- Dynamic content management
- Advanced agent memory
- Additional portfolio integrations
- More sophisticated project discovery

Avoid implementing future enhancements before the initial version is stable.

---

**Project Status:** Planning / Initial Setup  
**Primary Goal:** Build and deploy a professional multi-page portfolio with a functional AI Portfolio Agent.