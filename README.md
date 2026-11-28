# Dynamic Skill Tree Graph

A local-first, desktop-focused personal development tracker that models goals and habits as interactive Directed Acyclic Graphs (DAGs). Organized into a **Cluster → Branch → Node** taxonomy, each node tracks concrete tasks (`boolean`, `counter`, `streak`) whose completion dynamically unlocks downstream nodes—with zero backend dependencies and full keyboard-driven canvas navigation.

## Core Architecture

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Framework** | Next.js (App Router, `ssr: false`) | Client-rendered SPA shell with dynamic canvas loading to prevent server hydration |
| **Visual Canvas** | React Flow | Node/edge rendering, pan/zoom, drag interactions, and custom viewport controls |
| **Auto-Layout** | ELK.js (Web Worker) | Off-main-thread layered DAG layout computation |
| **State Management** | Zustand | Multi-store domain architecture (`graph`, `cluster`, `navigation`, `view`, `keymap`, `tabLock`, `fileSync`) |
| **Persistence & Durability** | Dexie.js (IndexedDB) + File System Access API | Fast local cache with versioned migrations, backed by human-readable JSON on disk |
| **UI & Command Palette** | Tailwind CSS, `cmdk`, `lucide-react` | Semantic CSS variable theming, portal-mounted command menu (`Cmd+K` / `Cmd+P`), and progressive-disclosure inspectors |

## Key Engineering & Design Decisions

- **Two-Tier Local-First Persistence:** Treats IndexedDB (via Dexie) as a fast local cache—with schema migrations and a transparent in-memory fallback when storage is unavailable (e.g., Incognito)—while the File System Access API write-behinds to a real JSON file on disk as the durable source of truth (with manual import/export fallback for unsupported browsers).
- **Unidirectional Data Flow (60 FPS Performance Boundary):** React Flow owns ephemeral per-frame drag coordinates so Zustand subscribers never re-render at 60 Hz. Final positions commit once on `onNodeDragStop`, triggering a 1000ms debounced IndexedDB write alongside a synchronous `visibilitychange` / `beforeunload` flush so closed tabs never lose recent edits.
- **Nonce-Guarded Async Worker Pipeline:** Graph payloads are stripped to primitives (`id`, `width`, `height`, `source`, `target`) before `postMessage` to minimize structured-clone overhead. Each ELK.js layout request mints a UUID nonce so out-of-order worker responses are silently discarded instead of overwriting newer edits.
- **Cross-Tab Concurrency Lock:** A `BroadcastChannel` election protocol (`PING` / `PONG` / `RELEASE`) detects active tabs on startup and locks secondary instances before store hydration, preventing silent last-write-wins corruption on IndexedDB.
- **Iterative Graph Algorithms & Ingestion:**
  - **Cycle Detection:** Implemented iteratively with an explicit stack array rather than recursion to prevent call-stack overflows on deep graphs, running both at edge creation and live on every keypress during Connect Mode.
  - **Stack-Based Markdown Parser:** Converts indented text into additive node/edge subgraphs while clamping indentation depth (`min(parsedDepth, previousDepth + 1)`) so malformed jumps cannot produce invalid hierarchies.
- **Modal Keyboard & Spatial Navigation:** Vim-inspired `VISUAL`, `EDIT`, and `CONNECT` modes bound directly to the canvas container, combining edge traversal with `atan2` ±45° cone-based spatial selection and progressive disclosure (single-click popover → side-panel inspector → context menu).
- **Derived State & Event-Sourced Stats:** Node states (`locked`, `available`, `completed`) are pure render-time derivations rather than stored flags, and an append-only per-day completion log drives streaks, heatmaps, and per-cluster progress metrics.

## Design Boundaries

- **Strictly Local-First:** Zero servers, accounts, or external databases; all state remains on the user's machine.
- **Desktop-Only Interaction Model:** Optimized for keyboard-first workflows; viewports under `768px` render a non-destructive CSS lockout overlay so active state is never unmounted.
