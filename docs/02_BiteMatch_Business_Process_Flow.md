# BiteMatch Business Process Flow Document

**Version:** 1.0  
**Date:** 2026-03-10  
**Related:** [01_BiteMatch_PRD.md](./01_BiteMatch_PRD.md)

---

## 1. Overview

This document describes the core business flows of BiteMatch and the data schemas that support them. Flows are organized by actor (Host, Participant, System) and by scenario (Session Lifecycle, Swiping & Matching, Post-Match).

---

## 2. Business Flow Summary

| Flow ID | Name | Trigger | Outcome |
|--------|------|---------|---------|
| BF-01 | Create Session | User taps "Start a Session" | Session created; shareable link/code generated |
| BF-02 | Join Session | User opens shared link or enters code | User added as session member; deck available |
| BF-03 | Configure Filters | Host sets filters before/during session | Restaurant deck filtered; deck may reset if mid-session |
| BF-04 | Swipe Deck | Participant swipes on restaurant cards | Swipe recorded; deck advances (right/left) or card saved (up) |
| BF-05 | Match Reveal | Consensus threshold met on a restaurant | Match recorded; reveal screen shown; outbound actions available |
| BF-06 | Post-Match Actions | User taps directions / reservation / delivery | External navigation or booking |
| BF-07 | Identity Migration | Anonymous user signs in (future) | Considerations and past matches linked to account |

---

## 3. Detailed Business Flows

### 3.1 BF-01: Create Session

**Actor:** Host (any user)  
**Precondition:** User is on home screen or app entry.  
**Postcondition:** Session exists; host is first member; shareable link/code is available.

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | Host | Opens app, selects "Start a Session" | — |
| 2 | System | Creates session (uuid, code, defaults) | Session record created; host_member_id set |
| 3 | System | Creates session member for host | Session member record; is_active = true |
| 4 | System | Returns shareable link and optional short code | Host can share link/code |

**Business rule:** No account required for MVP. Session identity is device/session-based.

---

### 3.2 BF-02: Join Session

**Actor:** Participant (invitee)  
**Precondition:** Participant has session link or code.  
**Postcondition:** Participant is a session member; sees same deck and filters as group.

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | Participant | Opens shared link or enters code | — |
| 2 | System | Resolves session by code | Session loaded; filters and status returned |
| 3 | System | Creates or resolves device user | device_user_id for anonymous user |
| 4 | System | Creates session member (unique session_id + member_id) | Session member record; is_active = true |
| 5 | System | Syncs session state (deck, swipes, match status) | Participant sees current deck and any existing match |

**Business rule:** Unique constraint on (session_id, member_id) so the same device/user cannot join twice as different members.

---

### 3.3 BF-03: Configure Filters (Host Only)

**Actor:** Host  
**Precondition:** Host is in an active session.  
**Postcondition:** Filters saved; deck may be refreshed; participants notified if mid-session.

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | Host | Opens filter controls | Current filters (and location) displayed |
| 2 | Host | Sets distance, price, cuisine, dietary, rating, open now, dine-in/delivery/takeout | — |
| 3 | System | Persists filters on session | Session.filters (jsonb) updated |
| 4 | System | If swiping has already started | Deck reset; participants notified; previous swipes excluded from matching for new deck |

**Business rule:** Only the host can set or change session filters. Mid-session filter change forces a deck reset for fairness.

---

### 3.4 BF-04: Swipe Deck

**Actor:** Any session participant (including host)  
**Precondition:** Session has a restaurant deck; no match yet.  
**Postcondition:** Swipe stored; deck advances for right/left; consideration saved for up (optional).

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | Participant | Views restaurant card (image, name, rating, price, cuisine, distance) | — |
| 2 | Participant | Swipes right (like), left (pass), or up (consideration) | — |
| 3 | System | Records swipe: (session_id, member_id, place_id, direction) | Swipes table; unique (session_id, member_id, place_id) |
| 4 | System | If direction = consideration | Optional: Considerations table (device_user_id or user_id, place_id, session_id nullable) |
| 5 | System | Advances deck for participant (right/left only) | Next card shown |
| 6 | System | Evaluates matching rules for this session | If threshold met → trigger BF-05 |

**Swipe semantics:**

| Direction | Meaning | Advances deck | Counts toward match |
|-----------|--------|----------------|---------------------|
| Right | Like | Yes | Yes |
| Left | Pass | Yes | Yes |
| Up | Consideration (save for later) | No | No |

**Business rules:**  
- One swipe per (session, member, place).  
- Matching: Couples = both like same place; Groups = configurable threshold (e.g. 50%+, 70%+, unanimous).

---

