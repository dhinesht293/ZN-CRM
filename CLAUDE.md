# ZN-CRM — Project Bible for AI Agents

> Read this entire file before writing a single line of code. Every architectural decision
> is documented here with the reason. Violating these decisions breaks agent-to-agent
> handoffs. When in doubt: follow the pattern already established, never invent a new one.

---

## 1. Project Overview

**ZN-CRM** (Zero NonSense CRM) is a full-stack CRM platform with two distinct surfaces:

- **Customer-facing surface** — a public service site + marketplace where customers browse, inquire, and manage their profiles
- **Admin surface** — a protected panel where operators manage CRM data via customizable objects, configure branding, and control users/roles

The defining feature is the **Object Engine**: admins define their own data structures (like "Lead", "Deal", "Ticket") without touching code. Each object type has user-defined fields. Records are stored with `data: Json` in Postgres.

**Non-goals for MVP**: billing, email automation, kanban boards, reporting dashboards, mobile app.

---

## 2. Tech Stack

| Layer | Choice | Version | Why |
|-------|--------|---------|-----|
| Framework | Next.js (App Router) | 14.x | Single repo for SSR site + React admin |
| Language | TypeScript | 5.x | End-to-end type safety; critical for dynamic object engine |
| Styling | Tailwind CSS | 3.x | Utility-first; theme vars map directly to CSS custom properties |
| Components | shadcn/ui | latest | Owned copies of Radix primitives; zero abstraction overhead |
| API | tRPC | 11.x | Type-safe API between Next.js server and client; no codegen |
| Validation | Zod | 3.x | Schema validation for all inputs; shared between tRPC and forms |
| Auth | NextAuth.js | v5 (beta) | Session management, JWT, credentials + future OAuth |
| ORM | Prisma | 5.x | Type-safe DB access; excellent JSONB support |
| Database | PostgreSQL | 15+ | Via Supabase (free tier for dev) |
| Client state | Zustand | 4.x | Theme config + transient UI state only |
| Server state | TanStack Query | 5.x | Cache, refetch, optimistic updates via tRPC-react |
| Deployment | Vercel | — | Zero-config Next.js; preview URLs per branch |

### Supabase vs raw Postgres
Use **Supabase** only for: hosted Postgres + file storage (logo/image uploads).
Do NOT use Supabase client SDK, Supabase Auth, or Supabase realtime — everything goes through Prisma + NextAuth.

---

## 3. Project Structure

