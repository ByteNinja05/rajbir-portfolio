# Rajbir Singh — Developer Portfolio

An AI-inspired, single-page developer portfolio built with **Angular 21**, **TypeScript**, and **Tailwind CSS 4**. It presents Rajbir Singh's full-stack and machine-learning work through an interactive dashboard-style interface with a boot-sequence introduction, animated role rotation, project case-study modals, and sections for skills, experience, education, and contact links.

## Overview

This repository contains the frontend for Rajbir's personal portfolio. The site is designed as a dark, terminal-inspired experience: visitors first see a short system-boot sequence, then enter a dashboard with a profile hero, availability status, downloadable résumé, headline statistics, and a professional summary.

The featured projects described on the site span enterprise full-stack development, computer vision, sports analytics, and interactive frontend engineering. Each project card opens a detailed modal covering the project's overview, architecture flow, engineering challenges, technology stack, status, and key learnings.

## Features

- **Animated introduction** — a staged boot sequence followed by the main portfolio dashboard.
- **Rotating role headline** — cycles through roles such as AI-powered full-stack developer, machine-learning enthusiast, and Angular/ASP.NET developer.
- **Interactive project showcase** — four featured projects with detailed case-study modals:
  - Smart Grocery Management System
  - Real-Time Face Attendance System
  - FIFA World Cup Analyzer & Predictor
  - AI Portfolio Assistant
- **Skills matrix** — languages, frameworks, databases, APIs, DevOps tools, and AI/ML skills presented in a responsive grid.
- **Experience timeline** — internships and leadership experience, including full-stack enterprise development and AI/computer-vision work.
- **Education section** — B.Tech in Computer Science & Engineering from KIIT University, plus earlier schooling.
- **Résumé download** — the current résumé PDF is served directly from the site's public assets.
- **Contact terminal** — a terminal-styled contact panel linking to email, LinkedIn, and GitHub.
- **Responsive dashboard UI** — slide-in sidebar navigation, smooth section scrolling, ambient glow effects, mouse-follow lighting, and scroll-triggered section reveals.

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Angular 21.2 (standalone component) |
| Language | TypeScript 5.9 |
| Styling | Tailwind CSS 4.3 via PostCSS, plus component CSS animations |
| Reactive utilities | RxJS 7.8 |
| Build tooling | Angular CLI / Angular Build 21.2 |
| Unit-test tooling | Vitest 4 with jsdom (configured via Angular) |
| Formatting | Prettier 3.8, EditorConfig |
| Package manager | npm 10.9.8 (declared in `package.json`) |

The application is intentionally frontend-only: portfolio content is defined in the Angular component and template, and static files such as the profile photo and résumé are served from `public/`.

## Getting Started

### Prerequisites

- Node.js (a version supported by Angular 21)
- npm

### Installation

```bash
git clone https://github.com/ByteNinja05/rajbir-portfolio.git
cd rajbir-portfolio
npm install
```

### Run locally

```bash
npm start
```

Then open [http://localhost:4200/](http://localhost:4200/). The development server reloads automatically when source files change.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Angular development server (`ng serve`). |
| `npm run build` | Create an optimised production build in `dist/`. |
| `npm run watch` | Rebuild continuously using the development configuration. |
| `npm test` | Run unit tests with the configured Vitest-based Angular test builder. |
| `npm run ng -- <command>` | Run any Angular CLI command through the project's local CLI. |

## Project Structure

```text
rajbir-portfolio/
├── public/                  # Static assets copied to the build output
│   ├── profile.jpg          # Profile photo shown in the hero
│   ├── favicon.jpg          # Site icon referenced by index.html
│   └── Rajbir_Singh_*.pdf   # Downloadable résumé
├── src/
│   ├── app/
│   │   ├── app.ts           # Portfolio data and interaction logic
│   │   ├── app.html         # Dashboard, sections, and project modal markup
│   │   ├── app.css          # Fade/role animations and global tweaks
│   │   ├── app.config.ts    # Application providers (router, error listeners)
│   │   └── app.routes.ts    # Route definitions (currently empty)
│   ├── index.html           # HTML shell and page title
│   ├── main.ts              # Application bootstrap
│   └── styles.css           # Tailwind CSS entry point
├── angular.json             # Build, serve, and test configuration
├── package.json             # Dependencies and npm scripts
└── tsconfig*.json           # TypeScript configuration (strict mode)
```

## Customisation

Most portfolio content can be updated without restructuring the app:

- **Roles, projects, statistics, and experience** — edit the `roles`, `projects`, `stats`, and `experiences` arrays in `src/app/app.ts`. Each project supports a title, description, tech list, status, overview, architecture, challenges, and learnings, all of which render automatically in the card and modal.
- **Skills, education, summary, and contact links** — edit the corresponding sections in `src/app/app.html`.
- **Profile photo and résumé** — replace the files in `public/` and update the `profile.jpg` image source or résumé download link in `src/app/app.html` if the filenames change.
- **Theme and motion** — adjust the Tailwind utility classes in `src/app/app.html` for colours and layout, and `src/app/app.css` for fade and typing-cursor animations.
- **Page title and favicon** — update `src/index.html`.

## Build and Deployment

Create a production build with:

```bash
npm run build
```

The production configuration is the default in `angular.json`: it enables optimisation and output hashing, and enforces bundle budgets (500 kB warning / 1 MB error for the initial bundle). Everything in `public/` is copied to the output root, so the profile image, favicon, and résumé are served alongside the app.

The build output in `dist/` is a static site and can be hosted on any static host or CDN. Because the app currently defines no routes and navigates by scrolling between sections, no SPA rewrite rules are required; if client-side routes are added later, configure the host to fall back to `index.html`. Note that `src/index.html` sets `<base href="/">`, so adjust it if the site is deployed under a sub-path.

## Author

**Rajbir Singh** — AI-powered full-stack developer working with Angular, ASP.NET Core, Python, and machine learning.

- GitHub: [github.com/ByteNinja05](https://github.com/ByteNinja05)
- LinkedIn: [linkedin.com/in/rajbirsingh005](https://linkedin.com/in/rajbirsingh005)
