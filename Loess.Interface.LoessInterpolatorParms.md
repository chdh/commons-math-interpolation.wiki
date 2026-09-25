[commons-math-interpolation](../wiki/Home) / [Loess](../wiki/Loess) / LoessInterpolatorParms

# Interface: LoessInterpolatorParms

Defined in: [Loess.ts:146](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L146)

Parameters for [createLoessInterpolator](../wiki/Loess.Function.createLoessInterpolator).

## Extends

- [`SmoothParms`](../wiki/Loess.Interface.SmoothParms)

## Properties

### accuracy?

```ts
optional accuracy?: number;
```

Defined in: [Loess.ts:124](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L124)

The accuracy threshold. Must be finite and >= 0.
If the median residual is less than or equal to this value, no more robustness iterations are performed.
Additionally, if the weighted standard deviation of the x values within a local regression is less than
this value, the slope of the local regression line is assumed to be 0.

#### Default Value

```ts
1E-12
```

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`accuracy`](../wiki/Loess.Interface.SmoothParms#accuracy)

***

### bandwidthFraction?

```ts
optional bandwidthFraction?: number;
```

Defined in: [Loess.ts:108](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L108)

The fraction of the points (with a non-zero weight) that is used for each local regression.
Must be greater than 0 and not greater than 1.
The resulting number of points is limited to at least 2 and at most all points.

#### Default Value

```ts
0.3
```

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`bandwidthFraction`](../wiki/Loess.Interface.SmoothParms#bandwidthfraction)

***

### diagInfo?

```ts
optional diagInfo?: LoessInterpolatorDiagInfo;
```

Defined in: [Loess.ts:168](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L168)

An optional object to receive diagnostics info.

#### Overrides

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`diagInfo`](../wiki/Loess.Interface.SmoothParms#diaginfo)

***

### interpolationMethod?

```ts
optional interpolationMethod?: BasicInterpolationMethod;
```

Defined in: [Loess.ts:155](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L155)

The interpolation method used to connect the smoothed points (knots).
If there are too few knots for the method, a simpler method is used
(akima → cubic → linear → nearestNeighbor).
If no knots remain, the returned function always returns `NaN`.

#### Default Value

```ts
"akima"
```

***

### minXDistance?

```ts
optional minXDistance?: number;
```

Defined in: [Loess.ts:163](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L163)

The minimum distance in x direction between the knots.
Points with an x value that is closer than this to the previous knot are skipped.
Points with the same x value as the previous knot are always skipped.
The default is 1/100 of the x range of the points.

***

### outlierDistanceFactor?

```ts
optional outlierDistanceFactor?: number;
```

Defined in: [Loess.ts:135](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L135)

The outlier distance, relative to the median residual. Must be finite and > 0.
In robustness iterations, points with a residual of at least `outlierDistanceFactor * medianResidual`
get the robustness weight 0. The other points are weighted with the bisquare function
`(1 - (residual / (outlierDistanceFactor * medianResidual))^2)^2`.
The median residual is computed over the points with a non-zero weight and a non-`NaN` smoothed value.
Points with a `NaN` smoothed value get the robustness weight 0.

#### Default Value

```ts
6
```

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`outlierDistanceFactor`](../wiki/Loess.Interface.SmoothParms#outlierdistancefactor)

***

### robustnessIters?

```ts
optional robustnessIters?: number;
```

Defined in: [Loess.ts:115](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L115)

The maximum number of additional robustness iterations. 0 for a single regression pass without robustness
weighting. Must be an integer >= 0.

#### Default Value

```ts
2
```

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`robustnessIters`](../wiki/Loess.Interface.SmoothParms#robustnessiters)

***

### weights?

```ts
optional weights?: ArrayLike<number>;
```

Defined in: [Loess.ts:100](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L100)

Optional weights of the points. The values must be finite and should not be negative.
Points with weight 0 are ignored for the local regressions, but a smoothed y value is computed for them.
If `undefined`, all points have the weight 1.

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`weights`](../wiki/Loess.Interface.SmoothParms#weights)

***

### xVals

```ts
xVals: ArrayLike<number>;
```

Defined in: [Loess.ts:88](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L88)

The x values of the points, in monotonically increasing order. Equal values are allowed.
The values must be finite.

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`xVals`](../wiki/Loess.Interface.SmoothParms#xvals)

***

### yVals

```ts
yVals: ArrayLike<number>;
```

Defined in: [Loess.ts:93](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Loess.ts#L93)

The y values of the points. The values must be finite.

#### Inherited from

[`SmoothParms`](../wiki/Loess.Interface.SmoothParms).[`yVals`](../wiki/Loess.Interface.SmoothParms#yvals)