```
zn-crm/
├── app/
│   ├── (site)/                        # Public customer routes — SSR/ISR, SEO-optimized
│   │   ├── layout.tsx                 # Site shell: nav, footer, injects theme CSS vars
│   │   ├── page.tsx                   # Home / service landing page
│   │   ├── services/
│   │   │   └── page.tsx               # Services listing
│   │   ├── marketplace/
│   │   │   ├── page.tsx               # Product grid with search + filter
│   │   │   └── [slug]/
│   │   │       └── page.tsx           # Product detail + inquiry form
│   │   ├── contact/
│   │   │   └── page.tsx               # Contact form
│   │   └── account/                   # Customer self-service (requires customer session)
│   │       ├── page.tsx               # Profile view/edit
│   │       └── inquiries/page.tsx     # Inquiry history
│   │
│   ├── (auth)/                        # Unauthenticated routes for admin + customer login
│   │   ├── login/page.tsx             # Admin login
│   │   ├── register/page.tsx          # Customer registration
│   │   └── layout.tsx                 # Minimal layout (no nav)
│   │
│   ├── (admin)/                       # Protected admin routes — always CSR hydrated
│   │   ├── layout.tsx                 # Admin shell: sidebar, header, role check
│   │   ├── dashboard/page.tsx         # Overview stats
│   │   ├── objects/
│   │   │   ├── page.tsx               # List all ObjectTypes
│   │   │   ├── new/page.tsx           # Create ObjectType
│   │   │   └── [objectSlug]/
│   │   │       ├── page.tsx           # Records table for this object type
│   │   │       ├── new/page.tsx       # Create record
│   │   │       ├── [recordId]/page.tsx # Record detail / edit
│   │   │       └── schema/page.tsx    # Field definition editor
│   │   ├── marketplace/
│   │   │   ├── products/page.tsx      # Admin: manage marketplace products
│   │   │   └── inquiries/page.tsx     # Admin: view all inquiries
│   │   ├── theme/
│   │   │   └── page.tsx               # Theme builder UI
│   │   └── master/
│   │       ├── users/page.tsx         # Admin user management
│   │       ├── roles/page.tsx         # Role + permission matrix
│   │       ├── audit/page.tsx         # Audit log viewer
│   │       └── settings/page.tsx      # System settings
│   │
│   ├── api/
│   │   └── trpc/
│   │       └── [trpc]/route.ts        # tRPC HTTP handler (GET + POST)
│   │
│   └── layout.tsx                     # Root layout: providers, theme CSS var injection
│
├── components/
│   ├── ui/                            # shadcn/ui primitives (DO NOT edit manually)
│   ├── site/                          # Customer-facing components
│   │   ├── SiteNav.tsx
│   │   ├── SiteFooter.tsx
│   │   ├── ProductCard.tsx
│   │   ├── InquiryForm.tsx
│   │   └── ContactForm.tsx
│   └── admin/
│       ├── AdminNav.tsx
│       ├── DynamicTable.tsx           # Renders ObjectRecord[] using FieldDef[] as columns
│       ├── DynamicForm.tsx            # Renders a record create/edit form from FieldDef[]
│       ├── FieldEditor.tsx            # Add/edit/reorder FieldDef within an ObjectType
│       ├── ThemeEditor.tsx            # Live preview + save theme config
│       └── RoleMatrix.tsx             # Grid: roles × permissions per object type
│
├── lib/
│   ├── trpc/
│   │   ├── root.ts                    # Merges all sub-routers into appRouter
│   │   ├── trpc.ts                    # createTRPCContext, procedure helpers, t object
│   │   ├── client.ts                  # createTRPCReact() — import this in components
│   │   └── routers/
│   │       ├── objects.ts
│   │       ├── theme.ts
│   │       ├── marketplace.ts
│   │       ├── master/
│   │       │   ├── users.ts
│   │       │   ├── roles.ts
│   │       │   ├── audit.ts
│   │       │   └── settings.ts
│   │       └── site.ts
│   │
│   ├── db/
│   │   └── client.ts                  # Prisma client singleton (global to avoid hot-reload leaks)
│   │
│   └── auth/
│       ├── config.ts                  # NextAuth config object
│       └── rbac.ts                    # RBAC helper: hasPermission(userId, action, resource)
│
├── prisma/
│   ├── schema.prisma                  # Single source of truth for all models
│   └── seed.ts                        # Dev seed: superadmin user, default theme, sample data
│
├── styles/
│   └── globals.css                    # Tailwind directives + CSS custom property definitions
│
├── middleware.ts                      # Route protection: admin routes, customer account routes
│
├── .env.local                         # Never commit — see Section 10 for all required vars
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 4. Complete Data Model (Prisma Schema)

This is the canonical schema. Do not change model or field names without updating all
routers, components, and this file simultaneously.

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── NextAuth required models ────────────────────────────────────────────────

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  user              AdminUser @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String    @id @default(cuid())
  sessionToken String    @unique
  userId       String
  expires      DateTime
  user         AdminUser @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}

// ─── Admin users + RBAC ──────────────────────────────────────────────────────

model AdminUser {
  id           String       @id @default(cuid())
  name         String
  email        String       @unique
  passwordHash String?
  active       Boolean      @default(true)
  createdAt    DateTime     @default(now())
  updatedAt    DateTime     @updatedAt
  accounts     Account[]
  sessions     Session[]
  userRoles    UserRole[]
  auditLogs    AuditLog[]
  objectRecords ObjectRecord[]
}

model Role {
  id          String           @id @default(cuid())
  name        String           @unique  // "Superadmin" | "Manager" | "Agent" | "Viewer"
  description String?
  userRoles   UserRole[]
  permissions RolePermission[]
}

model UserRole {
  userId String
  roleId String
  user   AdminUser @relation(fields: [userId], references: [id], onDelete: Cascade)
  role   Role      @relation(fields: [roleId], references: [id], onDelete: Cascade)

  @@id([userId, roleId])
}

// action: "create" | "read" | "update" | "delete"
// resource: objectType.slug OR "marketplace" | "theme" | "master"
model RolePermission {
  id       String @id @default(cuid())
  roleId   String
  resource String  // objectType slug or module key
  action   String  // create | read | update | delete
  role     Role   @relation(fields: [roleId], references: [id], onDelete: Cascade)

  @@unique([roleId, resource, action])
}

// ─── Object engine ───────────────────────────────────────────────────────────

model ObjectType {
  id          String         @id @default(cuid())
  name        String         @unique  // "Lead"
  slug        String         @unique  // "lead" — used in URLs and permission keys
  description String?
  icon        String?        // Lucide icon name e.g. "user-plus"
  color       String?        // hex color for object type badge
  fields      FieldDef[]
  records     ObjectRecord[]
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt
}

// FieldType is a Postgres enum. Values are fixed — do not add without migration.
enum FieldType {
  TEXT
  TEXTAREA
  NUMBER
  DECIMAL
  DATE
  DATETIME
  BOOLEAN
  SELECT
  MULTISELECT
  RELATION
  EMAIL
  PHONE
  URL
}

model FieldDef {
  id           String     @id @default(cuid())
  objectTypeId String
  objectType   ObjectType @relation(fields: [objectTypeId], references: [id], onDelete: Cascade)
  name         String     // Display name: "First Name"
  slug         String     // Key in ObjectRecord.data: "first_name"
  type         FieldType
  required     Boolean    @default(false)
  order        Int        // Sort order in form + table (0-indexed)
  // options schema per type:
  // SELECT/MULTISELECT: { choices: string[] }
  // RELATION: { targetObjectSlug: string, displayField: string }
  // NUMBER/DECIMAL: { min?: number, max?: number }
  // TEXT: { maxLength?: number, pattern?: string }
  options      Json?
  showInList   Boolean    @default(true)  // visible as column in DynamicTable
  createdAt    DateTime   @default(now())

  @@unique([objectTypeId, slug])
}

model ObjectRecord {
  id           String     @id @default(cuid())
  objectTypeId String
  objectType   ObjectType @relation(fields: [objectTypeId], references: [id], onDelete: Cascade)
  // Stores { fieldSlug: value } pairs.
  // Values are typed per FieldDef.type but stored as JSON.
  // Numbers stored as numbers, dates as ISO strings, booleans as booleans.
  data         Json       @default("{}")
  createdById  String
  createdBy    AdminUser  @relation(fields: [createdById], references: [id])
  createdAt    DateTime   @default(now())
  updatedAt    DateTime   @updatedAt
}

// ─── Theme ───────────────────────────────────────────────────────────────────

// Only one row ever exists. Use upsert with id = "singleton".
model ThemeConfig {
  id            String   @id @default("singleton")
  primaryColor  String   @default("#7F77DD")   // hex
  accentColor   String   @default("#1D9E75")   // hex
  fontHeading   String   @default("Inter")     // Google Fonts name
  fontBody      String   @default("Inter")     // Google Fonts name
  logoLight     String?  // Supabase storage URL for light bg logo
  logoDark      String?  // Supabase storage URL for dark bg logo
  baseMode      String   @default("light")     // "light" | "dark"
  borderRadius  String   @default("0.5rem")    // CSS value
  updatedAt     DateTime @updatedAt
}

// ─── Marketplace ─────────────────────────────────────────────────────────────

model Product {
  id          String    @id @default(cuid())
  name        String
  slug        String    @unique
  description String    @db.Text
  price       Decimal?  @db.Decimal(10, 2)
  priceLabel  String?   // e.g. "From $99/mo" — overrides numeric price display
  category    String?
  tags        String[]  // Postgres array
  imageUrls   String[]  // Supabase storage URLs
  published   Boolean   @default(false)
  order       Int       @default(0)
  inquiries   Inquiry[]
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
}

model Inquiry {
  id         String         @id @default(cuid())
  productId  String?
  product    Product?       @relation(fields: [productId], references: [id])
  customerId String?
  customer   Customer?      @relation(fields: [customerId], references: [id])
  // For unauthenticated inquiries:
  guestName  String?
  guestEmail String?
  message    String         @db.Text
  status     InquiryStatus  @default(PENDING)
  notes      String?        @db.Text  // internal admin notes
  createdAt  DateTime       @default(now())
  updatedAt  DateTime       @updatedAt
}

enum InquiryStatus {
  PENDING
  REVIEWING
  RESPONDED
  CLOSED
}

// ─── Customer (public-facing users) ──────────────────────────────────────────

model Customer {
  id           String    @id @default(cuid())
  name         String
  email        String    @unique
  passwordHash String?
  phone        String?
  active       Boolean   @default(true)
  inquiries    Inquiry[]
  createdAt    DateTime  @default(now())
  updatedAt    DateTime  @updatedAt
}

// ─── System ──────────────────────────────────────────────────────────────────

// Only one row ever exists. id = "singleton".
model SystemSettings {
  id           String   @id @default("singleton")
  companyName  String   @default("ZN-CRM")
  timezone     String   @default("UTC")
  currency     String   @default("USD")
  locale       String   @default("en-US")
  contactEmail String?
  updatedAt    DateTime @updatedAt
}

model AuditLog {
  id         String    @id @default(cuid())
  userId     String
  user       AdminUser @relation(fields: [userId], references: [id])
  action     String    // "create" | "update" | "delete"
  resource   String    // e.g. "ObjectRecord:cuid123" | "ThemeConfig" | "AdminUser:cuid456"
  before     Json?     // snapshot before change
  after      Json?     // snapshot after change
  ipAddress  String?
  createdAt  DateTime  @default(now())
}
```

