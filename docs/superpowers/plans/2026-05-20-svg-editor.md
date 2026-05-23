# SVG Icon Editor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single `index.html` SVG icon editor that lets users move and scale `<g>` groups via drag-and-drop on a canvas, with copy-paste SVG text I/O.

**Architecture:** Single self-contained HTML file with inline CSS and JS — no dependencies, opens via `file://`. SVG is parsed into a live DOM, manipulated via transforms, then serialized back to a string on Save. Canvas interaction uses pointer events; bounding boxes come from `getBBox()`.

**Tech Stack:** Vanilla HTML/CSS/JavaScript, SVG DOM API, no frameworks or build tools.

---

## File Structure

```
index.html        — entire app (HTML + inline <style> + inline <script>)
```

All logic lives in one file, split into clearly separated `<script>` sections by responsibility:
- **svgManager** — parse, serialize, group enumeration
- **canvasController** — selection, drag-move, drag-scale, bounding box overlay
- **sidebar** — group list rendering and click-to-select
- **propertiesBar** — display x/y/w/h/scale
- **toolbar** — Load, Save, Copy SVG button handlers

---

### Task 1: HTML skeleton + layout

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html` with layout structure**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>SVG Icon Editor</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: monospace; background: #1a1a2e; color: #ccc; height: 100vh; display: flex; flex-direction: column; }

    #toolbar {
      display: flex; align-items: center; gap: 8px;
      padding: 6px 12px; background: #12121f; border-bottom: 1px solid #333;
    }
    #toolbar button {
      padding: 4px 12px; background: #2d2d4e; color: #7eb8f7;
      border: 1px solid #444; border-radius: 4px; cursor: pointer; font-family: monospace;
    }
    #toolbar button:hover { background: #3d3d6e; }

    #main {
      display: flex; flex: 1; overflow: hidden;
    }

    #canvas-area {
      flex: 1; position: relative; overflow: hidden;
      background: #111; display: flex; align-items: center; justify-content: center;
    }
    #svg-host {
      /* SVG injected here */
    }
    #bbox-overlay {
      position: absolute; pointer-events: none;
      border: 1.5px dashed #4a9eff; display: none;
    }
    #scale-handle {
      position: absolute; width: 10px; height: 10px;
      background: #4a9eff; border: 1px solid #fff;
      cursor: se-resize; pointer-events: all; display: none;
    }

    #sidebar {
      width: 160px; background: #12121f; border-left: 1px solid #333;
      display: flex; flex-direction: column;
      padding: 8px;
      overflow-y: auto;
    }
    #sidebar .sidebar-title { font-size: 10px; color: #666; margin-bottom: 6px; letter-spacing: 1px; }
    #sidebar .group-item {
      padding: 4px 8px; border-radius: 3px; cursor: pointer;
      font-size: 11px; color: #7eb8f7; margin-bottom: 2px;
    }
    #sidebar .group-item:hover { background: #2d2d4e; }
    #sidebar .group-item.selected { background: #3d3d5e; color: #fff; }

    #properties {
      padding: 6px 12px; background: #12121f; border-top: 1px solid #333;
      font-size: 11px; color: #aaa; display: flex; gap: 16px;
    }
    #properties span { color: #7eb8f7; }

    #textarea-area {
      height: 140px; border-top: 1px solid #333; display: flex; flex-direction: column;
    }
    #svg-textarea {
      flex: 1; width: 100%; background: #0d0d1a; color: #aaa;
      border: none; padding: 8px; font-family: monospace; font-size: 11px;
      resize: none; outline: none;
    }
  </style>
</head>
<body>
  <div id="toolbar">
    <button id="btn-load">Load</button>
    <button id="btn-save">Save</button>
    <button id="btn-copy">Copy SVG</button>
  </div>
  <div id="main">
    <div id="canvas-area">
      <div id="svg-host"></div>
      <div id="bbox-overlay"></div>
      <div id="scale-handle"></div>
    </div>
    <div id="sidebar">
      <div class="sidebar-title">GROUPS</div>
      <div id="group-list"></div>
    </div>
  </div>
  <div id="properties">
    x: <span id="prop-x">—</span> &nbsp;
    y: <span id="prop-y">—</span> &nbsp;
    w: <span id="prop-w">—</span> &nbsp;
    h: <span id="prop-h">—</span> &nbsp;
    scale: <span id="prop-scale">—</span>
  </div>
  <div id="textarea-area">
    <textarea id="svg-textarea" placeholder="Paste SVG source here, then click Load…"></textarea>
  </div>

  <script>
    // modules filled in subsequent tasks
  </script>
</body>
</html>
```

