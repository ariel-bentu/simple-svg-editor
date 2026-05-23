# SVG Icon Editor — Design Spec

Date: 2026-05-20

## Overview

Single self-contained `index.html` file. Opens directly in browser via `file://`. No server, no build step, no dependencies. Lets the user move and scale `<g>` groups inside individual SVG icon files via drag-and-drop on a canvas.

## Layout: Canvas + Sidebar

```
┌─────────────────────────────────────────────────────┐
│  [Load]  [Save]  [Copy SVG]          icon.svg        │
├────────────────────────┬────────────────────────────┤
│                        │  GROUPS                     │
│       Canvas           │  ▶ g#outline                │
│   (SVG rendered        │  ▶ g#fill  ●  (selected)   │
│    inline here)        │  ▶ g#detail                 │
│                        │                             │
├────────────────────────┴────────────────────────────┤
│  x: 9.0  y: 9.0  w: 6.0  h: 6.0  scale: 1.0×       │
├─────────────────────────────────────────────────────┤
│  [SVG textarea — paste source here]                  │
└─────────────────────────────────────────────────────┘
```

## Components

### Toolbar
- **Load** button: parses textarea content, renders SVG on canvas, populates group list.
- **Save** button: serializes current SVG DOM state back to textarea.
- **Copy SVG** button: copies textarea content to clipboard.

### Canvas
- Renders SVG inline (injected into DOM, not `<img>` or `<object>`).
- Click a `<g>` element → selects it (shows bounding box overlay + corner handle).
- Drag inside bounding box → moves the group.
- Drag bottom-right corner handle → scales the group uniformly.
- Visual feedback during drag (live transform applied to element).

### Group Sidebar
- Lists all direct child `<g>` elements of the SVG root.
- Each entry shows `id` attribute if present, else `g[index]`.
- Click to select (syncs with canvas selection).
- Selected group highlighted.

### Properties Bar
- Shows read-only: x, y, width, height (from `getBBox()`), scale factor.
- Updates live during drag.

### Textarea
- Full SVG source. User pastes here before loading, copies from here after saving.
- Not live-synced during editing — only updated on Save.

## Data Flow

```
Paste SVG → [Load] → parse DOM → render canvas → list groups
                                                       ↓
                                              click/drag on canvas
                                                       ↓
                                         apply transform to <g> in DOM
                                                       ↓
                                              [Save] → serialize DOM
                                                       → update textarea
                                                       → user copies out
```

## Transform Model

- Move: `transform="translate(dx, dy)"` applied to the `<g>`.
- Scale: `transform="translate(cx, cy) scale(s) translate(-cx, -cy)"` to scale around center.
- If `<g>` already has a transform, new transform is composed (prepended).
- Bounding box computed via SVG `getBBox()` after each change.

## Constraints (MVP)

- No undo/redo.
- No multi-select.
- Scale is uniform (proportional). Single corner handle (bottom-right).
- No file picker — textarea only for load/save.
- No zoom/pan on the canvas.
- Targets modern browsers (Chrome/Firefox/Safari latest). No IE/legacy support.

## File Structure

```
index.html        — entire app, single file
```
