# APEX Store — Product Requirements Document

> A full-featured local electronics ecommerce website built to test the APEX persistent learning MCP server.

---

## Overview

**Project**: APEX Store  
**Purpose**: Create a polished, real-world ecommerce site as a test environment for APEX (Adaptive Personal Experience eXtraction) — a persistent learning layer for Claude Code  
**Theme**: Electronics & Mobile Devices  
**Design**: Premium dark theme inspired by drinksom.eu (bold typography, grain textures) and ctek.se (warm accents, product cards, mega-menu)

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 16.2.3 |
| React | React | 19.2.5 |
| UI Components | shadcn/ui | 4.2.0 |
| Database | Prisma + SQLite | 7.7.0 |
| Auth | NextAuth.js (Auth.js) | 5.0.0-beta.30 |
| Styling | Tailwind CSS | 4.2.2 |
| Animations | Framer Motion | 12.38.0 |
| State (Cart) | Zustand | 5.0.12 |
| Validation | Zod | 4.3.6 |
| Icons | Lucide React | latest (via shadcn) |
| Passwords | bcryptjs | latest |
| Fonts | Manrope (headings), Inter (body) | Google Fonts |

---

## Design System — shadcn/ui + Tailwind Theme Classnames

All colors defined as CSS variables in **oklch** format. All components use **semantic Tailwind theme classnames** — never raw hex/rgb values.

### Theme Variables

Defined in `globals.css` using CSS custom properties, mapped to Tailwind via `@theme inline`:

| Variable | Tailwind Class | Purpose | Dark Theme Value |
|----------|---------------|---------|-----------------|
| `--background` | `bg-background` | Page background | Near-black |
| `--foreground` | `text-foreground` | Body text | Near-white |
| `--card` | `bg-card` | Card/panel surfaces | Dark surface |
| `--card-foreground` | `text-card-foreground` | Card text | Light text |
| `--popover` | `bg-popover` | Dropdowns/popovers | Dark surface |
| `--popover-foreground` | `text-popover-foreground` | Popover text | Light text |
| `--primary` | `bg-primary` | CTAs, accent buttons | Electric orange |
| `--primary-foreground` | `text-primary-foreground` | Text on primary | White |
| `--secondary` | `bg-secondary` | Secondary buttons | Dark gray |
| `--secondary-foreground` | `text-secondary-foreground` | Secondary text | Light gray |
| `--muted` | `bg-muted` | Subtle backgrounds | Very dark gray |
| `--muted-foreground` | `text-muted-foreground` | Subdued text | Medium gray |
| `--accent` | `bg-accent` | Hover/active states | Slight lift |
| `--accent-foreground` | `text-accent-foreground` | Accent text | Light |
| `--destructive` | `bg-destructive` | Error/delete | Red |
| `--border` | `border-border` | Borders | Dark border |
| `--input` | `border-input` | Input borders | Slightly lighter |
| `--ring` | `ring-ring` | Focus rings | Orange ring |
| `--radius` | `rounded-*` | Corner radius | 0.625rem |
| `--chart-1` to `--chart-5` | `text-chart-*` | Data viz colors | Various |

### shadcn/ui Components Used

| Component | Used For |
|-----------|---------|
| `button` | All buttons (CTA, add-to-cart, nav) |
| `input` | Form fields (search, login, register, checkout) |
| `label` | Form labels |
| `card` | Product cards, category cards, order cards |
| `badge` | Status badges (order status, "Sale", "New") |
| `skeleton` | Loading states |
| `sheet` | Cart drawer (slide-in), mobile nav |
| `dialog` | Quick view modal, confirm dialogs |
| `dropdown-menu` | Sort dropdown, account menu |
| `navigation-menu` | Mega-menu category navigation |
| `select` | Filter dropdowns |
| `separator` | Visual dividers |
| `avatar` | User avatar in header/reviews |
| `sonner` | Toast notifications (cart add, checkout) |
| `form` | Form handling (react-hook-form + zod) |
| `table` | Product specs, order details |
| `tabs` | Product detail sections (description/specs/reviews) |
| `slider` | Price range filter |
| `checkbox` | Brand filter checkboxes |
| `scroll-area` | Cart drawer scroll |

### Custom Design Elements

- **Primary = Electric orange** (`#ff6b2b` in oklch) — `bg-primary` renders accent everywhere
- **Grain texture** — CSS SVG noise pattern at low opacity over hero/sections
- **Sticky header** — transitions from `bg-background/0` to `bg-background` on scroll
- **Bold typography** — Manrope 800 for hero headings, Inter for body
- **Fictional brands**: VoltTech, NovaByte, AuraSound, PeakMobile, ZenithLab
- **Product images**: placehold.co placeholder service

---

## Database Schema

### Models

