# Deployment and Configuration

## Overview

QMaster is designed to run as a Next.js application connected to a Supabase project. A correct deployment depends on:

- environment variables
- Supabase authentication setup
- database schema and RPC procedures
- realtime configuration
- correct redirect URLs

## Required environment variables

The application expects at least:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase public anon/publishable key |
| `VERCEL_URL` | Used to build metadata base URL in deployed environments |

## Application runtime dependencies

At runtime, the deployment must support:

- Next.js App Router
- server components
- server actions
- cookie-based session handling
- browser-to-Supabase connectivity
- websocket/realtime connectivity to Supabase

## Supabase configuration checklist

## 1. Authentication providers

Enable the auth providers needed by the product:

- email/password
- Google OAuth

## 2. Redirect URLs

Configure redirect URLs for both local development and production.

At minimum, include the relevant auth destinations used by the app:

- `/auth/callback`
- `/auth/update-password`
- `/auth/confirm`

## 3. Database objects

Provision:

- `queues` table
- `queue_entries` table
- `open_queue` procedure
- `close_queue` procedure
- `recalculate_positions` procedure

## 4. Realtime

Enable realtime on:

- `queues`
- `queue_entries`

## 5. Row Level Security

Enable RLS and add policies consistent with:

- owner-only queue management
- controlled public queue joining
- safe guest visibility rules

## Local development

A typical local setup process is:

1. install dependencies
2. set environment variables in local env file
3. connect to a Supabase project
4. apply schema and procedures
5. configure auth redirect URLs for localhost
6. run the Next.js development server

## Production deployment

A typical production workflow is:

1. deploy the Next.js app to a host such as Vercel
2. configure production environment variables
3. configure production redirect URLs in Supabase
4. apply production database migrations and procedures
5. verify realtime subscriptions
6. verify public queue URLs from the deployed domain

## Release verification checklist

Before marking a deployment ready, verify the following:

### Auth

- email signup works
- Google login works
- callback route exchanges session correctly
- email confirmation works
- password reset email links return to the correct domain

### Protected pages

- unauthenticated access to dashboard routes redirects properly
- authenticated users can access dashboard routes without session loss

### Queue operations

- queue creation succeeds
- queue opening and closing work
- public queue link loads without auth
- guest joining works
- call next updates guest view live
- served/no-show/remove recalculate positions correctly
- clear queue behaves as intended

### Settings

- display name update persists
- password change works for email accounts
- sign out works
- destructive actions are protected by confirmation

