# Use an exported SVG as a page background

Stopdeck exports its gradient as a square SVG (a `1024 × 1024` viewBox). You can
use that file as the background of a hero or banner, even when the section is not
square. This guide uses the **Solar Bloom** preset, but any exported SVG works the
same way.

## 1. Export and save the SVG

1. Pick a preset in Stopdeck and choose **SVG** under **Export**.
2. Click **Save**. Solar Bloom is saved as `solar-bloom.svg`.
3. Put the file next to the page that will use it, for example:

   ```text
   hero.html
   solar-bloom.svg
   ```

   No network connection is needed: the browser loads the SVG from the same
   folder as the page. If your CSS lives in a different folder, adjust the path
   in `url(...)` — it is resolved relative to the stylesheet, not the page.

## 2. Add it as a background

Save this as `hero.html` beside `solar-bloom.svg` and open it in a browser:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Solar Bloom Hero</title>
  <style>
    body {
      margin: 0;
      font-family: system-ui, sans-serif;
    }

    .hero {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 2rem 1rem;
      box-sizing: border-box;
      text-align: center;
      /* Fallback color shown while the SVG loads, or if it is missing. */
      background-color: #36196a;
      background-image: url("solar-bloom.svg");
      background-position: center;
      background-size: cover;
      background-repeat: no-repeat;
    }

    .hero h1 {
      margin: 0;
      padding: 0.5em 1em;
      background-color: #171717;
      color: #ffffff;
      border-radius: 0.5em;
      font-size: clamp(1.5rem, 5vw, 3rem);
      overflow-wrap: anywhere;
    }
  </style>
</head>
<body>
  <header class="hero">
    <h1>Explore Solar Bloom</h1>
  </header>
</body>
</html>
```

The four background properties can also be written as one shorthand line. The
slash separates the position from the size:

```css
background: url("solar-bloom.svg") center / cover no-repeat #36196a;
```

## 3. What each value does

- **`background-position: center`** — aligns the center of the SVG with the
  center of the section. When part of the image is cropped (see below), the
  crop is split equally between opposite sides, so the middle of the gradient
  always stays in the middle of the section.
- **`background-size: cover`** — scales the square SVG, keeping its aspect
  ratio, until it covers the whole section. The gradient is never stretched or
  distorted and there are no empty gaps, but whatever overflows the section is
  cropped.
- **`background-repeat: no-repeat`** — draws the SVG once instead of tiling it.
  With `cover` the image already fills the section, but stating it explicitly
  keeps the layout predictable if you later change the size.

## 4. Portrait vs. landscape: what gets cropped

The exported SVG is square, so on a non-square section `cover` always crops two
opposite sides. The same file works for both orientations — only the visible
slice changes:

- **Portrait (taller than wide, e.g. a phone screen):** the SVG is scaled to
  the section's height, so its width overflows. The left and right edges are
  cropped equally and you see the central vertical band of the gradient.
- **Landscape (wider than tall, e.g. a desktop banner):** the SVG is scaled to
  the section's width, so its height overflows. The top and bottom edges are
  cropped equally and you see the central horizontal band of the gradient.

Because the ends of the gradient can fall in the cropped area, the first and
last colors may be partly or fully out of view, especially on very wide or very
tall sections. The center of the gradient is always visible. If every color
stop must be seen, use the CSS export instead — a CSS gradient adapts to the
container instead of being cropped — or change `cover` to `contain`, which
shows the whole square and leaves the rest of the section filled with the
fallback `background-color`.

## 5. Keep the text readable

A background image is decoration, so keep the heading as real text in the HTML,
as in the example. The solid panel behind the heading keeps it readable over
any part of the gradient; without a panel, check the text against the colors
that will actually be behind it in both orientations, since the crop changes
which colors sit under the text. You can test combinations with Stopdeck's
**Check contrast** view.
