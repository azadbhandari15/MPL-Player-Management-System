# MPL v2: Architecture and Tech Stack


### Artifact Link: https://claude.ai/artifact/GfYWHS4xsRKAxWZ2sN8J8U
## Architecture

Keep one Spring Boot application, split into modules. Microservices would add cost with no benefit at this size.

Each tournament is configured on its own: it has a **type** and its own **registration forms**.

| Type | Registration | Auction, purse, trade, release | Squads come from | Fixtures and points |
|---|---|---|---|---|
| `AUCTION` | Players and teams separately | Yes | Auction | Yes |
| `TEAM_ONLY` | Teams, with their player list | No | Team's registered roster | Yes |

| Module | Owns |
|---|---|
| identity | Users, roles, login |
| tournament | Settings, type, status |
| forms | Form definitions and validation |
| registration | Submissions, approval, fees |
| auction | Lots, bids, live stream (`AUCTION` only) |
| squad | Rosters and limits; trades and releases for `AUCTION` |
| match | Fixtures, toss, scores, results |
| standings | Points and net run rate |

```mermaid
flowchart LR
  P[Public site] -->|REST + SSE| API
  A[Admin portal] -->|REST| API
  O[Team owner area] -->|REST + SSE| API
  subgraph API[Spring Boot modular monolith]
    I[identity] --- T[tournament] --- R[registration]
    F[forms] --- AU[auction] --- S[squad] --- M[match] --- PT[standings]
  end
  API --> DB[(PostgreSQL)]
  API --> ST[(Object storage: photos)]
  API -.optional.-> PAY[Payment gateway]
```

## Tech stack

| Layer | Choice | Note |
|---|---|---|
| Language | Java 25 LTS | Currently 17 |
| Backend | Spring Boot 4.2.x, Spring Modulith | Currently 4.1.1 |
| Security | Spring Security, short-lived JWT + refresh cookie | Replaces the in-memory token store |
| Data | PostgreSQL (Supabase), Spring Data JPA, Liquibase | Already in use |
| Real time | Server-Sent Events | Already in use; bids go up by POST |
| Dynamic forms | PostgreSQL `JSONB` + React Hook Form + Zod | Form fields stored as data, no code change per tournament |
| API docs | springdoc-openapi | Generate the TypeScript client from it |
| Frontend | React 19, Vite 8, Tailwind 4, React Router 7 | Already in use |
| Frontend additions | TypeScript, TanStack Query, React Hook Form, Zod, shadcn/ui | Adopt page by page |
| Photos | Supabase Storage | Replaces Google Drive thumbnails and the proxy |
| Testing | JUnit, Testcontainers, Vitest, Playwright | Auction rules need tests first |
| Delivery | Docker, GitHub Actions, current Render setup | Add build and test on each pull request |
| Payments (optional) | Razorpay | For registration fees |
| Scale (only if needed) | Redis pub/sub | Needed only with more than one backend instance |

## Live auction

Applies to `AUCTION` tournaments only. Each auction has its own state and live stream, so several tournaments can run auctions at the same time.

```mermaid
flowchart LR
  O -->|Bid by POST| S
  A[Admin auction console] -->|Draw, bid, sold, unsold, undo| S[Auction module]
  S -->|Lock lot and check rules| DB[(PostgreSQL)]
  S -->|SSE stream per auction| P[Public live page]
  S -->|SSE stream per auction| O[Team owner area]
```

| Part | Design |
|---|---|
| Source of truth | The server and database, not the admin's browser |
| Bidding | Team owners tap Bid on their own device; the admin can also bid for a team. Both use POST, and the server validates and saves each bid |
| Rules checked | Squad not full, and purse covers the next bid |
| Updates | `LOT_OPENED`, `BID_PLACED`, `PLAYER_SOLD`, `PLAYER_UNSOLD` over SSE |
| Recovery | A refresh or restart reloads the current lot from the database |
| Scaling | Add Redis pub/sub only if you run more than one backend instance |

### Team owner bidding

No WebSocket is used. The owner's Bid button sends a POST, and updates come back over SSE.

