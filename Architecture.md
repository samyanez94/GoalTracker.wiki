# Architecture

GoalTracker is a SwiftUI application with SwiftData persistence, value-based progress logic, and a separate local-notification subsystem. Views read persisted goals through `@Query`; user write actions go through `GoalManager`. Observable objects own navigation, form drafts, persistence loading, reminder feedback, and keyboard state.

> Code snapshot: October 5, 2026 · [`255c49d`](https://github.com/samyanez94/GoalTracker/commit/255c49d217491a6dc63e138875c84b46eb9b9e36). This describes the repository implementation, not a guarantee of availability in the published App Store release.

## System map

```mermaid
flowchart TD
    App["GoalTrackerApp"] --> Persistence["GoalTrackerPersistence"]
    Persistence --> Container["SwiftData ModelContainer"]
    Persistence --> Recovery["Persistence recovery UI"]
    App --> Router["GoalNotificationRouter"]
    App --> Navigation["GoalNavigationView"]
    Container --> Navigation
    Navigation --> List["GoalListView"]
    Navigation --> Detail["GoalDetailView and history"]
    Navigation --> Coordinator["GoalReminderCoordinator"]
    List --> Manager["GoalManager"]
    Detail --> Manager
    Manager --> Context["SwiftData ModelContext"]
    Context --> Store["Local persistent store"]
    Store <--> Cloud["Private CloudKit database"]
    Manager --> Coordinator
    Coordinator --> Scheduler["GoalNotificationScheduler"]
    Scheduler --> Center["UNUserNotificationCenter"]
    Center --> Router
    Router --> List
```

CloudKit synchronizes persisted data. It does not synchronize pending local notification requests; each device reconciles those requests from the saved goal configuration.

## Components and ownership

| Component | Responsibility |
| --- | --- |
| `GoalTrackerApp` | Owns persistence and notification routing with `@State`; installs the notification delegate; chooses normal content or recovery UI. |
| `GoalTrackerPersistence` | Creates the model container and exposes ready/failed state; retries failed startup. |
| `GoalNavigationView` | Hosts `NavigationSplitView` and the detail `NavigationStack`; owns navigation, reminder coordinator, and keyboard state; initiates active-scene reminder reconciliation. |
| `GoalNavigationState` | Separates the selected goal UUID from destinations pushed within the detail column. Changing selection clears the detail path. |
| List, detail, form, and history views | Present data and collect user actions. `@Query` reads persisted models; `@Bindable` exposes observable state bindings. |
| `GoalFormState` | Holds draft values, validation, dirty-state detection, and conversion into `GoalFormData`. Schedule and progress drafts have separate value types. |
| `GoalManager` | Creates, edits, deletes, and updates progress; resolves tags; saves explicitly; restores state on failure; initiates reminder work after successful saves. It does not cache goals. |
| Progress value types | Validate numeric and binary history and calculate completion, values, and recurrence-period progress. |
| `GoalReminderCoordinator` | Maintains per-goal issue/retry state, serializes scheduling per goal, and reconciles permissions and pending requests. |
| `GoalNotificationScheduler` | Converts reminder state into notification requests, checks/requests authorization, and adds or cancels requests. A small protocol enables test doubles. |
| `GoalNotificationRouter` | Extracts the goal UUID from notification responses and exposes pending navigation intent. |

`@Observable` services and form state are explicitly `@MainActor`; the app target also uses Main Actor default isolation and Swift 6 language mode. Pure progress and recurrence types declare `nonisolated` where appropriate. SwiftData models and contexts stay on the main actor in the current design. The project uses async/await notification APIs where available, with delegate bridging for notification responses.

## Data model

Only **Goal** and **Tag** are persisted SwiftData model types. Progress, recurrence, reminders, units, and progress events are Codable values embedded in a goal, not separate persisted records.

```mermaid
flowchart LR
    Goal["Goal: SwiftData model"] <-->|"Optional many-to-many relationship"| Tag["Tag: SwiftData model"]
    Goal --> Progress["GoalProgress: Codable enum"]
    Goal --> Recurrence["Optional GoalRecurrence"]
    Goal --> Reminder["Optional GoalReminder"]
    Progress --> Outcome["OutcomeProgress"]
    Progress --> Measurable["MeasurableProgress"]
    Outcome --> Events["Embedded GoalProgressEvent array"]
    Measurable --> Events
    Measurable --> Unit["Optional GoalProgressUnit"]
```

- **Goal:** stable UUID, name, optional details and target date, creation timestamp, optional reminder and recurrence, progress, and optional tags.
- **Tag:** stable UUID, sanitized display name, normalized name for lookup, creation timestamp, and optional inverse goal relationship. Its relationship uses a nullify delete rule.
- **GoalProgressEvent:** UUID, signed delta, and timestamp. Numeric and binary progress derive current values from events.
- **OutcomeProgress:** evaluates binary completion; **MeasurableProgress** adds target value, step, and optional unit.
- **GoalRecurrence:** daily, weekly, monthly, or yearly cadence evaluated with a calendar. Event membership uses an inclusive start and exclusive end.

One-time goals evaluate all progress events. Recurring goals evaluate the active calendar period. A current streak includes consecutive completed periods; an incomplete current period allows the streak to begin with the previous period.

### Persistence configuration

`GoalTrackerSchemaV1` is the versioned baseline. `GoalTrackerMigrationPlan` currently contains that one schema and no migration stages. Production uses the private CloudKit container `iCloud.com.samuel.Moku`; test and screenshot containers use in-memory storage without CloudKit.

The persisted models have defaults or optional properties, optional relationships, and no uniqueness attributes. Tag normalization and reuse happen in application logic rather than a CloudKit uniqueness constraint.

### Important data boundary

Progress history is currently stored as one Codable value. Concurrent or stale cross-device writes can replace the entire event array; this limitation is explicitly documented in `GoalProgress.swift`. Separately persisted progress-event records are a future design option, not the present implementation. A change requires a new schema and a migration strategy that preserves existing histories.

## Write and error flow

```mermaid
sequenceDiagram
    actor User
    participant View
    participant Manager as GoalManager
    participant Context as ModelContext
    participant Coordinator as Reminder coordinator
    participant Center as Notification center
    User->>View: Save or update progress
    View->>Manager: Submit action
    Manager->>Context: Mutate and explicitly save
    alt Save succeeds
        Context-->>Manager: Saved
        Manager-->>View: Success
        Manager->>Coordinator: Start post-save reminder sync
        Coordinator->>Context: Fetch latest goal state
        Coordinator->>Center: Reconcile notification through scheduler
        Center-->>Coordinator: Outcome or error
        Coordinator-->>View: Observable reminder issue state
    else Save fails
        Context-->>Manager: Error
        Manager->>Context: Roll back
        Manager->>Manager: Restore captured goal state where applicable
        Manager-->>View: Throw save failure
        View-->>User: Show save-failure alert
    end
```

Saving goal data and scheduling a notification are separate operations. Notification failure does not undo a successful goal save. Retry operates on the latest saved goal and does not repeat its progress update. Post-save scheduling uses a main-actor task that can finish after the originating sheet disappears; it retains the model container for asynchronous fetches. Per-goal scheduling is serialized by `GoalReminderOperationQueue`.

Startup container failure takes a different path: the app presents `GoalPersistenceRecoveryView`, which offers retry and diagnostic sharing rather than continuing with an unavailable store.

## Navigation and notification routing

```mermaid
flowchart TD
    Sidebar["Sidebar selection"] --> Selection["selectedGoalID"]
    Tap["Notification response"] --> Router["Router pendingGoalId"]
    Router --> Resolve["GoalListView resolves goal UUID"]
    Resolve --> Selection
    Selection --> Detail["Selected goal detail"]
    Detail --> Path["Detail navigation path"]
    Path --> History["Progress history destination"]
    List["Goals list"] --> Create["Create sheet with NavigationStack"]
    Detail --> Edit["Edit sheet with NavigationStack"]
    Detail --> Update["Progress adjustment sheet"]
```

If notification intent arrives before its goal is available, the list checks again when queried goal IDs change. Successful routing exits bulk edit mode, dismisses list-owned presentations, selects the goal, clears the detail path, and consumes the pending UUID. Missing selected goals display an unavailable state. Bulk edit selection does not replace the selected detail goal.

## Reminders

Saved reminder intent is independent of device authorization. On active-scene transitions and relevant queried goal-state changes, the navigation root asks the coordinator to reconcile this device's pending requests. The scheduler compares identifiers, triggers, and content before replacing requests, and removes obsolete owned requests.

One-time reminders require a future fire date and an incomplete goal. Recurring reminders repeat at the cadence boundary, defaulting to 9 AM, and remain scheduled after completion. Read [Notifications and Reminders](Notifications-and-Reminders) for the detailed behavior and verification checklist.

## Source map

| Directory or file | Purpose |
| --- | --- |
| `GoalTracker/GoalTrackerApp.swift` | App entry point |
| `GoalTracker/Models/` | Goal/tag schema, scheduling values, sorting options, and progress logic |
| `GoalTracker/Helpers/` | Persistence, goal writes, search, sorting, notifications, and reminder coordination |
| `GoalTracker/Views/` | Navigation and feature folders for list, detail, form, history, keyboard support, and reminder feedback |
| `GoalTracker/Localization/` | App and Info.plist string catalogs |
| `GoalTracker/DebugSupport/` | DEBUG-only screenshot arguments, seeding, and container factory |
| `GoalTrackerTests/` | Swift Testing suites for model logic, persistence, manager actions, forms, navigation, search/sorting, and reminders |

## Verification and current engineering limits

On October 5, 2026, the reviewed revision built and its 245 test definitions passed on an iPhone 17 Pro Max simulator running iOS 26.5, with no failures or skips. This run does not establish live cross-device CloudKit correctness or complete visual/accessibility coverage.

Areas to revisit as the implementation evolves:

- Embedded progress-history conflict handling and migration to future schemas.
- Explicit invalidation of date-dependent UI across recurrence boundaries and significant time changes.
- Unsaved form protection on interactive sheet dismissal; currently the Cancel action checks dirty state.
- Repeated in-memory filtering/sorting and event scanning as goal and history counts grow.

These are implementation boundaries and review follow-ups, not shipped feature promises.

## Source references and maintenance

- [GoalTracker/GoalTrackerApp.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/GoalTrackerApp.swift)
- [GoalTracker/Models/GoalTrackerSchema.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Models/GoalTrackerSchema.swift)
- [GoalTracker/Models/Goal.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Models/Goal.swift)
- [GoalTracker/Models/Tag.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Models/Tag.swift)
- [GoalTracker/Models/Progress/GoalProgress.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Models/Progress/GoalProgress.swift)
- [GoalTracker/Helpers/GoalManager.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Helpers/GoalManager.swift)
- [GoalTracker/Views/GoalNavigationView.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Views/GoalNavigationView.swift)
- [GoalTracker/Helpers/Reminders/GoalReminderCoordinator.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Helpers/Reminders/GoalReminderCoordinator.swift)
- [GoalTracker/Helpers/Notifications/GoalNotificationScheduler.swift](https://github.com/samyanez94/GoalTracker/blob/255c49d217491a6dc63e138875c84b46eb9b9e36/GoalTracker/Helpers/Notifications/GoalNotificationScheduler.swift)

Update this guide alongside changes to state ownership, persisted models, navigation, or save/reminder behavior. Keep the diagrams aligned with those changes and refresh the snapshot revision. Detailed operational instructions belong in the linked specialist wiki pages.