- **User** — id, email, name, passwordHash, timestamps
- **Address** — id, userId, name, street, city, state, zip, country, isDefault
- **Category** — id, name, slug, description, image, parentId (self-referential tree), sortOrder
- **Product** — id, name, slug, description, price, comparePrice, sku, brand, stock, categoryId, featured, timestamps
- **ProductImage** — id, url, alt, sortOrder, productId
- **ProductSpec** — id, key, value, productId
- **Review** — id, rating (1-5), title, content, userId, productId, timestamp (unique per user+product)
- **Order** — id, userId, addressId, subtotal, tax, total, status, paymentMethod, timestamps
- **OrderItem** — id, orderId, productId, quantity, price, name

---

## Seed Data

- **6 categories** with subcategories: Smartphones, Laptops, Audio, Tablets, Wearables, Accessories
- **40-50 products** with fictional brands (VoltTech, NovaByte, AuraSound, PeakMobile, ZenithLab)
- **100-150 reviews** with realistic star distribution
- **5 seed users** including demo account: `demo@apexstore.test` / `password123`
- **10-15 seed orders** across statuses (pending, processing, shipped, delivered)

---

## Pages & Routes

| Route | Description |
|-------|-------------|
| `/` | Homepage — hero, featured products, category grid |
| `/products` | Full catalog — search, filter, sort |
| `/products/[slug]` | Product detail — gallery, specs, reviews, add to cart |
| `/categories/[slug]` | Category-filtered listing |
| `/cart` | Shopping cart with quantity editing |
| `/checkout` | Shipping address + simulated payment |
| `/checkout/success` | Order confirmation |
| `/login` | Login form |
| `/register` | Registration form |
| `/account` | Account dashboard |
| `/account/orders` | Order history |
| `/account/orders/[id]` | Order detail with status |

---

## Authentication

- NextAuth v5 with Credentials provider + JWT sessions
- bcrypt password hashing
- Registration → auto sign-in
- Middleware protects `/account/*` and `/checkout`

---

## APEX Integration

`.mcp.json` configured to point to APEX server at:
```
/Users/simonlacey/Documents/GitHub/apex/dist/mcp/server.js
```

---

## Build Phases & Checklists

### Phase 0: Documentation
- [ ] Create PRD.md at project root
- [ ] Create CLAUDE.md with APEX usage instructions

### Phase 1: Project Scaffold + shadcn/ui
- [ ] Initialize Next.js 16 project with TypeScript, Tailwind, ESLint, App Router, src directory
- [ ] Run `npx shadcn@latest init` — dark theme, oklch colors, default style
- [ ] Install additional deps (prisma, next-auth, bcryptjs, zustand, framer-motion, zod)
- [ ] Add shadcn components: button, card, input, label, badge, skeleton, sheet, dialog, dropdown-menu, navigation-menu, select, separator, avatar, sonner, form, table, tabs, slider, checkbox, scroll-area
- [ ] Create `.mcp.json` with APEX server config
- [ ] Create `.env` with DATABASE_URL, NEXTAUTH_SECRET, NEXTAUTH_URL
- [ ] Initialize git repository
- [ ] Update `.gitignore` (add `.apex-data/`, `prisma/dev.db`)

### Phase 2: Theme Customization
- [ ] Customize `globals.css` — override shadcn defaults with APEX Store dark theme
- [ ] Set `--primary` to electric orange (`#ff6b2b` oklch equivalent)
- [ ] Set `--background` to near-black, `--foreground` to near-white
- [ ] Set `--card`, `--muted`, `--border`, `--accent` for dark premium feel
- [ ] Add grain texture CSS (SVG noise pattern)
- [ ] Configure Manrope + Inter fonts via `next/font/google`
- [ ] Verify all Tailwind theme classnames work (`bg-background`, `text-foreground`, `bg-primary`, etc.)

### Phase 3: Database
- [ ] Write `prisma/schema.prisma` with complete schema (User, Address, Category, Product, ProductImage, ProductSpec, Review, Order, OrderItem)
- [ ] Run `npx prisma migrate dev --name init`
- [ ] Write `prisma/seed.ts` with all seed data (categories, products, images, specs, users, reviews, orders)
- [ ] Run seed script and verify data

### Phase 4: Authentication
- [ ] Configure NextAuth v5 in `src/lib/auth.ts` (Credentials provider, JWT strategy)
- [ ] Create API route `src/app/api/auth/[...nextauth]/route.ts`
- [ ] Build login page using shadcn `Card`, `Form`, `Input`, `Button`
- [ ] Build register page using shadcn `Card`, `Form`, `Input`, `Button`
- [ ] Add auth middleware for protected routes (`/account/*`, `/checkout`)
- [ ] Add SessionProvider to root layout
- [ ] Test login/register flow with seed user

