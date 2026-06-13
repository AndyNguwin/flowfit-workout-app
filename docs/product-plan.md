# FlowFit Product and Architecture Plan

## 1. Product Goal

FlowFit is a responsive workout-tracking web application for casual but consistent
gym-goers who want low-friction logging and useful feedback.

Core promise: **The app pays attention so you do not have to.**

The initial release is intended for the owner and invited testers, but registration
is open to anyone with the URL. The target delivery window is 3-4 weeks and the
system should run at zero cost for fewer than 100 users.

## 2. Launch Success Criteria

The must-work journey is:

1. Sign up with email and password.
2. Create or select a workout template.
3. Start a workout.
4. Log exercises and independently tracked sets with previous values prefilled.
5. Finish the workout.
6. Review current and previous exercise performance.
7. Later view the workout in history and receive an in-app weekly recap.

The release is successful when real users can complete this flow reliably on
current Safari and Chrome on mobile and desktop.

## 3. MVP Scope

### Accounts

- Open email/password registration.
- Password reset is supported; email verification is deferred.
- Each user selects lb or kg and may change the preference later.
- Display weights are rounded to the nearest 0.5 lb or 0.25 kg.
- Browser timezone is saved as an IANA timezone; server timestamps use UTC.
- Account deletion is immediate and permanent after password confirmation.

### Exercise Library

- Exercises are custom and belong to a user; there is no required global catalog.
- Names must be case-insensitively unique per user.
- Exercises can be created inline or from a dedicated library screen.
- Exercises can be renamed, archived, restored, and viewed in historical records.
- Archived exercises are excluded from future selection.

### Templates

- Templates store a name and an ordered list of exercises only.
- Templates do not store sets, reps, or weight.
- Templates can be renamed and have exercises added, removed, or reordered.
- Changes affect future workouts only.
- Templates can be permanently deleted after confirmation.
- A completed ad hoc workout can be saved as a template.

### Active Workout

- A workout may start from a template or start blank.
- Starting a workout starts the overall elapsed timer.
- Exercises can be added or removed for the current workout without changing the
  source template.
- An exercise may appear only once in a workout.
- Exercise cards are independently selectable; logging order is unrestricted.
- One active workout is allowed per account.
- Another device may take over the active workout. The previous device becomes
  read-only after reconnecting; real-time multi-device editing is out of scope.
- Refreshing, closing, or backgrounding the browser must not lose the workout.
- On return, the user may resume or discard it. Discarded workouts and their sets
  are permanently removed.

### Set Logging

- Show one set row when an exercise is first opened.
- Prefill each set position from the exercise's most recent occurrence in any
  workout. If that set position has no history, show an empty row.
- Reps are required to complete a set; external weight is optional.
- Each set has independent reps and weight values.
- A user explicitly confirms a set as completed.
- Initial confirmation resets a passive rest timer that counts upward from zero.
- Confirmed sets can be edited; confirming an edit does not reset the timer.
- Confirming a set does not automatically add another set.
- Users add another row with an `Add set` action and may freely navigate elsewhere.
- Set rows can be deleted, with a temporary undo action.
- Draft and confirmed values survive refresh and temporary connection loss.

### Finishing and History

- A workout with no completed sets is discarded after confirmation.
- Save only exercises that contain at least one completed set.
- Save only completed sets; empty and unconfirmed drafts are excluded.
- Workout names are derived from start date and time in the user's timezone.
- Start time and duration are automatic and cannot be changed or paused.
- Completed workouts appear in chronological history with duration and read-only
  details.
- Completed workouts can be edited or deleted for two hours after completion.
- After two hours they become read-only.
- Template changes and deletions never alter completed workout history.

### Post-Workout Comparison

For each completed exercise, show:

- Completed set values.
- Current total volume.
- Previous total volume.
- Per-set current and previous values when set counts match.

Volume is the sum of `reps * weight` for completed sets. A comparison is available
only when every completed set in both the current and immediately previous exercise
occurrence has a weight.

- If set counts match, compare each corresponding set by `reps * weight` and show
  total volume.