```mermaid
sequenceDiagram
  participant O as Team owner
  participant S as Server
  participant V as All viewers
  O->>S: POST bid (lot, expected current bid)
  S->>S: Check login, team, lot open, squad, purse
  alt Allowed
    S-->>O: Accepted
    S-->>V: BID_PLACED (SSE)
  else Blocked or bid already changed
    S-->>O: Rejected with reason
  end
```

The owner cannot bid when:

1. **Squad is full:** the team has reached the tournament's player limit.
2. **Purse is too low:** the remaining purse is less than the next bid (current bid + increment, or the base price for the first bid).

- The button is disabled with the reason shown, and the server checks both rules again.
- The button is also inactive while the team is already the highest bidder.
- If two owners tap at once, the first bid is accepted and the second owner sees the new price.
- An owner can bid only for their own team, in a tournament where that team is approved.
- Only the admin can draw a player, mark sold or unsold, and undo.

# Low-level flows

All paths are under `/api/v1`. Every write runs in one database transaction, and events are published only after it commits.

## Conventions

| Error | Meaning |
|---|---|
| 400 | Invalid input |
| 401 / 403 | Not logged in / not allowed for this role, team or tournament |
| 409 | State conflict, such as a bid that already changed |
| 422 | Business rule failed, returned with a code such as `SQUAD_FULL` |

## Core tables

| Table | Key columns |
|---|---|
| `app_user` | id, phone (unique), password_hash |
| `user_role` | user_id, role, tournament_id, team_id |
| `tournament` | id, slug, type, status, purse, base_price, increment_slabs, min_squad, max_squad, overs, win/tie/nr points, refund_pct, registration, release and trade windows |
| `registration_form` | id, tournament_id, audience, version, fields, published |
| `submission` | id, form_id, answers, status, reject_reason, fee_status |
| `player` / `team` | id, name, phone or short name, photo_url |
| `player_registration` | id, tournament_id, player_id, submission_id, role, status. Unique (tournament, player) |
| `tournament_team` | id, tournament_id, team_id, submission_id, status, purse_remaining, version |
| `squad_member` | tournament_team_id, player_registration_id (unique), price |
| `auction` | id, tournament_id, status, round |
| `auction_lot` | id, auction_id, player_registration_id, round, status, current_bid, leading_team_id, seq |
| `bid` | id, lot_id, tournament_team_id, amount, placed_by, voided |
| `squad_transaction` | tournament_team_id, player_registration_id, type, points_delta, ref_id |
| `release_request` | id, squad_member, refund, status |
| `trade` / `trade_item` | id, from_team, to_team, points, status / trade_id, player_registration_id |
| `match` | id, tournament_id, home_id, away_id, starts_at, venue, status, toss_winner_id, toss_decision, winner_id, result_type, version |
| `innings` | match_id, batting_team_id, runs, wickets, legal_balls, all_out |
| `audit_log` | user_id, action, entity, before, after, at |

## 1. Login

`POST /auth/login` → find user by phone → verify password hash → issue access token (15 min) and refresh cookie. `POST /auth/refresh` rotates the cookie and `POST /auth/logout` revokes it. Rate-limit failed attempts. Each request checks role plus tournament and team scope.

## 2. Tournament setup

1. Super admin: `POST /tournaments` with name and type. Status is `DRAFT`.
2. `PATCH /tournaments/{id}` sets rules. Check `min_squad <= max_squad`, and for `AUCTION` also `min_squad × base_price <= purse`.
3. Assign a tournament admin.
4. Publish the forms (flow 3).
5. `POST /tournaments/{id}/status` moves to `REGISTRATION_OPEN`. It fails if a required form is not published. `AUCTION` needs player and team forms, `TEAM_ONLY` needs the team form.

## 3. Form builder

1. `GET /tournaments/{id}/forms/{audience}` returns the latest draft.
2. `PUT` saves fields: key, label, type, required, options, public.
3. Validate unique keys, allowed types, options for dropdowns, and that core fields remain.
4. `POST .../publish` stores a new immutable version.

## 4. Player registration (`AUCTION`)

