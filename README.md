<div align="center">

# RoutineFlow

### A daily routine planner and habit tracker built with Flutter

Plan your day, stay on schedule with reminders, build streaks, and understand your productivity, fully offline.

![Flutter](https://img.shields.io/badge/Flutter-3.19+-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.0+-0175C2?logo=dart&logoColor=white)
![State](https://img.shields.io/badge/State-GetX-8A2BE2)
![Database](https://img.shields.io/badge/Database-Hive-FFA000)
![Design](https://img.shields.io/badge/UI-Material%203-6C63FF)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)

</div>

---

> **Note:** This repository is a **project showcase**. It contains documentation, architecture notes, and screenshots only. The source code is kept in a private repository. I'm happy to walk through the code live or share access on request (see [Contact](#contact)).

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Notifications](#notifications)
- [Key Engineering Decisions](#key-engineering-decisions)
- [Challenges and Learnings](#challenges-and-learnings)
- [Roadmap](#roadmap)
- [Contact](#contact)

---

## Overview

Most to-do apps treat tasks as one-off items. Building habits needs something different: **recurring, time-aware routines**, gentle reminders, and visible progress.

**RoutineFlow** lets users design their day as a set of routines, schedule them by time, get reminded before each one starts, and track completion over time through streaks and analytics. All data is stored locally on the device, so the app works fully offline with no account required.

**Project type:** Solo project, end to end (architecture, UI/UX, implementation)
**Focus areas:** Layered architecture, local persistence, scheduled notifications, data visualization, animation

---

## Screenshots

> Replace the placeholders below with your own screenshots (store images in a `/screenshots` folder).

| Onboarding | Home Dashboard | Timeline |
|:---:|:---:|:---:|
| ![Onboarding](screenshots/onboarding.jpg) | ![Home](screenshots/home.jpg) | ![Timeline](screenshots/timeline.jpg) |

| Create Routine | Statistics | Focus Mode |
|:---:|:---:|:---:|
| ![Create](screenshots/create.jpg) | ![Stats](screenshots/stats.jpg) | ![Focus](screenshots/focus.jpg) |

| Settings | Dark Mode |
|:---:|:---:|
| ![Settings](screenshots/settings.jpg) | ![Dark](screenshots/dark.jpg) |

**Demo video:** Not currently published.

---

## Features

### Onboarding
- Four-screen animated welcome flow explaining the benefits of routine tracking
- Requests notification permission at the end of the flow

### Home Dashboard
- Time-aware greeting with the current date
- Animated circular progress ring showing today's completion
- Quick stats: current streak, longest streak, tasks done today, weekly average
- Dynamic motivational message that changes with progress
- Today's task list with a floating "Add Routine" button
- Empty state with a call to action when no routines exist

### Routine Creation and Editing
- Title, description, emoji icon, color tag, and category
- Start time plus a **toggle between duration and end time**
- Repeat options: **Daily, Weekdays, Weekends, or Custom days**
- Reminder toggle with configurable lead time (5 to 30 minutes before)
- Form validation and a smart default start time based on free slots in the day

### Timeline View
- Vertical timeline of tasks sorted by time
- Collapsible calendar and a scrollable 31-day date strip
- **Swipe right** to complete, **swipe left** to edit or delete
- **Pulsing highlight** on the task that is happening right now

### Habit and Streak Tracking
- Daily completion percentage
- Current streak and longest streak
- Skipped tasks tracked separately from missed ones

### Statistics
- **Weekly completion** bar chart (last 7 days)
- **30-day productivity heatmap**
- **Time spent by category** pie chart with interactive segments
- **Most skipped tasks** report with skip rates

### Focus Mode
- Pomodoro-style timer with a custom-painted animated progress arc
- Pick a task from today's list or enter a custom focus topic
- Configurable focus and break durations
- Session counter and an ongoing notification while a session runs

### Settings and Data
- Light and dark theme (Material 3)
- Notification controls
- **JSON export and import** for backup and restore via the system share sheet and file picker
- Full data reset with confirmation

---

## Tech Stack

| Area | Technology |
|---|---|
| **Framework** | Flutter, Dart |
| **State management, DI, routing** | GetX |
| **Local database** | Hive, hive_flutter (custom TypeAdapters) |
| **Notifications** | flutter_local_notifications, timezone |
| **Charts** | fl_chart (bar and pie), custom-built heatmap |
| **UI components** | Material 3, percent_indicator, flutter_slidable, table_calendar |
| **Animation** | Implicit animations, TweenAnimationBuilder, AnimationController, CustomPainter |
| **Utilities** | intl, uuid, shared_preferences, share_plus, file_picker, path_provider |

---

## Architecture

The app uses a **layered architecture** with a repository pattern, keeping data access, business logic, and UI separate.

```
lib/
├── core/            Theme, constants, and shared utilities
├── data/            Hive models, generated adapters, repositories
├── presentation/    Screens, GetX controllers, reusable widgets
├── services/        Notification service
└── main.dart        App bootstrap, Hive initialization, dependency injection
```

```
┌──────────────────────────────────────────────────┐
│  Presentation                                    │
│  Screens ── Widgets ── GetX Controllers (Rx)     │
└───────────────────────┬──────────────────────────┘
                        │ calls
┌───────────────────────▼──────────────────────────┐
│  Data                                            │
│  Repositories ── Hive Models ── Type Adapters    │
└───────────────────────┬──────────────────────────┘
                        │ persists to
┌───────────────────────▼──────────────────────────┐
│  Hive local storage (offline-first)              │
└──────────────────────────────────────────────────┘

         Services (Notifications) <── used by controllers
```

**How it fits together**

- **Repositories** are the only layer that touches Hive, so the UI never depends on storage details.
- **GetX controllers** hold reactive state (`Rx` types). Screens rebuild with `Obx` when state changes.
- **Dependency injection** is wired once at startup with `Get.put`.
- **Reusable widgets** (progress ring, task tile, stat tile, empty state, completion checkbox) keep the UI consistent.

---

## Data Model

Three Hive-backed models, each with serialization support.

| Model | Purpose | Key fields |
|---|---|---|
| **RoutineTask** | A scheduled routine | title, description, emoji, color, start time, end time or duration, repeat type, active days, reminder settings, category |
| **CompletionLog** | One record per task per day | task id, date, completed flag, completion timestamp, skipped flag |
| **AppSettings** | User preferences | theme, notification toggles, summary hour, user name |

**Design note:** completion is stored as per-day logs rather than a flag on the routine. This makes streaks, the heatmap, weekly charts, and skip rates all derivable from one source of truth, and it preserves history when a routine is edited.

---

## Notifications

Three notification channels, all scheduled locally:

| Channel | Behavior |
|---|---|
| **Task reminders** | Timezone-aware reminder before each task starts, repeating daily |
| **Daily summary** | Recurring end-of-day progress notification at 9 PM |
| **Focus mode** | Ongoing notification while a focus session is active |

Reminders are registered to survive device reboots on Android.

---

## Key Engineering Decisions

- **Offline-first with Hive.** No backend or login. Hive is fast, lightweight, and well suited to structured local data.
- **Per-day completion logs.** One log model feeds every analytic in the app, which avoids duplicated or inconsistent counters.
- **Repository pattern.** Keeps persistence logic out of controllers and makes storage swappable and testable.
- **Soft delete for routines.** Deleting marks a routine inactive, so historical stats are not corrupted.
- **Portable backups.** Export and import use plain JSON, so users own and can inspect their data.
- **Custom visuals where it mattered.** The focus timer arc is drawn with `CustomPainter`, and the heatmap is built by hand rather than pulled from a package.

---

## Challenges and Learnings

- **Flexible scheduling.** Supporting both duration and end time, plus four repeat modes, required a model that stays simple to query for "what is active today".
- **Streak calculation.** Deriving current and longest streaks from per-day logs, including edge cases around days with no tasks.
- **Reliable reminders.** Working with timezones, repeating schedules, and Android exact-alarm and boot behavior.
- **Animation without jank.** Keeping pulsing and swipe animations smooth in long, reactive lists.

---

## Roadmap

Planned improvements, in rough priority order:

- [ ] Persist the remaining Settings toggles (daily summary, smart features)
- [ ] Auto-carry unfinished tasks to the next day
- [ ] Smart reschedule for missed tasks
- [ ] Suggest the best routine time from completion history
- [ ] Unit tests for repositories and streak logic
- [ ] Dedicated domain layer (entities and use cases)
- [ ] Lottie animations and Hero transitions
- [ ] iOS release and tablet layouts
- [ ] Home screen widget

---

## About the developer

**Jaydeep Poojary** · Flutter Developer · Navi Mumbai, India

- Portfolio: https://jaydeep-portfolio-5yb.pages.dev/
- LinkedIn: https://www.linkedin.com/in/jaydeep-poojary-218186279
- GitHub: https://github.com/JaydeepPoojary
- Email: www.jaydeeppoojary2001@gmail.com

The source code for this project is maintained in a private repository. For a walkthrough or code discussion, please reach out through LinkedIn or email.

---

<div align="center">

Built with Flutter

</div>

---

## License

All Rights Reserved.

See [LICENSE](LICENSE) for details.