- If set counts differ, show only total-volume comparison.
- Always show raw current and previous values.
- Show an `Improved` indicator only when current total volume is higher.
- Do not show `Flat` or `Declined` labels.
- Do not compare unweighted or partially weighted occurrences.

### Weekly Recap and Plateau Detection

Recaps cover Monday through Sunday in the user's timezone and are generated on
Monday by a scheduled job. Do not generate a recap for a week with no completed
workouts. Users can browse previous recaps.

Each recap contains:

- Workout days: distinct local calendar days with a completed workout.
- Total exercises: all exercise occurrences across completed workouts, including
  repeated exercises across separate workouts.
- Improvements: occurrences whose fully weighted total volume exceeds that
  exercise's immediately previous fully weighted occurrence.
- Plateaus as of Sunday night.

A plateau requires at least three fully weighted occurrences of an exercise within
the preceding 14 days and no increase in total volume. A new higher total volume
clears the plateau. Plateau information appears in weekly recaps, not as a separate
dashboard alert.

Recaps are in-app only; email delivery is out of scope.

## 4. Dashboard and Screens

### Dashboard

- Start workout action.
- Resume/take-over active workout card when applicable.
- Recent workouts.
- Workout templates.
- Latest weekly recap.

### Initial Screen Map

1. Sign up, sign in, and password reset.
2. Dashboard.
3. Template list and template editor.
4. Exercise library.
5. Start-workout template picker.
6. Active workout and exercise logging view.
7. Post-workout summary.
8. Workout history and workout details.
9. Weekly recap list and details.
10. Account settings and deletion.

The initial release is a responsive web app, not an installable PWA. A manifest,
service worker, push notifications, and platform-specific background execution are
deferred.

## 5. Explicitly Deferred

- Goals and goal pace tracking.
- Muscle-group volume and imbalance analysis.
- General effort scoring.
- Shared or real-time partner sessions.
- Workout and exercise notes.
- Email recaps.
- Fully offline workout creation.
- Real-time multi-device synchronization.
- Native mobile applications and installable PWA behavior.

## 6. Technical Architecture

### Repository

Use one monorepo:

```text
flowfit-workout-app/
  frontend/       Vite, React, TypeScript
  backend/        FastAPI, SQLAlchemy, Alembic, tests
  docs/           Product and architecture documentation
  README.md
```

### Services

- **Frontend:** Vite + React + TypeScript, hosted on Vercel Hobby.
- **API:** FastAPI, hosted on Render Free.
- **Database:** Supabase PostgreSQL Free.
- **Authentication:** Supabase Auth for email/password and password reset.
- **Scheduler:** Supabase Cron calls a protected FastAPI endpoint each Monday.

Free-tier cold starts and inactive-project pausing are acceptable for the MVP.

### Ownership Boundaries

- The frontend talks to Supabase directly only for authentication.
- The frontend sends the Supabase access token to FastAPI as a bearer token.
- FastAPI verifies the token and derives the authenticated user ID.
- All workout data and business operations go through FastAPI.
- FastAPI connects directly to PostgreSQL using SQLAlchemy 2.0 ORM.
- Alembic owns database migrations.
- Complex plateau/recap queries may use explicit SQL where clearer than ORM code.
- Authorization is enforced in the API; client-supplied user IDs are never trusted.

### Weekly Job

Supabase Cron calls a protected FastAPI endpoint using a dedicated secret HTTP
header stored in Supabase Vault and Render environment variables. Generation must
be idempotent, backed by a unique `(user_id, week_start)` database constraint.

### Resilience and Draft Sync

- The server stores the active workout and timestamps used to derive elapsed time.
- The browser stores draft set mutations in IndexedDB during connection loss.
- Reconnection sync uses most-recent-edit-wins per set, based on edit timestamps.
- Server APIs should use stable client-generated mutation IDs or equivalent
  idempotency protection so retries do not duplicate sets.
- Detailed takeover and sync protocols should be finalized during implementation;
  full real-time synchronization is not required.

## 7. Proposed Data Model

All primary keys use UUIDs. All mutable records include `created_at` and
`updated_at` UTC timestamps where appropriate.

### Core Tables

