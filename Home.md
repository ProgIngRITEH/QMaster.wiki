# QMaster

QMaster is a queue management web application for service operators and walk-in guests. Authenticated users create and manage queues, while guests can join a queue through a public link without creating an account.

This wiki provides technical documentation for maintainers and contributors, covering system design, backend contracts, and key operational aspects of deployment, maintenance, and future development.

## Product summary

QMaster supports two primary actors:

- **Queue owners/operators**: authenticated users who create queues, open or close them, manage guests, and review queue health in the dashboard.
- **Guests**: unauthenticated users who open a public queue link, enter their information, and track their position in real time.

## Core capabilities

### Owner-facing capabilities

- account registration and sign-in with email/password
- Google OAuth sign-in
- queue creation with configurable type and service mode
- queue listing and quick open/close controls
- live operator console for a single queue
- queue guest management:
  - call next guest
  - mark served
  - mark no-show
  - remove from queue
  - clear queue
- account settings:
  - update display name
  - change password for email-based accounts
  - sign out

### Guest-facing capabilities

- join a public queue page without authentication
- provide name and optional phone number
- optionally provide notes when the queue allows it
- see live queue length and estimated wait
- receive live status changes for their entry
- leave the queue voluntarily

## Technology stack

QMaster is built with the following technologies:

- **Next.js App Router**
- **React**
- **TypeScript**
- **Tailwind CSS**
- **shadcn/ui**
- **Supabase**
  - authentication
  - database
  - realtime subscriptions
  - RPC/stored procedures
- **next-themes** for light/dark mode
- **lucide-react** for iconography

## Functional model

At a high level, the application revolves around two domain objects:

- **Queue**
  - owned by an authenticated operator
  - configurable by type, opening hours, capacity, and guest-entry settings
- **Queue entry**
  - represents one guest inside a queue
  - tracks position and lifecycle status such as waiting, called, served, no-show, or left

## Queue types

The UI recognizes three queue types:

- **temporary**
- **permanent**
- **scheduled**

From the current behavior:

- permanent queues are treated as always open in several UI contexts
- temporary and scheduled queues display operating hours
- actual enforcement of opening/closing behavior depends on queue flags and backend procedures

## Service modes

Queue creation supports three service modes:

- **walkin**
- **reservation**
- **hybrid**

These values are persisted as queue metadata. They are useful for future extension and reporting, although the guest join screen currently behaves as a generic queue join flow rather than a reservation-slot picker.

## Wiki map

- [[[Architecture](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Architecture)]] - explains rendering, routing, realtime, and application layers.
- [[[Routes-and-User-Journeys](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Routes-and-User-Journeys)]] - describes route behavior and end-to-end user flows.
- [[[Authentication-and-Session-Management](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Authentication-and-Session-Management)]] - documents login, signup, callbacks, and session handling.
- [[[Database-and-Backend-Contracts](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Database-and-Backend-Contracts)]] - describes the expected schema, fields, and stored procedures.
- [[[Queue-Lifecycle-and-Realtime-Behavior](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Queue-Lifecycle-and-Realtime-Behavior)]] - documents the queue state machine and live updates.
- [[[Dashboard-and-Admin-Console](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Dashboard-and-Admin-Console)]] - explains the owner dashboard, queue list, detail page, and settings.
- [[[Deployment-and-Configuration](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Deployment-and-Configuration)]] - covers environment variables, Supabase setup, and rollout guidance.
- [[[Known-Limitations-and-Implementation-Notes](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Known-Limitations-and-Implementation-Notes)]] - captures important implementation caveats for maintainers.
- [[[Project-Organization](https://github.com/ProgIngRITEH/QMaster/wiki/Home/Project-Organization)]] – WBS and PERT project planning

## Audience

This documentation is written for:

- developers onboarding to the project
- maintainers operating the application in production
- contributors extending queue logic, auth flows, or realtime behavior
- reviewers preparing the repository for release, handoff, or academic evaluation