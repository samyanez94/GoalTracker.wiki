# App Overview

Moku is a native iPhone and iPad app for personal goals and recurring habits. The Xcode project and repository are named **GoalTracker**; the customer-facing app name is **Moku**.

> Code snapshot: October 5, 2026 · [`255c49d`](https://github.com/samyanez94/GoalTracker/commit/255c49d217491a6dc63e138875c84b46eb9b9e36). This describes the repository implementation, not a guarantee of availability in the published App Store release.

## Product at a glance

| Area | Current implementation |
| --- | --- |
| Platforms | iPhone and iPad; iOS 26.4 or later |
| Project app version | 1.3.0 |
| Interface | SwiftUI with adaptive sidebar and detail navigation |
| Storage | SwiftData on device, configured for private iCloud sync |
| Account | No separate Moku account |
| Reminders | Local notifications through UserNotifications |
| Languages | English; user-facing strings use string catalogs |
| Analytics and advertising | No third-party analytics, advertising, or tracking in the documented app |

## Supported features

- **Goal creation and editing:** title, optional description, reusable tags, scheduling, and progress configuration.
- **Two progress types:** binary completion or measurable numeric progress, with a target, step size, and optional preset or custom unit.
- **Recurring goals:** daily, weekly, monthly, and yearly calendar periods. Completion and progress are evaluated within the current period.
- **Progress actions:** completion toggling, numeric increments and decrements, and custom signed adjustments.
- **History and streaks:** timestamped progress events, history review and deletion, and current streaks for recurring goals.
- **Target dates:** optional dates for one-time goals, relative date labels, and overdue indicators.
- **Organization:** search across goal titles, descriptions, and tags; sorting by creation date, target date, or name; ascending or descending order; completed-goal visibility; collapsible sections; and bulk deletion.
- **Reminders:** opt-in notifications, permission and scheduling feedback, retries, device-local reconciliation, and navigation from notification taps.
- **iPad and keyboard support:** adaptive split navigation and shortcuts for creating, finding, saving, and cancelling. See [Keyboard Shortcuts](Keyboard-Shortcuts).
- **Recovery:** save-failure alerts and a startup persistence recovery screen with retry and shareable diagnostics.

## Main user journey

```mermaid
flowchart TD
    List["Goals list"] --> Create["Create goal"]
    Create --> Configure["Choose progress, tags, and schedule"]
    Configure --> Save["Save goal"]
    Save --> List
    List --> Detail["Goal detail"]
    Detail --> Update["Complete or adjust progress"]
    Update --> Detail
    Detail --> History["Progress history"]
    Detail --> Edit["Edit goal"]
    Edit --> Save
    Notification["Notification tap"] --> Detail
```

The goals list separates pending and completed goals when completed goals are visible. Selecting a goal opens its detail; the detail exposes status or numeric progress, applicable streak information, and progress actions. On iPad, the list and detail can appear together. Create and edit forms are presented as sheets.

## Current boundaries

- Recurring goals use calendar cadence periods; there is no selected-weekday or every-N-days schedule in the current implementation.
- The form offers reminder toggles rather than a custom time picker. Reminders default to 9 AM; recurring reminders occur on the first day of each cadence period and continue after that period's goal is completed.
- The form makes recurrence and target dates mutually exclusive.
- There are no widget or Shortcuts/App Intents targets in the current project, and no goal-data export/import flow.
- Goal data can work locally; iCloud availability and propagation depend on the user's Apple account and device environment. Reminders are scheduled separately on each device.

## Related documentation

- [Architecture](Architecture) — components, ownership, models, write flow, and engineering boundaries.
- [Notifications and Reminders](Notifications-and-Reminders) — scheduling and reconciliation details.
- [App Store Screenshots](App-Store-Screenshots) — repeatable screenshot setup.
- [Releases](Releases) — release and versioning workflow.
- [README](https://github.com/samyanez94/GoalTracker#readme), [Support](https://github.com/samyanez94/GoalTracker/blob/main/docs/support.md), and [Privacy policy](https://github.com/samyanez94/GoalTracker/blob/main/docs/privacy.md).

## Maintenance

Update this page when a user-facing capability, platform requirement, or product boundary changes. Keep release-specific availability in release notes; update the snapshot revision when rechecking this overview against the code.