1. `GET` the published form and render it.
2. Upload files to storage through a short-lived signed URL. Check type and size.
3. `POST /tournaments/{id}/player-registrations` with formVersion and answers.
4. Check window open, version current, answers valid, no duplicate phone in this tournament.
5. Find or create `player`, then insert `submission` and `player_registration` as `PENDING`.
6. Return a registration number.

## 5. Team registration

1. `POST /tournaments/{id}/team-registrations` with formVersion, answers and, for `TEAM_ONLY`, a roster.
2. Check window open, answers valid, team name unique in the tournament.
3. `TEAM_ONLY`: roster size within min and max, no player twice, no player already in another team.
4. Insert `team`, `submission`, `tournament_team` (`PENDING`) and, for `TEAM_ONLY`, roster players and `squad_member`.
5. The manager or owner account is linked by phone.

## 6. Fees and approval

1. If a fee is set, create a payment order. Mark `PAID` only from a signature-verified webhook, handled once per payment id.
2. Admin: `PATCH /registrations/{id}` with approve or reject and a reason.
3. Approve player: status `APPROVED`, enters the pool.
4. Approve team: status `APPROVED`, grant the role. For `AUCTION`, set purse (less any co-owner deduction). For `TEAM_ONLY`, re-check the roster.
5. Reject: keep the record, and free `TEAM_ONLY` roster players.
6. Write `audit_log`.

## 7. Auction setup and draw

1. `POST /tournaments/{id}/auctions`. Requires type `AUCTION`, registration closed, and approved teams and players. Tournament moves to `AUCTION`.
2. `POST /auctions/{id}/lots/next`. Lock the auction row and fail if a lot is already `OPEN`.
3. Pick a random `APPROVED` player with no lot in this round.
4. Insert the lot as `OPEN` with no leader, publish `LOT_OPENED`.
5. If the pool is empty, start a second round with `UNSOLD` players. After that, mark the auction `COMPLETED`.

## 8. Place a bid

`POST /lots/{lotId}/bids` with `{teamId, expectedCurrentBid}`. Owners bid for their own team, and admins for any team.

```mermaid
flowchart TD
  A[POST bid] --> B{Role and team allowed?}
  B -->|No| X403[403]
  B -->|Yes| C[Lock lot row]
  C --> D{Lot OPEN and price unchanged?}
  D -->|No| X409[409 with latest state]
  D -->|Yes| E{Already leading?}
  E -->|Yes| X1[422 ALREADY_LEADING]
  E -->|No| F{Squad below max?}
  F -->|No| X2[422 SQUAD_FULL]
  F -->|Yes| G{Purse covers next bid?}
  G -->|No| X3[422 LOW_PURSE]
  G -->|Yes| H[Insert bid, update lot, raise seq]
  H --> I[Commit, then publish BID_PLACED]
```

Next bid = base price if there is no leader, otherwise current bid + the increment for that slab. The client never sends the amount.

### Bid button on the front end

The button is disabled in the owner's screen, with the reason as its label. It recalculates on every live event.

| Condition, checked in order | Button label |
|---|---|
| No open lot | Waiting for player |
| Disconnected from the live stream | Reconnecting |
| Bid request in progress | Placing bid |
| Team is already leading | Leading |
| `squad_size >= max_squad` | Squad full |
| `purse_remaining < next_bid` | Low purse |
| None of the above | Bid `next_bid` |

The server sends `next_bid` with each lot state, so the screen does not repeat the increment rules. The admin console disables each team's button on the same squad, purse and leading checks.

Disabling is for the user's convenience only. The server runs the same checks on every request, because a screen can be out of date or the API can be called directly.

## 9. Sold, unsold and undo (admin)

- **Sold** `POST /lots/{id}/sold`: lock lot and team, require a leader, re-check squad and purse, insert `squad_member` and a `BUY` transaction, deduct purse, set lot and player `SOLD`, publish `PLAYER_SOLD`.
- **Unsold** `POST /lots/{id}/unsold`: require no active bids, set lot and player `UNSOLD`, publish `PLAYER_UNSOLD`.
- **Undo** `POST /lots/{id}/undo`: void the last bid, restore the previous price and leader, publish `BID_UNDONE`. Only while the lot is open.
- A repeated sold or unsold request returns 409 and changes nothing.

