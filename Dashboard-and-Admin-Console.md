# Dashboard and Admin Console

## Overview

The dashboard is the operational workspace for signed-in queue owners. It includes:

- an overview dashboard
- a queue list page
- a queue creation page
- a live queue detail page
- account settings

## Dashboard layout

The dashboard uses a dedicated application shell with:

- persistent sidebar on desktop
- slide-out drawer on mobile
- internal content scrolling
- theme controls
- auth controls

This creates a workspace-like experience rather than a marketing-site layout.

## Overview dashboard

The overview page aggregates data for the current owner.

### Metrics displayed

- total waiting guests across active queues
- number of open queues
- queues on scheduled mode
- average wait across queues that define average service time
- served today
- no-shows today
- no-show rate

### Queue preview list

The dashboard surfaces a preview subset of queues, prioritizing:

- open queues first
- then queues with more waiting entries

This gives the operator quick access to the most relevant live queues.

## Queue list page

The queue list page shows all queues belonging to the owner.

### Summary cards

The list page displays at least:

- total queues
- open queues
- total waiting guests
- number of permanent queues

### Queue card contents

Each queue card shows:

- queue name
- optional description
- queue type
- current open/closed status
- waiting guest count
- max capacity when defined
- average service time when defined
- hours for non-permanent queues

### Queue card actions

- open / close queue
- view and manage queue
- open guest view in a new tab
- delete queue

## Queue creation page

The queue creation page is a substantial configuration surface.

## Configurable queue fields

### Basic details

- name
- description

### Queue mode

- queue type: temporary, permanent, scheduled
- service mode: walk-in, reservation, hybrid

### Capacity and timing

- max size
- average service time
- start time
- end time
- timezone

### Behavior toggles

- allow guest notes
- no-show tracking
- auto-close

### Advanced timing fields

- grace period
- slot interval

## Presets

The creation page includes presets that quickly populate common queue configurations, such as:

- fast temporary queue
- scheduled service
- reservation queue

## Live preview

The creation page maintains client-side form state and renders a live queue preview so the owner can understand the resulting configuration before submission.

## Validation rules

Queue creation validates at least:

- queue name length
- valid queue type
- valid service mode
- positive capacity when provided
- positive average service time when provided

## Queue detail: operator console

The queue detail page is the most important operational page in QMaster.

### Header actions

- copy guest link
- open guest view
- open/close queue

### Stats section

- waiting count
- called count
- served today
- hours or always-open indicator

### Primary operator actions

- call next
- clear queue

### Queue lists

- called entries
- waiting entries

### Guest row actions

- mark served
- mark no-show, when enabled
- remove entry

## Queue info side panel

The operator console also displays queue metadata:

- type
- max size
- average service time
- auto-close
- guest notes enabled/disabled
- no-show tracking enabled/disabled
- hours for non-permanent queues

## Settings page

The settings page provides account administration.

### Profile section

- update display name
- show immutable email address

### Security section

- change password for email-based users
- explain provider-managed passwords for OAuth users
- sign out

### Account info section

- join date
- age of account in days
- auth provider

### Danger zone

Provides a destructive delete-account action guarded by typed confirmation.

## Administrative semantics

### Queue deletion

Queue deletion is owner-scoped and removes the queue record for the authenticated owner. Backend foreign-key and cascade design should define what happens to associated entries.

### Account deletion

The current account deletion behavior removes owner queues and signs the user out. Full auth-user deletion is not yet part of the application-layer flow.
