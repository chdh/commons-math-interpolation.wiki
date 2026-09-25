[commons-math-interpolation](../wiki/Home) / Index

# Index

Main entry point of the package.

Re-exports the main functions and types of the other modules, and provides [createInterpolator](../wiki/Index.Function.createInterpolator)
and [createInterpolatorWithFallback](../wiki/Index.Function.createInterpolatorWithFallback), which select the interpolation method by name.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [InterpolatorOptions](../wiki/Index.Interface.InterpolatorOptions) | Options for [createInterpolator](../wiki/Index.Function.createInterpolator) and [createInterpolatorWithFallback](../wiki/Index.Function.createInterpolatorWithFallback). |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [InterpolationMethod](../wiki/Index.TypeAlias.InterpolationMethod) | The names of all interpolation methods. |

## Functions

| Function | Description |
| ------ | ------ |
| [createInterpolator](../wiki/Index.Function.createInterpolator) | Returns an interpolating function for a dataset, using the interpolation method with the specified name. |
| [createInterpolatorWithFallback](../wiki/Index.Function.createInterpolatorWithFallback) | Returns an interpolating function for a dataset, using the interpolation method with the specified name or a simpler method if there are too few points (see [createBasicInterpolatorWithFallback](../wiki/BasicInterpolators.Function.createBasicInterpolatorWithFallback)). |

## References

### BasicInterpolationMethod

Re-exports [BasicInterpolationMethod](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod)

***

### computeAkimaPolyCoefficients

Re-exports [computeAkimaPolyCoefficients](../wiki/Akima.Function.computeAkimaPolyCoefficients)

***

### computeCubicPolyCoefficients

Re-exports [computeCubicPolyCoefficients](../wiki/Cubic.Function.computeCubicPolyCoefficients)

***

### computeLinearPolyCoefficients

Re-exports [computeLinearPolyCoefficients](../wiki/Linear.Function.computeLinearPolyCoefficients)

***

### createAkimaSplineInterpolator

Re-exports [createAkimaSplineInterpolator](../wiki/Akima.Function.createAkimaSplineInterpolator)

***

### createCubicSplineInterpolator

Re-exports [createCubicSplineInterpolator](../wiki/Cubic.Function.createCubicSplineInterpolator)

***

### createLinearInterpolator

Re-exports [createLinearInterpolator](../wiki/Linear.Function.createLinearInterpolator)

***

### createNearestNeighborInterpolator

Re-exports [createNearestNeighborInterpolator](../wiki/NearestNeighbor.Function.createNearestNeighborInterpolator)

***

### UniFunction

Re-exports [UniFunction](../wiki/Utils.TypeAlias.UniFunction)
