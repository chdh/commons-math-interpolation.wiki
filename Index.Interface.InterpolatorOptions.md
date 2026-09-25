[commons-math-interpolation](../wiki/Home) / [Index](../wiki/Index) / InterpolatorOptions

# Interface: InterpolatorOptions

Defined in: [Index.ts:32](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Index.ts#L32)

Options for [createInterpolator](../wiki/Index.Function.createInterpolator) and [createInterpolatorWithFallback](../wiki/Index.Function.createInterpolatorWithFallback).

## Properties

### domainRestricted?

```ts
optional domainRestricted?: boolean;
```

Defined in: [Index.ts:40](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Index.ts#L40)

`true` if the returned function should return `NaN` when its argument is outside the range
`xVals[0] ... xVals[xVals.length - 1]`.
`false` if arguments outside that range should be extrapolated.

#### Default Value

```ts
false
```