### 3.5 BF-05: Match Reveal

**Actor:** System (triggered when consensus reached); then all participants.  
**Precondition:** Consensus threshold met for a restaurant in the session.  
**Postcondition:** Match record created; reveal screen shown; outbound actions available.

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | System | Detects consensus (e.g. all liked, or ≥ threshold) on a place_id | — |
| 2 | System | Inserts match (session_id, place_id, matched_at) | Matches table; unique per session_id |
| 3 | System | Optionally writes user_past_matches for each participant (device_user_id or user_id) | For history / home feed |
| 4 | System | Pushes real-time update to all session members | Reveal screen with restaurant details |
| 5 | Participants | View match: details, map preview, directions, reservation, delivery | — |

**Business rule:** One match per session (first consensus wins). Session status can move to "matched".

---

### 3.6 BF-06: Post-Match Actions

**Actor:** Participant  
**Precondition:** Match revealed.  
**Postcondition:** User directed to maps, reservation, or delivery (outbound).

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | Participant | Taps "Directions" | Open maps with restaurant address/coordinates |
| 2 | Participant | Taps "Reservation" (if available) | Open reservation affiliate or deep link |
| 3 | Participant | Taps "Delivery" (if available) | Open delivery affiliate or deep link |

**Business rule:** All actions are outbound links; no server-side booking in MVP.

---

### 3.7 BF-07: Identity Migration (Future)

**Actor:** User (anonymous → signed-in)  
**Precondition:** User has device_user_id and optional considerations / user_past_matches.  
**Postcondition:** Considerations and past matches linked to user_id; device_user_id can be cleared.

| Step | Actor | Action | System Response |
|------|--------|--------|------------------|
| 1 | User | Signs in (e.g. Google via Supabase) | user_id created or resolved |
| 2 | System | Finds records by device_user_id (considerations, user_past_matches) | — |
| 3 | System | Updates those records: set user_id, clear device_user_id | Data now tied to account |
| 4 | System | Optionally merges device history into account profile | Cross-device persistence |

---

## 4. Data Schemas

The following schemas align with the PRD Data Model (Section 16) and support the flows above. They are suitable for implementation in Postgres (e.g. Supabase) with jsonb where noted.

### 4.1 Session

Represents a single swipe session (one group, one decision).