- `profiles`: `id` (Supabase user ID), `weight_unit`, `timezone`.
- `exercises`: `id`, `user_id`, `name`, `archived_at`.
- `templates`: `id`, `user_id`, `name`.
- `template_exercises`: `id`, `template_id`, `exercise_id`, `position`.
- `workouts`: `id`, `user_id`, `source_template_id` nullable, `status`,
  `started_at`, `completed_at`, `discarded_at`, `last_rest_started_at`,
  `active_device_id` nullable.
- `workout_exercises`: `id`, `workout_id`, `exercise_id`, `position`.
- `workout_sets`: `id`, `workout_exercise_id`, `set_number`, `reps` nullable,
  `weight_value` nullable, `weight_unit` nullable, `status`, `completed_at`,
  `client_updated_at`.
- `weekly_recaps`: `id`, `user_id`, `week_start`, `content_json`, `generated_at`.

### Important Constraints

- Case-insensitive unique active exercise name per user.
- Unique exercise per workout.
- Unique exercise per template.
- Unique set number per workout exercise.
- At most one active workout per user, enforced with a partial unique index.
- Unique weekly recap per user and week.
- Historical workouts reference exercises even after those exercises are archived.

Weight should be converted to a canonical database unit for calculation while also
retaining enough information to present the user's preferred unit without cumulative
rounding errors. The exact canonical representation is an implementation decision.

## 8. API Areas

- `/me`: profile, unit, timezone, and account deletion.
- `/exercises`: list, create, rename, archive, and restore.
- `/templates`: CRUD and ordered exercise membership.
- `/workouts/active`: start, resume, take over, sync drafts, and discard.
- `/workouts/{id}/exercises`: add and remove current-workout exercises.
- `/workouts/{id}/sets`: add, update, confirm, and delete sets.
- `/workouts/{id}/finish`: validate, finish, and return comparison summary.
- `/workouts`: paginated history.
- `/workouts/{id}`: details and time-limited edit/delete operations.
- `/weekly-recaps`: recap history and details.
- `/internal/jobs/weekly-recaps`: protected idempotent scheduled job.

Exact request and response schemas should be designed immediately before each
feature is implemented rather than speculating on every field up front.

## 9. Delivery Plan

### Week 1: Foundation and Vertical Slice

- Scaffold monorepo, local development, linting, formatting, and tests.
- Configure Supabase Auth/PostgreSQL, FastAPI token verification, SQLAlchemy, and
  Alembic.
- Implement profiles, exercise library, and templates.
- Complete a thin mobile-first flow from sign-in through starting a workout.

### Week 2: Reliable Workout Logging

- Implement active workout, per-exercise navigation, set prefill, confirmation,
  edits, deletion/undo, and passive timers.
- Persist drafts and recover active workouts after refresh.
- Implement finish/discard rules, comparison summary, and workout history.
- Start using the application for real workouts.

### Week 3: Intelligence and Resilience

- Implement the two-hour historical edit/delete window.
- Add temporary connection-loss queueing and idempotent synchronization.
- Implement improvement and plateau queries with focused tests.
- Implement recap generation, protected job endpoint, and recap history UI.

### Week 4: Deployment and Product Polish

- Deploy frontend, API, database, auth, and cron on free tiers.
- Test current Safari and Chrome on mobile and desktop.
- Resolve cold-start, timezone, recovery, and edge-case behavior.
- Add seed/demo data, architecture diagram, screenshots or demo recording, and a
  README that explains the product decisions and analysis layer.

If time slips, preserve the complete logging/comparison flow first. Temporary
offline sync depth and historical editing should be reduced before cutting weekly
recaps or shipping an unreliable active-workout flow.

## 10. Portfolio Narrative

The strongest story is not custom authentication or a large feature count. It is:

> Most workout trackers store what users log. FlowFit is designed around reliable,
> low-friction capture and a read/analysis layer that identifies improvements and
> plateaus across irregular workout history.

Emphasize the active-session recovery model, sparse weighted data rules, temporal
plateau query, idempotent timezone-aware recap generation, and decisions made from
real usage by invited testers.