- [ ] **Step 2: Open `index.html` in browser, verify layout renders correctly**

Open via: `open index.html` (macOS) or drag to browser.
Expected: dark UI, toolbar at top, empty canvas, empty sidebar, properties bar, textarea at bottom.

- [ ] **Step 3: Commit**

```bash
git init
git add index.html
git commit -m "feat: html skeleton and layout"
```

---

### Task 2: svgManager — parse, enumerate groups, serialize

**Files:**
- Modify: `index.html` — replace `// modules filled in subsequent tasks` comment with module code

- [ ] **Step 1: Add `svgManager` to the script block**

Replace the `// modules filled in subsequent tasks` comment with:

```javascript
const svgManager = (() => {
  let svgEl = null; // the live <svg> element in the DOM

  function load(source) {
    const parser = new DOMParser();
    const doc = parser.parseFromString(source, 'image/svg+xml');
    const parsed = doc.querySelector('svg');
    if (!parsed) throw new Error('No <svg> element found');
    const parseError = doc.querySelector('parsererror');
    if (parseError) throw new Error('SVG parse error: ' + parseError.textContent);
    svgEl = parsed;
    return svgEl;
  }

  function getGroups() {
    if (!svgEl) return [];
    return Array.from(svgEl.children).filter(el => el.tagName === 'g');
  }

  function serialize() {
    if (!svgEl) return '';
    const s = new XMLSerializer();
    return s.serializeToString(svgEl);
  }

  function getSvgEl() { return svgEl; }

  return { load, getGroups, serialize, getSvgEl };
})();

// modules filled in subsequent tasks
```

- [ ] **Step 2: Verify manually in browser console**

Open browser console. Paste:
```javascript
const el = svgManager.load('<svg xmlns="http://www.w3.org/2000/svg"><g id="a"><rect width="10" height="10"/></g></svg>');
console.log(svgManager.getGroups().length); // expect: 1
console.log(svgManager.getGroups()[0].id);  // expect: "a"
console.log(svgManager.serialize().includes('<g'));  // expect: true
```
Expected: no errors, values as commented above.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: svgManager parse/enumerate/serialize"
```

---

### Task 3: Toolbar — Load, Save, Copy SVG

**Files:**
- Modify: `index.html` — append to script block (replace `// modules filled in subsequent tasks`)

- [ ] **Step 1: Add toolbar wiring after the `svgManager` block**

Replace `// modules filled in subsequent tasks` with:

```javascript
const canvasArea = document.getElementById('canvas-area');
const svgHost = document.getElementById('svg-host');

function renderSvgOnCanvas(svgEl) {
  svgHost.innerHTML = '';
  // Size the SVG to fit canvas while preserving aspect ratio
  svgEl.style.maxWidth = '100%';
  svgEl.style.maxHeight = '100%';
  svgEl.style.display = 'block';
  svgHost.appendChild(svgEl);
}

document.getElementById('btn-load').addEventListener('click', () => {
  const source = document.getElementById('svg-textarea').value.trim();
  if (!source) { alert('Paste SVG source into the textarea first.'); return; }
  try {
    const svgEl = svgManager.load(source);
    renderSvgOnCanvas(svgEl);
    sidebar.render(svgManager.getGroups());
    canvasController.reset();
  } catch (e) {
    alert('Failed to load SVG: ' + e.message);
  }
});

document.getElementById('btn-save').addEventListener('click', () => {
  document.getElementById('svg-textarea').value = svgManager.serialize();
});

document.getElementById('btn-copy').addEventListener('click', () => {
  const text = document.getElementById('svg-textarea').value;
  if (!text) { alert('Nothing to copy — save first.'); return; }
  navigator.clipboard.writeText(text).then(() => {
    const btn = document.getElementById('btn-copy');
    const orig = btn.textContent;
    btn.textContent = 'Copied!';
    setTimeout(() => { btn.textContent = orig; }, 1200);
  });
});

// modules filled in subsequent tasks
```

- [ ] **Step 2: Test Load/Save/Copy manually**

1. Paste a simple SVG into textarea:
   ```svg
   <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><g id="circle"><circle cx="12" cy="12" r="8" fill="blue"/></g></svg>
   ```
2. Click Load → circle appears on canvas.
3. Click Save → textarea updates with serialized SVG.
4. Click Copy SVG → button briefly shows "Copied!", clipboard contains SVG text.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: toolbar load/save/copy wiring"
```

---

### Task 4: Sidebar — group list and click-to-select

**Files:**
- Modify: `index.html` — replace `// modules filled in subsequent tasks`

- [ ] **Step 1: Add `sidebar` module**

