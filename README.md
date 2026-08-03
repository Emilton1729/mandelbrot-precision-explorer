# Mandelbrot Precision Explorer

A single-page Mandelbrot set explorer built for deep zooming, visual study, and smoother high-quality renders. It starts at the standard Mandelbrot view and lets you zoom into any region while increasing precision for very small coordinates.

## Features

- Right-click zoom into any point.
- Shift + right-click zoom out.
- Drag a rectangle to zoom into an exact region.
- Manual coordinate entry for real center, imaginary center, and view width.
- Adjustable maximum iterations for more detail at deep zooms.
- Adjustable precision bits using BigInt fixed-point arithmetic.
- Edge smoothing with 4x, 9x, and 16x sampling to reduce grainy boundaries.
- Preview, Fine, and Ultra quality modes.
- Undo and reset controls.

## How To Use

Open `index.html` in a modern browser.

Recommended settings for clean visual renders:

- Quality: `Ultra`
- Edge smoothing: `Detailed 9x` or `Extreme 16x`
- Maximum iterations: increase gradually as you zoom deeper
- Precision bits: increase when exploring extremely tiny regions

The app uses fast floating-point math for normal zoom levels and switches to BigInt fixed-point rendering for deep views where standard JavaScript numbers lose useful precision.

## GitHub Pages

This project is ready to publish with GitHub Pages. After pushing the repository to GitHub:

1. Open the repository settings.
2. Go to `Pages`.
3. Choose the `main` branch.
4. Choose `/root` as the publishing folder.
5. Save.

GitHub will serve the explorer from the repository Pages URL.

## Files

- `index.html` - the complete Mandelbrot explorer application
- `README.md` - project documentation

## Notes

Higher smoothing and iteration values improve image quality, but they also increase render time. For exploration, use `Preview` or `Fine`; for final images, switch to `Ultra` with stronger edge smoothing.
