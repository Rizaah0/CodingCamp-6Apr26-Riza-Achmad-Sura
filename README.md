# Requirements Document

## Introduction

A personal dashboard web app built with HTML, CSS, and Vanilla JavaScript. It runs entirely in the browser with no backend — all data is persisted via the Local Storage API. The dashboard provides a greeting with time/date, a configurable focus (Pomodoro) timer, a to-do list, and quick-access links. It also supports light/dark mode theming and a custom user name in the greeting.

## Glossary

- **Dashboard**: The single-page web application that hosts all widgets.
- **Timer**: The focus countdown timer widget (Pomodoro-style).
- **TodoList**: The to-do list widget that manages tasks.
- **Task**: A single to-do item stored in the TodoList.
- **QuickLinks**: The widget that stores and displays user-defined shortcut links.
- **Link**: A single quick-access URL entry in QuickLinks.
- **Storage**: The browser's Local Storage API used for all persistence.
- **ThemeManager**: The component responsible for applying and persisting the light/dark theme.
- **GreetingWidget**: The component that displays the current time, date, and personalized greeting.
- **User**: The person using the Dashboard in a browser.

---

## Requirements

### Requirement 1: Greeting Widget

**User Story:** As a user, I want to see the current time, date, and a greeting based on the time of day, so that I have an at-a-glance overview when I open the dashboard.

#### Acceptance Criteria

1. THE GreetingWidget SHALL display the current time in HH:MM format, updated every minute.
2. THE GreetingWidget SHALL display the current date in a human-readable format (e.g., "Sunday, 6 April 2025").
3. WHEN the current hour is between 05:00 and 11:59, THE GreetingWidget SHALL display the greeting "Good Morning".
4. WHEN the current hour is between 12:00 and 17:59, THE GreetingWidget SHALL display the greeting "Good Afternoon".
5. WHEN the current hour is between 18:00 and 20:59, THE GreetingWidget SHALL display the greeting "Good Evening".
6. WHEN the current hour is between 21:00 and 04:59, THE GreetingWidget SHALL display the greeting "Good Night".

---

### Requirement 2: Custom Name in Greeting

**User Story:** As a user, I want to set my name so that the greeting addresses me personally.

#### Acceptance Criteria

1. THE GreetingWidget SHALL display an input field or prompt that allows the User to enter a custom name.
2. WHEN the User submits a non-empty name, THE GreetingWidget SHALL display the greeting with the name appended (e.g., "Good Morning, Riza").
3. WHEN the User submits a name, THE Storage SHALL persist the name so it is restored on the next page load.
4. WHEN the Dashboard loads and a saved name exists in Storage, THE GreetingWidget SHALL display the saved name without prompting the User again.
5. IF the User submits an empty name, THEN THE GreetingWidget SHALL retain the previously saved name and not update the display.

---

### Requirement 3: Focus Timer

**User Story:** As a user, I want a countdown focus timer so that I can manage my work sessions using the Pomodoro technique.

#### Acceptance Criteria

1. THE Timer SHALL display a countdown in MM:SS format.
2. WHEN the Dashboard loads, THE Timer SHALL initialize with the saved duration from Storage, or default to 25 minutes if no saved duration exists.
3. WHEN the User clicks the Start button, THE Timer SHALL begin counting down one second at a time.
4. WHEN the User clicks the Stop button, THE Timer SHALL pause the countdown at the current remaining time.
5. WHEN the User clicks the Reset button, THE Timer SHALL reset the countdown to the configured duration.
6. WHEN the countdown reaches 00:00, THE Timer SHALL stop automatically and notify the User with a browser alert or audio cue.
7. WHILE the Timer is counting down, THE Timer SHALL disable the Start button and enable the Stop button.
8. WHILE the Timer is paused or reset, THE Timer SHALL enable the Start button and disable the Stop button.

---

### Requirement 4: Configurable Pomodoro Duration

**User Story:** As a user, I want to change the focus timer duration so that I can adapt it to my preferred work session length.

#### Acceptance Criteria