## 10. Live stream

1. Client calls `GET /auctions/{id}/state` for the current snapshot.
2. Client opens `GET /auctions/{id}/stream` (SSE). Each event carries the lot state and `seq`.
3. Ignore events with an older `seq`. On reconnect or a gap, fetch the snapshot again.
4. Server sends a heartbeat every 20 seconds.

The stream is public and carries no phone or email. Owners read private data through authenticated REST calls.

## 11. Squad lock

`POST /tournaments/{id}/status` to `SQUADS_LOCKED`: every approved team must be within min and max squad, with no open lot, pending release or pending trade. Failures list the teams.

## 12. Release (`AUCTION`)

1. Owner: `POST /tournament-teams/{id}/releases`. Check window, ownership, player in squad, no open lot, no pending trade for that player.
2. Create `PENDING` request with refund = price × refund_pct.
3. Admin approves. Re-check, delete `squad_member`, add purse, log `RELEASE`, set player `APPROVED` so they can be auctioned again.

## 13. Trade (`AUCTION`)

1. Owner: `POST /trades` with target team, players on each side and points. Check trade window and ownership.
2. Other owner: `PATCH /trades/{id}` accept or reject. Proposer can cancel before acceptance.
3. Admin approves. Lock both teams in id order, re-check ownership, squad limits, purses and no open lot.
4. Move players, adjust purses, log `TRADE_OUT` and `TRADE_IN`, mark `COMPLETED`.
5. Any failed check leaves both teams unchanged.

## 14. Fixtures

1. Requires `SQUADS_LOCKED` or `IN_PROGRESS`.
2. `POST /tournaments/{id}/matches/generate` builds a round robin preview, adding a bye for an odd number of teams.
3. Admin sets date and venue. Reject same team twice and warn on team or venue clashes.
4. Save as `SCHEDULED`. Reschedule or `POSTPONED` updates are audited.

## 15. Match day and result

1. `POST /matches/{id}/toss` with winner and decision. Match becomes `IN_PROGRESS`, and so does the tournament.
2. `PUT /matches/{id}/result` with both innings and result type: `WIN`, `TIE`, `NO_RESULT`.
3. Check teams belong to the match, wickets 0 to 10, balls within overs × 6, winner consistent with the scores unless a revised target is flagged.
4. Save innings and set `COMPLETED` or `ABANDONED`. Corrections require `version` and are audited.
5. After the last match, admin marks the tournament `COMPLETED`.

## 16. Points table

`GET /tournaments/{id}/standings`

1. Load approved teams and all completed or abandoned matches.
2. Per team, count played, won, lost, tied, no result and points.
3. For decided or tied matches, add runs and balls for and against. An all-out side counts the full overs.
4. NRR = runs for ÷ (balls faced ÷ 6) − runs against ÷ (balls bowled ÷ 6). Use 0 when no balls exist.
5. Sort by points, NRR, head-to-head, then name.

## 17. Excel import (optional)

Admin uploads per tournament → parse and validate every row → dry run returns errors and writes nothing → confirm upserts players by phone. It never deletes sold players or changes purses.

# Form input design

Forms are data, not code. Each tournament stores its own definition and one renderer draws it.

## Field types

| Type | Control | Options you can set | Stored as |
|---|---|---|---|
| `text` | Input | min, max length, pattern | string |
| `textarea` | Multi-line | max length | string |
| `number` | Numeric input | min, max | number |
| `phone` / `email` | Input | required | string |
| `date` | Date picker | earliest, latest, minimum age | ISO date |
| `select` / `radio` | Dropdown / radio buttons | options | string |
| `multiselect` / `checkbox` | Chips / tick box | options, max choices | array / boolean |
| `file` / `image` | Upload | allowed types, max size | storage key |
| `url` | Input | allowed domain | string |
| `roster` | Repeating player rows | min, max, row fields | array (`TEAM_ONLY`) |

## Definition

