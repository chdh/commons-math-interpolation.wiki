[commons-math-interpolation](../wiki/Home) / [Loess](../wiki/Loess) / smooth

# Function: smooth()

```ts
function smooth(parms): Float64Array;
```

Defined in: [Loess.ts:263](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L263)

Computes the weighted LOESS linear fit on a sequence of points.

For each point, a local linear regression is computed over the `bandwidthFraction` part of the points
(with a non-zero weight) that are nearest to it. The points are weighted by the product of their weights
and the tri-cube function of their x distance.
In each robustness iteration, the robustness weights of the points are computed from the residuals
of the previous pass (see [SmoothParms.outlierDistanceFactor](../wiki/Loess.Interface.SmoothParms#outlierdistancefactor)) and the regression is repeated.

If there are no more than 2 points, a copy of `yVals` is returned.

## Parameters

### parms

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms)

The parameters.

## Returns

`Float64Array`

The smoothed y values of the points. An element is `NaN` if the sum of the weights
   within its local regression is 0.

## Throws

Error
   If the array lengths do not match, if `xVals` contains non-finite values or is not monotonically
   increasing, if `yVals` or `weights` contain non-finite values, if a numeric parameter is invalid,
   or if fewer than 2 points have a non-zero weight.
