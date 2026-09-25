[commons-math-interpolation](../wiki/Home) / [Loess](../wiki/Loess) / LoessInterpolatorDiagInfo

# Interface: LoessInterpolatorDiagInfo

Defined in: [Loess.ts:56](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L56)

Diagnostics info returned by [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator).

To receive it, pass an object (e.g. `{}`) in [LoessInterpolatorParms.diagInfo](../wiki/Loess.Interface.LoessInterpolatorParms#diaginfo).
The fields are set by `createLoessInterpolator()`.

## Extends

- [`SmoothDiagInfo`](../wiki/Loess.Interface.SmoothDiagInfo)

## Properties

### fitYVals

```ts
fitYVals: Float64Array;
```

Defined in: [Loess.ts:61](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L61)

The smoothed y values of all points, as returned by [smooth](../wiki/Loess.Function.smooth).

***

### knotFilter

```ts
knotFilter: boolean[];
```

Defined in: [Loess.ts:66](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L66)

For each point, `true` if the point is used as a knot for the interpolation, `false` if it is skipped.

***

### knotXVals

```ts
knotXVals: Float64Array;
```

Defined in: [Loess.ts:71](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L71)

The x values of the knots.

***

### knotYVals

```ts
knotYVals: Float64Array;
```

Defined in: [Loess.ts:76](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L76)

The y values (smoothed) of the knots.

***

### lastMedianResidual?

```ts
optional lastMedianResidual?: number;
```

Defined in: [Loess.ts:41](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L41)

The median residual that stopped the iteration early because it was less than
or equal to [SmoothParms.accuracy](../wiki/Loess.Interface.SmoothParms#accuracy). `undefined` if the iteration was not stopped early.

#### Inherited from

[`SmoothDiagInfo`](../wiki/Loess.Interface.SmoothDiagInfo).[`lastMedianResidual`](../wiki/Loess.Interface.SmoothDiagInfo#lastmedianresidual)

***

### robustnessIters

```ts
robustnessIters: number;
```

Defined in: [Loess.ts:29](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L29)

The number of robustness iterations actually performed.

#### Inherited from

[`SmoothDiagInfo`](../wiki/Loess.Interface.SmoothDiagInfo).[`robustnessIters`](../wiki/Loess.Interface.SmoothDiagInfo#robustnessiters)

***

### robustnessWeights?

```ts
optional robustnessWeights?: Float64Array<ArrayBufferLike>;
```

Defined in: [Loess.ts:47](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L47)

The robustness weights of the points that were used in the last iteration.
`undefined` if no robustness iteration was performed.

#### Inherited from

[`SmoothDiagInfo`](../wiki/Loess.Interface.SmoothDiagInfo).[`robustnessWeights`](../wiki/Loess.Interface.SmoothDiagInfo#robustnessweights)

***

### secondLastMedianResidual?

```ts
optional secondLastMedianResidual?: number;
```

Defined in: [Loess.ts:35](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L35)

The median residual from which the robustness weights of the last performed robustness iteration
were computed. `undefined` if no robustness iteration was performed.

#### Inherited from

[`SmoothDiagInfo`](../wiki/Loess.Interface.SmoothDiagInfo).[`secondLastMedianResidual`](../wiki/Loess.Interface.SmoothDiagInfo#secondlastmedianresidual)
