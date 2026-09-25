[commons-math-interpolation](../wiki/Home) / [Loess](../wiki/Loess) / SmoothDiagInfo

# Interface: SmoothDiagInfo

Defined in: [Loess.ts:24](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L24)

Diagnostics info returned by [smooth](../wiki/Loess.Function.smooth).

To receive it, pass an object (e.g. `{}`) in [SmoothParms.diagInfo](../wiki/Loess.Interface.SmoothParms#diaginfo). The fields are set by `smooth()`.

## Extended by

- [`LoessInterpolatorDiagInfo`](../wiki/Loess.Interface.LoessInterpolatorDiagInfo)

## Properties

### lastMedianResidual?

```ts
optional lastMedianResidual?: number;
```

Defined in: [Loess.ts:41](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L41)

The median residual that stopped the iteration early because it was less than
or equal to [SmoothParms.accuracy](../wiki/Loess.Interface.SmoothParms#accuracy). `undefined` if the iteration was not stopped early.

***

### robustnessIters

```ts
robustnessIters: number;
```

Defined in: [Loess.ts:29](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L29)

The number of robustness iterations actually performed.

***

### robustnessWeights?

```ts
optional robustnessWeights?: Float64Array<ArrayBufferLike>;
```

Defined in: [Loess.ts:47](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L47)

The robustness weights of the points that were used in the last iteration.
`undefined` if no robustness iteration was performed.

***

### secondLastMedianResidual?

```ts
optional secondLastMedianResidual?: number;
```

Defined in: [Loess.ts:35](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L35)

The median residual from which the robustness weights of the last performed robustness iteration
were computed. `undefined` if no robustness iteration was performed.
