# Photo Whiteboard

A client-side webapp for arranging photos and text on an infinite canvas.

## Features

- **Drag & drop images** onto the whiteboard (or use "Add Images" button)
- **Add text elements** that scale with resize
- **Drag** any element to reposition
- **Multi-select** by dragging a rectangle on empty space, or Shift+click to add to selection
- **Move multiple** selected elements together by dragging
- **Resize** via corner handles when selected
- **Delete** with × button or Delete/Backspace key (works on multi-selection)
- **Pan** by holding Space and dragging, or middle-mouse drag
- **Zoom** with scroll wheel
- **Spread Out** button to automatically separate overlapping elements
- **Grid layout** fills page horizontally (1600px wide) before wrapping to next row

## Storage

- **Images**: Stored as Blob URLs (thumbnails, max 800px). Original file hash (SHA-256) used for matching.
- **Layout**: Positions, sizes, and image hashes saved to localStorage.
- **Reload recovery**: Re-upload the same images and they snap back into position. Missing images show placeholder rectangles with filenames.

## Performance

- Uses `transform: translate()` instead of `left/top` for GPU-accelerated dragging
- Generates thumbnails (800px max, JPEG 85%) to reduce memory usage
- `will-change: transform` hint on elements

## Tech

- Single HTML file, no build step
- Vanilla JS, no frameworks
- Blob API for image storage
- localStorage for layout persistence
- Canvas API for thumbnail generation
- Web Crypto API for SHA-256 hashing

## Serving

```bash
busybox httpd -f -p 8000 -h .
```

Access at https://phil-photo-whiteboard.exe.xyz:8000/
