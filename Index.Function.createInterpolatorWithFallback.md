[commons-math-interpolation](../wiki/Home) / [Index](../wiki/Index) / createInterpolatorWithFallback

# Function: createInterpolatorWithFallback()

```ts
function createInterpolatorWithFallback(
   interpolationMethod, 
   xVals, 
   yVals, 
   options?
): UniFunction;
```

Defined in: [Index.ts:101](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Index.ts#L101)

Returns an interpolating function for a dataset, using the interpolation method with the specified name
or a simpler method if there are too few points (see [createBasicInterpolatorWithFallback](../wiki/BasicInterpolators.Function.createBasicInterpolatorWithFallback)).

LOESS does not need a fallback here, because [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator) already applies the fallback
when connecting the smoothed points.

## Parameters

### interpolationMethod

[`InterpolationMethod`](../wiki/Index.TypeAlias.InterpolationMethod)

The requested interpolation method.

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
   If `xVals` and `yVals` have different lengths, if the interpolation method is unknown,
   or if `xVals` contains non-finite values or is not in the required order.
