# App Overview

**Moku helps people set goals, build habits, and track progress.** It runs on iPhone and iPad. GoalTracker is the name of its repository and Xcode project.

> Reviewed October 5, 2026, at [commit `09cffb6`](https://github.com/samyanez94/GoalTracker/commit/09cffb68ae4b835857188741b3bae37385d2766d). Describes the code in this revision; App Store availability may differ.

## What you can do

| Feature | Example |
| --- | --- |
| Track simple completion | Finish a portfolio website |
| Track a numeric target | Read 12 books or save $3,000 |
| Repeat a goal | Take a daily walk or exercise each week |
| Set a target date and reminder | Finish a project by Friday |
| Organize goals with tags | Group goals under Fitness or Learning |
| Review progress | See recorded changes and your current streak |

Numeric goals support preset or custom units, a step size, and custom progress adjustments. Recurring goals can repeat daily, weekly, monthly, or yearly.

## How it works

```mermaid
flowchart TD
    Create["Create a goal"] --> Track["Record progress"]
    Track --> Review["Review history and streaks"]
```

Start in the goals list. Search, sort, or hide completed goals to find what you need. Open a goal to record progress, edit its details, or review its history. You can delete goals and history entries individually or in bulk.

On iPad, the list and goal detail can appear side by side. External keyboards support shortcuts for common actions; see [Keyboard Shortcuts](Keyboard-Shortcuts).

## Storage and privacy

Goals are saved on your device and configured to sync through your private iCloud account. Moku needs no separate account and includes no third-party analytics, advertising, or tracking.

Reminders are local notifications. Tapping one opens its goal. Each device schedules its own reminders from the saved goal settings.

## Current limits

- Requires **iOS 26.4 or later**; the interface is currently **English only**.
- Reminders default to **9 AM**. Recurring reminders fire on the first day of each period and continue even when that period's goal is complete.
- Recurrence and target dates are separate choices: a recurring goal cannot also have a target date in the form.
- Custom weekdays, widgets, Shortcuts actions, and data export/import are not available in this revision.

The project app version is **1.3.0**.

## Learn more

- [Architecture](Architecture) — how the app is built and where its main logic lives.
- [Notifications and Reminders](Notifications-and-Reminders) — reminder behavior and troubleshooting.
- [App Store Screenshots](App-Store-Screenshots) and [Releases](Releases) — development workflows.
- [README](https://github.com/samyanez94/GoalTracker#readme), [Support](https://github.com/samyanez94/GoalTracker/blob/main/docs/support.md), and [Privacy policy](https://github.com/samyanez94/GoalTracker/blob/main/docs/privacy.md).
