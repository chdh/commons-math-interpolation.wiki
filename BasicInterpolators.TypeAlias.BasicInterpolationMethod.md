[commons-math-interpolation](../wiki/Home) / [BasicInterpolators](../wiki/BasicInterpolators) / BasicInterpolationMethod

# Type Alias: BasicInterpolationMethod

```ts
type BasicInterpolationMethod = "akima" | "cubic" | "linear" | "nearestNeighbor";
```

Defined in: [BasicInterpolators.ts:23](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/BasicInterpolators.ts#L23)

The names of the basic interpolation methods (all methods except LOESS).

- `"akima"`: Akima cubic spline interpolation, requires at least 5 points.
- `"cubic"`: Natural cubic spline interpolation, requires at least 3 points.
- `"linear"`: Linear interpolation, requires at least 2 points.
- `"nearestNeighbor"`: Nearest neighbor interpolation, also accepts 0 or 1 points.
