# APEX Store — Claude Code Instructions

## Project Purpose

**This project exists primarily to test APEX.** APEX Store is a local ecommerce website built as a real-world test environment for the APEX (Adaptive Personal Experience eXtraction) MCP server. The site itself is secondary — the main goal is to exercise APEX's persistent memory, self-reflection, skill extraction, and cross-project learning capabilities during active development.

Every session working on this project is an opportunity to generate meaningful APEX data. Use APEX tools deliberately and consistently.

---

## APEX — Your Persistent Memory

You have access to APEX, a persistent learning layer that remembers across sessions. Use it. Past you solved problems, hit dead ends, and learned patterns that current you can benefit from. All APEX tools are pure local data ops — zero extra API cost.

**APEX server location:** `/Users/simonlacey/Documents/GitHub/apex/dist/mcp/server.js`
**APEX data directory:** `.apex-data/` (in this project root)
**APEX global directory:** `~/.apex/`

### Core Behaviors (follow these EVERY session)

#### 1. Start every session with recall

Before diving into work, query your memory for relevant context:

```
apex_recall({ query: "brief summary of what you're about to work on" })
```

Do this even if the task seems straightforward. You may have encountered edge cases, project-specific gotchas, or learned patterns that apply.

#### 2. Record significant outcomes as you work

After completing a subtask, fixing a bug, or hitting a notable failure, log it:

```
apex_record({
  task: "what you were trying to do",
  actions: [
    { type: "code_edit", description: "what you did", success: true },
    { type: "command", description: "ran tests", success: false }
  ],
  outcome: { success: true, description: "what happened", duration: 30000 }
})
```

**Since this project is for testing APEX, record more than you normally would.** Record not just bug fixes and tricky problems, but also routine setup steps, component patterns, and build decisions. The goal is to populate APEX's memory with rich data so we can evaluate its recall, reflection, and skill extraction.

#### 3. Check memory before debugging errors

When you encounter an error, search memory BEFORE starting to debug:

```
apex_recall({ query: "the error message or error pattern" })
```

#### 4. Search skills before writing new modules

Before building something new, check if you have learned patterns that apply:

```
apex_skills({ action: "search", query: "what you're about to build" })
```

#### 5. Record and reflect on task completion

When finishing a task:

```
apex_record({
  task: "the overall task",
  actions: [...],
  outcome: { success: true, description: "final outcome summary", duration: 120000 }
})
```

Then reflect — especially on anything surprising, non-obvious, or reusable:

```
apex_reflect_get({ scope: "recent" })
apex_reflect_store({
  level: "micro",
  content: "your analysis of what happened and why",
  actionableInsights: ["concrete takeaway 1", "concrete takeaway 2"]
})
```

#### 6. Save reusable skills aggressively

Since we're testing APEX, save skills more liberally than normal:

```
apex_skill_store({
  name: "short-descriptive-name",
  description: "When to use this and what it does",
  pattern: "The step-by-step approach or code pattern",
  preconditions: ["conditions that must hold"],
  tags: ["relevant", "categories"]
})
```

Good candidates: shadcn component patterns, Prisma query patterns, Next.js App Router patterns, auth flow patterns, Zustand store patterns, Tailwind theme classname conventions.

#### 7. Use planning context for complex tasks

For non-trivial tasks, get experience-backed planning context:

```
apex_plan_context({ task: "description of what you need to plan" })
```

#### 8. Consolidate memory at session end

Run this at the end of every session:

```
apex_consolidate()
```

#### 9. Exercise advanced features when appropriate

Since we're testing APEX, use these advanced tools when the opportunity arises:

- **Foresight**: Before multi-step tasks, predict outcomes with `apex_foresight_predict`, check drift with `apex_foresight_check`, resolve with `apex_foresight_resolve`
- **Goals**: Track multi-session objectives with `apex_goals`
- **World model**: For causal reasoning about why things worked or failed, use `apex_world_model`
- **Self-benchmark**: Periodically run `apex_self_benchmark({ action: "run" })` to measure APEX performance
- **Status check**: Run `apex_status()` to monitor memory health
- **Telemetry**: Check `apex_telemetry({ action: "summary" })` to see passive learning signals

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router, Server Components, Server Actions) |
| React | React 19 |
| UI Components | shadcn/ui 4.2 |
| Database | Prisma 7.7 + SQLite (`prisma/dev.db`) |
| Auth | NextAuth.js v5 (Credentials provider, JWT sessions) |
| Styling | Tailwind CSS 4.2 (`@theme inline`, oklch color format) |
| Animations | Framer Motion 12 |
| State | Zustand 5 (cart, localStorage persistence) |
| Validation | Zod 4 |
| Icons | Lucide React (via shadcn) |
| Fonts | Manrope (headings), Inter (body) via `next/font/google` |