---

## 5. tRPC API Layer

### Setup pattern

```ts
// lib/trpc/trpc.ts
import { initTRPC, TRPCError } from '@trpc/server'
import { auth } from '@/lib/auth/config'
import { db } from '@/lib/db/client'
import type { Session } from 'next-auth'

export type Context = {
  session: Session | null
  db: typeof db
}

export async function createTRPCContext(): Promise<Context> {
  const session = await auth()
  return { session, db }
}

const t = initTRPC.context<Context>().create()

export const router = t.router
export const publicProcedure = t.procedure
export const protectedProcedure = t.procedure.use(({ ctx, next }) => {
  if (!ctx.session?.user) throw new TRPCError({ code: 'UNAUTHORIZED' })
  return next({ ctx: { ...ctx, session: ctx.session } })
})
```

### Router inventory

Every router lives in `lib/trpc/routers/`. All are merged in `lib/trpc/root.ts`.

| Router key | File | Procedures |
|------------|------|------------|
| `objects` | `objects.ts` | `listTypes`, `getType`, `createType`, `updateType`, `deleteType`, `listFields`, `createField`, `updateField`, `deleteField`, `reorderFields`, `listRecords`, `getRecord`, `createRecord`, `updateRecord`, `deleteRecord` |
| `theme` | `theme.ts` | `get`, `update` |
| `marketplace` | `marketplace.ts` | `listProducts`, `getProduct`, `createInquiry`, `listInquiries` (admin), `getMyInquiries` (customer) |
| `site` | `site.ts` | `getSettings` |
| `master.users` | `master/users.ts` | `list`, `get`, `create`, `update`, `deactivate` |
| `master.roles` | `master/roles.ts` | `list`, `get`, `create`, `update`, `delete`, `setPermissions` |
| `master.audit` | `master/audit.ts` | `list` (paginated, filterable) |
| `master.settings` | `master/settings.ts` | `get`, `update` |

