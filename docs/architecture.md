# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep one page component per capability and use the shared API client with relative `/api` paths. Pages own presentation states (accessible loading, empty, and error messages) and render response data; API and business rules stay out of components.
- Logic tier decision: Keep Express routes thin and put validation, persistence, aggregation, and recommendation rules in the service layer. Return deliberate 4xx responses for invalid or unknown client input, including malformed and nonexistent IDs; let unexpected failures reach the existing error middleware.
- Data tier decision: Use Mongoose schemas with required fields and sensible defaults, including an empty team-members array. Keep references between users, teams, and activities; make seeding repeatable and additive so it preserves unrelated existing records and maintains both sides of seeded team membership.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and positive `minutes`; validate both ID format and referenced records before writing. Store the corresponding user/team references, use one point per minute as the deterministic scoring rule, and set `occurredAt` when the activity is created.
- Team management approach: Require a non-empty name and mascot, default omitted members to an empty array, and store member references. Return the submitted name and mascot in both create and list responses.
- Leaderboard approach: Aggregate activity points by team, include teams with no activity at zero, sort descending by total, and assign ranks starting at 1.
- Workout suggestions approach: Find the requested user by email, prefer a workout matching their fitness goal, and use recent activity as a fallback when no goal-matching workout exists. Include a short reason tying the suggestion to the goal or activity; return 4xx for an unknown email.
- Authentication: Do not add authentication; it remains a follow-up challenge.

## Test plan

Run data contracts before API contracts, then the frontend contract suite; run both builds to catch type and bundling errors. Results below are from 2026-12-02:

- `npm run test:data --prefix octofit-tracker/backend` — **4 failed, 1 passed**. Failures show missing required-field validation in the user, team, activity, and workout schemas. The seed/idempotency test passed.
- `npm run test:api --prefix octofit-tracker/backend` — **4 failed**. Activity and team creation return `501` for invalid requests instead of `4xx`; leaderboard results are empty; suggestions do not select a user-appropriate workout. These point to incomplete service-layer behavior.
- `npm test --prefix octofit-tracker/frontend` — **15 failed**. Capability pages do not yet fetch and render API data or expose the expected accessible loading, empty, and error states.
- `npm run build --prefix octofit-tracker/backend` — **passed**. Backend TypeScript check found no type errors.
- `npm run build --prefix octofit-tracker/frontend` — **passed**. Frontend type-check and Vite production build succeeded.
