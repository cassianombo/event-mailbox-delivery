# Event Mailbox Delivery

A postal service for your systems: apps drop off events through a simple API, and configurable "couriers" deliver them to any partner's existing API.

> **Status:** early design. Nothing here is ready to use yet, and everything below describes the intended behaviour.

## Why

Connecting a system to external partners often means writing the same code again for each one: authentication, sending, retries, error tracking and reprocessing. This project aims to move that work into one place, so that adding a partner is mostly configuration.

## How it works

```mermaid
flowchart LR
    A[Source system] --> P[Publisher]
    P -->|HTTP| M[(Mailbox)]
    M --> D[Dispatcher]
    D -->|HTTP| X[Partner A API]
    D -->|HTTP| Y[Partner B API]
```

| Part | Role |
|---|---|
| **Publisher** | Collects events from a source and sends them to the mailbox API. It lives outside this project, because every source is different. |
| **Mailbox** | Receives events through an API, organises them by topic and keeps their history. |
| **Dispatcher** | Picks up pending events and delivers them to each partner. Authentication, sending and post-send steps are configurable. |

## Planned features

- [ ] API to receive events
- [ ] Topics and subscriptions
- [ ] Per-partner delivery configuration
- [ ] Automatic retries, until an event is marked as failed
- [ ] Event history
- [ ] Dashboard to inspect and reprocess failed events

## Duplicate deliveries

An event may be delivered more than once, for example if a dispatcher stops after sending it but before recording the result. Each delivery will carry a unique event ID, and receivers should use it to ignore repeats.
