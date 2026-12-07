# Backend Integration Contract (`INVISIBLE` Community Map)

This frontend works immediately in **Mock Mode** (`localStorage` + realistic Munich seed data) and switches automatically to your teammate's backend when `VITE_API_BASE_URL` is set (e.g., `VITE_API_BASE_URL=http://localhost:4000`).

See [`src/services/communityApi.ts`](./src/services/communityApi.ts) for the exact client integration layer.

---

## 1. Endpoints Required from Backend Teammate

### `GET /api/map/gaps`
Returns neighborhood zones with aggregated check-in demand.

**Critical Privacy Requirement ($k$-Anonymity):**
- Never store or return individual user coordinates.
- If `demandCount < 5` in a zone, the backend should either omit raw counts (`demandCount: 0` or masked flag) or return raw counts only when `>= 5`. The frontend (`computeZoneGap` in `src/utils/gapEngine.ts`) also enforces `k >= 5` client-side as defense in depth.

```json
[
  {
    "id": "zone-maxvorstadt",
    "name": "Maxvorstadt University Quarter",
    "district": "Central Campus",
    "description": "...",
    "center": [48.1495, 11.568],
    "polygon": [[48.155, 11.557], [48.155, 11.579], [48.144, 11.579], [48.144, 11.557]],
    "demandCount": 38,
    "demandByCategory": {
      "international_students": 21,
      "study_buddies": 11,
      "language_exchange": 6
    },
    "primaryDemographics": ["International Students", "First-Year Undergrads"]
  }
]
```

### `GET /api/activities`
Returns discoverable communities, events, and support hubs (plus optional AI Matching annotations from the AI teammate).

```json
[
  {
    "id": "act-india-germany-tea",
    "title": "India-to-Germany Newcomer Tea & Study Buddy Circle",
    "organizer": "Munich Student Welcome Collective",
    "type": "event",
    "category": "international_students",
    "zoneId": "zone-maxvorstadt",
    "locationLabel": "TUM Main Building Courtyard Room 104",
    "coordinates": [48.1497, 11.5678],
    "format": "in_person",
    "scheduleLabel": "Thu 17:30 CET",
    "isoDate": "2026-12-10T17:30:00Z",
    "languages": ["English", "Hindi", "German"],
    "accessibilityFlags": ["anonymous_friendly", "wheelchair_accessible", "sensory_friendly"],
    "description": "...",
    "welcomingScore": 4.9,
    "feedbackCount": 18,
    "aiRecommended": true,
    "aiMatchReason": "Matches your newcomer student needs and anonymous-first entry."
  }
]
```

### `POST /api/checkins/signal`
Increments the aggregated demand count for `(zoneId, category)`. Backend should rate-limit per session/IP so hot spots cannot be spoofed.
- Request: `{ "zoneId": "zone-maxvorstadt", "category": "study_buddies" }`
- Response: updated `ZoneRawData[]`.

### `POST /api/rsvps`
Toggles an anonymous RSVP using a generated pseudonym (no user PII required).
- Request: `{ "activityId": "act-india-germany-tea" }`
- Response: `{ "rsvps": AnonymousRsvp[], "added": AnonymousRsvp | null }`.

### `POST /api/activities`
Allows Organizations / NGOs to create a new program in response to an identified participation gap.
- Request: `CreateActivityPayload`
- Response: created `CommunityActivity`.

### `GET /api/reports` & `POST /api/reports` & `PATCH /api/reports/:id`
- `POST /api/reports`: submits safety/accessibility flag (`CreateReportPayload`).
- `PATCH /api/reports/:id`: updates moderation status (`{ "status": "open" | "under_review" | "resolved" }`).
- Rule: Listings with `>= 2` unresolved reports are auto-quarantined from public discovery.

### `GET /api/feedback` & `POST /api/feedback`
Records post-activity welcoming rating (`1–5`) and accessibility accuracy (`accurate | partially_accurate | needs_update`).
