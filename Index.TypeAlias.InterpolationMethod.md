[commons-math-interpolation](../wiki/Home) / [Index](../wiki/Index) / InterpolationMethod

# Type Alias: InterpolationMethod

```ts
type InterpolationMethod = 
  | BasicInterpolationMethod
  | "loess";
```

Defined in: [Index.ts:27](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Index.ts#L27)

The names of all interpolation methods.

In addition to the [BasicInterpolationMethod](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod) names, `"loess"` selects LOESS/LOWESS local regression
with default parameters (see [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator)).