### RBAC in procedures

```ts
// Pattern for protected resource procedures:
export const objectsRouter = router({
  createRecord: protectedProcedure
    .input(z.object({ objectSlug: z.string(), data: z.record(z.unknown()) }))
    .mutation(async ({ ctx, input }) => {
      await requirePermission(ctx, input.objectSlug, 'create')  // throws FORBIDDEN
      // ... mutation logic
    })
})

// lib/auth/rbac.ts
export async function requirePermission(
  ctx: Context,
  resource: string,
  action: 'create' | 'read' | 'update' | 'delete'
) {
  const userId = ctx.session!.user.id
  const allowed = await ctx.db.rolePermission.findFirst({
    where: {
      role: { userRoles: { some: { userId } } },
      resource,
      action,
    },
  })
  if (!allowed) throw new TRPCError({ code: 'FORBIDDEN' })
}
```

---

## 6. Authentication & Authorization

### Two separate sessions

There are **two user types** with separate session strategies:

1. **AdminUser** — uses NextAuth.js with credentials provider. Session stored in `Session` table (database strategy). Route prefix: `/admin/*`.
2. **Customer** — uses a custom lightweight session (JWT cookie, no NextAuth). Route prefix: `/account/*`.

Do NOT mix these. Admin NextAuth config is in `lib/auth/config.ts`. Customer auth is handled directly in tRPC `marketplace.ts` procedures with manual JWT signing using `jose`.

