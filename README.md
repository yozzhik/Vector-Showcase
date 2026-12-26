# Vector

**From ideas to actionable plans.**

Vector is an independent productivity application that brings project planning, task management, notes, and schedules into one focused workspace. It is designed for people who manage multiple projects and want to keep their work organized without switching between separate tools.

**Development status:** a working HTML/JavaScript prototype exists. A native Flutter/Dart implementation for Windows is in active development, with preview builds already available.

[Explore preview releases](https://github.com/yozzhik/Vector-Releases/releases) · [Technical overview](#architecture) · [Migration status](#migration-status)

![Vector's native Flutter project board with sample tasks in three status columns](assets/project-board.png)

*Actual Flutter development screenshot using sample data. The current interface is shown in Russian; this overview is written in English.*

## What Vector does

Vector organizes work around projects rather than treating every task as an isolated item.

| Area | Purpose |
| --- | --- |
| Overview | See upcoming work, overdue tasks, events, and priorities; capture new tasks quickly. |
| Projects | Organize projects and optional subprojects into stages, task groups, tasks, and subtasks. |
| Task workspace | Switch between lists, a Kanban-style board, and a project calendar. Inspect deadlines, assignees, priorities, and progress. |
| Roadmaps | Break a project into stages, organize related tasks, and track completion. |
| Laboratory | Keep project notes and materials alongside the work they support. The original prototype also contains linked notes, attachments, and a relationship graph. |
| Events and priorities | Schedule activities and connect higher-level priorities to projects, lists, and individual tasks. |
| Custom views | Create shortcuts to specific notes, task collections, calendars, or projects. |
| Workspaces | Keep separate sets of work and manage local data through JSON import, export, and recovery. |

The guiding design principle is **functional minimalism**: a compact, consistent interface with direct navigation, clear hierarchy, and minimal visual noise.

## A closer look

| Project planning | Project calendar |
| --- | --- |
| ![Flutter project task list with stage tabs and progress](assets/project-tasks.png) | ![Flutter project calendar](assets/project-calendar.png) |
| Track stages, groups, tasks, and completion in one view. | View dates in the context of a specific project. |

## Architecture

The original HTML/CSS/JavaScript application serves as the behavioral and visual reference. The current Windows application is a native Flutter implementation, not a WebView wrapper.

```mermaid
flowchart TD
    A["Flutter UI · navigation and theme"] --> B["Feature modules · projects, tasks, notes, calendar"]
    B --> C["Domain operations · progress, parsing, task rules"]
    B --> D["Workspace document and persistence"]
    C --> D
    D --> E["Local JSON · queued writes, backups, recovery"]
    A --> F["Windows integration · file selection and updates"]
```

- **UI:** native Flutter widgets, feature-oriented modules, shared palette, workspace navigation, and keyboard-driven interactions.
- **Domain:** reusable Dart operations for task metrics, quick-entry parsing, note markup, calendar ranges, and linked priorities.
- **Data:** versioned JSON documents compatible with the original format; queued writes, migration backups, import/export, and recovery from damaged data.
- **Platform:** Windows desktop is the current target. Native file selection and an update mechanism are integrated into the application.
- **Quality:** unit, widget, and Windows integration tests, CI release builds, and visual comparisons against the original application.

The architecture is evolving incrementally. This is a local-data-first design, not a claim that the current application provides encrypted storage, end-to-end synchronization, or complete multi-device support.

## Migration status

Snapshot: **26 December 2026**.

The immediate objective is feature and design parity with the existing prototype, not a redesign or an expansion of the feature set.

| Area | Current Flutter implementation | Remaining work |
| --- | --- | --- |
| Data foundation | JSON migration, workspace switching, import/export, queued saves, backups and recovery | Validate installed-app upgrades, rollback and old user data |
| Application shell and tasks | Overview, personal and household lists, participant view, task inspector, subtasks, comments, search and history | Finish appearance settings, interaction details and DPI parity |
| Projects | Catalog, subprojects, stages, groups, lists, board, calendar, filters and progress | Finish drag/reorder/undo acceptance and visual parity checks |
| Laboratory | Folder and note tree, editing, search, pinning and Markdown preview | Wiki-link navigation, backlinks, attachments, graph, Live Preview and split editor |
| Other sections | Linked priorities, local chat, calendar events, custom tabs | Remaining chat/network behavior, onboarding and settings |
| Distribution | Windows previews, installer and portable packages, updater | Full regression, release acceptance and upgrade/rollback validation |

The project records a successful checkpoint with **34 Flutter tests and 4 native Windows integration scenarios**, as well as a successful Windows release build. These are development results recorded on 26 December, not a guarantee of complete parity. The preview should not yet be treated as a finished replacement for the prototype.

### Visual parity

| Original HTML reference | Native Flutter preview |
| --- | --- |
| ![Original HTML project task list](assets/html-reference.png) | ![Native Flutter project task list](assets/project-tasks.png) |

These are real development screenshots with a synthetic project. The migration preserves the original workflow and visual identity while improving the implementation. Remaining spacing, iconography, and interaction differences are part of the acceptance process.

## Roadmap

### Immediate: complete the native Windows migration

1. Finish project interaction and visual parity.
2. Complete the Laboratory, including note links, file management and the editor.
3. Finish the remaining settings, onboarding and local/network workflows.
4. Validate data preservation, updates, rollback, responsiveness, and visual regression.
5. Produce a stable Windows release after acceptance.

### Future direction: connect everyday work to long-term goals

After parity, Vector may extend its planning model into a global view connecting goals, projects, problems being solved, milestones, expected outcomes, and actual results along a timeline. The aim is to make it possible to review progress and adjust the next steps without duplicating existing project data.

This is a product direction, not a shipped feature or a delivery commitment. Additional platform support can be evaluated once the Windows foundation is stable.

## Availability

Windows preview packages are available from the existing [Vector Releases repository](https://github.com/yozzhik/Vector-Releases/releases). Releases may contain incomplete functionality; use sample data or keep a separate backup when evaluating a preview.

The application source is currently private. This showcase documents the project and its progress; it is not an open-source distribution or a software license.