Replace `// modules filled in subsequent tasks` with:

```javascript
const sidebar = (() => {
  const listEl = document.getElementById('group-list');
  let onSelectCallback = null;

  function render(groups) {
    listEl.innerHTML = '';
    groups.forEach((g, i) => {
      const label = g.id ? `g#${g.id}` : `g[${i}]`;
      const item = document.createElement('div');
      item.className = 'group-item';
      item.textContent = label;
      item.dataset.index = i;
      item.addEventListener('click', () => {
        if (onSelectCallback) onSelectCallback(g);
      });
      listEl.appendChild(item);
    });
  }

  function setSelected(gEl) {
    const groups = svgManager.getGroups();
    const idx = groups.indexOf(gEl);
    Array.from(listEl.children).forEach((item, i) => {
      item.classList.toggle('selected', i === idx);
    });
  }

  function onSelect(cb) { onSelectCallback = cb; }

  return { render, setSelected, onSelect };
})();

// modules filled in subsequent tasks
```

- [ ] **Step 2: Test sidebar renders and highlights**

1. Load SVG with multiple `<g>` elements via textarea.
2. Verify sidebar lists all groups by id or index.
3. Click a group in sidebar — verify it gets `selected` class (highlighted).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: sidebar group list and selection"
```

---

### Task 5: Properties bar update

**Files:**
- Modify: `index.html` — replace `// modules filled in subsequent tasks`

- [ ] **Step 1: Add `propertiesBar` module**

Replace `// modules filled in subsequent tasks` with:

```javascript
const propertiesBar = (() => {
  const xEl = document.getElementById('prop-x');
  const yEl = document.getElementById('prop-y');
  const wEl = document.getElementById('prop-w');
  const hEl = document.getElementById('prop-h');
  const scaleEl = document.getElementById('prop-scale');

  function update(gEl, scale) {
    if (!gEl) { clear(); return; }
    const bb = gEl.getBBox();
    xEl.textContent = bb.x.toFixed(1);
    yEl.textContent = bb.y.toFixed(1);
    wEl.textContent = bb.width.toFixed(1);
    hEl.textContent = bb.height.toFixed(1);
    scaleEl.textContent = (scale !== undefined ? scale.toFixed(2) : '1.00') + '×';
  }

  function clear() {
    [xEl, yEl, wEl, hEl, scaleEl].forEach(el => { el.textContent = '—'; });
  }

  return { update, clear };
})();

// modules filled in subsequent tasks
```

- [ ] **Step 2: Wire properties bar to sidebar selection (temporary test)**

After the `propertiesBar` block, add temporary wiring:
```javascript
sidebar.onSelect(g => {
  sidebar.setSelected(g);
  propertiesBar.update(g, 1.0);
});
```

Test: load SVG, click group in sidebar → properties bar shows bounding box values.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: properties bar with getBBox display"
```

---

### Task 6: canvasController — selection by click on canvas

**Files:**
- Modify: `index.html` — replace `// modules filled in subsequent tasks`

- [ ] **Step 1: Add `canvasController` module (selection only, no drag yet)**

Remove the temporary sidebar wiring from Task 5, then replace `// modules filled in subsequent tasks` with:

```javascript
const canvasController = (() => {
  let selectedGroup = null;
  let currentScale = 1.0;
  const bboxOverlay = document.getElementById('bbox-overlay');
  const scaleHandle = document.getElementById('scale-handle');

  function reset() {
    selectedGroup = null;
    currentScale = 1.0;
    bboxOverlay.style.display = 'none';
    scaleHandle.style.display = 'none';
    propertiesBar.clear();
    sidebar.setSelected(null);
  }

  function selectGroup(gEl) {
    selectedGroup = gEl;
    currentScale = getCurrentScale(gEl);
    updateOverlay();
    sidebar.setSelected(gEl);
    propertiesBar.update(gEl, currentScale);
  }

  function getCurrentScale(gEl) {
    // Extract scale from existing transform if present
    const t = gEl.getAttribute('transform') || '';
    const m = t.match(/scale\(([^)]+)\)/);
    if (m) {
      const parts = m[1].split(/[\s,]+/);
      return parseFloat(parts[0]) || 1.0;
    }
    return 1.0;
  }

  function updateOverlay() {
    if (!selectedGroup) return;
    const bb = selectedGroup.getBBox();
    const svgEl = svgManager.getSvgEl();
    const svgRect = svgEl.getBoundingClientRect();
    const canvasRect = document.getElementById('canvas-area').getBoundingClientRect();

    // Convert SVG coordinates to screen coordinates
    const pt = svgEl.createSVGPoint();
    function toScreen(x, y) {
      pt.x = x; pt.y = y;
      const s = pt.matrixTransform(svgEl.getScreenCTM());
      return { x: s.x - canvasRect.left, y: s.y - canvasRect.top };
    }

    const tl = toScreen(bb.x, bb.y);
    const br = toScreen(bb.x + bb.width, bb.y + bb.height);

    bboxOverlay.style.display = 'block';
    bboxOverlay.style.left = tl.x + 'px';
    bboxOverlay.style.top = tl.y + 'px';
    bboxOverlay.style.width = (br.x - tl.x) + 'px';
    bboxOverlay.style.height = (br.y - tl.y) + 'px';

    scaleHandle.style.display = 'block';
    scaleHandle.style.left = (br.x - 5) + 'px';
    scaleHandle.style.top = (br.y - 5) + 'px';
  }

  // Click on canvas to select a group
  document.getElementById('canvas-area').addEventListener('click', (e) => {
    const target = e.target;
    if (target === bboxOverlay || target === scaleHandle) return;
    // Walk up DOM to find a direct <g> child of the SVG root
    let el = target;
    const svgEl = svgManager.getSvgEl();
    if (!svgEl) return;
    while (el && el.parentElement !== svgEl) {
      el = el.parentElement;
    }
    if (el && el.tagName === 'g') {
      selectGroup(el);
    } else {
      reset();
    }
  });

  sidebar.onSelect(g => selectGroup(g));

  return { reset, selectGroup, updateOverlay, getCurrentScale };
})();

// modules filled in subsequent tasks
```

- [ ] **Step 2: Test canvas click selection**

1. Load SVG with multiple groups.
2. Click directly on a group shape in the canvas → dashed bounding box appears around it, sidebar highlights it, properties bar shows values.
3. Click empty canvas area → selection cleared.
4. Click group in sidebar → same result.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: canvas click selection with bounding box overlay"
```

---

### Task 7: canvasController — drag to move

**Files:**
- Modify: `index.html` — replace `// modules filled in subsequent tasks`

- [ ] **Step 1: Add drag-move logic inside `canvasController`**

Replace `// modules filled in subsequent tasks` with:

```javascript
// Drag-move state
let isDragging = false;
let dragStartScreen = null;
let dragStartTransform = null;

function getExistingTranslate(gEl) {
  const t = gEl.getAttribute('transform') || '';
  const m = t.match(/translate\(([^)]+)\)/);
  if (m) {
    const parts = m[1].split(/[\s,]+/);
    return { x: parseFloat(parts[0]) || 0, y: parseFloat(parts[1]) || 0 };
  }
  return { x: 0, y: 0 };
}

function setTransform(gEl, tx, ty, scale) {
  gEl.setAttribute('transform', `translate(${tx},${ty}) scale(${scale})`);
}

bboxOverlay.addEventListener('pointerdown', (e) => {
  if (!selectedGroup) return;
  e.preventDefault();
  isDragging = true;
  dragStartScreen = { x: e.clientX, y: e.clientY };
  dragStartTransform = getExistingTranslate(selectedGroup);
  bboxOverlay.setPointerCapture(e.pointerId);
});

bboxOverlay.addEventListener('pointermove', (e) => {
  if (!isDragging || !selectedGroup) return;
  const svgEl = svgManager.getSvgEl();

  // Convert screen delta to SVG coordinate delta
  const ctm = svgEl.getScreenCTM();
  const dx = (e.clientX - dragStartScreen.x) / ctm.a;
  const dy = (e.clientY - dragStartScreen.y) / ctm.d;

  const newTx = dragStartTransform.x + dx;
  const newTy = dragStartTransform.y + dy;
  setTransform(selectedGroup, newTx, newTy, currentScale);
  updateOverlay();
  propertiesBar.update(selectedGroup, currentScale);
});

bboxOverlay.addEventListener('pointerup', () => {
  isDragging = false;
});

// Extend canvasController return to expose setTransform and getExistingTranslate
// (used by scale handler in next task)
Object.assign(canvasController, { setTransform, getExistingTranslate });

// modules filled in subsequent tasks
```

**Note:** `setTransform` and `getExistingTranslate` are exposed on `canvasController` for use in Task 8.

- [ ] **Step 2: Test drag-move**

1. Load SVG, click a group to select it.
2. Click and drag anywhere inside the dashed bounding box → group moves with the cursor.
3. Release → group stays at new position.
4. Properties bar x/y updates during drag.
5. Click Save → textarea shows updated `transform` on the `<g>`.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: drag-to-move selected group"
```

---

### Task 8: canvasController — drag corner to scale

**Files:**
- Modify: `index.html` — replace `// modules filled in subsequent tasks`

