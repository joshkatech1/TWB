# Update 001: TWB Red Carpet Workflow Alignment, Research Benchmarks & Full-Stack Sync Specification

**Project:** Connection Matters (`connection-fullstack-web-app` v0.5.0+)  
**Target Deployment:** TWB (The Waterbrook / TWB Church) Red Carpet & Welcome Ministry  
**Status:** Ready for Implementation  

---

## 1. Executive Summary & Strategic Alignment

This update aligns the **Connection Matters** MVP (`v0.5.0`) with TWB's end-to-end Sunday first-timer workflow—from initial recognition and lounge interaction with the pastor, through Red Carpet data capture, to the rotational multi-touch follow-up cycle (`Monday–Tuesday` for Wednesday midweek service and `Saturday–Sunday` for Sunday service).

### How Current MVP (`v0.5.0`) Addresses TWB's Process
1. **Eliminates Manual Card Transcription:** Replaces physical detachable first-timer cards and manual Google Sheet data entry with a single permanent QR code (`Scan.tsx`, `ContactForm.tsx`) that saves directly to Cloudflare D1 (`worker/index.ts`) in under 60 seconds.
2. **Replaces Fragile Spreadsheet Ticks with Structured Queues:** Replaces shared Google Sheets—where volunteer edits collide or context gets lost—with role-based queues (`Review.tsx`, `Admin.tsx`).
3. **Automates Instant Acknowledgement & Community Matching:** Delivers an immediate on-screen welcome message (`04-visitor-thanks.png`) and AI-assisted neighbourhood/interest-group recommendations (`worker/ai.ts`, `shared/connect.ts`) right after lounge registration.
4. **Offline-Resilient Lounge Capture:** Uses a Progressive Web App service worker (`public/sw.js`) so poor sanctuary or lounge connectivity never blocks visitor registration.

### Critical Operational Upgrades Introduced in Update 001
1. **Rotational Multi-Touch Follow-Up Engine (`Mon–Tue` & `Sat–Sun`):** Tracks the required minimum of **3 touchpoints** per cycle window, prevents simultaneous volunteer call collisions via 15-minute record locking, and passes structured conversation context from one rotational caller to the next.
2. **Red Carpet "Lounge Assist" Kiosk Mode:** Allows Red Carpet specialists in the lounge to rapidly capture guest details on their own tablet/phone after the pastor's prayer, record pastoral prayer context, and trigger an instant one-tap WhatsApp welcome link.
3. **Read-Only Leadership Google Sheet Mirror:** Syncs live database state to a read-only Google Sheet on a 2-hour cron schedule so church leadership retains spreadsheet visibility without volunteers performing double data entry.

---

## 2. Empirical Research Benchmarks on Follow-Up & Retention

*Note: While "MIT" is frequently referenced informally in church growth discussions, the foundational empirical studies governing first-timer response windows, follow-up drop-off, and small-group retention come from **Herb Miller (National Evangelistic Association / Lyle Schaller)**, **Faith Perceptions**, **Lifeway Research**, **Thom Rainer**, and **15-year longitudinal congregational studies (Krejcir / Asbury Seminary)**.*

