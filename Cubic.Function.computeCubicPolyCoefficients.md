[commons-math-interpolation](../wiki/Home) / [Cubic](../wiki/Cubic) / computeCubicPolyCoefficients

# Function: computeCubicPolyCoefficients()

```ts
function computeCubicPolyCoefficients(xVals, yVals): Float64Array<ArrayBufferLike>[];
```

Defined in: [Cubic.ts:69](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Cubic.ts#L69)

Computes the polynomial coefficients for the natural cubic spline
interpolation of a dataset.

## Parameters

### xVals

`ArrayLike`\<`number`\>

The arguments of the interpolation points, in strictly increasing order.
   The values must be finite.

### yVals

`ArrayLike`\<`number`\>

The values of the interpolation points.

## Returns

`Float64Array`\<`ArrayBufferLike`\>[]

The polynomial coefficients of the `xVals.length - 1` segments.
   Element `i` contains the coefficients of the segment from `xVals[i]` to `xVals[i + 1]`,
   in ascending order (up to 4 coefficients) and relative to `xVals[i]`.
   Zero coefficients of the highest orders are trimmed.
   The result can be evaluated with [evaluatePolySegment](../wiki/Utils.Function.evaluatePolySegment).

## Throws

Error
   If `xVals` and `yVals` have different lengths, if there are fewer than 3 points,
   or if `xVals` contains non-finite values or is not strictly increasing.