### Middleware route protection

```ts
// middleware.ts
import { auth } from '@/lib/auth/config'
import { NextResponse } from 'next/server'

export default auth((req) => {
  const isAdminRoute = req.nextUrl.pathname.startsWith('/admin')
  const isAccountRoute = req.nextUrl.pathname.startsWith('/account')

  if (isAdminRoute && !req.auth) {
    return NextResponse.redirect(new URL('/login', req.url))
  }

  if (isAccountRoute) {
    // check customer JWT cookie
    const token = req.cookies.get('customer-token')?.value
    if (!token) return NextResponse.redirect(new URL('/register', req.url))
  }
})

export const config = {
  matcher: ['/admin/:path*', '/account/:path*'],
}
```

### RBAC model

- `Superadmin` role has implicit access to everything (checked in `requirePermission` before DB query)
- All other roles: explicitly granted via `RolePermission` rows
- Resource keys: object type slugs (e.g. `"lead"`, `"deal"`) OR module keys: `"marketplace"`, `"theme"`, `"master"`

---

## 7. Object Engine — How It Works

The Object Engine is the core differentiator. Follow this model exactly.

### Data flow

```
Admin defines ObjectType { name: "Lead", slug: "lead" }
Admin adds FieldDef[] to "lead":
  - { slug: "full_name", type: TEXT, required: true, order: 0 }
  - { slug: "email", type: EMAIL, required: true, order: 1 }
  - { slug: "status", type: SELECT, options: { choices: ["New","Contacted","Qualified"] }, order: 2 }

Admin creates an ObjectRecord:
  ObjectRecord {
    objectTypeId: "lead-id",
    data: {
      "full_name": "Alice Chen",
      "email": "alice@example.com",
      "status": "New"
    }
  }
```

### DynamicTable component

`DynamicTable` receives `fields: FieldDef[]` and `records: ObjectRecord[]`.
It renders:
- Column headers from `fields.filter(f => f.showInList).sort((a,b) => a.order - b.order)`
- Row cells by reading `record.data[field.slug]` and formatting by `field.type`

Cell formatting by type:
- `TEXT`, `EMAIL`, `PHONE`, `URL` → plain string
- `NUMBER`, `DECIMAL` → locale-formatted number
- `DATE` → `toLocaleDateString()`
- `DATETIME` → `toLocaleString()`
- `BOOLEAN` → checkmark / dash icon
- `SELECT` → plain string
- `MULTISELECT` → comma-separated badges
- `RELATION` → resolved display value (requires separate fetch or include)

### DynamicForm component

`DynamicForm` receives `fields: FieldDef[]` and optional `defaultValues: Record<string, unknown>`.
It renders a shadcn/ui `<Form>` built from `fields.sort((a,b) => a.order - b.order)`.
Field type → form control mapping:
- `TEXT`, `EMAIL`, `PHONE`, `URL` → `<Input>`
- `TEXTAREA` → `<Textarea>`
- `NUMBER`, `DECIMAL` → `<Input type="number">`
- `DATE` → `<Input type="date">`
- `DATETIME` → `<Input type="datetime-local">`
- `BOOLEAN` → `<Switch>`
- `SELECT` → `<Select>` with `options.choices`
- `MULTISELECT` → multi-select combobox from shadcn
- `RELATION` → searchable combobox that queries the target object type's records

### Validation

Build Zod schema dynamically from `FieldDef[]`:

