<p align="center">
  <img src="https://raw.githubusercontent.com/adityaamore/yatrasetu/main/public/yatrasetu-logo.jpg" width="88" alt="YatraSetu logo" />
</p>

<h1 align="center">YatraSetu — TripRescue</h1>

<p align="center"><em>Your trip changes. Your plan adapts.</em></p>

<p align="center">
  <a href="https://yatrasetu-tau.vercel.app/"><b>Live app</b></a>
  &nbsp;·&nbsp;
  <a href="#demo">Watch the demo</a>
  &nbsp;·&nbsp;
  <a href="#getting-started">Run locally</a>
</p>

---

Most travel products are built for the planning stage. The harder part comes later: your flight is delayed three hours, and now the airport pickup, the hotel check-in and tomorrow morning's tour are all wrong. YatraSetu works on that second half.

The app models a trip as a chain of dependent bookings. When one of them breaks, it works out what else breaks and by how much, then offers three concrete ways to recover. Each option spells out its trade-off before you commit, and applying one rewrites the itinerary.

## Demo

<video src="https://yatrasetu-tau.vercel.app/demo.mp4" controls playsinline preload="metadata" poster="https://img.youtube.com/vi/thBEYGnhghw/maxresdefault.jpg" width="760">
  <source src="https://yatrasetu-tau.vercel.app/demo.mp4" type="video/mp4" />
</video>

<p><em>2 min 28 sec: create a trip, delay a flight by two hours, follow the impact through the chain, compare three recovery plans, apply one, and land on the updated itinerary. Same video on <a href="https://youtu.be/thBEYGnhghw">YouTube</a>.</em></p>

## Why we built this

Cancellation and rebooking flows usually handle one booking. Real trips don't work that way. A missed pickup means a late check-in, a late check-in means a rushed morning, and a rushed morning means a tour you already paid for is now at risk. Every downstream item is quietly connected to the one before it, and most tools make you work that out in your head at the worst possible moment.

YatraSetu makes that chain visible and turns recovery into a decision instead of a support ticket. We built it for our first hackathon, so it is deliberately scoped: one trip, one disruption at a time, and a complete end-to-end flow rather than a half-finished booking engine.

## The flow

```mermaid
flowchart TD
    L["Landing"] -->|"Get started"| C["Create trip"]
    L -->|"Try demo trip"| D["Trip dashboard"]
    C -->|"Continue to trip"| D
    D -->|"Edit trip"| C
    D -->|"Simulate disruption"| S["Disruption simulation"]
    S -->|"Analyze impact"| I["Impact analysis"]
    I -->|"Find recovery options"| R["Recovery options"]
    R -->|"View plan"| P["Plan details"]
    P -->|"Back to options"| R
    P -->|"Apply recovery plan"| U["Updated itinerary"]
    U -->|"Back to dashboard"| D
```

| # | Screen | What happens |
|---|--------|--------------|
| 1 | **Landing** | Explains the problem and loads a ready-made Mumbai → Paris → Amsterdam trip in one click. |
| 2 | **Create trip** | Add flights, hotels, trains, transfers and activities with date validation. Items can be edited or deleted. |
| 3 | **Dashboard** | The whole trip as a chronological timeline, with a sidebar breaking down bookings and cost. |
| 4 | **Simulate disruption** | Choose an event (delayed or cancelled flight, delayed train, unavailable hotel, cancelled activity) and set the delay from a preset or your own hours. Arrival times recalculate as you move the control. |
| 5 | **Impact analysis** | The dependency chain, derived from the delay. A two-hour flight slip misses the airport pickup, pushes hotel check-in late, puts the morning tour in conflict and leaves the onward train safe. |
| 6 | **Recovery options** | Three plans, compared on cost, time and how many bookings change. |
| 7 | **Plan details** | A before/after line for every affected booking, plus totals for added cost and items changed. Nothing is applied until you say so. |
| 8 | **Updated itinerary** | The plan is applied, the timeline is rewritten, and the dashboard keeps the new state on every later visit. |

## The three plans

We chose three strategies because travellers weigh cost, time and certainty differently, and a single "best" answer hides that.

| Plan | Strategy | What changes | Trade-off |
|------|----------|--------------|-----------|
| **Recommended** | Keep the flight | Transfer moved to the new arrival, morning tour rescheduled | Small rescheduling fee; most of the trip stays intact |
| **Lowest cost** | Keep the flight | Transfer re-dispatched, tour cancelled and refunded | You lose the activity |
| **Fastest** | Change the flight | Direct alternative flight booked, transfer and tours untouched | Highest cost |