```json
{
  "version": 3,
  "sections": [{
    "title": "Cricket details",
    "fields": [
      {"key": "role", "label": "Player role", "type": "select", "core": true,
       "required": true,
       "options": ["BATSMAN", "BOWLER", "ALL_ROUNDER", "WICKET_KEEPER"]},
      {"key": "bowling_style", "label": "Bowling style", "type": "select",
       "options": ["Pace", "Spin"], "required": true,
       "visibleWhen": {"field": "role", "in": ["BOWLER", "ALL_ROUNDER"]}}
    ]
  }]
}
```

Every field has `key`, `label`, `type` and may have `required`, `help`, `core`, `public` and `visibleWhen`. A key never changes after publishing.

## Rendering and validation

```mermaid
flowchart LR
  D[Published definition] --> R[FormRenderer]
  R --> M[Field type to React component]
  D --> Z[Build Zod schema]
  Z --> H[React Hook Form]
  D --> S[Server validator]
```

- A hidden field is not required, and its value is not submitted.
- The server applies the same rules to the same version. The browser check is only for quick feedback.
- A new tournament needs no code. Only a new field **type** does.

## Builder and reuse

```
 Form builder: Player form (draft v3)          [Preview] [Publish]
 ┌ Fields ─────────────────┐  ┌ Selected field ───────────────┐
 │ ⋮ Full name      (core) │  │ Label     [Bowling style    ] │
 │ ⋮ Phone          (core) │  │ Type      [Dropdown       ▾ ] │
 │ ⋮ Player role    (core) │  │ Options   Pace, Spin          │
 │ ⋮ Bowling style         │  │ Required  [x]   Public [ ]    │
 │ + Add field             │  │ Show when role is Bowler      │
 └─────────────────────────┘  └───────────────────────────────┘
```

Start from a template (auction player, auction team, team only) or copy a form from an earlier tournament.

## Storing forms and answers

PostgreSQL holds both, using `JSONB` for the parts that vary. No new column or table is needed for a new custom field.

```sql
CREATE TABLE registration_form (
  id            BIGSERIAL PRIMARY KEY,
  tournament_id BIGINT NOT NULL REFERENCES tournament(id),
  audience      TEXT   NOT NULL CHECK (audience IN ('PLAYER','TEAM')),
  version       INT    NOT NULL,
  definition    JSONB  NOT NULL,
  published_at  TIMESTAMPTZ,               -- NULL means draft
  UNIQUE (tournament_id, audience, version)
);

CREATE TABLE submission (
  id            BIGSERIAL PRIMARY KEY,
  form_id       BIGINT NOT NULL REFERENCES registration_form(id),
  answers       JSONB  NOT NULL,           -- custom fields only
  status        TEXT   NOT NULL DEFAULT 'PENDING',
  fee_status    TEXT,
  reject_reason TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE submission_file (
  id            BIGSERIAL PRIMARY KEY,
  submission_id BIGINT REFERENCES submission(id),  -- NULL until submitted
  field_key     TEXT NOT NULL,
  storage_key   TEXT NOT NULL,
  content_type  TEXT NOT NULL,
  size_bytes    BIGINT NOT NULL
);
```

| Data | Where it goes | Why |
|---|---|---|
| Core fields (name, phone, role, team name) | Normal columns on `player`, `player_registration`, `team` | Used for search, duplicates and auction rules |
| Custom answers | `submission.answers` | Differ per tournament |
| Roster rows | `player`, `player_registration`, `squad_member` | Squads need real rows |
| Files and photos | Private object storage, key in `submission_file` | Keeps the database small |

Example `answers`:

```json
{ "jersey_size": "L", "bowling_style": "Pace" }
```

- **Reading old data:** each submission points to its form version, so labels and options match what the person saw.
- **Liquibase:** add these with the `jsonb` column type. Published versions are never updated.
- **Admin list and export:** build columns from the form definition. Across versions, combine them by `key`.
- **Filtering:** `answers ->> 'jersey_size' = 'L'`. Add a GIN index only if filtering becomes slow.
- **Privacy:** serve private files through short-lived signed URLs, and delete uploads that are never submitted.
