# AI R&D Assignment — Parametric Curve Fit

## Problem
Recover the unknown parameters `theta`, `M`, `X` in:

```
x = t*cos(theta) - e^(M|t|) * sin(0.3t) * sin(theta) + X
y = 42 + t*sin(theta) + e^(M|t|) * sin(0.3t) * cos(theta)
```

for `t` in `(6, 60)`, given 1500 unordered `(x, y)` points sampled from the curve
(`xy_data.csv`), with:

```
0 deg < theta < 50 deg
-0.05 < M < 0.05
0 < X < 100
```

## Approach

1. **Model the curve.** For any candidate `(theta, M, X)`, generate the curve by
   sampling `t` densely (6000+ points) over `(6, 60)`.
2. **Score a candidate.** For every real data point, find the nearest point on
   the candidate curve (via a KD-tree for speed) and sum the squared distances.
   This mirrors the assignment's own L1-distance grading metric.
3. **Global search.** Use `scipy.optimize.differential_evolution` over the full
   allowed parameter box to avoid getting stuck in a local minimum (the
   `sin(0.3t)` term makes the error surface bumpy).
4. **Local polish.** Refine the best candidate with `Nelder-Mead` to tighten
   the last few decimal digits.
5. **Verify.** Rebuild the curve with the final parameters and confirm the
   maximum distance from any data point to the curve is ~0.

## Result

| Parameter | Value        |
|-----------|--------------|
| theta     | 30°  (0.5236 rad) |
| M         | 0.03         |
| X         | 55           |

Verification: max distance from any of the 1500 data points to the fitted
curve is **~0.0023**, i.e. essentially a perfect match (residual is just
floating point noise in how the data was generated).

## Files
- `solve_curve.py` — full, runnable script (Kaggle-ready) that loads the data,
  runs the fit, verifies it, and prints the final answer + Desmos string.
- `fit_verification.png` — plot overlaying the data points and fitted curve.

## How to submit

1. **GitHub repo**: push `solve_curve.py`, `xy_data.csv` (or a note on where to
   get it), `fit_verification.png`, and this `README.md`.
2. **In the README**, paste the Desmos equation string (see below) as required
   by the assignment's submission format.
3. **Report the unknowns** clearly: `theta = 30 deg, M = 0.03, X = 55`.

## Desmos verification steps

1. Go to the assignment's Desmos link (or open a new
   [Desmos calculator](https://www.desmos.com/calculator)).
2. Click the `+` to add a new expression.
3. Paste this exactly:

```
\left(t*\cos(0.5236)-e^{0.03\left|t\right|}\cdot\sin(0.3t)\sin(0.5236)+55,42+t*\sin(0.5236)+e^{0.03\left|t\right|}\cdot\sin(0.3t)\cos(0.5236)\right)
```

4. Desmos will detect `t` as a parameter and show a "domain" option under the
   expression — click it and set `6 <= t <= 60` (matches the example in the
   assignment PDF).
5. To visually confirm the fit: click the folder/table icon, paste in the
   `x, y` columns from `xy_data.csv` as a table (or import it), and check the
   points sit directly on your red curve.
6. Save a copy of this Desmos graph and include the link/screenshot in your
   submission.