```json
{
  "id": "uuid",
  "code": "string (unique, short code for sharing)",
  "created_at": "timestamp with time zone",
  "host_member_id": "uuid (FK to session_members or derived)",
  "location_lat": "number (nullable)",
  "location_lng": "number (nullable)",
  "filters": {
    "distance_radius_km": "number",
    "price_range": ["string (e.g. $, $$, $$$)"],
    "cuisine_types": ["string"],
    "dietary_preferences": ["string"],
    "min_rating": "number",
    "open_now": "boolean",
    "service_type": "string (dine_in | delivery | takeout)"
  },
  "consensus_threshold": "string (e.g. '50', '70', '100' for %)",
  "status": "string (active | matched | abandoned)"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | uuid | Yes | PK |
| code | text | Yes | Unique, shareable |
| created_at | timestamptz | Yes | |
| host_member_id | uuid | Yes | References session member who is host |
| location_lat | double | No | Center for distance filter |
| location_lng | double | No | |
| filters | jsonb | No | See filter shape above |
| consensus_threshold | text | No | e.g. "50", "70", "100" |
| status | text | Yes | active, matched, abandoned |

---

### 4.2 Session Member

Links a member (device or user) to a session.

```json
{
  "id": "uuid",
  "session_id": "uuid",
  "member_id": "uuid (device_user_id or user_id)",
  "joined_at": "timestamp with time zone",
  "is_active": "boolean"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | uuid | Yes | PK |
| session_id | uuid | Yes | FK sessions |
| member_id | uuid | Yes | FK device_users or auth.users |
| joined_at | timestamptz | Yes | |
| is_active | boolean | Yes | Default true |

**Constraint:** UNIQUE (session_id, member_id).

---

### 4.3 Restaurant

Restaurant from discovery (e.g. Google Places). Keyed by place_id.

```json
{
  "place_id": "string",
  "name": "string",
  "rating": "number (nullable)",
  "price_level": "number or string (1-4 or $-$$$$)",
  "cuisine_types": ["string"],
  "address": "string",
  "lat": "number",
  "lng": "number",
  "photo_url": "string (nullable)",
  "open_now": "boolean (nullable)",
  "raw_payload": "object (nullable, API response cache)",
  "updated_at": "timestamp with time zone"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| place_id | text | Yes | PK (e.g. Google place_id) |
| name | text | Yes | |
| rating | double | No | |
| price_level | text/int | No | |
| cuisine_types | text[] or jsonb | No | |
| address | text | No | |
| lat | double | No | |
| lng | double | No | |
| photo_url | text | No | |
| open_now | boolean | No | |
| raw_payload | jsonb | No | |
| updated_at | timestamptz | Yes | |

---

### 4.4 Session Restaurant

Deck for a session: which restaurants are in the deck and in what order.

```json
{
  "session_id": "uuid",
  "place_id": "string",
  "rank": "integer (order in deck)"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| session_id | uuid | Yes | FK sessions |
| place_id | text | Yes | FK restaurants |
| rank | int | Yes | Order in deck |

**Constraint:** Composite PK (session_id, place_id).

---

### 4.5 Swipe

A single participant’s swipe on a restaurant in a session.

```json
{
  "id": "uuid",
  "session_id": "uuid",
  "member_id": "uuid",
  "place_id": "string",
  "direction": "string (like | pass)",
  "created_at": "timestamp with time zone"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | uuid | Yes | PK |
| session_id | uuid | Yes | FK sessions |
| member_id | uuid | Yes | FK session member |
| place_id | text | Yes | FK restaurants |
| direction | text | Yes | like \| pass |
| created_at | timestamptz | Yes | |

**Constraint:** UNIQUE (session_id, member_id, place_id). (Consideration is separate — see Considerations.)

---

### 4.6 Match

The chosen restaurant for a session (one per session).

```json
{
  "id": "uuid",
  "session_id": "uuid",
  "place_id": "string",
  "matched_at": "timestamp with time zone"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | uuid | Yes | PK |
| session_id | uuid | Yes | FK sessions, UNIQUE |
| place_id | text | Yes | FK restaurants |
| matched_at | timestamptz | Yes | |

**Constraint:** UNIQUE (session_id).

---

### 4.7 Device User

Anonymous participant identity (MVP).

```json
{
  "device_user_id": "uuid",
  "created_at": "timestamp with time zone",
  "last_seen_at": "timestamp with time zone"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| device_user_id | uuid | Yes | PK |
| created_at | timestamptz | Yes | |
| last_seen_at | timestamptz | Yes | |

---

### 4.8 Consideration

Saved “maybe” restaurant (swipe up). Tied to device or user.

```json
{
  "id": "uuid",
  "place_id": "string",
  "created_at": "timestamp with time zone",
  "device_user_id": "uuid (nullable)",
  "user_id": "uuid (nullable)",
  "session_id": "uuid (nullable)"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | uuid | Yes | PK |
| place_id | text | Yes | FK restaurants |
| created_at | timestamptz | Yes | |
| device_user_id | uuid | No | Exactly one of device_user_id or user_id |
| user_id | uuid | No | |
| session_id | uuid | No | Optional session context |

**Constraint:** Exactly one of device_user_id or user_id must be non-null.

---

### 4.9 User Past Match

History of matches per user/device for home feed and revisit.

```json
{
  "id": "uuid",
  "session_id": "uuid",
  "place_id": "string",
  "matched_at": "timestamp with time zone",
  "device_user_id": "uuid (nullable)",
  "user_id": "uuid (nullable)"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | uuid | Yes | PK |
| session_id | uuid | Yes | FK sessions |
| place_id | text | Yes | FK restaurants |
| matched_at | timestamptz | Yes | |
| device_user_id | uuid | No | Exactly one of device_user_id or user_id |
| user_id | uuid | No | |

**Constraint:** Exactly one of device_user_id or user_id must be non-null.

---

## 5. Entity Relationship Overview

```
Session 1───* SessionMember
Session 1───* SessionRestaurant *───1 Restaurant
Session 1───* Swipe *───1 Restaurant
Session 1───0..1 Match *───1 Restaurant

DeviceUser 1───* SessionMember (via member_id)
DeviceUser 1───* Consideration
DeviceUser 1───* UserPastMatch

(User 1───* SessionMember, Consideration, UserPastMatch when auth is added)
```

---

## 6. Glossary

| Term | Definition |
|------|------------|
| Session | A single group decision round; has a shareable link/code, host, filters, and deck. |
| Deck | Ordered set of restaurants (SessionRestaurant) for a session. |
| Consensus threshold | Minimum fraction of participants who must like a restaurant to trigger a match (e.g. 50%, 70%, 100%). |
| Consideration | A “maybe” save (swipe up); does not advance deck or count toward match. |
| Match | The restaurant selected when consensus is reached; one per session. |
| Host | The session creator; only role that can set or change filters. |

---

*This business process flow document should be read alongside the [BiteMatch PRD](./01_BiteMatch_PRD.md) for product context and technical architecture.*
