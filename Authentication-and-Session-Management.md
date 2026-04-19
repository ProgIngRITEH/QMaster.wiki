# Authentication and Session Management

## Overview

QMaster uses Supabase Authentication for both traditional and social login. Session access is split between:

- a **browser Supabase client** for interactive auth behavior
- a **server Supabase client** for protected page rendering and server actions

## Supported authentication methods

### Email and password

Supported flows:

- sign up
- sign in
- password reset email request
- password update
- password change from account settings

### Google OAuth

Supported flows:

- sign in with Google
- sign up with Google
- callback-based session exchange

## Auth flow map

```mermaid
   flowchart TD
    A[Auth page] --> B{Method}
    B --> C[Email/Password]
    B --> D[Google OAuth]

    C --> E[Supabase auth]
    D --> F[OAuth provider]
    F --> G[Callback → session exchange]

    E --> H[Active session]
    G --> H
```

## Browser auth client

Browser client handles user authentication in the frontend. It:

- stores the session in the browser
- refreshes tokens automatically
- reads login state from the URL

It is used for all interactive UI flows such as login, signup, and guest access.

## Server auth client

Server client runs on each request and uses cookies to identify the user. It ensures:

- correct user is loaded per request
- secure server-side rendering
- no shared auth state between users

## Login behavior

The login form supports:

- email/password sign-in
- Google OAuth sign-in
- immediate redirect away from the page if the user already has a session

On successful email/password login, the UI redirects to the home route.

## Signup behavior

The signup flow supports:

- email/password registration
- Google OAuth registration
- basic user metadata initialization

The implementation derives a default display name from the local-part of the email address and stores it as auth user metadata.

## OAuth callback behavior

The callback route:

1. reads the `code` query parameter
2. exchanges it for a Supabase session
3. redirects to the home route on success
4. redirects to the login route on failure

This is the key return point for Google OAuth.

## Email confirmation flow

The confirmation route processes:

- `token_hash`
- `type`
- optional `next` redirect target

It verifies the OTP through Supabase and redirects either to the requested route or to an auth error page.

## Password recovery

### Step 1: forgot password

The forgot-password form sends a reset email using Supabase and points the reset link back to:

- `/auth/update-password`

### Step 2: update password

The update-password page lets the user set a new password through `supabase.auth.updateUser`.

## Account settings security flow

Within settings:

- email-based users can change their password
- OAuth users are informed that password management belongs to their identity provider
- display name changes update auth user metadata

The password change flow re-authenticates the user with the current password before applying the new password.

## Session-aware UI elements

Several UI elements adapt to auth state:

### Auth button

Displays:

- sign-in / sign-up buttons when unauthenticated
- greeting plus logout when authenticated

### Smart CTA button

Adapts its label and destination based on whether the user is authenticated.

This is useful on the landing page because it prevents duplicate onboarding steps for returning users.

## Protected route strategy

Protected content is guarded in two ways:

### 1. Server-side page checks

Protected routes explicitly call `supabase.auth.getUser()` and redirect to login if no user exists.

This is the most important enforcement mechanism.

### 2. Request-time session update helper

A session-update helper defines public route patterns and is designed to redirect unauthenticated traffic away from non-public paths.

This helper should be wired into the app's request pipeline if not already integrated at the root level.

## Auth metadata model

The application uses auth metadata for at least:

- `display_name`
- `full_name`

These values are used for greetings and settings display.

## Operational configuration required in Supabase

To make auth work correctly, Supabase must be configured with proper redirect URLs for:

- local development
- production
- OAuth callback
- password reset page

Typical required routes:

- `/auth/callback`
- `/auth/update-password`
- `/auth/confirm`
