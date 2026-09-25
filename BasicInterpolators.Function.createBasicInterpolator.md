[commons-math-interpolation](../wiki/Home) / [BasicInterpolators](../wiki/BasicInterpolators) / createBasicInterpolator

# Function: createBasicInterpolator()

```ts
function createBasicInterpolator(
   interpolationMethod, 
   xVals, 
   yVals
): UniFunction;
```

Defined in: [BasicInterpolators.ts:41](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/BasicInterpolators.ts#L41)

Returns an interpolating function for a dataset, using the specified basic interpolation method.

## Parameters

### interpolationMethod

[`BasicInterpolationMethod`](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod)

The interpolation method.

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
   If the interpolation method is unknown, or for the invalid input conditions of the
   `create*Interpolator()` function of the method (e.g. too few points for the method).