---

## Coding Conventions

### Tailwind Theme Classnames — MANDATORY

**Never use raw color values** (hex, rgb, hsl, oklch literals) in components. Always use semantic Tailwind theme classnames:

```tsx
// CORRECT
<div className="bg-background text-foreground">
<button className="bg-primary text-primary-foreground">
<p className="text-muted-foreground">
<div className="border border-border rounded-lg bg-card">

// WRONG — never do this
<div className="bg-[#0a0a0a] text-white">
<button className="bg-[#ff6b2b] text-white">
<div style={{ backgroundColor: '#141414' }}>
```

Theme classname reference:

| Use | Classname |
|-----|-----------|
| Page background | `bg-background` |
| Body text | `text-foreground` |
| Cards/panels | `bg-card text-card-foreground` |
| Primary buttons | `bg-primary text-primary-foreground` |
| Secondary buttons | `bg-secondary text-secondary-foreground` |
| Subtle backgrounds | `bg-muted text-muted-foreground` |
| Hover states | `bg-accent text-accent-foreground` |
| Error states | `bg-destructive` |
| Borders | `border-border` |
| Input borders | `border-input` |
| Focus rings | `ring-ring` |

### shadcn/ui Components

Always use shadcn components for standard UI elements. They're in `src/components/ui/`. Import like:

```tsx
import { Button } from "@/components/ui/button"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Input } from "@/components/ui/input"
import { Sheet, SheetContent, SheetTrigger } from "@/components/ui/sheet"
```

Don't build custom versions of components that shadcn already provides.

### File Organization

- **Pages**: `src/app/` — Next.js App Router file-based routing
- **shadcn components**: `src/components/ui/` — auto-generated, don't manually edit
- **Custom components**: `src/components/{domain}/` — layout, products, cart, checkout, home
- **Server Actions**: `src/actions/` — auth, cart, checkout, reviews, products
- **Lib utilities**: `src/lib/` — prisma client, auth config, cart store, utils, validators
- **Types**: `src/types/`

### Database

- Prisma with SQLite at `prisma/dev.db`
- Schema at `prisma/schema.prisma`
- After schema changes: `npx prisma migrate dev --name <description>`
- Seed data: `npx prisma db seed`
- Prisma client singleton at `src/lib/prisma.ts`

### Auth

- NextAuth v5 config at `src/lib/auth.ts`
- Credentials provider with bcrypt
- JWT session strategy
- Protected routes via middleware
- Demo user: `demo@apexstore.test` / `password123`

---

## Project Structure Reference

```
apex-test/
  .mcp.json                    # APEX MCP server config
  .env                         # DATABASE_URL, NEXTAUTH_SECRET, NEXTAUTH_URL
  components.json              # shadcn config
  PRD.md                       # Full requirements with phase checklists
  CLAUDE.md                    # This file
  prisma/
    schema.prisma              # Database schema
    seed.ts                    # Seed data script
  src/
    app/                       # Next.js App Router pages
    components/
      ui/                      # shadcn components (don't edit manually)
      layout/                  # Header, Footer, MobileNav, CartDrawer
      products/                # ProductCard, ProductGrid, ReviewList, etc.
      cart/                    # CartItem, CartSummary, AddToCartButton
      checkout/                # CheckoutForm, OrderSummary
      home/                    # HeroSection, CategoryGrid, FeaturedProducts
    lib/                       # Utilities, configs, stores
    actions/                   # Server Actions
    types/                     # TypeScript types
```

---

## Development Commands

```bash
npm run dev          # Start dev server (localhost:3000)
npm run build        # Production build
npx prisma studio    # Visual database browser
npx prisma migrate dev --name <name>  # Run migrations
npx prisma db seed   # Run seed script
npx shadcn@latest add <component>     # Add new shadcn component
```
