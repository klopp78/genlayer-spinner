# GenLayer Spinner

An original loading spinner concept for the GenLayer Portal.

The design uses a judge-ring motif:

- outer consensus ticks for validator agreement
- inner reasoning orbit for GenVM/AI execution
- central verdict mark for adjudication

## Assets

- `index.html` - live preview page
- `spinner.css` - reusable HTML/CSS spinner
- `genlayer-spinner.svg` - standalone animated SVG

## Requirements Covered

- Smooth infinite loop
- Works on light and dark backgrounds
- Readable at small sizes: 24px, 48px, and 96px
- Web-ready: pure CSS and SVG, no JavaScript runtime required
- GenLayer identity through consensus, judgment, and verdict visual cues

## Usage

```html
<link rel="stylesheet" href="./spinner.css" />

<div class="genlayer-spinner genlayer-spinner-md" role="status" aria-label="Loading">
  <span class="genlayer-spinner-ring"></span>
  <span class="genlayer-spinner-orbit"></span>
  <span class="genlayer-spinner-core"></span>
</div>
```

Available sizes:

- `genlayer-spinner-sm` - 24px
- `genlayer-spinner-md` - 48px
- `genlayer-spinner-lg` - 96px
- `genlayer-spinner-xl` - 132px

## Live Demo

https://klopp78.github.io/genlayer-spinner/
