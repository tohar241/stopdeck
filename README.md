# Stopdeck

[Open the editor](https://tohar241.github.io/stopdeck/) · [Try the contrast checker](https://tohar241.github.io/stopdeck/#contrast) · [Find a first issue](https://github.com/tohar241/stopdeck/issues)

An offline gradient editor for designers and game developers. Pick a palette, adjust each color and the angle, then copy the code or download a file. No build step, account or network connection required.

## Meet the contributors

[@yuvvalhushcoder](https://github.com/yuvvalhushcoder) contributed the [responsive banner example](#responsive-gradient-banner) in [PR #8](https://github.com/tohar241/stopdeck/pull/8). [See everyone who has contributed](https://github.com/tohar241/stopdeck/graphs/contributors).

## Make your first change

[Choose an unclaimed issue](https://github.com/tohar241/stopdeck/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and check the comments before starting. Open `index.html` locally to try your change, then describe how you tested it in your pull request. [Ask for help or suggest an idea](https://github.com/tohar241/stopdeck/discussions/9).

## Try it

Download the ZIP from the green **Code** menu, extract it and open **index.html**. Keep contrast.js and gradients.js beside it.

Try **Solar Bloom** at 90 degrees. Reverse the colors and save as SVG for a square game icon background. Reset restores the original preset. Switching presets discards unsaved edits.

| Export | How to use it |
| --- | --- |
| CSS | Paste the rule into a stylesheet and apply the gradient class |
| SVG | Open the square vector in a browser or design tool, or   [use it as a page background](docs/svg-background.md)  |
| JSON | Read the angle in CSS degrees and the array of evenly spaced hex colors |

The SVG uses a square canvas. CSS adapts to its container, so diagonal gradients can look different on a wide banner.

## Responsive gradient banner

Use the Solar Bloom preset to create a responsive banner. The solid background behind the heading keeps the text readable even when you change the gradient colors.

Save the following example as `banner.html` and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Gradient Banner</title>
  <style>
    .gradient {
      background: linear-gradient(
        125deg, #36196a, #c04185, #ff7354, #ffdf87
      );
    }

    .banner {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: clamp(2rem, 8vw, 6rem) 1rem;
      border-radius: 1rem;
      text-align: center;
    }

    .banner h1 {
      margin: 0;
      padding: 0.5em 1em;
      background-color: #171717;
      color: #ffffff;
      border-radius: 0.5em;
      font-family: system-ui, sans-serif;
      font-size: clamp(1.5rem, 5vw, 3rem);
      overflow-wrap: anywhere;
    }
  </style>
</head>
<body>
  <header class="banner gradient">
    <h1>Explore Solar Bloom</h1>
  </header>
</body>
</html>
```

To try another preset, replace the `.gradient` rule with the CSS exported from Stopdeck.

## Check text over a gradient or photo

Pick a preset and open **Check contrast**. Choose black or white text, then try your own background photo. The image stays in your browser. For a photo alone, move the gradient slider to zero.

The ring marks one of the weakest points. Toggle the suggested overlay to compare, then copy the CSS. Replace photo.jpg with your own file. Try the brightest and darkest photos you expect to use.

The tool uses [WCAG relative luminance](https://www.w3.org/WAI/WCAG21/Techniques/general/G18) across a 480 × 270 sRGB canvas with a centered cover crop. It searches whole percentage points of black or white overlay. The normal text target is 4.5, large text 3, and enhanced normal text 7. Always verify the final layout. Sampling can miss fine details and browser rounding can shift borderline results. The lowest point may fall outside the actual letters.

## Help build the library

[Add your first gradient](CONTRIBUTING.md) or choose a task below. Open an issue with your idea first if you want feedback.

- **Palette design** — create a moonlit desert, deep sea, or autumn orchard palette. Include the use case and a screenshot.
- **Keyboard support** — let arrow keys move between presets and test focus at the ends.
- **Export** — add a 1024 px PNG download and check its corners against the SVG.
- **Accessibility** — allow checking a selected text region and show which samples fall below target.
- **Import** — load a JSON export with validation and helpful errors for invalid colors.
- **Editing** — add and remove stops while preserving the two-to-five limit.
- **Testing** — cover diagonal SVG endpoints beyond the square and verify intermediate offsets.
- **Documentation** — show how to apply exported CSS to a responsive hero with readable text.

## Development

Run `node --test` with Node.js 22 or newer. The editor itself only needs a browser.

MIT licensed.
