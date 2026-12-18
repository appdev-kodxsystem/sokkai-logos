# Sokkai logos

Animated splash screens for the three Sokkai logo options. Light theme: background `#F5F2F2`, marks in rose `#A03356` (C's feather is coral `#E08A6B`).

| Option | Logo | Intro |
| --- | --- | --- |
| `A-ribbon-serif` | Ribbon "S" forming a woman's profile, serif wordmark | Reveals bottom to top, wordmark follows |
| `B-leaf-sans` | Profile inside a leaf, sans wordmark | Leaf appears, slides aside, wordmark emerges |
| `C-pin-feather` | Circle pin with profile and feather, lowercase wordmark | Outline sweeps around, feather settles, wordmark appears |

Each folder in `animated/` has:

- `splash-animated.html` – self-contained (inline SVG + CSS, no libraries). The intro takes about 2 to 3 seconds, then a gentle idle loop. It fires a `sokkai:splash-done` event on `window` when the intro ends, `window.sokkaiSplash.replay()` restarts it, and it respects `prefers-reduced-motion`.
- `splash-animated.mp4` – 1080x1920 preview for sharing and approval (not meant for in-app use).

## Using it in the app (Capacitor / web view)

1. Use a plain `#F5F2F2` native splash so there is no jump, and hide it as soon as the web view is ready.
2. Show `splash-animated.html` full-screen (inline its `<svg>` and `<style>` in the root component, or route to it).
3. On `sokkai:splash-done`, remove the overlay or navigate into the app.

Native iOS and Android launch screens cannot animate, which is why the animation lives in the web layer.

## Logo picker

`picker/index.html` is a self-contained page for trying the blob-and-dot Sokkai logo in different styles. Open it in a browser; it loads its fonts from Google Fonts.

- **Colours:** the 13 Sokkai app themes (Figma, Softer and New). The blob and dot use the theme's Kai colour. The wordmark is a deeper shade of that same colour, darkened only until it reads (3:1 contrast).
- **Typography:** Jost Medium (current wordmark), DM Sans, Plus Jakarta Sans, Fraunces, Nunito, Google Sans Flex, SF Pro (Apple devices only; other systems show their own system font), Roboto, Inter, Open Sans, Noto Sans, and five script faces (Courgette, Norican, Leckerli One, Kaushan Script, Yellowtail).
- **Text colour:** Toned (a deeper shade of the shape colour), Deep (the theme's text primary), Charcoal (`#3B393D`) or Black (`#1D1C1F`).
- **Finish:** Flat, Gradient (soft diagonal light-to-dark), Soft shadow, or Satin (gradient, soft shadow and a gentle top-left sheen).
- **Splash screen:** the logo on a phone launch screen, with the flower-line background from the Botanical concept (theme-coloured radial gradient, 12 petals at 10% opacity) or a plain light background.

The last colour, font and splash background chosen are remembered in the browser.