| Research Dimension | Empirical Benchmark | Source & Operational Implication for TWB |
| :--- | :--- | :--- |
| **The 24–36 Hour Golden Window** | **85%** of first-time guests return when contacted within **24–36 hours**; return rate drops to **60%** between 24–72 hours, and plunges to **15%** after 7 days. | TWB's **Monday–Tuesday** rotational wave hits the peak retention window—provided Sunday lounge data is already digital on Sunday afternoon rather than waiting until Tuesday to be typed into a spreadsheet. |
| **Industry Follow-Up Failure Rate** | Across 1,321 tracked first-time visitors, **76%** of guests who explicitly left contact information received **zero follow-up** within 30 days. | Eliminating physical card handoffs and manual sheet uploads removes the #1 point of failure where visitor cards are misplaced or delayed. |
| **Second-Visit Conversion Rate** | Churches lose **~80%** of first-time guests on average, whereas churches with systematic 48-hour digital follow-up achieve **50%–70%** second-visit return rates. | Automated cycle routing ensures every Sunday visitor enters the Monday morning queue automatically. |
| **Initial Form Friction** | Research cited by the Lewis Center for Church Leadership shows **63%** of first-time visitors hesitate to share deep personal details on visit one. | Lounge registration must stay strictly under 60 seconds (Name, Phone/WhatsApp, Neighbourhood, Primary Interest), deferring extended profiling until after visit two. |
| **Small Group & Hospitality Predictors** | Longitudinal analysis of 1,103 churches shows **intentional hospitality systems** and **small group integration** are top-five statistical predictors of sustained annual growth (**18%–20%** annual growth vs. stagnation/decline). | Neighbourhood clustering (`Ikeja`, `Yaba`, `Surulere`, `Lekki`, `Agege`, `Ikorodu`, `Igando`) and interest-group matching anchor visitors socially before week four. |
| **Channel Open Rates** | SMS and WhatsApp messages achieve a **~98% open rate** compared to **~20%** for email. | One-tap WhatsApp and phone call actions must be the primary interface controls for Red Carpet volunteers. |

---

## 3. End-to-End Synchronized Workflow (TWB Blueprint)

```text
[1. Sunday Arrival & Lounge]
   Guest recognized -> Welcomed in Lounge -> Pastor prays with guest
         │
         ▼
[2. Red Carpet Capture (Zero Paper Glitch)]
   Option A: Guest scans permanent QR code on own phone (Self-QR Mode)
   Option B: Red Carpet specialist logs guest on tablet/phone (Lounge Assist Mode)
   -> Captures: Name, WhatsApp/Phone, Neighbourhood, Interest, Pastoral Prayer Note
   -> Instant DB write (Cloudflare D1) + Immediate personalized welcome & group matches
   -> One-tap WhatsApp welcome sent to guest with community discovery link
         │
         ▼
[3. Rotational Follow-Up Wave 1: Monday – Tuesday (Goal: 3 Touchpoints before Wednesday Midweek)]
   -> Volunteer A claims record (15-min lock) -> Calls/WhatsApps -> Logs Touchpoint #1 + Handoff Note
   -> Volunteer B opens record Tuesday -> Reads Volunteer A's note -> Logs Touchpoint #2 (Midweek Invite)
   -> Volunteer C confirms Wednesday attendance -> Logs Touchpoint #3 -> Stage advances
         │
         ▼
[4. Rotational Follow-Up Wave 2: Saturday – Sunday (Goal: Second Sunday Attendance)]
   -> Automated shift into Sat–Sun queue -> Pre-Sunday check-in & seat/welcome coordination
         │
         ▼
[5. Integration & Leadership Visibility]
   -> Guest joins neighbourhood/interest community -> Marked "Integrated"
   -> Automated 2-hour cron mirrors read-only status to Leadership Google Sheet
```

---

## 4. Database Schema Migration (`migrations/0005_rotational_followup_and_lounge.sql`)

Builds directly on `migrations/0001_demo_status.sql` through `migrations/0004_suggestions.sql` in `connection-fullstack-web-app`.

