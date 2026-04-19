# Database and Backend Contracts

## Overview

QMaster relies on Supabase as its primary backend. The application expects a database schema centered on queues and queue entries, plus a small set of stored procedures for lifecycle management.
## Core entities

## 1. `queues`

Represents one queue owned by an authenticated user.

### Expected fields

| Field | Type | Purpose |
|---|---|---|
| `id` | UUID / string | Primary key |
| `owner_id` | UUID / string | References the owning auth user |
| `name` | text | Queue name shown in owner and guest views |
| `description` | text nullable | Optional queue description |
| `queue_type` | enum/text | `temporary`, `permanent`, or `scheduled` |
| `service_mode` | enum/text | `walkin`, `reservation`, or `hybrid` |
| `max_size` | integer nullable | Maximum number of waiting guests |
| `avg_service_time` | integer nullable | Average service time in minutes |
| `start_time` | time/text nullable | Opening time for non-permanent queues |
| `end_time` | time/text nullable | Closing time for non-permanent queues |
| `timezone` | text | Queue timezone or timezone mode |
| `allow_guest_notes` | boolean | Enables optional guest notes field |
| `no_show_tracking` | boolean | Enables no-show action in operator UI |
| `auto_close` | boolean | Marks queue for automatic close behavior |
| `grace_period` | integer nullable | Reserved for no-show / reservation logic |
| `slot_interval` | integer nullable | Reserved for reservation slot behavior |
| `is_open` | boolean | Whether guests may currently join |
| `is_active` | boolean | Lifecycle/visibility flag used by dashboard summaries |
| `created_at` | timestamp | Queue creation time |

### Behavioral meaning

- `is_open` controls public join availability in the UI.
- `is_active` is used when aggregating dashboard summary data.
- non-permanent queues surface `start_time` and `end_time` in the UI.
- several metadata fields are stored even where enforcement is not yet fully implemented in the guest join flow.

## 2. `queue_entries`

Represents one guest in one queue.

### Expected fields

| Field | Type | Purpose |
|---|---|---|
| `id` | UUID / string | Primary key |
| `queue_id` | UUID / string | Parent queue |
| `guest_name` | text | Name shown in queue |
| `guest_phone` | text nullable | Optional phone number |
| `notes` | text nullable | Optional guest notes |
| `position` | integer | Queue order position |
| `status` | enum/text | `waiting`, `called`, `served`, `no_show`, `left` |
| `joined_at` | timestamp | Time guest joined |
| `called_at` | timestamp nullable | Time guest was called |
| `served_at` | timestamp nullable | Time guest was served |

### Status meanings

| Status | Meaning |
|---|---|
| `waiting` | Guest is actively waiting in queue |
| `called` | Operator has called the guest forward |
| `served` | Service completed |
| `no_show` | Guest did not respond when called |
| `left` | Guest left voluntarily or was removed |

## Entity relationships

```mermaid
erDiagram
    queues ||--o{ queue_entries : contains

    queues {
        string id
        string owner_id
        string name
        string queue_type
        string service_mode
        boolean is_open
        boolean is_active
    }

    queue_entries {
        string id
        string queue_id
        string guest_name
        int position
        string status
        datetime joined_at
    }
```

## Stored procedures / RPC contracts

The application expects the following stored procedures to exist.

## 1. `open_queue`

### Expected input

- `p_queue_id`

### Expected behavior

- set the queue to open
- optionally perform any schedule-related housekeeping
- preserve existing queue entries unless business rules specify otherwise

## 2. `close_queue`

### Expected input

- `p_queue_id`
- `p_clear` boolean

### Expected behavior

- set the queue to closed
- if `p_clear = true`, clear or archive waiting guests as defined by business rules
- if `p_clear = false`, preserve entries but stop new joins

This procedure is used both for simple closure and for queue clearing workflows.

## 3. `recalculate_positions`

### Expected input

- `p_queue_id`

### Expected behavior

- recalculate positions of active waiting entries after one is served, marked no-show, or removed
- ensure remaining `waiting` rows are contiguous and ordered consistently

This procedure is important because the operator UI updates statuses directly and then asks the backend to normalize positions.

## Query patterns used by the application

## Queue list / dashboard summary

Typical queries:

- queues for one `owner_id`
- queue counts derived through joined `queue_entries(count)`
- filtering by `queue_entries.status = 'waiting'`
- ordering by `created_at desc`

## Queue detail

Typical queries:

- fetch a single queue by ID
- fetch queue entries for the queue
- filter active list to `waiting` and `called`
- order active list by ascending `position`

## Daily metrics

The dashboard computes metrics from `queue_entries`, including:

- served today
- no-shows today
- total waiting guests
- average service time across queues

## Realtime requirements

Realtime subscriptions must be enabled for:

- `public.queues`
- `public.queue_entries`

The application listens for Postgres change events rather than using a custom websocket layer.