## How the impact is calculated

The engine lives in `src/utils/impactEngine.ts`. It is plain TypeScript on top of the trip's own timings, with no network calls:

1. **Flight** — the new arrival is the scheduled touchdown plus the delay you entered.
2. **Airport transfer** — terminal exit is modelled as touchdown + 60 min (immigration, baggage, customs). If the pickup time falls before that, the transfer is a miss. If the gap is under 45 minutes, it is flagged as tight rather than missed.
3. **Hotel** — estimated arrival is terminal exit + 45 min drive, compared against the booked check-in.
4. **Tour and train** — checked against the new hotel arrival and their own fixed times, so a next-day tour survives a short delay and breaks on a long one.

These constants are tuned to the sample itinerary (CDG, a 7:30 PM pickup, a 9:00 PM check-in). They are not general-purpose scheduling rules yet, which is the first thing we would change.

## Project structure

```
src/
  components/
    layout/     AppShell, Sidebar, TopBar
    modals/     SignInModal, EditBookingModal
    screens/    one file per screen, from LandingPage to UpdatedItineraryView
  context/      TripContext.tsx — trip state, screen routing, localStorage writes
  data/         mockData.ts — demo trip and plan definitions
  types/        trip.ts — Booking, Trip, RecoveryPlanOption and friends
  utils/        impactEngine.ts, timeCalculations.ts
public/         logo and static assets
scripts/        verify-scenarios.js — assert-based checks for the time maths
```

Routing is a `screen` value in context, not a router. Each screen is a component that reads from `useTrip()` and calls back into it. That keeps the eight-step flow linear and makes it easy to demo without managing URLs.

## Tech stack

| Layer | Choice |
|-------|--------|
| UI | React 19, TypeScript, Vite |
| Styling | Tailwind CSS, `clsx` and `tailwind-merge` for class composition |
| Icons | Lucide React |
| Linting | oxlint, `tsc` for type checks |
| Hosting | Vercel |

No backend, no database, no API keys.

## Getting started

Requires Node 18 or newer.

```bash
git clone https://github.com/adityaamore/yatrasetu.git
cd yatrasetu
npm install
npm run dev
```

Vite serves the app at `http://localhost:5173`.

```bash
npm run build                    # type check, then production build into dist/
npm run preview                  # sanity-check the built output
node scripts/verify-scenarios.js # assert-based checks on the time calculations
```

Deployment is zero-config on Vercel: framework preset **Vite**, build command `npm run build`, output directory `dist`.

## How the state works

`TripProvider` holds one trip object. Every screen reads from it, and every action (editing a booking, applying a plan) writes back to it and mirrors to `localStorage` under `yatrasetu_trip`, `yatrasetu_recovered` and `yatrasetu_delay`. Reload on the recovered itinerary and you are still on the recovered itinerary.

That sounds small, but it is the difference between a demo that survives being probed by a judge and one that quietly resets.

## What this is not

Worth being explicit about, since the app looks like a booking product:

- **No live data.** Nothing is connected to airlines, hotels or OTAs. Delays, fares and alternatives are simulated to exercise the flow.
- **Nothing gets booked.** Applying a plan changes the trip inside the app. No real reservation is touched.
- **No live search.** The three plans are modelled strategies with fixed costs, not results from an availability API.
- **Guest access only.** The sign-in modal is a prototype gate, not authentication. There are no accounts and no server.
- **The "AI" in the page title is aspirational.** The recovery logic is deterministic rules, not a model. We would rather label it honestly than dress up arithmetic.

## If we kept going

- Pull real flight status instead of typing the delay in by hand.
- Back the recovery options with live availability and pricing.
- Score plans against each traveller's own priorities instead of three fixed choices.
- Derive transfer and check-in buffers from the booking data instead of tuning constants.
- Accounts and shared trips, so a group sees the same recovered plan.

## Team

Built by **Team CodeHunters** for our first hackathon, using Google Antigravity as the build environment.

- Repository: [github.com/adityaamore/yatrasetu](https://github.com/adityaamore/yatrasetu)
- Author: [github.com/adityaamore](https://github.com/adityaamore)
- Live app: [yatrasetu-tau.vercel.app](https://yatrasetu-tau.vercel.app/)
- Demo video: [youtu.be/thBEYGnhghw](https://youtu.be/thBEYGnhghw)

If you are reviewing this, the fastest way in is **Try Demo Trip** on the landing page. It skips the trip builder and drops you onto a complete itinerary.
