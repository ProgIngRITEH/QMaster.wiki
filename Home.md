# QMaster

QMaster is a queue management application built with the Next.js App Router. Authenticated users can create and manage queues, while guests can open a public queue link, join the line, track their position, and leave the queue without creating an account.

This wiki was produced from the archived `app`, `components`, `hooks`, and `lib` directories. It documents what is **implemented in the uploaded source**, and explicitly marks anything that is **inferred** because migrations, package metadata, and deployment files were not included.

## What QMaster does

- Lets authenticated users create queues with configurable behavior.
- Provides a protected dashboard for queue monitoring and queue operations.
- Exposes public guest-facing queue pages at `/queue/[id]`.
- Uses Supabase Auth for email/password and Google sign-in.
- Uses Supabase tables, RPC functions, and realtime subscriptions to keep queue state live for both staff and guests.
- Supports theming with `next-themes` and a component layer based on shadcn/Radix primitives.

## Verified technology stack

The following stack is directly visible from the source:

- **Next.js App Router**
- **React + TypeScript**
- **Supabase** via `@supabase/ssr` and `@supabase/supabase-js`
- **Tailwind CSS**
- **shadcn/ui** style component layer
- **Radix UI** primitives
- **Lucide React** icons
- **next-themes** for dark/light/system theme switching
- **Embla Carousel** for the landing-page testimonials

## Functional scope covered by the archive

### Public routes
- `/` — marketing / landing page
- `/auth/login`
- `/auth/sign-up`
- `/auth/forgot-password`
- `/auth/update-password`
- `/auth/error`
- `/auth/callback`
- `/auth/confirm`
- `/queue/[id]` — guest queue page

### Protected routes
- `/dashboard`
- `/dashboard/queues`
- `/dashboard/queues/create`
- `/dashboard/queues/[id]`
- `/dashboard/settings`

### Mentioned in navigation but not present in the archive
- `/dashboard/scheduled`
- `/dashboard/guests`

These routes are referenced in the sidebar, but their implementations are not included in the uploaded files.

## High-level product model

QMaster revolves around two core concepts:

1. **Queues**  
   Created by authenticated owners. A queue carries settings such as type, service mode, opening hours, capacity, and behavior flags.

2. **Queue entries**  
   Guests join a queue, receive a position, and move through statuses such as `waiting`, `called`, `served`, `no_show`, or `left`.

## Wiki map

- [[Getting Started](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Getting-Started)](Getting-Started)
- [[Architecture](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Architecture)](Architecture)
- [[Routing and User Flows](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Routing-and-User-Flows)](Routing-and-User-Flows)
- [[Authentication](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Authentication)](Authentication)
- [[Supabase Data Model](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Supabase-Data-Model)](Supabase-Data-Model)
- [[Queue Lifecycle and Realtime](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Queue-Lifecycle-and-Realtime)](Queue-Lifecycle-and-Realtime)
- [[UI Components and Styling](https://github.com/ProgIngRITEH/QMaster/wiki/Home/UI-Components-and-Styling)](UI-Components-and-Styling)
- [[Settings and Account Management](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Settings-and-Account-Management)](Settings-and-Account-Management)
- [[Known Gaps and Recommendations](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Known-Gaps-and-Recommendations)](Known-Gaps-and-Recommendations)

## Repository areas covered

```text
app/
  auth/
  dashboard/
  queue/
components/
  ui/
hooks/
lib/
  supabase/
```

## Important caveats

Because the archive does **not** include database migrations, `package.json`, or deployment config, the following wiki sections contain reasoned reconstruction:

- Supabase table definitions
- RPC contract expectations
- local setup commands and scripts
- deployment notes beyond what is implied in the code

Where that happens, the page says so explicitly.