### Phase 5: Layout Shell
- [ ] Build root `layout.tsx` with font loading (Manrope, Inter), providers, `<Toaster />`
- [ ] Build `Header.tsx` — sticky `bg-background/0` → `bg-background` on scroll, using `NavigationMenu`, `Button`, `Avatar`, `Badge` (cart count)
- [ ] Build `MegaMenu.tsx` using `NavigationMenu` with category tree from DB
- [ ] Build `MobileNav.tsx` using `Sheet` (slide-in from left)
- [ ] Build `Footer.tsx` with `Separator`, links, copyright
- [ ] Build `CartDrawer.tsx` using `Sheet` (slide-in from right), `ScrollArea`, `Separator`, `Button`

### Phase 6: Homepage
- [ ] Build `HeroSection.tsx` — full-width `bg-background`, grain overlay, bold Manrope heading, `Button` CTA with `bg-primary`
- [ ] Build `CategoryGrid.tsx` — responsive grid of `Card` components with category images and names
- [ ] Build `FeaturedProducts.tsx` — horizontal `ScrollArea` of featured `ProductCard` components
- [ ] Wire homepage to fetch data from Prisma (featured products, categories)

### Phase 7: Product Catalog
- [ ] Build `ProductCard.tsx` — `Card` with image hover zoom, name, brand, price, `Badge` (sale/new), star rating, hover `Button` add-to-cart
- [ ] Build `ProductGrid.tsx` — responsive grid with Framer Motion staggered animation
- [ ] Build `/products` page with server-side Prisma data fetching
- [ ] Build `FilterSidebar.tsx` — `Checkbox` for brands, `Slider` for price range, `Select` for category
- [ ] Build `SortDropdown.tsx` — `DropdownMenu` for sort by price/rating/newest
- [ ] Build `SearchBar.tsx` — `Input` with server action, autocomplete suggestions
- [ ] Build `/categories/[slug]` page with category-filtered products

### Phase 8: Product Detail
- [ ] Build `/products/[slug]` page layout with `Tabs` (description/specs/reviews)
- [ ] Build `ProductGallery.tsx` — main image + thumbnail row, click to switch
- [ ] Build specs display using `Table` component
- [ ] Build `AddToCartButton.tsx` — quantity selector + `Button`
- [ ] Build `StarRating.tsx` — display (read-only) and interactive (for review form) modes
- [ ] Build `ReviewList.tsx` — paginated reviews with `Avatar`, star ratings, `Separator`
- [ ] Build `ReviewForm.tsx` — auth-gated, using `Form`, `Input`, `Button`

### Phase 9: Cart & Checkout
- [ ] Implement Zustand cart store (`src/lib/cart-store.ts`) with localStorage persistence
- [ ] Cart operations: add, remove, update quantity, clear
- [ ] Build `/cart` page — `Table` of cart items, `Button` quantity controls, subtotal/tax/total with `Separator`
- [ ] Build `/checkout` page — `Form` with `Input`, `Select` for shipping address + simulated payment `Card`
- [ ] Build checkout server action — validate, create Order + OrderItems, clear cart
- [ ] Build `/checkout/success` page — `Card` with order confirmation, order number, summary

### Phase 10: Account Section
- [ ] Build `/account` page — user info `Card`, quick links
- [ ] Build `/account/orders` page — `Table` of orders with `Badge` status, dates, totals
- [ ] Build `/account/orders/[id]` page — order detail with items `Table`, address `Card`, status `Badge`

### Phase 11: Polish & Responsive
- [ ] Add Framer Motion page transitions (layout animations)
- [ ] Add staggered grid mount animations for product grids
- [ ] Add `Skeleton` loading states for all data-fetching pages (`loading.tsx` files)
- [ ] Add `Sonner` toast notifications for cart actions (add item, remove item, checkout success)
- [ ] Responsive pass — test all pages at mobile (375px), tablet (768px), desktop (1280px+)
- [ ] Test full user flow: browse → register → add to cart → checkout → view order history
- [ ] Verify ALL components use Tailwind theme classnames — no raw color values anywhere
- [ ] Run `apex_setup` in Claude Code to initialize APEX for the project
- [ ] Verify APEX tools work (`apex_status`, `apex_recall`)

---

## Verification Checklist

- [ ] `npm run dev` starts successfully on localhost:3000
- [ ] Homepage renders hero, featured products, category grid
- [ ] `/products` shows full catalog, filters and sort work
- [ ] Product detail page shows gallery, specs, reviews in `Tabs`
- [ ] User can register, login, logout
- [ ] Cart: add items, change quantity, remove items (toast notifications)
- [ ] Checkout flow creates order in database
- [ ] `/account/orders` shows order history with status `Badge`
- [ ] Login as `demo@apexstore.test` / `password123` — see pre-seeded orders
- [ ] Submit a review as logged-in user
- [ ] Site is responsive on mobile viewports
- [ ] All components use `bg-background`, `text-foreground`, `bg-primary`, `bg-card`, `border-border`, etc. — zero raw color values
- [ ] APEX is initialized and responsive via MCP tools
