[commons-math-interpolation](../wiki/Home) / [Linear](../wiki/Linear) / computeLinearPolyCoefficients

# Function: computeLinearPolyCoefficients()

```ts
function computeLinearPolyCoefficients(xVals, yVals): Float64Array<ArrayBufferLike>[];
```

Defined in: [Linear.ts:54](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Linear.ts#L54)

Computes the polynomial coefficients for the linear interpolation of a dataset.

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
   in ascending order (`[yVals[i], slope]`) and relative to `xVals[i]`.
   A zero slope is trimmed, so a segment may contain only one coefficient.
   The result can be evaluated with [evaluatePolySegment](../wiki/Utils.Function.evaluatePolySegment).

## Throws

Error
   If `xVals` and `yVals` have different lengths, if there are fewer than 2 points,
   or if `xVals` contains non-finite values or is not strictly increasing.
