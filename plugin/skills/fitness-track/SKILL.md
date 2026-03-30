---
name: fitness-track
description: Log, query, and analyze fitness data (workouts, nutrition, body metrics, goals) using claude-mem's persistent memory. Use when the user wants to track a workout, log meals, check progress, set goals, or review past performance across sessions.
---

# Fitness Track

Persistent fitness tracking across all sessions. Log workouts, nutrition, and body metrics — then recall progress, streaks, and trends from any future session.

## When to Use

- "Log today's workout"
- "Track my meal / what I ate"
- "Record my weight / body metrics"
- "How did I do last week?"
- "What's my bench press PR?"
- "Show my nutrition this week"
- "Am I hitting my goals?"
- "What's my current streak?"

## Observation Types for Fitness Data

All fitness data is stored as claude-mem observations with structured facts. Use these `obs_type` values when searching:

| obs_type | What It Stores |
|---|---|
| `workout` | Exercise sessions — exercises, sets, reps, weight, duration, notes |
| `nutrition` | Meals, macros (protein/carbs/fat/calories), hydration |
| `metric` | Body metrics — weight, body fat %, measurements, sleep, HRV |
| `goal` | Fitness goals — target, timeline, progress checkpoints |
| `pr` | Personal records — exercise name, weight/time/reps, date |

## 4-Step Workflow

### Step 1: Determine Intent

Is the user **logging** new data or **querying** existing data?

- **Logging** → go to Step 2 (Capture)
- **Querying** → go to Step 3 (Search)

---

### Step 2: Log New Fitness Data

Use the `record_observation` MCP tool to store the entry. Structure the observation carefully so future searches are precise.

#### Workout Log

```
record_observation(
  project="elite-fitness",
  type="workout",
  title="[Day] — [Focus Area] Workout",
  subtitle="[Duration] min | [Volume summary]",
  narrative="Brief description of the session — energy, performance notes, how it felt.",
  facts=[
    "Date: YYYY-MM-DD",
    "Focus: Push / Pull / Legs / Full Body / Cardio / etc.",
    "Duration: X min",
    "Exercise: Bench Press — 3×8 @ 185 lbs",
    "Exercise: Incline DB Press — 3×10 @ 70 lbs",
    "Exercise: Tricep Pushdown — 4×12 @ 60 lbs",
    "Total Volume: X lbs",
    "Cardio: 20 min LISS / HIIT",
    "Notes: Any PRs, injuries, deload, etc."
  ]
)
```

#### Nutrition Log

```
record_observation(
  project="elite-fitness",
  type="nutrition",
  title="Nutrition Log — [Date]",
  subtitle="[Calories] kcal | P:[g]g C:[g]g F:[g]g",
  narrative="Summary of meals and adherence to plan.",
  facts=[
    "Date: YYYY-MM-DD",
    "Calories: X kcal",
    "Protein: X g",
    "Carbohydrates: X g",
    "Fat: X g",
    "Fiber: X g",
    "Water: X oz / L",
    "Meal 1: [description]",
    "Meal 2: [description]",
    "Supplements: [list]",
    "Adherence: On-plan / Off-plan"
  ]
)
```

#### Body Metrics Log

```
record_observation(
  project="elite-fitness",
  type="metric",
  title="Body Metrics — [Date]",
  subtitle="[Weight] lbs | BF: [%]%",
  narrative="Context for the measurement — morning/evening, fasted, notes.",
  facts=[
    "Date: YYYY-MM-DD",
    "Body Weight: X lbs",
    "Body Fat %: X%",
    "Lean Mass: X lbs",
    "Waist: X in",
    "Chest: X in",
    "Sleep: X hrs (quality: good/fair/poor)",
    "HRV: X ms",
    "Resting HR: X bpm",
    "Energy Level: 1-10"
  ]
)
```

#### Goal Entry

```
record_observation(
  project="elite-fitness",
  type="goal",
  title="Goal: [Goal Name]",
  subtitle="Target: [value] by [date]",
  narrative="Why this goal matters. What success looks like.",
  facts=[
    "Goal Type: Strength / Hypertrophy / Fat Loss / Endurance / Habit",
    "Metric: [e.g., Bench Press 1RM]",
    "Current: X",
    "Target: X",
    "Target Date: YYYY-MM-DD",
    "Weekly Milestone: [description]",
    "Status: Active / Achieved / Paused"
  ]
)
```

#### Personal Record (PR)

```
record_observation(
  project="elite-fitness",
  type="pr",
  title="PR: [Exercise Name]",
  subtitle="[Value] — [Date]",
  narrative="Context around the PR — how it felt, what led to it.",
  facts=[
    "Exercise: [name]",
    "Category: Strength / Endurance / Body Composition",
    "Previous PR: X",
    "New PR: X",
    "Date: YYYY-MM-DD",
    "Conditions: [rested, deload week, competition, etc.]"
  ]
)
```

---

### Step 3: Query Past Data

Use the 3-layer `mem-search` workflow (search → timeline → fetch) targeted at fitness observations.

#### Find recent workouts

```
search(query="workout", obs_type="workout", project="elite-fitness", limit=14)
```

#### Find nutrition for a date range

```
search(query="nutrition", obs_type="nutrition", project="elite-fitness", dateStart="2026-03-01", dateEnd="2026-03-30")
```

#### Find all PRs

```
search(query="PR personal record", obs_type="pr", project="elite-fitness", limit=50)
```

#### Check progress on a specific exercise

```
search(query="bench press", obs_type="workout", project="elite-fitness", limit=30, orderBy="date_asc")
```

#### Check body weight trend

```
search(query="body weight", obs_type="metric", project="elite-fitness", limit=30, orderBy="date_asc")
```

#### Find active goals

```
search(query="goal active", obs_type="goal", project="elite-fitness", limit=20)
```

---

### Step 4: Analyze and Report

After fetching observations, synthesize the data into actionable insight:

#### Weekly Performance Summary

Present as a table:

```
| Date | Focus | Volume | Highlight |
|------|-------|--------|-----------|
| Mar 24 | Push | 18,450 lbs | Bench PR: 225 lbs |
| Mar 26 | Pull | 14,200 lbs | 4 sets deadlift |
| Mar 28 | Legs | 22,100 lbs | — |
```

#### Streak Calculation

Count consecutive days with a workout observation. Report:
- Current streak: N days
- Longest streak: N days (date range)
- Rest days this week: N

#### Trend Analysis

For body metrics or exercise performance fetched in `date_asc` order, describe the trend:
- Direction: improving / declining / plateau
- Rate: avg change per week
- Outliers: any anomalous readings

#### Goal Progress

Compare current metric value (from most recent `metric` observation) against goal target:
- % complete
- Days remaining
- On-track / behind / ahead

---

## Project Name Convention

All fitness data uses `project="elite-fitness"` by default unless the user has a different project name configured. If unsure, ask once and use that value for all subsequent calls in the session.

## Context Injection

At session start, claude-mem automatically injects recent context. For fitness sessions this means the last logged workout, current body weight, and active goals will already be in context — use them without re-querying if they are present.

## Integration with Other Skills

- **`/make-plan`** — Generate a full training block (4–12 weeks), phase by phase
- **`/do`** — Execute a pre-built training plan phase by phase
- **`/mem-search`** — Deep-dive into historical performance for a specific exercise or date range
- **`/timeline-report`** — Generate a "Journey Into Elite Fitness" narrative covering your entire training history
