# AI R&D Assignment — Parametric Curve Fit

## Problem
The unknown parameters `theta`, `M`, `X` need to be recovered in:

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

**Fitting the curve**

1. The curve is built for a guessed `(theta, M, X)` by sampling `t` at many
   points between 6 and 60.
2. For every real data point, the closest point on that guessed curve is
   found.
3. All those distances are added up into one error number. This is the same
   idea as the L1 distance the assignment uses to grade answers.
4. The allowed range for `theta`, `M`, and `X` is searched using
   `scipy.optimize.differential_evolution`, which tries many combinations and
   keeps the one with the smallest error.
5. The best answer is polished with `Nelder-Mead` to get cleaner decimal
   values.
6. The curve is rebuilt with the final numbers and checked to confirm every
   data point sits almost exactly on it.

## Result

| Parameter | Value        |
|-----------|--------------|
| theta     | 30°  (0.5236 rad) |
| M         | 0.03         |
| X         | 55           |
