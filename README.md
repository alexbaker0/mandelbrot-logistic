# Mandelbrot meets the logistic map

The Mandelbrot set and the logistic map's bifurcation diagram drawn on one
shared parameter axis, with a live cursor through both.

Live: https://alexbaker0.github.io/mandelbrot-logistic/

The app runs entirely in your browser. It is a single `index.html` with no
dependencies beyond a web font; download it and open it in any modern
browser.

## Why they line up

Substitute $z = r(\tfrac12 - x)$ into the logistic map $x \to r\,x(1-x)$ and
it becomes $z \to z^2 + c$ with

$$
c = \frac{r}{2} - \frac{r^2}{4}, \qquad r = 1 + \sqrt{1 - 4c}.
$$

That is a change of coordinates, so every orbit of one is an orbit of the
other. On the real line the Mandelbrot set is $c \in [-2, \tfrac14]$, which is
$r \in [1, 4]$. The period-doubling points fall exactly where bulbs on the
real axis touch, and the gaps between them shrink by Feigenbaum's
$\delta = 4.6692\ldots$

## Controls

| Control                         | What it does                                      |
| ------------------------------- | ------------------------------------------------- |
| **Drag a box on the Mandelbrot set** (mouse) | Zooms into that box. The view can leave the real axis; the logistic plot then follows the real part of c, and **Back to real axis** returns. |
| **Drag the lower plot sideways** (or either plot on touch) | Pans along the parameter axis. |
| **Pinch**, or **Ctrl/⌘ + scroll** | Zooms around the pointer. Plain scroll scrolls the page. |
| **Shift + drag** (mouse)        | Zooms to the range you select.                    |
| **Double-click**                | Zooms in 2×; Shift + double-click zooms out.      |
| **Sideways trackpad swipe**     | Pans.                                             |
| **Tap / hover**                 | Moves the cursor and probes that value of c.      |
| **Presets**                     | Whole set, doubling cascade, Feigenbaum point, period-3 window. |
| **Feigenbaum table rows**       | Zoom to that doubling point.                      |

The inset in the corner of the Mandelbrot plot shows the whole set, with a
box for the current view and the cursor in gold.

The readout gives c, the matching r, the attractor's period (or "chaotic")
and the Lyapunov exponent, recomputed live from the orbit.
