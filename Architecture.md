# Architecture

## System overview

QMaster uses a modern full-stack web architecture built around Next.js and Supabase.

```mermaid
flowchart LR
    A[Browser] --> B[Next.js application]
    B --> C[Supabase Auth]
    B --> D[Supabase Database]
    B --> E[Supabase Realtime]

    subgraph Next.js application
        B1[Public routes]
        B2[Protected dashboard routes]
        B3[Server actions]
        B4[Client components]
    end

    B --> B1
    B --> B2
    B --> B3
    B --> B4
```

## Architectural style

The application is a hybrid of:

- **server-rendered route entry points** for authenticated pages and page shells
- **client-rendered interactive screens** for queue management and guest participation
- **server actions** for mutations that should run on the server with access to the authenticated user
- **browser-side Supabase access** for realtime subscriptions and interactive guest/operator operations

## Layered view

### 1. Presentation layer

The presentation layer is built with Next.js route components, React components, Tailwind CSS, and shadcn/ui primitives.

Responsibilities include:

- route rendering
- page layout
- responsive navigation
- forms and validation feedback
- dashboard cards and queue cards
- operator queue controls
- guest queue join and status screens
- theme switching

### 2. Application layer

The application layer is distributed across page components, server actions, and client-side event handlers.

Responsibilities include:

- auth-based route redirection
- queue creation validation
- queue open/close orchestration
- queue state transitions
- dashboard metric calculation
- settings updates
- client-side queue position and wait calculations

### 3. Data access layer

Supabase is the backend integration point.

Responsibilities include:

- user authentication and session handling
- queue and queue entry persistence
- realtime subscriptions to database changes
- RPC/stored procedure execution

## Rendering model

The application uses a hybrid rendering approach based on Next.js:

### Server rendering

Used for initial page loads and protected content:

- dashboards
- queue lists
- settings pages
- authentication checks

Ensures secure data access and fast initial rendering.

### Client rendering

Used for interactive and realtime parts of the app:

- live queue updates
- operator controls
- guest queue view
- forms and UI state handling

Enables real-time interactivity and fast UI updates.

## Session and access control architecture

The application uses two complementary patterns:

1. **server-side user checks inside protected pages**
2. **a request-time session update helper for public/protected route distinction**

This is important because even if request-time protection is not wired globally, the protected pages still verify the authenticated user before rendering sensitive content.

## Realtime architecture

Realtime is central to queue visibility.

### Operator subscriptions

The operator queue screen subscribes to:

- `queue_entries` changes for the active queue
- `queues` updates for the queue itself

This allows the owner view to refresh guest lists and status badges without reloading the page.

### Guest subscriptions

The guest queue screen also subscribes to:

- `queue_entries` changes filtered by queue ID
- `queues` updates filtered by queue ID

This allows guests to see:

- whether the queue is open or closed
- how many people are waiting
- whether their own entry has been called, served, or removed

## Local persistence architecture

The public guest screen stores the current guest entry in browser local storage using a queue-specific key. This enables a guest to refresh the page or revisit the queue link and keep seeing their own position.

This is a convenience mechanism, not an identity system.

## Navigation architecture

The owner dashboard uses a dedicated layout with:

- desktop sidebar
- mobile drawer
- mobile top bar
- internal scroll container for dashboard content

This keeps dashboard navigation separate from the public marketing layout.

## High-level sequence: guest joins queue

```mermaid
sequenceDiagram
    participant G as Guest Browser
    participant N as Next.js UI
    participant S as Supabase DB
    participant R as Supabase Realtime
    participant O as Operator Browser

    G->>N: Open public queue page
    N->>S: Read queue + waiting/called entries
    N->>R: Subscribe to queue and queue_entries changes
    G->>N: Submit join form
    N->>S: Insert queue_entries row
    S-->>R: Broadcast change
    R-->>N: Update guest queue view
    R-->>O: Update operator queue view
```

## High-level sequence: operator serves guest

```mermaid
sequenceDiagram
    participant O as Operator Browser
    participant N as Next.js UI
    participant S as Supabase DB
    participant R as Supabase Realtime
    participant G as Guest Browser

    O->>N: Mark guest as served
    N->>S: Update queue_entries status=served
    N->>S: Call recalculate_positions RPC
    S-->>R: Broadcast changes
    R-->>O: Refresh waiting/called lists
    R-->>G: Update personal queue state
```
