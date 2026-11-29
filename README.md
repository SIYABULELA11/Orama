# Orama

Orama is an academic scheduling and planning web application for students. It brings class schedules, study planning, reminders, deadlines and AI-assisted academic support into one responsive interface.

## Features

- Set up and manage class schedules.
- Create study plans and organise study sessions.
- Add reminders and track upcoming deadlines.
- Use the Ora AI Assistant for study-planning help and task management.
- Access profile, settings, accessibility, FAQ and support pages.
- Use a responsive interface designed for desktop and mobile layouts.

## Technology

- React 18 with TypeScript
- Vite
- React Router with hash-based routing
- Tailwind CSS and Radix UI components
- Express and TypeScript for the AI assistant server
- OpenAI API integration for the assistant

## Project structure

- `src/App.tsx` — application routes and providers.
- `src/pages` — home, schedules, study planner, reminders, deadlines, assistant, settings, profile, accessibility, FAQ and support pages.
- `src/components` — shared layout and UI components.
- `src/hooks` and `src/lib` — reusable hooks and utilities.
- `server/chat.ts` — Express chat endpoint, assistant tools and in-memory task handling.
- `public`, `icon`, `logo` and `favicon` — static assets.
- `.github/workflows` — deployment workflow configuration.

## Getting started

### Install dependencies

~~~bash
npm install
~~~

### Start the web application

~~~bash
npm run dev
~~~

### Start the AI assistant server

In a second terminal, run:

~~~bash
npm run server
~~~

The server reads `OPENAI_API_KEY` from the environment and exposes the `/api/ai/chat` endpoint. Keep API keys in local environment configuration and do not commit secrets.

### Other scripts

~~~bash
npm run build
npm run lint
npm run preview
~~~

## Notes

The assistant currently keeps task data in memory while the server is running. Restarting the server clears those temporary tasks.

## Project status

Orama is a Vite-based student productivity application with a deployed GitHub Pages workflow and an active frontend/backend structure.

                                                  
