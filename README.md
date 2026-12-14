# SherpaAI — AI-Powered Lead Acquisition Platform

SherpaAI is a web platform presenting AI-powered solutions for HR and recruitment. The project is built with Next.js and TypeScript, with a focus on reusable page architecture, structured content, technical SEO, and lead generation.

## Project Overview

The platform presents several AI solutions for HR teams and recruitment workflows:

- **AI Recruiter** — support for candidate screening and recruitment tasks.
- **Recruitment Automation** — automation of repetitive recruitment workflows.
- **HR Assistant** — AI-assisted information processing and routine HR tasks.
- **Recruitment Chatbot** — candidate communication and information collection.

The application uses a data-driven architecture: solution pages share a common rendering system while their content, metadata, sections, and FAQs are defined independently.

## Key Features

### Reusable Page Architecture

- Dynamic routing based on solution slugs.
- Centralized solution registry.
- Shared page renderer for different solution types.
- Reusable layout components, including headers, footers, and breadcrumbs.
- TypeScript interfaces for structured solution content.

### Technical SEO

- Dynamic metadata generation for individual solution pages.
- Page-specific titles and meta descriptions.
- Canonical URLs.
- Indexing directives.
- XML sitemap and robots.txt generation.
- Static generation of solution pages using `generateStaticParams()`.

### Structured Data

JSON-LD structured data is generated for solution pages:

- `WebPage`
- `BreadcrumbList`
- `FAQPage`

The structured data is generated from the same solution data used to render the page content.

### Lead Generation

- Reusable callback request form.
- API endpoint for handling form submissions.
- Input validation and solution slug verification.
- Email notifications through the Resend API.
- Server-side handling of API credentials.

### Content Architecture

Solution content is represented through typed data structures, including:

- Problems and proposed solutions.
- Capabilities and use cases.
- Workflow descriptions.
- Business value sections.
- Evidence items with explicit status labels.
- Frequently asked questions.
- Primary and secondary calls to action.

## Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Application framework and routing |
| React 19 | UI components |
| TypeScript 5 | Type safety and data models |
| CSS Modules | Component-level styling |
| Resend | Transactional email delivery |
| GitHub | Source control |

## Project Structure

```text
sherpaai-showcase/
├── app/
│   ├── [slug]/              # Dynamic solution pages
│   ├── api/
│   │   └── callback/        # Lead submission endpoint
│   ├── layout.tsx
│   ├── page.tsx             # Homepage
│   ├── robots.ts
│   └── sitemap.ts
├── components/
│   ├── layout/              # Shared layout components
│   └── solutions/           # Solution page renderer and form
├── content/
│   └── solutions/            # Solution data and registry
├── lib/
│   └── seo/                  # Metadata generation
├── public/
├── types/
│   └── solution.ts           # TypeScript content models
├── package.json
└── next.config.ts
```

## Getting Started

### Requirements

- Node.js (LTS recommended)
- npm

### Installation

```bash
git clone https://github.com/SergeyShurekov/sherpaai-showcase.git
cd sherpaai-showcase
npm install
```

### Environment Variables

Create a `.env.local` file:

```env
RESEND_API_KEY=your_resend_api_key
NEXT_PUBLIC_SITE_URL=https://your-domain.com
```

`RESEND_API_KEY` is required for callback email delivery.

`NEXT_PUBLIC_SITE_URL` defines the canonical site origin. If omitted, the application uses its configured default URL.

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production Build

```bash
npm run build
npm run start
```

## Build Verification

The project production build was successfully verified with Next.js 16.3.1.

The build completed TypeScript checks and generated the application routes, including the homepage, dynamic solution pages, callback API, robots.txt, and sitemap.xml.

## Development Focus

The project demonstrates practical implementation of:

- Data-driven Next.js architecture.
- Reusable React components.
- Dynamic routing and static page generation.
- Technical SEO and metadata management.
- Schema.org JSON-LD integration.
- API-based lead submission.
- TypeScript-based content modeling.

---

**Repository:** [github.com/SergeyShurekov/sherpaai-showcase](https://github.com/SergeyShurekov/sherpaai-showcase)