```ts
// lib/trpc/routers/objects.ts — helper
function buildRecordSchema(fields: FieldDef[]): z.ZodObject<any> {
  const shape: Record<string, z.ZodTypeAny> = {}
  for (const field of fields) {
    let schema: z.ZodTypeAny
    switch (field.type) {
      case 'TEXT': schema = z.string(); break
      case 'EMAIL': schema = z.string().email(); break
      case 'NUMBER': schema = z.number(); break
      case 'BOOLEAN': schema = z.boolean(); break
      case 'SELECT': schema = z.string(); break
      case 'MULTISELECT': schema = z.array(z.string()); break
      case 'DATE':
      case 'DATETIME': schema = z.string(); break
      default: schema = z.unknown()
    }
    shape[field.slug] = field.required ? schema : schema.optional()
  }
  return z.object(shape)
}
```

---

## 8. Theme System — How It Works

### Storage

Single `ThemeConfig` row, `id = "singleton"`. Always use upsert:

```ts
await db.themeConfig.upsert({
  where: { id: 'singleton' },
  create: { id: 'singleton', ...data },
  update: data,
})
```

### CSS injection

In `app/layout.tsx`, fetch `ThemeConfig` server-side and inject as inline style on `<html>`:

```tsx
export default async function RootLayout({ children }) {
  const theme = await db.themeConfig.findUnique({ where: { id: 'singleton' } })
  const cssVars = theme ? `
    --brand-primary: ${theme.primaryColor};
    --brand-accent: ${theme.accentColor};
    --brand-radius: ${theme.borderRadius};
    --font-heading: '${theme.fontHeading}', sans-serif;
    --font-body: '${theme.fontBody}', sans-serif;
  `.trim() : ''

  return (
    <html style={cssVars} data-mode={theme?.baseMode ?? 'light'}>
      <body>{children}</body>
    </html>
  )
}
```

### Using theme vars in Tailwind

Extend `tailwind.config.ts`:

```ts
theme: {
  extend: {
    colors: {
      brand: 'var(--brand-primary)',
      accent: 'var(--brand-accent)',
    },
    borderRadius: {
      brand: 'var(--brand-radius)',
    },
    fontFamily: {
      heading: 'var(--font-heading)',
      body: 'var(--font-body)',
    },
  },
}
```

Then use `text-brand`, `bg-accent`, `rounded-brand`, `font-heading` in JSX.

### ThemeEditor

`ThemeEditor` is a client component that:
1. Loads current theme via `trpc.theme.get.useQuery()`
2. Shows live preview in an iframe or a styled preview div
3. Saves via `trpc.theme.update.useMutation()` + `router.refresh()` to re-fetch server layout

---

## 9. Component Conventions

### Naming
- Page components: `page.tsx` (Next.js convention, no named export needed)
- Shared components: `PascalCase.tsx`, named export
- shadcn/ui components in `components/ui/` — **never edit these files directly**
- Admin components in `components/admin/`, site components in `components/site/`

### Client vs Server

- `app/(site)/` pages: Server Components by default, add `'use client'` only for interactive parts
- `app/(admin)/` pages: Wrap interactive admin pages in `'use client'`; fetch via tRPC hooks
- Never use `fetch()` directly in components — always go through tRPC

### Import order (enforced by project)

```ts
// 1. React / Next
import { useState } from 'react'
import { useRouter } from 'next/navigation'
// 2. Third-party
import { z } from 'zod'
// 3. Internal: lib/
import { trpc } from '@/lib/trpc/client'
// 4. Internal: components
import { Button } from '@/components/ui/button'
// 5. Types
import type { FieldDef } from '@prisma/client'
```

### Error handling pattern

In tRPC mutations, throw `TRPCError` with appropriate codes:
- `UNAUTHORIZED` — no session
- `FORBIDDEN` — session exists but lacks permission
- `NOT_FOUND` — record doesn't exist
- `BAD_REQUEST` — input failed validation (Zod handles this automatically)
- `CONFLICT` — unique constraint violation

In client components, display errors with shadcn `<Alert variant="destructive">`.

---

## 10. Environment Variables

All required variables. App fails to start if any are missing — validate in `lib/env.ts` using `@t3-oss/env-nextjs`.

```env
# .env.local

# Database (Supabase Postgres connection string)
DATABASE_URL="postgresql://postgres:[password]@db.[ref].supabase.co:5432/postgres"

# NextAuth
AUTH_SECRET="[generate with: openssl rand -base64 32]"
NEXTAUTH_URL="http://localhost:3000"

# Supabase (storage only)
NEXT_PUBLIC_SUPABASE_URL="https://[ref].supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="[anon key]"
SUPABASE_SERVICE_ROLE_KEY="[service role key]"

# Customer JWT (separate from NextAuth)
CUSTOMER_JWT_SECRET="[generate with: openssl rand -base64 32]"

# App
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

---

## 11. Development Commands

```bash
# Install dependencies
npm install

