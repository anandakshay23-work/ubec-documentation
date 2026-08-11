# BPP Catalog Availability Management Guide

**UBC EV Charging — Connector Visibility & Availability Control**  
Version 1.0

---

## Table of Contents

1. [Overview](#1-overview)
2. [Two Controls for Discoverability](#2-two-controls-for-discoverability)
   - [2.1 beckn:availabilityWindow — Time-Slot Availability](#21-becknavailabilitywindow--time-slot-availability)
   - [2.2 beckn:isActive — Operational Kill Switch](#22-becknisactive--operational-kill-switch)
3. [Decision Logic for Discovery Indexer](#3-decision-logic-for-discovery-indexer)
4. [How to Update: catalog_publish Flow](#4-how-to-update-catalog_publish-flow)
5. [Scenario-Wise Implementation Guide](#5-scenario-wise-implementation-guide)
   - [5.1 Booking Reduces Availability Window](#51-booking-reduces-availability-window)
   - [5.2 Session Completes — Slot Freed](#52-session-completes--slot-freed)
   - [5.3 All Slots Booked for the Day](#53-all-slots-booked-for-the-day)
   - [5.4 Charger Hardware Fault — Emergency Deactivation](#54-charger-hardware-fault--emergency-deactivation)
   - [5.5 Charger Repaired — Reactivation](#55-charger-repaired--reactivation)
   - [5.6 Scheduled Maintenance Window](#56-scheduled-maintenance-window)
   - [5.7 Station Permanently Decommissioned](#57-station-permanently-decommissioned)
6. [Payload Examples](#6-payload-examples)
   - [6.1 Full Availability — Active Connector](#61-full-availability--active-connector)
   - [6.2 Partial Availability — Slot Booked](#62-partial-availability--slot-booked)
   - [6.3 No Availability — Fully Booked](#63-no-availability--fully-booked)
   - [6.4 Inactive Connector — Fault or Maintenance](#64-inactive-connector--fault-or-maintenance)
7. [BPP Implementation Checklist](#7-bpp-implementation-checklist)
8. [Field Reference](#8-field-reference)

---

## 1. OVERVIEW

BPP implementations must manage the discoverability of each EV charging connector (item) through two independent controls provided in the `catalog_publish` payload. These two controls serve different purposes and work together to determine whether a connector appears in `on_discover` responses to BAP queries.

**Key Principle:** A connector is discoverable ONLY when BOTH conditions are met:
- `beckn:isActive` is `true`
- `beckn:availabilityWindow` contains at least one open time slot

---

## 2. TWO CONTROLS FOR DISCOVERABILITY

### 2.1 `beckn:availabilityWindow` — Time-Slot Availability

**Purpose:** Controls *when* the connector is available for booking within a given time period.

| Aspect | Detail |
|---|---|
| **Type** | Array of `beckn:TimePeriod` objects |
| **Granularity** | Temporal — specific time ranges |
| **Updated by** | BPP booking/reservation system (dynamic, per-session) |
| **Trigger** | Booking confirmed, session completed, reservation cancelled |
| **Behavior** | Shrinks when slots are booked, expands when sessions end |

The availability window is an **array** because a single continuous window gets **split into multiple windows** when a booking occupies a slot in the middle.

**Example:** A connector operates 06:00–22:00. When a user books 10:00–11:00, the BPP must split the window:

```
Before booking:  |██████████████████████████████████|
                 06:00                            22:00

After booking:   |████████████|    |█████████████████|
                 06:00    10:00  11:00             22:00
                              ↑
                         Booked slot
```

### 2.2 `beckn:isActive` — Operational Kill Switch

**Purpose:** Controls *whether* the connector is available at all, regardless of time-slot availability.

| Aspect | Detail |
|---|---|
| **Type** | Boolean |
| **Granularity** | Binary — on or off |
| **Updated by** | BPP operator or automated monitoring system |
| **Trigger** | Hardware fault, safety hazard, maintenance, decommission |
| **Behavior** | Overrides availability window — if `false`, connector is never discoverable |

This field acts as an **emergency brake**. Even if availability windows have open slots, setting `isActive` to `false` immediately removes the connector from discovery results.

---

## 3. DECISION LOGIC FOR DISCOVERY INDEXER

The Discovery Indexer (CDS) MUST apply the following logic when processing `discover` requests:

```
┌─────────────────────────────┐
│  BAP sends discover request │
└──────────────┬──────────────┘
               ▼
   ┌───────────────────────┐
   │ beckn:isActive = true? │
   └───────────┬───────────┘
          ┌────┴────┐
          No        Yes
          │          │
          ▼          ▼
   ┌──────────┐  ┌──────────────────────────┐
   │  EXCLUDE │  │ beckn:availabilityWindow  │
   │ from     │  │ has open slots matching   │
   │ results  │  │ requested time?           │
   └──────────┘  └────────────┬─────────────┘
                         ┌────┴────┐
                         No        Yes
                         │          │
                         ▼          ▼
                  ┌──────────┐  ┌──────────────┐
                  │  EXCLUDE │  │  INCLUDE in   │
                  │ from     │  │  on_discover  │
                  │ results  │  │  results ✅    │
                  └──────────┘  └──────────────┘
```

**Summary Rule:** An item appears in `on_discover` IF AND ONLY IF:
```
beckn:isActive == true  AND  beckn:availabilityWindow has ≥ 1 open slot
```

---

## 4. HOW TO UPDATE: `catalog_publish` FLOW

The BPP updates connector availability and status by **re-publishing the catalog** using the `catalog_publish` action. There is no separate "update" action — the BPP sends the full updated catalog each time.

```
BPP detects change (booking, fault, repair, etc.)
         │
         ▼
BPP updates internal state:
  - Adjusts beckn:availabilityWindow (for bookings)
  - Toggles beckn:isActive (for operational changes)
         │
         ▼
BPP sends catalog_publish to Discovery Indexer
  - context.action = "catalog_publish"
  - Full catalog with updated items
         │
         ▼
Discovery Indexer processes and responds
  - on_catalog_publish with ACCEPTED / REJECTED per catalog
         │
         ▼
Indexer updates its index
  - Subsequent on_discover responses reflect the changes
```

**Important:** The `catalog_publish` operates at the **item (connector/EVSE) level**, not the station level. This means the BPP can:
- Disable a specific CCS2 connector while keeping the Type2 connector at the same station active.
- Remove availability from one connector without affecting others.

---

## 5. SCENARIO-WISE IMPLEMENTATION GUIDE

### 5.1 Booking Reduces Availability Window

**Trigger:** A user confirms a booking for a specific time slot.

**BPP Action:**
1. Remove the booked time range from `beckn:availabilityWindow`
2. Split the original window into pre-booking and post-booking windows
3. Re-publish catalog via `catalog_publish`

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `true` | `true` (no change) |
| `beckn:availabilityWindow` | `[{06:00–22:00}]` | `[{06:00–10:00}, {11:00–22:00}]` |

---

### 5.2 Session Completes — Slot Freed

**Trigger:** A charging session ends and the connector is free again.

**BPP Action:**
1. Merge the freed slot back into `beckn:availabilityWindow`
2. Combine adjacent windows if they are contiguous
3. Re-publish catalog via `catalog_publish`

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `true` | `true` (no change) |
| `beckn:availabilityWindow` | `[{06:00–10:00}, {11:00–22:00}]` | `[{06:00–22:00}]` |

---

### 5.3 All Slots Booked for the Day

**Trigger:** All available time slots for the day are reserved.

**BPP Action:**
1. Set `beckn:availabilityWindow` to an empty array `[]`
2. Keep `beckn:isActive` as `true` (the charger is operational, just fully booked)
3. Re-publish catalog via `catalog_publish`

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `true` | `true` (no change — charger is healthy) |
| `beckn:availabilityWindow` | `[{06:00–10:00}]` | `[]` |

> **Note:** The charger is NOT faulty — it's just fully booked. `isActive` remains `true` so that when a cancellation happens or the next day begins, the BPP only needs to update the availability window.

---

### 5.4 Charger Hardware Fault — Emergency Deactivation

**Trigger:** Charger malfunction, safety hazard, power failure, or any abnormal condition detected during or outside a charging session.

**BPP Action:**
1. Set `beckn:isActive` to `false` **immediately**
2. `beckn:availabilityWindow` can remain as-is (it becomes irrelevant when inactive)
3. Re-publish catalog via `catalog_publish` with high priority

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `true` | **`false`** |
| `beckn:availabilityWindow` | `[{06:00–22:00}]` | `[{06:00–22:00}]` (unchanged, but irrelevant) |

> **Critical:** The BPP SHOULD publish this update as soon as possible to prevent new bookings on a faulty charger. Any existing active session on this connector should be handled via the `update` / `on_update` flow.

---

### 5.5 Charger Repaired — Reactivation

**Trigger:** Maintenance team confirms the charger is repaired, tested, and safe to use.

**BPP Action:**
1. Set `beckn:isActive` back to `true`
2. Set `beckn:availabilityWindow` to the correct operating hours
3. Re-publish catalog via `catalog_publish`

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `false` | **`true`** |
| `beckn:availabilityWindow` | (was irrelevant) | `[{06:00–22:00}]` (restored) |

---

### 5.6 Scheduled Maintenance Window

**Trigger:** Planned maintenance during specific hours (e.g., 14:00–16:00).

**BPP Action:**
1. Keep `beckn:isActive` as `true` (charger is operationally healthy, just temporarily unavailable)
2. Remove the maintenance window from `beckn:availabilityWindow`
3. Re-publish catalog via `catalog_publish`

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `true` | `true` (charger is fine, just under maintenance) |
| `beckn:availabilityWindow` | `[{06:00–22:00}]` | `[{06:00–14:00}, {16:00–22:00}]` |

> **Alternative:** If the maintenance is a full-day shutdown or the BPP prefers to be cautious, it MAY set `beckn:isActive` to `false` during the maintenance period and restore it afterward.

---

### 5.7 Station Permanently Decommissioned

**Trigger:** Charging station is permanently shut down or connector is removed.

**BPP Action:**
1. Set `beckn:isActive` to `false`
2. Set `beckn:availabilityWindow` to `[]`
3. Re-publish catalog via `catalog_publish`
4. Optionally, remove the item entirely from the catalog in future publishes

| Field | Before | After |
|---|---|---|
| `beckn:isActive` | `true` | **`false`** |
| `beckn:availabilityWindow` | `[{06:00–22:00}]` | `[]` |

---

## 6. PAYLOAD EXAMPLES

All examples show the relevant item excerpt within a `catalog_publish` payload. The full catalog structure can be referenced at `Example-schemas/21_publish/ev-charging-catalog-publish.json`.

### 6.1 Full Availability — Active Connector

Charger is healthy and fully available for booking (06:00–22:00).

```json
{
  "@type": "beckn:Item",
  "beckn:id": "IND*ecopower-charging*cs-01*IN*ECO*BTM*01*CCS2*A*CCS2-A",
  "beckn:isActive": true,
  "beckn:availabilityWindow": [
    {
      "@type": "beckn:TimePeriod",
      "schema:startTime": "2026-01-04T06:00:00Z",
      "schema:endTime": "2026-01-04T22:00:00Z"
    }
  ]
}
```

**Result:** ✅ Discoverable for any slot between 06:00 and 22:00.

---

### 6.2 Partial Availability — Slot Booked

A user has booked 10:00–11:00. The BPP splits the availability window.

```json
{
  "@type": "beckn:Item",
  "beckn:id": "IND*ecopower-charging*cs-01*IN*ECO*BTM*01*CCS2*A*CCS2-A",
  "beckn:isActive": true,
  "beckn:availabilityWindow": [
    {
      "@type": "beckn:TimePeriod",
      "schema:startTime": "2026-01-04T06:00:00Z",
      "schema:endTime": "2026-01-04T10:00:00Z"
    },
    {
      "@type": "beckn:TimePeriod",
      "schema:startTime": "2026-01-04T11:00:00Z",
      "schema:endTime": "2026-01-04T22:00:00Z"
    }
  ]
}
```

**Result:** ✅ Discoverable for 06:00–10:00 and 11:00–22:00. ❌ NOT discoverable for 10:00–11:00.

---

### 6.3 No Availability — Fully Booked

All slots for the day are booked. Charger is healthy but has no free slots.

```json
{
  "@type": "beckn:Item",
  "beckn:id": "IND*ecopower-charging*cs-01*IN*ECO*BTM*01*CCS2*A*CCS2-A",
  "beckn:isActive": true,
  "beckn:availabilityWindow": []
}
```

**Result:** ❌ NOT discoverable (no open slots). Charger is still operational — `isActive` remains `true` so it can be restored when slots free up.

---

### 6.4 Inactive Connector — Fault or Maintenance

Charger has a hardware fault. Operator deactivates it immediately.

```json
{
  "@type": "beckn:Item",
  "beckn:id": "IND*ecopower-charging*cs-01*IN*ECO*BTM*01*CCS2*A*CCS2-A",
  "beckn:isActive": false,
  "beckn:availabilityWindow": [
    {
      "@type": "beckn:TimePeriod",
      "schema:startTime": "2026-01-04T06:00:00Z",
      "schema:endTime": "2026-01-04T22:00:00Z"
    }
  ]
}
```

**Result:** ❌ NOT discoverable. Even though the availability window has open slots, `isActive: false` overrides everything.

---

## 7. BPP IMPLEMENTATION CHECKLIST

BPP implementations MUST ensure the following:

### Availability Window Management

- [ ] On every confirmed booking, remove the booked time range from `beckn:availabilityWindow` and re-publish
- [ ] On session completion or cancellation, merge the freed slot back into `beckn:availabilityWindow` and re-publish
- [ ] When all slots are booked, set `beckn:availabilityWindow` to `[]` — do NOT set `isActive` to `false`
- [ ] At the start of each operating day, reset `beckn:availabilityWindow` to full operating hours and re-publish
- [ ] For scheduled maintenance, remove the maintenance window from `beckn:availabilityWindow`

### Active Status Management

- [ ] On charger hardware fault or safety hazard, set `beckn:isActive` to `false` and re-publish **immediately**
- [ ] On successful repair and testing, set `beckn:isActive` to `true` and re-publish with correct availability windows
- [ ] For permanent decommission, set `beckn:isActive` to `false` and `beckn:availabilityWindow` to `[]`
- [ ] Never set `beckn:isActive` to `false` just because the charger is fully booked — use availability window for that

### General

- [ ] Always re-publish via `catalog_publish` after any state change
- [ ] Handle `on_catalog_publish` responses — check for `ACCEPTED` / `REJECTED` status per catalog
- [ ] If a catalog is `REJECTED`, fix the error indicated in the response and re-publish
- [ ] Manage visibility at the **item (connector/EVSE) level** — individual connectors can have independent `isActive` and `availabilityWindow` states

---

## 8. FIELD REFERENCE

| Field | Type | Required | Location | Description |
|---|---|---|---|---|
| `beckn:isActive` | Boolean | ✅ | `message.catalogs[].beckn:items[]` | Whether the connector is operationally active. `false` = never discoverable regardless of availability. |
| `beckn:availabilityWindow` | Array of `beckn:TimePeriod` | ❌ | `message.catalogs[].beckn:items[]` | Array of time ranges during which the connector is available for booking. Empty array = fully booked. |
| `beckn:availabilityWindow[].schema:startTime` | DateTime (ISO 8601) | ✅ | Inside each `TimePeriod` | Start of the available time slot. |
| `beckn:availabilityWindow[].schema:endTime` | DateTime (ISO 8601) | ✅ | Inside each `TimePeriod` | End of the available time slot. |

### State Matrix

| `isActive` | `availabilityWindow` | Discoverable? | Meaning |
|---|---|---|---|
| `true` | Has open slots | ✅ Yes | Normal operation, connector available |
| `true` | Empty `[]` | ❌ No | Fully booked, charger is healthy |
| `false` | Has open slots | ❌ No | Charger fault / maintenance — overridden |
| `false` | Empty `[]` | ❌ No | Decommissioned or inactive |

---

*Related schemas: `Example-schemas/21_publish/ev-charging-catalog-publish.json`, `Example-schemas/22_on_publish/ev-charging-catalog-on_publish.json`*
