# Flocci Draw

**Fast infinite canvas for diagrams and live sketching.**

![Cover](cover.png)

- **Live App:** [https://draw.flocci.in](https://draw.flocci.in)
- **Documentation & Showcase:** [https://heyafsar.github.io/flocci-draw/](https://heyafsar.github.io/flocci-draw/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Pricing (Free to Start):** [https://account.flocci.in/plans](https://account.flocci.in/plans) (includes a 1,000-credit founder gift and 500 free monthly credits)

Flocci Draw is a fast, distraction-free infinite canvas built for developers, designers, and product teams who want to sketch architecture diagrams, wireframes, and system flows without fighting bloated whiteboard software.

---

## A Day Inside Flocci Draw

### Before: The Whiteboard Friction Loop

It is 9:15 AM. You are on a call and need to map out a new API flow before everyone forgets the edge cases. You open a traditional enterprise whiteboard tool. First comes the SSO redirect, then a "Create a Team" modal, then a template picker you did not ask for, then a sluggish canvas weighed down by sidebars, sticky-note upsells, and AI prompt popups. Five minutes in, your momentum is gone.

Or you try a barebones browser sketchpad. It loads fast, you spend forty minutes mapping out services and database tables, and then you need to share it with two engineers and a product manager. You end up exporting a static PNG, pasting it into chat, and watching it go stale the moment someone suggests a change.

### After: Instant Sketching, Live Sync, Zero Bloat

1. **09:15 AM - Zero-Login Instant Canvas:** You open [draw.flocci.in](https://draw.flocci.in). There is no login wall and no onboarding wizard. The infinite canvas is ready immediately. You drop in boxes, arrows, and labels in hand-drawn style, and your browser saves every stroke locally as you draw.
2. **09:22 AM - One-Click Cloud Import & Autosave:** You decide to keep this diagram long term. You click **Sign in with your Flocci account**. Your local sketch imports straight into your personal cloud workspace automatically, with 900ms debounced autosave and a clear sync status indicator (`Local`, `Saving`, `Saved`).
3. **09:25 AM - Live Multiplayer with Rotating Links:** You generate a rotating share link and drop it in your team call. Teammates join the room immediately. You see live cursors, presence avatars, and instant element updates. Stakeholders get read-only viewer access enforced at the server level, so nobody accidentally drags a box out of place.
4. **11:40 AM - Synced Inside Flocci Workspaces:** Later, you open your team's project inside [Flocci Workspaces](https://workspaces.flocci.in). The embedded Draw panel connects to the exact same live room as `draw.flocci.in`. Changes you make in Workspaces appear instantaneously in the standalone app, with zero manual re-exporting.

---

## Exhaustive Customer-Facing Functional Guide

### 1. Local-First Drawing (No Account Required)
- **Zero-Friction Entry:** Launch `draw.flocci.in` and start sketching immediately without creating an account or signing in.
- **Automatic Browser Persistence:** Your active scene is saved continuously in browser storage, protecting your work across refreshes and offline sessions.
- **Automatic Cloud Bootstrap:** The first time you sign in with your Flocci account, Flocci Draw detects your local sketch and imports it into your cloud workspace without overwriting existing cloud scenes.

### 2. Core Canvas & Diagramming Tools
- **Hand-Drawn & Clean Primitives:** Rectangles, diamonds, ellipses, arrows, lines, freehand drawing, and text with adjustable stroke, fill, roughness, and typography.
- **Media & Export:** Embed reference images directly onto the canvas, export diagrams to PNG/SVG, or save portable scene files locally.
- **Theme Support:** Switch between warm-paper light mode (default) and electric dark mode to match your environment.
- **Distraction-Free Workspace:** No floating AI sidebars, no telemetry bloat, and no nested enterprise menus blocking the canvas.

### 3. Cloud Scenes & Workspace Management
- **1:1 Personal Workspace:** Every signed-in user gets a dedicated personal cloud workspace.
- **900ms Debounced Autosave:** Every edit syncs automatically to the cloud with a clear, honest status indicator (`Local`, `Saving`, `Saved`, or `Save failed`) so you always know where your work lives.
- **Canvas Switcher:** Open the in-canvas menu to list, create, rename, switch between, or delete your cloud scenes without leaving the editor.

### 4. Real-Time Multiplayer Collaboration
- **Live Cursors & Presence:** See who is currently viewing or editing a scene with live cursor tracking and a presence avatar roster.
- **Rotating Share Links:** Generate a shareable collaboration link per scene and rotate it anytime to revoke old links.
- **Explicit Collaborator Grants:** Invite specific collaborators and manage access cleanly.
- **Read-Only Viewer Mode:** Viewers can follow along live with zero risk of accidental edits; read-only permissions are enforced server-side.
- **Two Frames, One Room:** Open a scene at `draw.flocci.in` or inside the Draw panel in Flocci Workspaces. Both views join the exact same live collaboration room automatically.

### 5. Pricing & Flocci Credits
- **Free to Draw & Autosave:** Local-only drawing, editing existing scenes, 900ms cloud autosave, exports, and joining shared rooms are all free.
- **Lightweight Scene Metering:** Creating a new cloud scene costs **5 Flocci credits** from your shared Flocci wallet.
- **Free to Start:** Every Flocci account includes a **1,000-credit founder gift** and **500 free monthly credits** ([view plans](https://account.flocci.in/plans)).

---

## Flocci Draw in the Flocci Ecosystem

### Sibling Products
Flocci Draw is part of the unified Flocci productivity and business suite at [flocci.in](https://flocci.in):
- **[Flocci Workspaces](https://workspaces.flocci.in):** Unified team workspace where the embedded Draw panel shares live rooms with `draw.flocci.in`.
- **[Flocci Infinity](https://infinity.flocci.in):** Collaborative infinite canvas for structured team workshops and visual planning (alternative to Mural).
- **[Flocci Projects](https://projects.flocci.in):** Issue tracking and sprint execution (alternative to Jira).
- **[Flocci Library](https://library.flocci.in):** Team documentation and knowledge base (alternative to Notion and Confluence).
- **[Flocci Pulse](https://pulse.flocci.in):** Live polls, surveys, word clouds, and audience engagement.
- **[Flocci Meet](https://meet.flocci.in):** Real-time video meetings and collaboration (alternative to Zoom).

### Flocci Graph & Flocci Graph Search
Flocci Draw integrates with **Flocci Identity** so your sign-in footprint connects to your unified Flocci account. By design, Flocci Draw keeps your private sketches and canvas contents strictly inside your personal workspace and does not emit scene contents or drawing activity into the Flocci Graph event mesh.

### Flocci Intelligence
Flocci Draw is intentionally a pure human sketching and diagramming tool. There are no intrusive AI sidebars, auto-generated clutter, or forced AI prompts on the canvas. Your credits go only toward creating new cloud scenes when you want them persisted.

### Unified Flocci Account & Plans
Sign in once at [account.flocci.in](https://account.flocci.in) to access Flocci Draw and every sibling app with a single session and a shared credit wallet. Start free at [account.flocci.in/plans](https://account.flocci.in/plans) with your 1,000-credit founder gift and 500 monthly free credits.

---

## Competitor Comparison

| Capability | Flocci Draw | Excalidraw | Lucidchart |
|---|---|---|---|
| **Zero-Login Instant Sketching** | Yes, immediate local persistence | Yes | No, account required before editing |
| **900ms Cloud Autosave** | Included with free Flocci account | Paid Plus plan required | Included (account required) |
| **Live Multiplayer & Rotating Links** | Built in, with server-enforced viewer mode | Live rooms available; workspace features paid | Paid tiers for full collaboration |
| **Suite Embedding** | Syncs live with Flocci Workspaces rooms | Standalone / third-party plugins | Separate embed links |
| **Pricing Model** | Free local + 500 free monthly credits (5 cr/new cloud scene) | Free local / $7+ per user/mo for cloud | Free limit of 3 docs / $9+ per user/mo |
| **Interface Bloat** | Slim, distraction-free canvas | Clean canvas | Heavy enterprise sidebars and upsells |

---

## Showcase

![Showcase](hero.png)

---

## Get Started

- **Launch Flocci Draw:** [https://draw.flocci.in](https://draw.flocci.in)
- **Explore All Flocci Apps:** [https://flocci.in](https://flocci.in)
- **Claim Free Credits & Plans:** [https://account.flocci.in/plans](https://account.flocci.in/plans)
