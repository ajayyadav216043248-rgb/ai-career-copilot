# AI Career Copilot

An AI-powered career platform that helps you land your dream job with personalized guidance at every step.

![Next.js](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8)

## Features

| Feature | Description |
|---------|-------------|
| **Resume Analyzer** | ATS scoring, keyword optimization, strengths/weaknesses analysis |
| **Job Matcher** | AI-powered job matching based on your skills and career goals |
| **Interview Prep** | Role-specific questions with tips and sample answers |
| **Skills Gap Analysis** | Identify missing skills with learning resources |
| **Cover Letter Generator** | Personalized cover letters in seconds |
| **Career Dashboard** | Central hub tracking your progress across all tools |
| **Profile Management** | Persistent profile powering all AI recommendations |

## Tech Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **State:** Zustand (with localStorage persistence)
- **AI:** OpenAI API (with intelligent demo fallback)
- **Icons:** Lucide React

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- OpenAI API key (optional — demo mode works without it)

### Installation

```bash
cd ai-career-copilot
npm install
```

### Environment Setup

Copy the example env file and add your OpenAI key:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
OPENAI_API_KEY=sk-your-key-here
OPENAI_MODEL=gpt-4o-mini
```

> **Note:** The app works without an API key using smart demo responses. Add your key for fully personalized AI output.

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
src/
├── app/
│   ├── page.tsx              # Landing page
│   ├── (app)/                # App layout with sidebar
│   │   ├── dashboard/        # Career dashboard
│   │   ├── resume/           # Resume analyzer
│   │   ├── jobs/             # Job matcher
│   │   ├── interview/        # Interview prep
│   │   ├── skills/           # Skills gap analysis
│   │   ├── cover-letter/     # Cover letter generator
│   │   └── profile/          # User profile
│   └── api/                  # API routes
├── components/
│   ├── ui/                   # Reusable UI components
│   └── layout/               # Sidebar, headers
├── lib/
│   ├── ai.ts                 # AI service layer
│   ├── types.ts              # TypeScript interfaces
│   └── utils.ts              # Utility functions
└── store/
    └── career-store.ts       # Zustand state management
```

## Usage Guide

1. **Set up your profile** — Go to Profile and fill in your career details
2. **Analyze your resume** — Paste resume text for ATS scoring and feedback
3. **Find matching jobs** — Get AI-ranked job matches based on your profile
4. **Prepare for interviews** — Generate role-specific practice questions
5. **Identify skill gaps** — See what skills to develop with learning resources
6. **Generate cover letters** — Create tailored letters for any application

## API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/api/analyze-resume` | POST | Analyze resume text |
| `/api/job-match` | POST | Match jobs to profile |
| `/api/interview` | POST | Generate interview questions |
| `/api/skills-gap` | POST | Analyze skill gaps |
| `/api/cover-letter` | POST | Generate cover letter |
| `/api/career-advice` | POST | Get career advice |
| `/api/chat` | POST | Chat with AI copilot |

## License

MIT
