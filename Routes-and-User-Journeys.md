# Routes and User Journeys

## Route inventory

The following routes are part of the current application structure.

## Public routes

| Route                   | Purpose                                 | Audience               |
| ----------------------- | --------------------------------------- | ---------------------- |
| `/`                     | Landing page and product marketing      | Everyone               |
| `/auth/login`           | Email/password and Google sign-in       | Unauthenticated users  |
| `/auth/sign-up`         | Account creation                        | Unauthenticated users  |
| `/auth/sign-up-success` | Signup confirmation status page         | Newly registered users |
| `/auth/forgot-password` | Request password reset email            | Existing users         |
| `/auth/update-password` | Set a new password after reset          | Existing users         |
| `/auth/callback`        | OAuth / auth code exchange landing page | Returning auth users   |
| `/auth/confirm`         | Email OTP confirmation route            | Returning auth users   |
| `/auth/error`           | Auth error display                      | Returning auth users   |
| `/queue/[id]`           | Public queue participation page         | Guests                 |

## Protected routes

| Route | Purpose | Audience |
|---|---|---|
| `/dashboard` | Operator overview dashboard | Authenticated owners |
| `/dashboard/queues` | Queue list and management entry point | Authenticated owners |
| `/dashboard/queues/create` | Queue creation form | Authenticated owners |
| `/dashboard/queues/[id]` | Live operator console for one queue | Authenticated owners |
| `/dashboard/settings` | Account and security settings | Authenticated owners |

## Route behavior

### Landing page

The landing page is a public marketing page with:

- CTA buttons that adapt to authentication state
- theme switching
- feature sections and pricing content
- navigation to signup or dashboard based on session state

### Login page

Supports:

- email/password login
- Google OAuth login
- redirect away from the page if the browser already has an active session

### Signup page

Supports:

- email/password registration
- Google OAuth signup
- pre-filling user metadata such as display name from the email prefix
- redirect away from the page if a session already exists

### Guest queue page

The guest queue page is intentionally public. It does not require authentication and is designed to be opened from a shared link.

### Dashboard pages

Protected pages check the authenticated user and redirect unauthenticated access attempts to the login route.

## User journey: owner onboarding

```mermaid
flowchart TD
    A[Open landing page] --> B[Choose Sign up]
    B --> C[Register with email or Google]
    C --> D[Return through callback / confirmation]
    D --> E[Open dashboard]
    E --> F[Create queue]
    F --> G[Open operator queue detail]
    G --> H[Share public queue link]
```

## User journey: guest joins a queue

```mermaid
flowchart TD
    A[Open public queue link] --> B[Read queue status]
    B --> C{Queue open and not full?}
    C -- No --> D[See closed/full message]
    C -- Yes --> E[Enter name]
    E --> F[Optional phone]
    F --> G{Guest notes enabled?}
    G -- Yes --> H[Add optional notes]
    G -- No --> I[Skip notes]
    H --> J[Join queue]
    I --> J
    J --> K[Entry stored in database]
    K --> L[Position stored in browser]
    L --> M[Watch live updates]
```

## User journey: operator manages queue

```mermaid
flowchart TD
    A[Open queue list] --> B[Choose queue]
    B --> C[Open operator queue detail]
    C --> D[Call next]
    D --> E[Guest status becomes called]
    E --> F{Outcome}
    F -- Served --> G[Mark served]
    F -- Absent --> H[Mark no-show]
    F -- Removed --> I[Remove entry]
    G --> J[Recalculate positions]
    H --> J
    I --> J
    J --> K[Realtime updates propagate]
```

## Redirect behavior

### Authenticated user visiting login/signup

The auth forms check for an existing session in the browser and redirect authenticated users away from the auth pages.

### Unauthenticated user visiting protected pages

Protected pages perform server-side user checks and redirect to the login route when no authenticated user is present.

### OAuth callback

The callback page exchanges the authorization code for a Supabase session, then redirects to the home route on success.

### Email confirmation

The confirmation route verifies the OTP token and redirects either to the requested route or to an auth error page.

## Navigation structure inside dashboard

The dashboard layout provides a stable owner workspace with links to:

- overview dashboard
- queues list
- new queue creation
- settings

The navigation is responsive and uses a sidebar on larger screens and a drawer on mobile.