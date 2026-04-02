# Workspace

## Overview

NM-Tech — a premium tech app subscription sales website with a full-stack backend, Clerk authentication, and a secure admin panel. Advanced interactive sci-fi theme with strict monochrome (black & white) palette.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Auth**: Clerk (Google OAuth + email, default `<SignIn />` component)
- **Frontend**: React + Vite (pure black & white sci-fi theme)

## Design System

- **Colors**: Pure black (#000000) background, pure white (#FFFFFF) text/accents, grays for depth. No other colors.
- **Fonts**: Space Mono / JetBrains Mono for headings & buttons, Inter for body, Fira Code as fallback mono.
- **Background**: Interactive HTML5 Canvas particle network (white nodes + connecting lines, reacts to mouse).
- **Effects**: CSS glitch animation on hero heading, typewriter text, scanline overlay, floating animations, pulse rings.
- **Cards**: `holo-card` class with `clip-path` clipped corners (geometric sci-fi edges), hover glow.
- **Buttons**: `btn-scifi` — transparent with white border, inverts to white bg/black text on hover.
- **Logo**: `public/nm-tech-logo-dark.svg` — octagonal targeting reticle with bold "NM" lettermark, pure B&W.

## Features

- **Landing page** — Particle canvas bg, glitch heading, typewriter subheading, apps showcase
- **Contact page** — Form that saves to PostgreSQL (public endpoint)
- **Sign In** — Clerk default `<SignIn />` component at `/sign-in`
- **Admin panel** — Restricted to `nawazhero5@gmail.com` and `nawaz.mughal.b@gmail.com`
  - View all contact form submissions ("Transmissions")
  - Full CRUD for app listings (name, description, price, images, gallery)

## Admin Auth

- Admin emails configured in `artifacts/nm-tech/src/lib/adminConfig.ts` (frontend) and `artifacts/api-server/src/lib/adminEmails.ts` (backend)
- Backend admin check uses `clerkClient.users.getUser(userId)` to fetch verified email (not JWT session claims)

## Database Schema

- `apps` — id, name, description, price, image_url, logo_url, gallery_images, created_at
- `messages` — id, sender_name, sender_email, selected_app, message_body, timestamp

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Routing

- `/` — Public landing page
- `/contact` — Contact form
- `/sign-in` — Clerk sign-in
- `/admin` — Admin panel (restricted)

## Key Components

- `ParticleCanvas.tsx` — Interactive canvas particle network background
- `TypewriterText.tsx` — Animated typewriter text with cursor
- `Header.tsx` — Navigation with logo, links, sign-in button
- `Footer.tsx` — Site footer with branding

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