1. THE Timer SHALL provide an input control that allows the User to set a custom duration in whole minutes (minimum 1 minute, maximum 120 minutes).
2. WHEN the User sets a new duration, THE Storage SHALL persist the new duration value.
3. WHEN the User sets a new duration, THE Timer SHALL reset the countdown to the new duration immediately.
4. IF the User enters a value outside the range of 1 to 120 minutes, THEN THE Timer SHALL reject the input and retain the current duration.

---

### Requirement 5: To-Do List

**User Story:** As a user, I want to manage a list of tasks so that I can track what I need to do.

#### Acceptance Criteria

1. THE TodoList SHALL display all saved tasks loaded from Storage on page load.
2. WHEN the User submits a non-empty task name, THE TodoList SHALL add the new Task to the list and persist it to Storage.
3. IF the User submits an empty task name, THEN THE TodoList SHALL not add a Task and SHALL display an inline validation message.
4. WHEN the User clicks the edit button on a Task, THE TodoList SHALL allow the User to modify the task name inline.
5. WHEN the User confirms an edit, THE TodoList SHALL update the Task in the list and persist the change to Storage.
6. WHEN the User clicks the complete button on a Task, THE TodoList SHALL toggle the Task's done state and persist the change to Storage.
7. WHEN the User clicks the delete button on a Task, THE TodoList SHALL remove the Task from the list and persist the change to Storage.

---

### Requirement 6: Prevent Duplicate Tasks

**User Story:** As a user, I want the to-do list to block duplicate entries so that my task list stays clean and unambiguous.

#### Acceptance Criteria

1. WHEN the User submits a task name that already exists in the TodoList (case-insensitive comparison), THE TodoList SHALL reject the new Task.
2. WHEN a duplicate task is rejected, THE TodoList SHALL display an inline message indicating the task already exists.
3. WHEN the User edits a Task to a name that already exists in the TodoList (case-insensitive, excluding the Task being edited), THE TodoList SHALL reject the edit and display an inline duplicate warning.

---

### Requirement 7: Quick Links

**User Story:** As a user, I want to save and access my favorite websites quickly so that I can navigate to them with one click.

#### Acceptance Criteria

1. THE QuickLinks SHALL display all saved links loaded from Storage on page load.
2. WHEN the User submits a link name and a valid URL, THE QuickLinks SHALL add the new Link to the list and persist it to Storage.
3. WHEN the User clicks a Link, THE QuickLinks SHALL open the URL in a new browser tab.
4. WHEN the User clicks the delete button on a Link, THE QuickLinks SHALL remove the Link from the list and persist the change to Storage.
5. IF the User submits a link with an empty name or an invalid URL format, THEN THE QuickLinks SHALL reject the input and display an inline validation message.

---

### Requirement 8: Light / Dark Mode

**User Story:** As a user, I want to toggle between light and dark themes so that I can use the dashboard comfortably in different lighting conditions.

#### Acceptance Criteria

1. THE ThemeManager SHALL provide a toggle control (e.g., a button or switch) visible on the Dashboard at all times.
2. WHEN the User activates the toggle, THE ThemeManager SHALL switch the Dashboard between light and dark visual themes.
3. WHEN the theme is changed, THE Storage SHALL persist the selected theme.
4. WHEN the Dashboard loads, THE ThemeManager SHALL apply the theme saved in Storage, or default to the light theme if no preference is saved.

---

### Requirement 9: Data Persistence

**User Story:** As a user, I want my data to be saved automatically so that I don't lose my tasks, links, or settings when I close or refresh the browser.

#### Acceptance Criteria

1. THE Storage SHALL persist all Task entries, Link entries, the custom name, the timer duration, and the selected theme.
2. WHEN the Dashboard loads, THE Dashboard SHALL restore all data from Storage before rendering any widget.
3. IF Storage is unavailable or returns a parse error, THEN THE Dashboard SHALL initialize each widget with its default empty or default state without throwing an unhandled error.

---

### Requirement 10: Browser Compatibility and Performance

**User Story:** As a user, I want the dashboard to load fast and work in any modern browser so that I can use it reliably.

#### Acceptance Criteria

