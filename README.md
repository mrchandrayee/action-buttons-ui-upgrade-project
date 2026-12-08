# Action Buttons UI Upgrade — Runnable Project

A runnable recreation of the uploaded **“ACTION BUTTONS UI UPGRADE — HTML | CSS”** video.

## Included in the demo

### Basic Action Buttons
- Add New (blue)
- Edit (green)
- Delete (red)
- Export (grey)

### Premium Action Buttons
- Four outlined white buttons with matching icons and dividers.
- Add New uses purple, Edit uses cyan/blue, Delete uses red, Export uses green.
- Hover/focus sweeps a solid matching colour from left to right.
- Text and icon become white on hover; subtle lift and shadow are included.
- Each button click displays a small status toast.

## Readable source code transcribed from the video

The following snippets preserve the visible code-panel content where legible.

### HTML (visible portion)

```html
<div class="action-list">
  <button class="premium-btn add">
    <i class="fa-solid fa-plus"></i>
    <span class="divider"></span>
    <span class="btn-text">Add New</span>
  </button>

  <button class="premium-btn edit">
    <span class="btn-text">Edit</span>
  </button>

  <button class="premium-btn delete">
    <span class="btn-text">Delete</span>
  </button>

  <button class="premium-btn export">
    <span class="btn-text">Export</span>
  </button>
</div>
```

### CSS (visible portion)

```css
.premium-btn {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  background: #fff;
  border: 1px solid transparent;
  border-radius: 12px;
  cursor: pointer;
  overflow: hidden;
  padding: 12px 22px;
  transition: background-color .35s,
    color .35s, border-color .35s;
}

.premium-btn.add::before { background: #5B3DF5; }
.premium-btn.edit::before { background: #0EA5E9; }
.premium-btn.delete::before { background: #EF4444; }
.premium-btn.export::before { background: #10B981; }

.premium-btn::after {
  background: linear-gradient(
    rgba(255, 255, 255, .55), transparent);
}
```

## Run

No dependencies or build tools are required.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.

Or run a local server:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Project structure

```text
action-buttons-ui-upgrade-project/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── js/
    └── app.js
```

## Accuracy note

The HTML/CSS snippets above are transcribed from the legible portions of the video editor panels.
The remaining styles, icons, responsive rules and JavaScript interactions are reconstructed to
match the visible design and make the demo functional. This is not a byte-for-byte extraction
of the creator's original source project.
