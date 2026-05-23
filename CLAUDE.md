# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal website for a yoga teacher, Shiatsu therapist, and author of *Yoga for Managers* (Hebrew). Built with Next.js (App Router) and TypeScript.

**Pages:**
- Home (`/`) — Hero, intro, featured content
- About (`/about`) — Bio, qualifications, approach
- Classes (`/classes`) — Schedule, class types, registration
- Book (`/book`) — "Yoga for Managers" info, reviews, purchase links
- Blog (`/blog`, `/blog/[slug]`) — Articles on yoga, health, management

## Commands

```bash
npm run dev       # Start dev server at http://localhost:3000
npm run build     # Production build
npm run start     # Run production build locally
npm run lint      # ESLint
```

## Architecture

**Stack:** Next.js App Router, TypeScript, Tailwind CSS

**Directory structure:**
```
app/              # App Router pages and layouts
  layout.tsx      # Root layout (fonts, nav, footer)
  page.tsx        # Home page
  about/
  classes/
  book/
  blog/
    [slug]/
components/       # Shared UI components
  ui/             # Primitives (Button, Card, etc.)
public/           # Static assets (images, fonts)
content/          # MDX or JSON content for blog posts and class info
lib/              # Utilities (date formatting, content loading)
```

**Content approach:** Blog posts and class schedules live in `content/` as MDX or JSON files — no CMS or database. Load them at build time using `fs` in Server Components.

**Language:** The site is primarily in Hebrew — use `dir="rtl"` on the root layout and ensure Tailwind spacing/flex directions account for RTL.

## Key conventions

- Server Components by default; use `"use client"` only for interactive elements (booking form, mobile nav)
- Images: use `next/image` with explicit `width`/`height`
- Styling: Tailwind utility classes; avoid inline styles
- No UI library — build components from scratch to keep the design unique
