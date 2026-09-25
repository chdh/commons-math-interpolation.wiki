[commons-math-interpolation](../wiki/Home) / [Loess](../wiki/Loess) / createLoessInterpolator

# Function: createLoessInterpolator()

```ts
function createLoessInterpolator(parms): UniFunction;
```

Defined in: [Loess.ts:186](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L186)

Returns a function that interpolates the LOESS-smoothed values of a dataset.

First, the smoothed y values of the points are computed with [smooth](../wiki/Loess.Function.smooth).
Then the knots for the interpolation are selected from the points:
points that are closer than `minXDistance` to the previous knot and points with a `NaN` smoothed value are skipped.
Finally, the knots are connected with the specified interpolation method.

## Parameters

### parms

[`LoessInterpolatorParms`](../wiki/Loess.Interface.LoessInterpolatorParms)

The parameters.

## Returns

[`UniFunction`](../wiki/Utils.TypeAlias.UniFunction)

A function which interpolates the smoothed dataset.

## Throws

Error
   For the invalid input conditions described for [smooth](../wiki/Loess.Function.smooth).
