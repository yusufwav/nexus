# Nexus Tutoring

**An AI-powered university learning platform built to make studying more accessible, interactive, and personalised.**

Nexus Tutoring is an educational platform designed initially for university Computer Science students. It combines AI-assisted tutoring, course materials, and interactive learning tools across two applications: a full-stack web platform and a native Android application.

The project explores how AI can be integrated into the learning process while maintaining a focus on accessibility, usability, and practical educational value.

<p align="center">
  <img src="Screenshot Landing.png" width="100%" />
</p>

**Live application:** https://nexus-tutoring.vercel.app/  
**Repository:** https://github.com/yusufwav/nexus

---

## Overview

University students often have to navigate fragmented learning resources, independently interpret difficult concepts, and find effective ways to practise what they learn.

Nexus aims to bring these activities into one environment.

Rather than functioning solely as an AI chatbot, the platform combines educational content, contextual AI assistance, and tools for active learning.

The project currently consists of two separate applications with different architectural approaches:

- **Web application:** A full-stack platform built with Next.js, PostgreSQL, and BYOK-powered AI functionality.
- **Android application:** An offline-first mobile application built with React Native and Expo, featuring local content storage, practice assessments, and learning progress tracking.

## Features

### AI-Assisted Learning

- AI-powered tutoring through BYOK.
- Conversational assistance for understanding academic concepts.
- Streaming AI responses.
- Tool-calling capabilities for structured interactions.
- Support for user-provided AI provider keys.

### Learning Materials

- Organised course and module content.
- Shared educational notes and resources.
- Note-retrieval infrastructure for contextual AI assistance.
- Local content access on Android.

### Interactive Learning

- Practice quizzes and assessments.
- Explanations accompanying answers.
- Learning progress tracking on Android.
- Accuracy tracking and identification of weaker modules.
- Saved reading positions to support continued learning.

### Accessibility and Security

- Offline-first Android architecture.
- Local data persistence using SQLite.
- Secure storage of sensitive credentials.
- Authentication and access controls on the web platform.
- Usage restrictions and rate-limiting mechanisms.

---

## Applications and Architecture

Nexus uses separate implementations for its web and Android applications. Although they share the same educational purpose, their architectures are designed around the requirements of their respective platforms.

### Web Application

<p align="center">
  <img src="Screenshot Dashboard.png" width="100%" />
</p>

<p align="center">
  <img src="Screenshot Tutor.png" width="100%" />
</p>

The web application is a full-stack Next.js application with a PostgreSQL database.

Key components include:

- **Frontend:** Next.js, React, TypeScript and Tailwind CSS.
- **Database:** PostgreSQL, hosted through Neon.
- **ORM:** Drizzle ORM.
- **Authentication:** Better Auth.
- **AI integration:** BYOK - OpenRouter built in as a default.
- **Deployment:** Vercel.

The application includes authentication, module access controls, chat history, AI usage management, and infrastructure for retrieving relevant educational notes.

User-provided AI provider keys are encrypted using AES-256-GCM before being stored in the database.

### Android Application

<p align="center">
  <img src="Mobile Login.jpg" width="32%" />
  <img src="Mobile Home.jpg" width="32%" />
  <img src="Mobile Tutor.jpg" width="32%" />
</p>

The Android application is built separately using Expo and React Native, with an emphasis on local-first functionality.

Key components include:

- **Framework:** React Native and Expo.
- **Language:** TypeScript.
- **Navigation:** Expo Router.
- **Local database:** SQLite.
- **Credential storage:** Expo SecureStore.
- **AI integration:** BYOK.

Its offline-first approach allows educational content and learning activities to remain accessible without a continuous internet connection. AI functionality still requires network access.

The Android application also provides interactive practice, answer explanations, progress tracking, and local note searching.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Languages | TypeScript, SQL |
| Web | Next.js, React, Tailwind CSS |
| Mobile | React Native, Expo, Expo Router |
| Backend | Next.js, Node.js |
| Database | PostgreSQL, SQLite, Neon |
| ORM | Drizzle ORM |
| Authentication | Better Auth |
| AI | BYOK, LLM integration, tool calling |
| Security | AES-256-GCM, SecureStore |
| Deployment | Vercel |
| Development | Git, GitHub, pnpm, Turborepo |

---

## Repository Structure

The repository contains the web application and shared backend packages. The Android application is maintained in a separate branch.

```text
nexus/
├── apps/
│   └── web/             # Next.js web application
│
├── packages/
│   ├── ui/              # Shared UI components
│   ├── auth/            # Authentication configuration
│   └── db/              # Database schema and queries
│
└── ...
```

The Android implementation is available in the `mobile` branch.

---

## Getting Started

The following instructions apply to the web application.

### Prerequisites

- Node.js
- pnpm
- PostgreSQL database
- OpenRouter API key

### Installation

Clone the repository:

```bash
git clone https://github.com/yusufwav/nexus.git
cd nexus
```

Install dependencies:

```bash
pnpm install
```

### Environment Configuration

Configure the environment variables using the application's environment schema and local environment files.

At minimum, the web application requires configuration for:

- PostgreSQL database connection.
- Authentication secrets and configuration.
- OpenRouter integration, where applicable.

Refer to the application's environment schema for the exact variable names and requirements.

**Important:** Never commit API keys, database credentials, authentication secrets, or other sensitive environment variables to version control.

### Database Setup

After configuring the database connection, apply the database schema:

```bash
pnpm run db:push
```

### Run the Development Server

Start the development environment:

```bash
pnpm run dev
```

The web application should be available at:

```text
http://localhost:3001
```

---

## Development Scripts

Some useful commands available in the repository:

| Command | Description |
|---|---|
| `pnpm install` | Install project dependencies |
| `pnpm run dev` | Start development applications |
| `pnpm run dev:web` | Start the web application |
| `pnpm run build` | Build applications |
| `pnpm run check-types` | Check TypeScript types |
| `pnpm run db:push` | Apply database schema changes |
| `pnpm run db:generate` | Generate database types |
| `pnpm run db:migrate` | Run database migrations |
| `pnpm run db:studio` | Open the database management interface |

Additional deployment and environment-management scripts are available in `package.json`.

---

## Project Status

Nexus Tutoring is an actively developed project.

The core applications and several supporting systems have been implemented, but development is ongoing. Some functionality and educational content still require further refinement and expansion.

Areas of continued development include:

- Expanding and formalising educational content.
- Improving contextual note retrieval and AI-assisted learning.
- Refining the user experience across both applications.
- Expanding learning activities and assessment functionality.
- Improving reliability, testing, and application security.

The project is intended to evolve alongside feedback and further development.

---

## Motivation

Nexus Tutoring is built around a simple idea: students should have access to learning tools that help them understand concepts, not merely retrieve answers.

The project combines software engineering, database design, mobile development, and applied AI to explore how a more integrated learning environment could work.

It is an ongoing independent development project, conceived and directed with a focus on building a practical application rather than a standalone demonstration of a particular technology.

---

**Built by [Yusuf Mohammed Seedat](https://github.com/yusufwav)**
