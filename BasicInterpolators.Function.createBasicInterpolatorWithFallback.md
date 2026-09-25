[commons-math-interpolation](../wiki/Home) / [BasicInterpolators](../wiki/BasicInterpolators) / createBasicInterpolatorWithFallback

# Function: createBasicInterpolatorWithFallback()

```ts
function createBasicInterpolatorWithFallback(
   interpolationMethod, 
   xVals, 
   yVals
): UniFunction;
```

Defined in: [BasicInterpolators.ts:99](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/BasicInterpolators.ts#L99)

Returns an interpolating function for a dataset, using the specified basic interpolation method
or a simpler method if there are too few points (see [getFallbackInterpolationMethod](../wiki/BasicInterpolators.Function.getFallbackInterpolationMethod)).

## Parameters

### interpolationMethod

[`BasicInterpolationMethod`](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod)

The requested interpolation method.

### xVals

`ArrayLike`\<`number`\>

The arguments of the interpolation points, in strictly increasing order.
   The values must be finite.

### yVals

`ArrayLike`\<`number`\>

The values of the interpolation points.

## Returns

[`UniFunction`](../wiki/Utils.TypeAlias.UniFunction)

A function which interpolates the dataset.

## Throws

Error
   If `xVals` and `yVals` have different lengths, if the interpolation method is unknown,
   or if `xVals` contains non-finite values or is not strictly increasing.