1. THE Dashboard SHALL load and render all widgets within 2 seconds on a standard broadband connection.
2. THE Dashboard SHALL function correctly in the latest stable versions of Chrome, Firefox, Edge, and Safari.
3. THE Dashboard SHALL use only HTML, CSS, and Vanilla JavaScript with no external frameworks or libraries.
4. THE Dashboard SHALL use exactly one CSS file located in the `css/` directory and exactly one JavaScript file located in the `js/` directory.
5. WHEN the User interacts with any widget (add, delete, toggle, start timer), THE Dashboard SHALL reflect the change in the UI within 100ms.
# Design Document: Personal Dashboard

## Overview

A single-page personal dashboard that runs entirely in the browser. No server, no build step, no frameworks — just `index.html`, one CSS file, and one JS file. All state is persisted to `localStorage`. The page renders five widgets: Greeting, Focus Timer, To-Do List, Quick Links, and a Theme toggle.

The architecture is a simple module pattern inside a single JS file. Each widget is represented by a plain-object module with `init()`, `render()`, and storage helpers. A central `Storage` utility wraps `localStorage` with safe JSON parse/stringify. A `ThemeManager` module handles the `data-theme` attribute on `<html>`.

---

## Architecture

```mermaid
graph TD
    HTML[index.html] --> CSS[css/style.css]
    HTML --> JS[js/app.js]

    subgraph js/app.js
        Storage["Storage (localStorage wrapper)"]
        ThemeManager
        GreetingWidget
        TimerWidget
        TodoList
        QuickLinks
        Storage --> ThemeManager
        Storage --> GreetingWidget
        Storage --> TimerWidget
        Storage --> TodoList
        Storage --> QuickLinks
    end
```

**Startup sequence:**

1. `DOMContentLoaded` fires.
2. `Storage.load()` reads all keys from `localStorage`.
3. Each module's `init()` is called in order: `ThemeManager`, `GreetingWidget`, `TimerWidget`, `TodoList`, `QuickLinks`.
4. `GreetingWidget` starts a `setInterval` to refresh time every 60 seconds.

---

## Components and Interfaces

### Storage

```js
Storage = {
  get(key, fallback),      // JSON.parse with try/catch; returns fallback on error
  set(key, value),         // JSON.stringify; silently ignores write errors
  KEYS: {
    THEME, NAME, TIMER_DURATION, TASKS, LINKS
  }
}
```

### ThemeManager

```js
ThemeManager = {
  init(),     // reads Storage.get(KEYS.THEME, 'light'), applies to <html data-theme>
  toggle()    // flips theme, persists
}
```

### GreetingWidget

```js
GreetingWidget = {
  init(),           // reads saved name, starts clock interval
  setName(name),    // validates non-empty, persists, re-renders
  getGreeting(hour) // pure function: hour → greeting string
}
```

### TimerWidget

```js
TimerWidget = {
  init(),             // loads saved duration, renders initial state
  start(),            // begins setInterval countdown
  stop(),             // clears interval, updates button states
  reset(),            // resets remaining to configured duration
  setDuration(mins),  // validates 1–120, persists, resets
  onComplete()        // fires alert/audio, stops timer
}
```

### TodoList

```js
TodoList = {
  init(),                    // loads tasks from Storage, renders list
  addTask(name),             // validates non-empty + no duplicate, persists
  editTask(id, newName),     // validates non-empty + no duplicate (excluding self), persists
  toggleTask(id),            // flips done state, persists
  deleteTask(id),            // removes by id, persists
  isDuplicate(name, excludeId) // case-insensitive check
}
```

### QuickLinks

```js
QuickLinks = {
  init(),              // loads links from Storage, renders list
  addLink(name, url),  // validates name non-empty + URL format, persists
  deleteLink(id),      // removes by id, persists
  isValidUrl(url)      // returns boolean
}
```

---

## Data Models

All data lives in `localStorage` as JSON strings under fixed keys.

### Theme

```
localStorage["pd_theme"] = "light" | "dark"
```

### User Name

```
localStorage["pd_name"] = "<string>"
```

### Timer Duration

```
localStorage["pd_timer_duration"] = <integer, 1–120>
```

### Tasks

```
localStorage["pd_tasks"] = JSON array of Task objects

Task {
  id:   string   // crypto.randomUUID() or Date.now().toString()
  name: string   // trimmed, non-empty
  done: boolean
}
```