- [ ] **Step 1: Add scale-handle drag logic**

Replace `// modules filled in subsequent tasks` with:

```javascript
// Drag-scale state
let isScaling = false;
let scaleStartScreen = null;
let scaleStartBBox = null;
let scaleStartTransform = null;
let scaleStartScale = 1.0;

scaleHandle.addEventListener('pointerdown', (e) => {
  if (!selectedGroup) return;
  e.preventDefault();
  e.stopPropagation();
  isScaling = true;
  scaleStartScreen = { x: e.clientX, y: e.clientY };
  scaleStartBBox = selectedGroup.getBBox();
  scaleStartTransform = canvasController.getExistingTranslate(selectedGroup);
  scaleStartScale = currentScale;
  scaleHandle.setPointerCapture(e.pointerId);
});

scaleHandle.addEventListener('pointermove', (e) => {
  if (!isScaling || !selectedGroup) return;
  const svgEl = svgManager.getSvgEl();
  const ctm = svgEl.getScreenCTM();

  // Original size in SVG units
  const origW = scaleStartBBox.width;
  const origH = scaleStartBBox.height;
  const origDiag = Math.sqrt(origW * origW + origH * origH);

  // Delta in SVG units
  const dx = (e.clientX - scaleStartScreen.x) / ctm.a;
  const dy = (e.clientY - scaleStartScreen.y) / ctm.d;
  const deltaDiag = Math.sqrt(dx * dx + dy * dy) * (dx + dy >= 0 ? 1 : -1);

  const newScale = Math.max(0.05, scaleStartScale + (deltaDiag / origDiag) * scaleStartScale);
  currentScale = newScale;

  canvasController.setTransform(
    selectedGroup,
    scaleStartTransform.x,
    scaleStartTransform.y,
    newScale
  );
  updateOverlay();
  propertiesBar.update(selectedGroup, newScale);
});

scaleHandle.addEventListener('pointerup', () => {
  isScaling = false;
});
```

- [ ] **Step 2: Test drag-to-scale**

1. Load SVG, click a group to select it.
2. Drag the small blue square handle at bottom-right corner → group scales up/down uniformly.
3. Scale stays above 0.05 (can't collapse to zero).
4. Properties bar scale updates during drag.
5. Click Save → textarea shows updated `transform` with new scale value.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: drag corner handle to scale selected group"
```

---

### Task 9: Polish and edge cases

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Handle SVGs with no `<g>` children**

In the `btn-load` click handler, after `sidebar.render(...)`, add:
```javascript
if (svgManager.getGroups().length === 0) {
  alert('No <g> groups found in this SVG. Nothing to select or move.');
}
```

- [ ] **Step 2: Prevent click-through on scale handle triggering canvas deselect**

The scale handle `pointerdown` already calls `e.stopPropagation()`. Verify the canvas `click` handler does not fire when releasing after a scale drag. Test by scaling a group and confirming selection is not lost on mouseup.

- [ ] **Step 3: Update overlay on window resize**

Add:
```javascript
window.addEventListener('resize', () => {
  if (canvasController) canvasController.updateOverlay();
});
```

- [ ] **Step 4: Ensure `<svg>` fills canvas reasonably for small icons**

In `renderSvgOnCanvas`, set explicit dimensions if the SVG has a `viewBox` but no `width`/`height`:
```javascript
function renderSvgOnCanvas(svgEl) {
  svgHost.innerHTML = '';
  if (!svgEl.getAttribute('width') && !svgEl.getAttribute('height')) {
    svgEl.setAttribute('width', '300');
    svgEl.setAttribute('height', '300');
  }
  svgEl.style.maxWidth = '100%';
  svgEl.style.maxHeight = '100%';
  svgEl.style.display = 'block';
  svgHost.appendChild(svgEl);
}
```

- [ ] **Step 5: Final manual test with a real icon SVG**

Use this test SVG:
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
  <g id="outline"><circle cx="12" cy="12" r="10" fill="none" stroke="black" stroke-width="2"/></g>
  <g id="fill"><circle cx="12" cy="12" r="8" fill="steelblue"/></g>
  <g id="detail"><rect x="10" y="10" width="4" height="4" fill="white"/></g>
</svg>
```

Verify:
- All 3 groups appear in sidebar.
- Each can be selected by click on canvas or sidebar.
- Each can be moved by dragging its bounding box.
- Each can be scaled by dragging its corner handle.
- Save → textarea contains updated SVG with transforms.
- Copy SVG → clipboard has the SVG text.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: edge case polish and resize handling"
```
