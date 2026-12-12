# Image Slider

A responsive, auto-advancing image slider built with vanilla HTML, CSS, and JavaScript that transitions smoothly across a gallery of photos with manual previous/next controls.

## Preview

<img width="1917" height="862" alt="Screenshot 2026-12-12 124514" src="https://github.com/user-attachments/assets/bfef0872-10ae-4e56-a8e0-c4a28be28051" />
## Features

* **Auto-Play & Manual Navigation:** Automatically advances to the next slide every 3 seconds (`3000ms`) via `setTimeout`, and lets users jump forward or backward anytime using the left/right arrow icons.
* **Timer Reset on Interaction:** Clears any pending `setTimeout` (`clearTimeout`) when clicking next or previous so manual navigation doesn't collide with automatic slide advancement.
* **Seamless Infinite Loop:** Wraps cleanly from the last slide back to the first and from the first slide back to the last.
* **Smooth Horizontal Transitions:** Shifts the flex image track using `translateX` (`-(currentImg - 1) * 500px`) with a `0.4s ease-in-out` transition inside a `500px x 300px` rounded frame over a `wheat` background.

---

## Project Structure

```text
├── index.html      # Slider track, four gallery images, Font Awesome icons, and script tag
├── style.css       # Frame dimensions, overflow clipping, flex slide track, and button hover states
├── index.js        # Slide index state, boundary wrapping, timer management, and click listeners
└── preview.png     # Application screenshot for the README