### Links

```
localStorage["pd_links"] = JSON array of Link objects

Link {
  id:   string  // crypto.randomUUID() or Date.now().toString()
  name: string  // trimmed, non-empty
  url:  string  // must pass URL validation
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Greeting maps every hour to exactly one greeting

*For any* integer hour in [0, 23], `GreetingWidget.getGreeting(hour)` SHALL return exactly one of "Good Morning", "Good Afternoon", "Good Evening", or "Good Night", and the four ranges SHALL be exhaustive and non-overlapping.

**Validates: Requirements 1.3, 1.4, 1.5, 1.6**

---

### Property 2: Storage round-trip preserves data

*For any* serializable value written via `Storage.set(key, value)`, reading it back with `Storage.get(key, null)` SHALL return a value deeply equal to the original.

**Validates: Requirements 9.1**

---

### Property 3: Timer duration validation rejects out-of-range values

*For any* integer input outside [1, 120], `TimerWidget.setDuration()` SHALL reject the value and leave the current duration unchanged.

**Validates: Requirements 4.4**

---

### Property 4: Timer duration validation accepts in-range values

*For any* integer input in [1, 120], `TimerWidget.setDuration()` SHALL accept the value, persist it, and reset the countdown to that duration.

**Validates: Requirements 4.1, 4.2, 4.3**

---

### Property 5: Adding a task grows the list by one

*For any* task list state and any valid (non-empty, non-duplicate) task name, calling `TodoList.addTask(name)` SHALL increase the task count by exactly one and the new task SHALL appear in the list.

**Validates: Requirements 5.2**

---

### Property 6: Whitespace-only and empty task names are rejected

*For any* string composed entirely of whitespace characters (including the empty string), `TodoList.addTask()` SHALL reject it and leave the task list unchanged.

**Validates: Requirements 5.3**

---

### Property 7: Duplicate task names are rejected (case-insensitive)

*For any* task list containing a task with name N, submitting a new task whose name equals N under case-insensitive comparison SHALL be rejected and the list SHALL remain unchanged.

**Validates: Requirements 6.1, 6.2**

---

### Property 8: Editing a task to a duplicate name is rejected

*For any* task list containing tasks A and B, editing task A's name to match task B's name (case-insensitive) SHALL be rejected and task A's name SHALL remain unchanged.

**Validates: Requirements 6.3**

---

### Property 9: Deleting a task removes exactly that task

*For any* task list and any task id present in the list, calling `TodoList.deleteTask(id)` SHALL reduce the task count by exactly one and the deleted task SHALL no longer appear in the list.

**Validates: Requirements 5.7**

---

### Property 10: Toggle task done state is idempotent over two applications

*For any* task, toggling its done state twice SHALL return it to its original done state.

**Validates: Requirements 5.6**

---

### Property 11: Valid URL accepted, invalid URL rejected

*For any* string that is a well-formed absolute URL (http/https), `QuickLinks.isValidUrl()` SHALL return true; for any string that is not a valid URL, it SHALL return false.

**Validates: Requirements 7.5**

---

### Property 12: Adding a link grows the list by one

*For any* quick-links list state and any valid (non-empty name, valid URL) link, calling `QuickLinks.addLink()` SHALL increase the link count by exactly one.

**Validates: Requirements 7.2**

---

## Error Handling

| Scenario | Behavior |
|---|---|
| `localStorage` unavailable (private mode, quota exceeded) | `Storage.set` silently swallows the error; `Storage.get` returns the provided fallback |
| `localStorage` value is corrupt JSON | `Storage.get` catches `JSON.parse` error and returns the fallback |
| Timer duration input is non-numeric or out of range | `TimerWidget.setDuration` rejects and shows inline validation message |
| Task name is empty or whitespace | `TodoList.addTask` / `editTask` rejects and shows inline validation message |
| Duplicate task name | `TodoList.addTask` / `editTask` rejects and shows inline duplicate warning |
| Link name empty or URL invalid | `QuickLinks.addLink` rejects and shows inline validation message |
| Timer reaches 00:00 | `TimerWidget.onComplete` fires `window.alert` (or `AudioContext` beep), stops interval |

---

## Testing Strategy

This project is pure Vanilla JS with no build tooling, so tests run directly in the browser or via a lightweight test runner (e.g., **Vitest** with jsdom, or plain Node.js with a minimal harness). Property-based tests use **fast-check**.

### Unit Tests (example-based)

Focus on concrete scenarios and edge cases:

- `getGreeting(hour)` returns correct string for boundary hours (0, 5, 12, 18, 21, 23).
- `Storage.get` returns fallback when key is absent.
- `Storage.get` returns fallback when stored value is malformed JSON.
- `TimerWidget.setDuration(0)` and `setDuration(121)` are rejected.
- `TodoList.addTask("")` and `addTask("   ")` are rejected.
- `QuickLinks.isValidUrl("not-a-url")` returns false; `isValidUrl("https://example.com")` returns true.
- Theme defaults to `"light"` when no preference is stored.

### Property-Based Tests (fast-check, minimum 100 iterations each)

Each test is tagged with the property it validates.

```
// Feature: personal-dashboard, Property 1: Greeting maps every hour to exactly one greeting
fc.assert(fc.property(fc.integer({min:0, max:23}), hour => {
  const g = GreetingWidget.getGreeting(hour);
  return ["Good Morning","Good Afternoon","Good Evening","Good Night"].includes(g);
}), { numRuns: 100 });

