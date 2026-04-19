# Queue Lifecycle and Realtime Behavior

## Overview

QMaster is built around a live queue lifecycle. The queue itself has an operational state, and each guest entry moves through its own status transitions.

## Queue lifecycle

A queue can be thought of as moving through these high-level states:

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Open
    Created --> Closed
    Open --> Closed
    Closed --> Open
    Open --> Cleared
    Cleared --> Open
    Cleared --> Closed
```

### Created

A queue is created by an authenticated owner through the queue creation form.

### Open

When open:

- the public queue page displays an open status badge
- guests are allowed to join if capacity allows
- the operator can call and manage entries

### Closed

When closed:

- guests cannot join
- the public queue page shows a closed banner
- existing entry data may still remain visible depending on status and storage state

### Cleared

Queue clearing is triggered by the operator and implemented via backend procedure. It is conceptually different from simply closing the queue.

## Queue entry lifecycle

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Called
    Waiting --> Left
    Called --> Served
    Called --> NoShow
    Called --> Left
```

## Entry status meanings

### Waiting

The guest has joined and is waiting to be called.

### Called

The operator has called the guest forward. On the guest page, this produces a highlighted message telling the user to proceed.

### Served

The guest has completed service. The public page shows a completion message and clears browser persistence when acknowledged.

### No-show

The operator can mark a called guest as a no-show when that queue configuration enables no-show tracking.

### Left

Used when:

- the guest leaves voluntarily from the public page
- the operator removes the guest from the queue

## Queue join flow

The guest join flow currently works like this:

1. load queue metadata and current waiting/called entries
2. calculate current waiting count in the browser
3. reject the join if the queue is full
4. insert a new `queue_entries` row with:
   - `guest_name`
   - optional `guest_phone`
   - optional `notes`
   - `position = waitingCount + 1`
5. store the returned entry in local storage for continuity

## Wait-time estimation

The guest page estimates wait using:

- current position
- queue average service time

This is a simple estimate, which is appropriate for a lightweight queue experience. It is not a predictive ML-style wait model.

## Operator actions

## Call next

The operator action selects the first waiting entry and updates it to:

- `status = called`
- `called_at = now`

## Mark served

The operator action updates an entry to:

- `status = served`
- `served_at = now`

Then it calls `recalculate_positions` so the remaining waiting guests are re-numbered correctly.

## Mark no-show

The operator action updates an entry to:

- `status = no_show`

Then it triggers position recalculation.

## Remove entry

The operator action updates an entry to:

- `status = left`

Then it triggers position recalculation.

## Leave queue from guest screen

The guest can leave their own queue entry. This updates the entry to:

- `status = left`

and removes the local browser copy.

## Realtime update model

Both queue detail screens use realtime subscriptions.

## Public guest screen reacts to:

- any change to queue entries for its queue
- queue updates for its queue

### Public-screen outcomes

- updated queue length
- updated personal position
- called state
- served state
- closure/opening of the queue

## Operator screen reacts to:

- any change to queue entries for its queue
- queue updates for its queue

### Operator-screen outcomes

- new guest arrivals
- status changes
- queue open/closed changes
- live waiting/called counts

## Local storage behavior

The public queue page stores the guest's current entry in browser local storage using a queue-specific key.

### Benefits

- refresh-safe guest experience
- avoids losing the guest's view on accidental reload
- enables lightweight session continuity without login

### Clearing rules

The local entry is removed when the guest entry becomes:

- served
- no_show
- left

It is also removed when the guest explicitly leaves the queue.

## Capacity behavior

If a queue has `max_size`, the public page compares that value against the number of `waiting` entries and blocks new joins when the limit is reached.

## Display behavior by queue type

### Permanent queues

The public page shows:

- hours = `Always`

### Non-permanent queues

The public page shows:

- start and end times

Note that display of hours is not the same as hard enforcement of schedule. Actual enforcement depends on how the backend maintains `is_open`.

## Queue info exposed to the guest

The guest view exposes:

- queue name
- optional description
- open/closed status
- number of people currently waiting
- average wait estimate field
- operating hours
- the guest's personal position and estimated wait, once joined

## Queue info exposed to the operator

The operator view exposes:

- queue status
- guest link
- waiting count
- called count
- served-today count
- queue info such as type, max size, auto-close, guest notes, and no-show tracking