# Push schema to DB (dev — no migration files)
npx prisma db push

# Generate Prisma client after schema changes
npx prisma generate

# Run dev server
npm run dev

# Seed database
npx prisma db seed

# Open Prisma Studio (DB browser)
npx prisma studio

# Type check
npx tsc --noEmit

# Build for production
npm run build
```

### Seed file must create

`prisma/seed.ts` must bootstrap:
1. A `Superadmin` role with all permissions
2. One `AdminUser` with email `admin@zncrm.dev` / password `Admin1234!`
3. Default `ThemeConfig` singleton
4. Default `SystemSettings` singleton
5. Two sample `ObjectType`s: `Lead` (slug: `lead`) and `Deal` (slug: `deal`) with sensible default fields
6. Three sample `Product`s for marketplace

---

## 12. Naming Conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| DB model names | PascalCase singular | `ObjectRecord` |
| DB field names | camelCase | `objectTypeId` |
| ObjectType slugs | kebab-case | `"sales-lead"` |
| FieldDef slugs | snake_case | `"first_name"` |
| tRPC procedure names | camelCase verb | `listRecords`, `createField` |
| Next.js route segments | kebab-case | `/admin/objects/[objectSlug]/schema` |
| React components | PascalCase | `DynamicTable` |
| Zustand stores | camelCase + `Store` suffix | `useThemeStore` |
| CSS custom properties | `--kebab-case` | `--brand-primary` |
| Tailwind extensions | kebab-case | `text-brand`, `font-heading` |

---

## 13. Anti-Patterns — Never Do These

1. **Never call `prisma` directly from a page or component** — always go through a tRPC procedure
2. **Never store derived data** — if something can be computed from existing data, compute it at query time
3. **Never add a new field to `ObjectRecord.data` as a top-level Prisma column** — all custom data lives in the `data: Json` field
4. **Never hard-code colors or fonts in components** — always use `var(--brand-primary)` or `text-brand` Tailwind class
5. **Never edit files in `components/ui/`** — these are shadcn owned copies; re-run shadcn CLI to update
6. **Never use `useEffect` to fetch data** — use tRPC `useQuery` hooks
7. **Never share AdminUser and Customer models** — they are separate user pools with separate auth
8. **Never skip audit logging for mutations** — every `create`, `update`, `delete` in a protected procedure must write to `AuditLog`
9. **Never use `any` type** — use `unknown` and narrow, or fix the upstream type
10. **Never write raw SQL** — use Prisma queries; only exception is complex JSONB filters (use `$queryRaw` with parameterized inputs only)

---

## 14. Audit Logging Pattern

Every mutating protected procedure must call this helper:

```ts
// lib/trpc/trpc.ts — exported helper
export async function writeAudit(
  ctx: Context,
  action: 'create' | 'update' | 'delete',
  resource: string,
  before?: unknown,
  after?: unknown
) {
  await ctx.db.auditLog.create({
    data: {
      userId: ctx.session!.user.id,
      action,
      resource,
      before: before ?? undefined,
      after: after ?? undefined,
    },
  })
}
```

Usage in a mutation:

```ts
const before = await ctx.db.objectRecord.findUnique({ where: { id } })
const updated = await ctx.db.objectRecord.update({ where: { id }, data: { data: input.data } })
await writeAudit(ctx, 'update', `ObjectRecord:${id}`, before, updated)
```

---

## 15. Implementation Phases (Dependency Order)

Execute phases strictly in order. Each phase must pass its acceptance criteria before the next begins.

```
Phase 0: Foundation          → Phase 1: Object Engine
Phase 1: Object Engine       → Phase 2: Theme System
Phase 1: Object Engine       → Phase 3: Master Management
Phase 2 + Phase 3            → Phase 4: Customer Site + Marketplace
Phase 4                      → Phase 5: Polish + Seed
```

See `docs/IMPLEMENTATION_PLAN.md` for the full task breakdown per phase.