```sql
-- migrations/0005_rotational_followup_and_lounge.sql

-- 1. Extend visitors table with lounge capture context, integration lifecycle, and concurrency locks
ALTER TABLE visitors ADD COLUMN capture_mode TEXT DEFAULT 'self_qr' 
  CHECK (capture_mode IN ('self_qr', 'lounge_assisted'));
ALTER TABLE visitors ADD COLUMN captured_by_specialist TEXT;
ALTER TABLE visitors ADD COLUMN pastoral_prayer_notes TEXT;
ALTER TABLE visitors ADD COLUMN integration_stage TEXT DEFAULT 'welcomed' 
  CHECK (integration_stage IN (
    'welcomed',
    'mon_tue_active',
    'midweek_attended',
    'sat_sun_active',
    'second_visit_completed',
    'integrated'
  ));
ALTER TABLE visitors ADD COLUMN active_claim_by TEXT;
ALTER TABLE visitors ADD COLUMN active_claim_expires_at TEXT;

-- 2. Rotational multi-touch follow-up log (replaces manual Google Sheet ticks)
CREATE TABLE IF NOT EXISTS follow_up_touchpoints (
  id TEXT PRIMARY KEY,
  visitor_id TEXT NOT NULL,
  cycle_window TEXT NOT NULL CHECK (
    cycle_window IN ('mon_tue_pre_midweek', 'sat_sun_pre_sunday', 'extended_care')
  ),
  touchpoint_number INTEGER NOT NULL, -- 1, 2, 3+ within the active cycle window
  channel TEXT NOT NULL CHECK (
    channel IN ('whatsapp', 'phone_call', 'sms', 'in_person')
  ),
  outcome TEXT NOT NULL CHECK (
    outcome IN (
      'connected_warm',
      'connected_needs_prayer',
      'voicemail_no_answer',
      'whatsapp_sent',
      'confirmed_attending',
      'wrong_number'
    )
  ),
  volunteer_name TEXT NOT NULL,
  conversation_summary TEXT NOT NULL,
  next_volunteer_angle TEXT, -- Explicit handoff prompt for the next rotational volunteer
  created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ', 'now')),
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_touchpoints_visitor 
  ON follow_up_touchpoints(visitor_id, created_at DESC);

CREATE INDEX IF NOT EXISTS idx_visitors_stage 
  ON visitors(integration_stage, created_at DESC);
```

---

## 5. Shared Types & Backend API Specification (`shared/connect.ts` & `worker/index.ts`)

### 5.1 Shared Domain Types (`shared/connect.ts`)

```typescript
export type CaptureMode = 'self_qr' | 'lounge_assisted';

export type IntegrationStage =
  | 'welcomed'
  | 'mon_tue_active'
  | 'midweek_attended'
  | 'sat_sun_active'
  | 'second_visit_completed'
  | 'integrated';

export type CycleWindow =
  | 'mon_tue_pre_midweek'
  | 'sat_sun_pre_sunday'
  | 'extended_care';

export type TouchpointChannel = 'whatsapp' | 'phone_call' | 'sms' | 'in_person';

export type TouchpointOutcome =
  | 'connected_warm'
  | 'connected_needs_prayer'
  | 'voicemail_no_answer'
  | 'whatsapp_sent'
  | 'confirmed_attending'
  | 'wrong_number';

export interface FollowUpTouchpoint {
  id: string;
  visitor_id: string;
  cycle_window: CycleWindow;
  touchpoint_number: number;
  channel: TouchpointChannel;
  outcome: TouchpointOutcome;
  volunteer_name: string;
  conversation_summary: string;
  next_volunteer_angle?: string;
  created_at: string;
}
```

### 5.2 Worker API Endpoints (`worker/index.ts`)

| Method & Route | Purpose | Key Logic & State Synchronization |
| :--- | :--- | :--- |
| `POST /api/visitors/lounge-assist` | Red Carpet Specialist lounge capture | Inserts visitor with `capture_mode = 'lounge_assisted'`, `captured_by_specialist`, `pastoral_prayer_notes`, and sets `integration_stage = 'mon_tue_active'`. Returns `whatsappWelcomeUrl` pre-populated with personalized greeting and community discovery link. |
| `POST /api/visitors/:id/claim` | Prevent duplicate rotational calls | Checks if `active_claim_expires_at > now()`. If free or expired, locks record to `volunteerName` for 15 minutes (`active_claim_expires_at = now + 15m`). Returns `409 Conflict` with active caller's name if currently locked. |
| `POST /api/visitors/:id/touchpoints` | Log rotational touchpoint & handoff | Computes `touchpoint_number` for the current `cycle_window`, inserts row into `follow_up_touchpoints`, clears `active_claim_by`, and advances `integration_stage` automatically when `touchpoint_number >= 3` or `outcome === 'confirmed_attending'`. |
| `GET /api/visitors/queue?cycle=...` | Feed rotational dashboard tabs | Returns visitors ordered by fewest touchpoints first (`0/3` -> `1/3` -> `2/3`), bundled with their latest `conversation_summary` and `next_volunteer_angle`. |

