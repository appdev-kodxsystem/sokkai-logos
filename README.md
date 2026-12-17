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
