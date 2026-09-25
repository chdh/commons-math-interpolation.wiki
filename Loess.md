[commons-math-interpolation](../wiki/Home) / Loess

# Loess

LOESS/LOWESS local regression.

This module implements the LOESS/LOWESS algorithm for local regression
(see [Local regression](https://en.wikipedia.org/wiki/Local_regression)).
For each point, a weighted linear least-squares fit is computed over the neighboring points.
Optional robustness iterations reduce the influence of outliers.

[smooth](../wiki/Loess.Function.smooth) computes the smoothed y values of the points.
[createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator) additionally connects the smoothed points with an interpolation method
and returns a function.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [LoessInterpolatorDiagInfo](../wiki/Loess.Interface.LoessInterpolatorDiagInfo) | Diagnostics info returned by [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator). |
| [LoessInterpolatorParms](../wiki/Loess.Interface.LoessInterpolatorParms) | Parameters for [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator). |
| [SmoothDiagInfo](../wiki/Loess.Interface.SmoothDiagInfo) | Diagnostics info returned by [smooth](../wiki/Loess.Function.smooth). |
| [SmoothParms](../wiki/Loess.Interface.SmoothParms) | Parameters for [smooth](../wiki/Loess.Function.smooth). |

## Functions

| Function | Description |
| ------ | ------ |
| [calculateLocalLinearRegression](../wiki/Loess.Function.calculateLocalLinearRegression) | Calculates the weighted least-squares linear fit at position `x` over the points `iLeft ... iRight`. |
| [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator) | Returns a function that interpolates the LOESS-smoothed values of a dataset. |
| [smooth](../wiki/Loess.Function.smooth) | Computes the weighted LOESS linear fit on a sequence of points. |
