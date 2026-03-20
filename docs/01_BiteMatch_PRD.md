# BiteMatch Product Requirements Document

**Version:** 1.1  
**Date:** 2026-02-28

---

## 1. Executive Summary V2

BiteMatch is a multiplayer, swipe-based restaurant decision platform designed to solve a frequent, high-friction consumer problem: groups waste time deciding where to eat.

The product turns restaurant selection into a fast, collaborative, mobile-native experience. A host creates a session, shares a link, sets group filters, and participants swipe through restaurant options until the group reaches a match. The result is a decision flow that is faster than browsing maps, more engaging than polls, and better suited to real-time social coordination.

BiteMatch sits at the intersection of consumer social behavior, local discovery, and performance marketing. In the near term, it delivers utility through faster group decision-making. Over time, it creates monetizable surfaces across affiliate reservations, delivery referrals, sponsored placements, and personalized recommendation layers.

### Investment Thesis

- Group dining is frequent, social, and underserved by existing decision tools.
- The core interaction is instantly familiar because swipe behavior is already mainstream.
- Distribution is naturally built into the product through shareable session links.
- Restaurant discovery and booking create multiple monetization paths without requiring a transaction-heavy MVP.

---

## 2. Product Vision

BiteMatch aims to become the default decision layer for group dining.

The long-term vision is not just helping users pick a restaurant once, but building a recurring social utility for shared local decision-making. Restaurants are the initial wedge because the problem is common, emotionally lightweight, mobile-first, and reinforced by repeat usage.

### Vision Statement

Make deciding where to eat as fast, social, and intuitive as swiping.

---

## 3. Market Problem

Choosing a restaurant as a group is a common but inefficient consumer workflow.

Current behavior is fragmented across group chats, maps, review platforms, and verbal back-and-forth. That process creates unnecessary friction:

- Too many options lead to decision fatigue.
- Discovery platforms are optimized for browsing, not consensus.
- One person often absorbs the burden of making the final decision.
- Review and menu scanning increase analysis paralysis.
- Existing polling tools lack context, speed, and restaurant-native workflows.

This problem is large because it is repeatable, socially shared, and tied to a high-frequency consumer occasion. Users do not need a better restaurant database; they need a better decision mechanism.

---

## 4. Why Now

Several market conditions make BiteMatch timely:

- Swipe interactions are universally understood across consumer apps.
- Group planning increasingly happens on mobile in real time.
- Restaurant APIs now make rich local discovery and downstream actions feasible.
- Consumers are accustomed to link-based, no-login participation.
- Local commerce platforms continue to expand affiliate and sponsored distribution models.

Together, these conditions make it possible to launch a lightweight product with strong engagement mechanics and credible monetization expansion.

---

## 5. Target Users

### Primary Segments

- Couples
  - Repetitive "what should we eat?" decisions
  - High frequency, low coordination overhead
- Friend groups of 3 to 8 people
  - Weekend hangouts
  - Birthdays
  - Hosting visitors
- Coworkers
  - Lunch decisions
  - Team outings
  - Happy hour coordination

### User Traits

- Mobile-first
- Comfortable with swipe-based UX
- Time-sensitive
- Socially coordinated in real time
- More interested in momentum than exhaustive research

### Representative Personas

These personas are directional planning tools rather than rigid demographic buckets. They are designed to reflect current consumer behavior among younger diners and socially coordinated groups.

**Research basis:**