// Feature: personal-dashboard, Property 2: Storage round-trip preserves data
// Feature: personal-dashboard, Property 3: Timer duration rejects out-of-range
// Feature: personal-dashboard, Property 4: Timer duration accepts in-range
// Feature: personal-dashboard, Property 5: Adding a task grows the list by one
// Feature: personal-dashboard, Property 6: Whitespace/empty task names rejected
// Feature: personal-dashboard, Property 7: Duplicate task names rejected (case-insensitive)
// Feature: personal-dashboard, Property 8: Editing to duplicate name rejected
// Feature: personal-dashboard, Property 9: Deleting a task removes exactly that task
// Feature: personal-dashboard, Property 10: Toggle done state is idempotent over two applications
// Feature: personal-dashboard, Property 11: Valid URL accepted, invalid URL rejected
// Feature: personal-dashboard, Property 12: Adding a link grows the list by one
```

### Integration / Smoke Tests

- Page loads without JS errors in Chrome, Firefox, Edge, Safari.
- All widgets render within 2 seconds (manual or Lighthouse audit).
- `localStorage` keys are written after each user action.
- Theme persists across page reload.
- Name persists across page reload.
- Timer duration persists across page reload.
# Implementation Plan: Personal Dashboard

## Overview

Implement a single-page personal dashboard using plain HTML, CSS, and Vanilla JavaScript. No build tools or frameworks. All state persists to `localStorage`. The implementation follows the module pattern defined in the design, wiring up five widgets: Greeting, Focus Timer, To-Do List, Quick Links, and Theme toggle.

## Tasks

- [x] 1. Scaffold project structure and HTML shell
  - Create `index.html` with semantic layout: header (greeting + theme toggle), main grid (timer, todo, quick links)
  - Create `css/style.css` with CSS custom properties for light/dark themes (`[data-theme="dark"]`)
  - Create `js/app.js` with `DOMContentLoaded` entry point and module stubs
  - _Requirements: 10.3, 10.4_

- [x] 2. Implement Storage utility
  - [x] 2.1 Implement `Storage` module with `get(key, fallback)` and `set(key, value)`
    - `get` uses `JSON.parse` wrapped in try/catch, returns fallback on any error
    - `set` uses `JSON.stringify` wrapped in try/catch, silently swallows errors
    - Define `Storage.KEYS`: `THEME`, `NAME`, `TIMER_DURATION`, `TASKS`, `LINKS`
    - _Requirements: 9.1, 9.3_
  - [ ]* 2.2 Write property test for Storage round-trip (Property 2)
    - **Property 2: Storage round-trip preserves data**
    - **Validates: Requirements 9.1**
    - Use `fc.anything()` to generate arbitrary serializable values, assert `Storage.get` after `Storage.set` returns deeply equal value

- [x] 3. Implement ThemeManager
  - [x] 3.1 Implement `ThemeManager.init()` and `ThemeManager.toggle()`
    - `init()` reads `Storage.get(KEYS.THEME, 'light')`, sets `document.documentElement.dataset.theme`
    - `toggle()` flips between `'light'` and `'dark'`, persists via `Storage.set`, updates attribute
    - Wire toggle button click handler in `DOMContentLoaded`
    - _Requirements: 8.1, 8.2, 8.3, 8.4_

- [x] 4. Implement GreetingWidget
  - [x] 4.1 Implement `GreetingWidget.getGreeting(hour)` pure function
    - Returns `"Good Morning"` for hours 5–11, `"Good Afternoon"` for 12–17, `"Good Evening"` for 18–20, `"Good Night"` for 21–23 and 0–4
    - _Requirements: 1.3, 1.4, 1.5, 1.6_
  - [ ]* 4.2 Write property test for greeting hour mapping (Property 1)
    - **Property 1: Greeting maps every hour to exactly one greeting**
    - **Validates: Requirements 1.3, 1.4, 1.5, 1.6**
    - Use `fc.integer({min:0, max:23})`, assert result is one of the four valid strings
  - [x] 4.3 Implement `GreetingWidget.init()`, `setName(name)`, and clock interval
    - `init()` loads saved name from Storage, renders time/date/greeting, starts `setInterval` every 60 seconds
    - `setName(name)` validates non-empty after trim, persists, re-renders greeting line
    - Display time in HH:MM, date in human-readable format (e.g., "Sunday, 6 April 2025")
    - _Requirements: 1.1, 1.2, 2.1, 2.2, 2.3, 2.4, 2.5_

- [x] 5. Checkpoint — Ensure Storage, ThemeManager, and GreetingWidget tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Implement TimerWidget
  - [x] 6.1 Implement `TimerWidget.setDuration(mins)` with validation
    - Accepts integers in [1, 120]; rejects anything outside that range with an inline validation message
    - On accept: persists via Storage, resets countdown to new duration
    - _Requirements: 4.1, 4.2, 4.3, 4.4_
  - [ ]* 6.2 Write property test for timer duration rejects out-of-range (Property 3)
    - **Property 3: Timer duration validation rejects out-of-range values**
    - **Validates: Requirements 4.4**
    - Use `fc.integer().filter(n => n < 1 || n > 120)`, assert duration unchanged after call
  - [ ]* 6.3 Write property test for timer duration accepts in-range (Property 4)
    - **Property 4: Timer duration validation accepts in-range values**
    - **Validates: Requirements 4.1, 4.2, 4.3**
    - Use `fc.integer({min:1, max:120})`, assert duration updated and countdown reset
  - [x] 6.4 Implement `TimerWidget.init()`, `start()`, `stop()`, `reset()`, and `onComplete()`
    - `init()` loads saved duration (default 25), renders MM:SS display
    - `start()` begins `setInterval` decrementing every second, disables Start, enables Stop
    - `stop()` clears interval, enables Start, disables Stop
    - `reset()` clears interval, restores remaining to configured duration, enables Start, disables Stop
    - `onComplete()` fires `window.alert` or `AudioContext` beep, calls `stop()`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8_

- [x] 7. Implement TodoList
  - [x] 7.1 Implement `TodoList.isDuplicate(name, excludeId)` and `addTask(name)`
    - `isDuplicate` does case-insensitive comparison against all tasks (excluding `excludeId` if provided)
    - `addTask` trims name, rejects empty/whitespace with inline message, rejects duplicates with inline message, otherwise appends task `{id, name, done:false}` and persists
    - _Requirements: 5.2, 5.3, 6.1, 6.2_
  - [ ]* 7.2 Write property test for adding a task grows list by one (Property 5)
    - **Property 5: Adding a task grows the list by exactly one**
    - **Validates: Requirements 5.2**
    - Use `fc.string().filter(s => s.trim().length > 0)` for unique names, assert count increases by 1
  - [ ]* 7.3 Write property test for whitespace/empty task names rejected (Property 6)
    - **Property 6: Whitespace-only and empty task names are rejected**
    - **Validates: Requirements 5.3**
    - Use `fc.stringOf(fc.constantFrom(' ', '\t', '\n'))`, assert list unchanged after call
  - [ ]* 7.4 Write property test for duplicate task names rejected (Property 7)
    - **Property 7: Duplicate task names are rejected (case-insensitive)**
    - **Validates: Requirements 6.1, 6.2**
    - Add a task, then attempt to add same name in varied casing, assert list count unchanged
  - [x] 7.5 Implement `TodoList.editTask(id, newName)`
    - Trims name, rejects empty, rejects duplicate excluding self, updates task name, persists
    - _Requirements: 5.4, 5.5, 6.3_
  - [ ]* 7.6 Write property test for editing to duplicate name rejected (Property 8)
    - **Property 8: Editing a task to a duplicate name is rejected**
    - **Validates: Requirements 6.3**
    - Create two tasks A and B, attempt to edit A to B's name (varied casing), assert A's name unchanged
  - [x] 7.7 Implement `TodoList.toggleTask(id)` and `deleteTask(id)`
    - `toggleTask` flips `done` boolean, persists
    - `deleteTask` removes task by id, persists
    - _Requirements: 5.6, 5.7_
  - [ ]* 7.8 Write property test for delete removes exactly that task (Property 9)
    - **Property 9: Deleting a task removes exactly that task**
    - **Validates: Requirements 5.7**
    - Use arbitrary task list, delete one by id, assert count decreases by 1 and id absent
  - [ ]* 7.9 Write property test for toggle done is idempotent over two applications (Property 10)
    - **Property 10: Toggle task done state is idempotent over two applications**
    - **Validates: Requirements 5.6**
    - Toggle a task twice, assert `done` equals original value
  - [x] 7.10 Implement `TodoList.init()` and full render/DOM wiring
    - `init()` loads tasks from Storage, renders list with edit/complete/delete buttons
    - Wire add-task form submit, inline edit confirm, toggle, and delete handlers
    - _Requirements: 5.1, 5.4, 5.5_

- [x] 8. Checkpoint — Ensure TodoList tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 9. Implement QuickLinks
  - [x] 9.1 Implement `QuickLinks.isValidUrl(url)` and `addLink(name, url)`
    - `isValidUrl` uses `new URL(url)` in try/catch, returns true only for `http:` or `https:` protocols
    - `addLink` validates non-empty name and valid URL, rejects with inline message otherwise, appends `{id, name, url}` and persists
    - _Requirements: 7.2, 7.5_
  - [ ]* 9.2 Write property test for valid URL accepted, invalid URL rejected (Property 11)
    - **Property 11: Valid URL accepted, invalid URL rejected**
    - **Validates: Requirements 7.5**
    - Use `fc.webUrl()` for valid URLs (assert true) and `fc.string()` filtered to non-URLs (assert false)
  - [ ]* 9.3 Write property test for adding a link grows list by one (Property 12)
    - **Property 12: Adding a link grows the list by exactly one**
    - **Validates: Requirements 7.2**
    - Use valid name + URL, assert link count increases by 1
  - [x] 9.4 Implement `QuickLinks.deleteLink(id)` and `QuickLinks.init()`
    - `deleteLink` removes link by id, persists
    - `init()` loads links from Storage, renders list; each link opens in new tab (`target="_blank" rel="noopener"`)
    - Wire add-link form submit and delete handlers
    - _Requirements: 7.1, 7.3, 7.4_

- [x] 10. Wire all modules in `DOMContentLoaded` and finalize CSS
  - Call `ThemeManager.init()`, `GreetingWidget.init()`, `TimerWidget.init()`, `TodoList.init()`, `QuickLinks.init()` in order
  - Apply responsive grid layout in `css/style.css` so all widgets are visible without horizontal scroll
  - Ensure UI changes reflect within 100ms of user interaction
  - _Requirements: 9.2, 10.1, 10.2, 10.5_

- [x] 11. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Property tests use **fast-check** (`fc`) and should run via Vitest with jsdom (`vitest --run`)
- Each property test is tagged with its property number and the requirements it validates
- All modules are plain objects inside `js/app.js`; no bundler or transpiler needed

