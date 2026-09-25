[commons-math-interpolation](../wiki/Home) / [BasicInterpolators](../wiki/BasicInterpolators) / getFallbackInterpolationMethod

# Function: getFallbackInterpolationMethod()

```ts
function getFallbackInterpolationMethod(interpolationMethod, n): BasicInterpolationMethod;
```

Defined in: [BasicInterpolators.ts:68](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/BasicInterpolators.ts#L68)

Degrades an interpolation method when there are too few points for it.

- `"akima"` with fewer than 5 points is replaced by `"cubic"`.
- `"cubic"` with fewer than 3 points is replaced by `"linear"`.
- Any method with fewer than 2 points is replaced by `"nearestNeighbor"`.
  The resulting function returns the y value of the single point, or `NaN` if there are no points.

The rules are applied one after the other, so e.g. `"akima"` with 2 points results in `"linear"`.

## Parameters

### interpolationMethod

[`BasicInterpolationMethod`](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod)

The requested interpolation method.

### n

`number`

The number of points.

## Returns

[`BasicInterpolationMethod`](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod)

The interpolation method that can be used for `n` points.
