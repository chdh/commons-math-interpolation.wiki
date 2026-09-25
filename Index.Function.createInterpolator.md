[commons-math-interpolation](../wiki/Home) / [Index](../wiki/Index) / createInterpolator

# Function: createInterpolator()

```ts
function createInterpolator(
   interpolationMethod, 
   xVals, 
   yVals, 
   options?
): UniFunction;
```

Defined in: [Index.ts:74](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Index.ts#L74)

Returns an interpolating function for a dataset, using the interpolation method with the specified name.

To specify LOESS parameters, use [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator) directly.

## Parameters

### interpolationMethod

[`InterpolationMethod`](../wiki/Index.TypeAlias.InterpolationMethod)

The interpolation method.

### xVals

`ArrayLike`\<`number`\>

The arguments of the interpolation points, in strictly increasing order
   (for `"loess"`: in monotonically increasing order). The values must be finite.

### yVals

`ArrayLike`\<`number`\>

The values of the interpolation points.

### options?

[`InterpolatorOptions`](../wiki/Index.Interface.InterpolatorOptions)

Optional options.

## Returns

[`UniFunction`](../wiki/Utils.TypeAlias.UniFunction)

A function which interpolates the dataset.

## Throws

Error
   If the interpolation method is unknown, or for the invalid input conditions of the
   `create*Interpolator()` function of the method (e.g. too few points for the method).