- [Pew Research Center: How we plan to report on generations moving forward](https://www.pewresearch.org/short-reads/2023/05/22/how-pew-research-center-will-report-on-generations-moving-forward/)
- [OpenTable: 2025 Dining Predictions](https://www.opentable.com/blog/press/page/opentable-serves-up-2025-dining-predictions/)
- [Deloitte US: Q3 2025 Emerging Retail and Consumer Trends](https://www.deloitte.com/us/en/Industries/consumer/articles/q3-2025-retail-consumer-trends.html)
- [Deloitte Insights: 2025 Digital Media Trends](https://www2.deloitte.com/us/en/insights/industry/technology/digital-media-trends-consumption-habits-survey/2025.html)

#### Persona 1: Maya and Jordan, the Millennial Couple

- Age range: 31 to 38
- Life stage: Dual-income couple balancing work, convenience, and planned social time
- Context: They regularly decide between takeout, dining out, or a casual date night after work
- Current behavior: They bounce between Google Maps, Instagram, and text messages, then default to familiar places when the decision takes too long
- Goals:
  - Decide quickly without one partner carrying the whole decision
  - Find a place that fits budget, distance, and dietary preferences
  - Keep the experience light and fun instead of turning it into a negotiation
- Pain points:
  - Too many choices lead to decision fatigue
  - One person usually ends up doing the research
  - They want novelty, but not at the cost of convenience
- Why BiteMatch fits:
  - Shared swiping makes the decision feel collaborative
  - Filters reduce the choice set before debate begins
  - A fast match flow fits weeknight and date-night behavior

#### Persona 2: Alex, the Gen Z Social Organizer

- Age range: 22 to 27
- Life stage: Early-career or post-college, highly social, digitally native, often coordinating spontaneous plans
- Context: Alex is usually the friend who starts the group chat and proposes places for dinner, drinks, or weekend hangouts
- Current behavior: Restaurant discovery starts on TikTok, Instagram, and peer recommendations, but decision-making still breaks down in the group chat
- Goals:
  - Find a place that feels fun, shareable, and group-approved
  - Move from inspiration to decision without losing momentum
  - Give everyone a voice without managing a messy chat thread
- Pain points:
  - Too many opinions stall the group
  - Social discovery is strong, but consensus is weak
  - Price sensitivity and convenience still matter even when the place has strong "vibe"
- Why BiteMatch fits:
  - Visual, mobile-first swiping matches how Alex already discovers places
  - Link-based join removes signup friction for the whole group
  - Consensus-based matching turns social planning into a faster, more participatory experience

#### Persona 3: Priya, the Young Professional Coordinator

- Age range: 27 to 34
- Life stage: Urban or near-urban professional working a hybrid schedule and regularly organizing lunch, coffee, or happy hour plans
- Context: Priya often coordinates outings for coworkers or friends with limited time and mixed preferences
- Current behavior: She checks proximity, availability, and price first, then ends up forcing a decision because the group does not converge quickly enough
- Goals:
  - Make a decision within a narrow time window
  - Account for location, dietary needs, and budget without opening multiple apps
  - Keep planning efficient and low-friction during the workweek
- Pain points:
  - Mid-week plans need speed more than deep research
  - Group size increases coordination overhead
  - Organizers take on too much invisible work
- Why BiteMatch fits:
  - Host controls and group filters create structure early
  - Real-time matching works well for lunch and happy-hour coordination
  - The product reduces planning labor for the person organizing everyone else

### Beachhead User

The strongest early segment is couples and small friend groups because coordination is frequent, participation is lightweight, and a successful match creates immediate product value.

---

## 6. Product Value Proposition

BiteMatch delivers value on three levels:

### Consumer Value

- Cuts decision time from 20 to 30 minutes to under 3 minutes
- Makes group coordination more fun and less frustrating
- Removes the social burden of one person choosing for everyone

### Behavioral Value

- Uses a familiar interaction model with almost no onboarding
- Encourages participation from every member of a group
- Creates lightweight positive feedback through shared matching

### Business Value

- Generates organic invites through every session
- Creates high-intent local commerce actions
- Establishes reusable surfaces for recommendations, sponsorships, and affiliate monetization

---

## 7. Product Goals

### Primary Goals

- Enable fast restaurant decisions for groups
- Deliver a collaborative, swipe-native experience
- Keep session creation and joining nearly frictionless
- Support real-time synchronization across participants

### Secondary Goals

- Encourage repeat usage for recurring dining occasions
- Improve restaurant discovery beyond default map browsing
- Create viral distribution through shared session links
- Build a monetizable home feed and post-match funnel

---

## 8. Scope

### MVP Scope

- Anonymous session creation
- Link-based multiplayer joining
- Host-controlled restaurant filters
- Real-time restaurant swiping
- Match reveal based on consensus
- Outbound links for directions, reservations, and delivery
- Mobile-first web application

### Out of Scope for MVP

- Native mobile apps
- Required accounts
- Persistent friend graphs
- Advanced personalization
- Paid subscriptions
- Deep restaurant CRM or merchant tooling

---

## 9. Core Product Experience

### 9.1 Session Creation

- A user opens the app and selects `Start a Session`.
- The system creates a shareable session link or code.
- The host invites others to join immediately.
- No account is required for MVP participation.

### 9.2 Restaurant Discovery Layer

**Primary source:** Google Places API

The restaurant dataset should include:

- Name
- Photos
- Rating
- Price range
- Distance
- Cuisine type
- Open or closed status
- Address and coordinates

### 9.3 Group Filters

Before swiping begins, the host can set filters for the full session:

- Distance radius
- Price range
- Cuisine types
- Dietary preferences
- Minimum rating
- Open now
- Dine-in, delivery, or takeout

### 9.4 Swipe Deck

Each restaurant card should include:

- Image
- Name
- Rating
- Price range
- Cuisine tags
- Distance
- Short context or description

### 9.5 Match Outcome

Once the group reaches a match, the app should display:

- Restaurant details
- Map preview
- Directions link
- Reservation action, if available
- Delivery action, if available

### 9.6 Home Feed

The home screen should support:

- Starting a session
- Joining a session
- Viewing saved considerations
- Viewing past matches

Strategically, this feed becomes an important long-term monetization surface for revisit prompts, featured placements, and personalized discovery.

---

## 10. User Flows

### Flow A: Couples

1. Host creates a session.
2. Host sets filters.
3. Host shares the session link.
4. Second participant joins.
5. Both users swipe on restaurant options.
6. A match is triggered when both users like the same restaurant.
7. Users proceed to directions, reservation, or delivery.

### Flow B: Groups

1. Host creates a session.
2. Host sets filters.
3. Host shares the session link.
4. Group members join.
5. Participants swipe through the shared deck.
6. A match is triggered when the consensus threshold is reached.
7. Users proceed to directions, reservation, or delivery.

---

## 11. Swipe and Matching Logic

### Swipe Actions

| Action | Meaning | Advances Deck | Counts Toward Match |
| --- | --- | --- | --- |
| Right | Interested | Yes | Yes |
| Left | Pass | Yes | Yes |
| Up | Consideration | No | No |

### Considerations

The `Consideration` action is a personal save mechanism for fallback discussion.

- It does not count toward matching.
- It does not remove the card from the deck.
- It can later power saved lists, revisit prompts, or recommendation features.

### Matching Rules

**Couples**

- A match occurs when both participants swipe right on the same restaurant.

**Groups of 3 to 8**

- The host or system applies a configurable consensus threshold:
  - 50%+
  - 70%+
  - Unanimous

When the threshold is met, the match reveal screen is triggered.

---

## 12. Session Controls

Only the host can set or modify session filters.

### Supported Filter Controls

- Distance radius
- Cuisine
- Price range
- Dietary preferences
- Minimum rating
- Open now
- Dine-in, delivery, or takeout

### Mid-Session Filter Changes

If filters change after swiping has started:

- The restaurant deck resets.
- Participants are notified.
- Previous swipes are excluded from matching for the refreshed deck.

This rule preserves fairness and avoids mismatched state across users.

---

## 13. Authentication and Identity Strategy

Accounts are optional in MVP.

### Anonymous Participation

- Users can join and participate without login.
- Device-based identity supports lightweight persistence.
- The experience prioritizes speed and low friction.

### Account Layer

Google sign-in through Supabase may be added later to enable:

- Cross-device persistence
- Synced considerations
- Synced match history
- Device-to-account migration

This approach allows BiteMatch to optimize initial conversion while preserving a path to stronger retention features.

---

## 14. Non-Functional Requirements

- Mobile-first responsive web experience
- Sub-3-second load target
- Real-time session synchronization
- Secure session IDs
- Graceful handling of third-party API limits
- Scalable architecture for concurrent multiplayer sessions

---

## 15. Technical Architecture

### Frontend

- React
- Realtime session state via WebSockets or equivalent realtime infrastructure

### Backend

- Node.js
- Session management services
- Matching logic
- Google Places integration

### Infrastructure

- Supabase for Postgres, Realtime, Edge Functions, and Auth
- Vercel for deployment and hosting

### Control Principle

All write operations should pass through controlled backend or Edge Function entry points.

---

## 16. Data Model

### Sessions

- `id` (uuid, primary key)
- `code` (text, unique)
- `created_at`
- `host_member_id`
- `location_lat`
- `location_lng`
- `filters` (jsonb)
- `consensus_threshold`
- `status`

### Session Members

- `id` (uuid, primary key)
- `session_id`
- `member_id`
- `joined_at`
- `is_active`

**Constraint:** unique on (`session_id`, `member_id`)

### Restaurants

- `place_id` (text, primary key)
- `name`
- `rating`
- `price_level`
- `cuisine_types`
- `address`
- `lat`
- `lng`
- `photo_url`
- `raw_payload`
- `updated_at`

### Session Restaurants

- `session_id`
- `place_id`
- `rank`

**Constraint:** composite primary key on (`session_id`, `place_id`)

### Swipes

- `id`
- `session_id`
- `member_id`
- `place_id`
- `direction` (`like` | `pass`)
- `created_at`

**Constraint:** unique on (`session_id`, `member_id`, `place_id`)

### Matches

- `id`
- `session_id`
- `place_id`
- `matched_at`

**Constraint:** unique on `session_id`

### Device Users

- `device_user_id` (primary key)
- `created_at`
- `last_seen_at`

### Considerations

- `id`
- `place_id`
- `created_at`
- `device_user_id` (nullable)
- `user_id` (nullable)
- `session_id` (nullable)

**Constraint:** exactly one of `device_user_id` or `user_id` must be non-null

### User Past Matches

- `id`
- `session_id`
- `place_id`
- `matched_at`
- `device_user_id` (nullable)
- `user_id` (nullable)

**Constraint:** exactly one of `device_user_id` or `user_id` must be non-null

---

## 17. Identity Migration Flow

When an anonymous user logs in for the first time:

1. Retrieve the existing `device_user_id`.
2. Update `considerations` records to set `user_id`.
3. Update `user_past_matches` records to set `user_id`.
4. Optionally clear `device_user_id` from migrated records.

---

## 18. Success Metrics

### Core KPI

- Time to Match under 3 minutes

### Product Metrics

- Session completion rate
- Matches per session
- Repeat session creation
- Share-link usage rate
- Percentage of sessions that result in reservation or delivery clicks

### Growth Metrics

- Invite-to-join conversion
- Account conversion rate
- Revisit rate from past matches

### Strategic Signal

Over time, the strongest signal of product-market fit will be whether BiteMatch becomes a repeated default behavior for social dining decisions, not just a one-time novelty utility.

---

## 19. Monetization Strategy

BiteMatch does not need aggressive monetization in MVP, but it should be architected from day one around high-intent local commerce actions.

### Phase 1: Performance Revenue

- Reservation affiliate revenue
- Delivery affiliate revenue

### Phase 2: Sponsored Discovery

- Sponsored placements in the home feed
- Featured restaurant inventory
- Premium visibility opportunities for partners

### Phase 3: Personalization and Yield Expansion

- Personalized restaurant recommendations
- Group revisit promotions
- AI-driven taste profiling
- Premium filters or convenience features

This monetization path is attractive because it layers on top of user intent rather than requiring behavior change.

---

## 20. Risks and Assumptions

### Key Risks

- Google Places API costs may compress margins as usage scales.
- Larger groups may stall if consensus thresholds are too strict.
- Swipe fatigue may emerge if restaurant decks are too long or repetitive.
- Reservation and delivery integrations may be incomplete across markets.
- The product could be perceived as novelty if retention loops are weak.

### Core Assumptions

- Users will adopt anonymous participation more readily than account-first onboarding.
- Swiping reduces cognitive load relative to traditional browsing interfaces.
- Users will naturally distribute the product through session invites.
- High-intent post-match actions can support meaningful monetization.

---

## 21. Competitive Landscape

### Indirect Competitors

- Google Maps
- Yelp
- OpenTable
- Polling and group chat workflows

### Competitive Gap

Most incumbent products help users discover restaurants individually. They do not solve real-time group consensus in a lightweight, multiplayer format.

### Positioning

**BiteMatch is the fastest way for groups to decide where to eat.**

---

## 22. Roadmap

### Near-Term

- Saved preferences
- Past-match revisit prompts
- Improved home feed
- Expanded outbound commerce integrations

### Mid-Term

- Shared group history
- Persistent friend groups
- Apple login
- Smart revisit suggestions
- "Surprise Me" mode

### Long-Term

- Calendar-based planning
- Native iOS app
- Corporate team version
- AI personalization based on historical dining behavior

---

## 23. Strategic Summary

BiteMatch starts with a simple wedge: helping groups make one dining decision faster. If executed well, that wedge can expand into a broader local decision platform with repeat consumer use, built-in social distribution, and commerce-driven monetization.

The MVP should therefore optimize for three things above all else:

- Fast time to value
- Low-friction multiplayer participation
- Clear downstream monetization optionality
