# Animated Button

A small HTML/CSS animated button demo with a subtle spinning border accent and mouse-following radial highlight.

## Files

- `index.html` — demo page
- `style.css` — styles and animations

## How to run

1. Open `index.html` in a modern browser (Chrome, Firefox, Edge, Safari).
2. Hover the button to reveal the radial highlight. Move the mouse over the button to move the highlight; on touch devices the touch position is used.

## Notes & compatibility

- The effect uses CSS features like `conic-gradient`, `mask`/`-webkit-mask`, and CSS animations. These are supported in modern browsers; for best results use the latest Chrome, Firefox, or Edge. Safari supports `-webkit-mask` but older versions may show reduced effects.
- If you need wider compatibility, consider replacing the mask-based ring with a thicker pseudo-element or SVG-based approach.

## Customization

- Change the accent color by editing the `--primary` variable in `style.css` (HSL format is used).
- Adjust speed by changing the `animation: spin 3s linear infinite;` duration.
- Tweak blur and ring thickness via the `::before` blur and the `mask` sizes in `::after`.

## Button image placeholder

Drop your button image file into the project (for example `button.png` in the project root or an `assets/` folder) and replace the path below with the actual file name.

![Button preview](button.png)

You can resize or replace the image reference as needed. If you keep the image in an `assets/` folder, update the path to `assets/button.png`.

## License

This project is provided for learning and experimentation. Feel free to reuse and modify.

---

Created for a simple animated button demo.