---

## 6. Frontend UI & UX Specifications

### 6.1 Red Carpet Lounge Kiosk Toggle (`src/pages/Scan.tsx`)
* **Mode Switcher:** Preserves the clean guest QR flow by default, with a top-right **"Red Carpet Lounge Mode"** toggle for authenticated/PIN-verified specialists.
* **Sticky Specialist Identity:** Stores `specialistName` in `sessionStorage` so a specialist registering 15 guests in the lounge enters their name only once per service.
* **Fast-Capture Fields:** First Name, Last Name, Phone/WhatsApp, Neighbourhood selector, Interest Group, and **Pastor's Prayer / Context Note**.
* **Post-Submit Action Card:**
  * Primary CTA: **Send WhatsApp Welcome** (opens `wa.me` with pre-filled personalized message + link to explore TWB communities).
  * Secondary CTA: **+ Register Next Lounge Guest** (resets form state immediately for rapid throughput).

### 6.2 Rotational Follow-Up Workspace (`src/pages/Review.tsx` & `src/pages/Admin.tsx`)
* **Cycle Navigation Tabs:**
  * **Mon–Tue Wave (Wednesday Midweek Push):** Displays visitors needing up to 3 touchpoints before Wednesday service.
  * **Sat–Sun Wave (Sunday Return Push):** Displays visitors transitioning toward their second Sunday service.
* **Visual Touchpoint Counter (`0/3`, `1/3`, `2/3`, `3/3`):** Replaces manual Google Sheet checkmarks with color-coded progress badges.
* **Live Collision Indicator:** Displays `"Locked by [Volunteer Name] (12m left)"` if another team member is currently on the phone with that visitor.
* **Mandatory Handoff Context Banner:** Before a volunteer dials or messages a guest on Touchpoint #2 or #3, the card highlights:
  * *Last Contact:* `[Channel] by [Volunteer Name] — [Timestamp]`
  * *What Was Discussed:* `[conversation_summary]`
  * *Recommended Next Angle:* `[next_volunteer_angle]`

---

## 7. Read-Only Leadership Google Sheet Bridge (`wrangler.json` & `worker/crm.ts`)

To ensure zero friction during TWB's transition away from manual spreadsheets:
* Configure a 2-hour Cloudflare Cron Trigger in `wrangler.json` (`"crons": ["0 */2 * * *"]`).
* `worker/crm.ts` posts a normalized JSON payload (`Visitor Name`, `Phone`, `Neighbourhood`, `Captured By`, `Mon–Tue Touchpoints (x/3)`, `Sat–Sun Touchpoints (x/3)`, `Latest Handoff Note`, `Current Stage`) to a Google Apps Script Web App endpoint.
* Leadership views a live, formatted Google Sheet at any time while Red Carpet volunteers operate exclusively inside **Connection Matters**.

---

## 8. Implementation Checklist

- [ ] Apply `migrations/0005_rotational_followup_and_lounge.sql` to local and production D1 databases.
- [ ] Add shared rotational types to `shared/connect.ts`.
- [ ] Implement `/lounge-assist`, `/claim`, `/touchpoints`, and `/queue` handlers in `worker/index.ts`.
- [ ] Add **Red Carpet Lounge Mode** and post-submit WhatsApp trigger to `src/pages/Scan.tsx`.
- [ ] Update `src/pages/Review.tsx` with `Mon–Tue` / `Sat–Sun` cycle tabs, `x/3` touchpoint pills, claim locks, and handoff context cards.
- [ ] Add Vitest integration tests in `test/connect.test.ts` covering 15-minute claim collisions and 3-touchpoint stage transitions.