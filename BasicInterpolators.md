[commons-math-interpolation](../wiki/Home) / BasicInterpolators

# BasicInterpolators

Dispatcher for the basic interpolation methods (without LOESS).

This module is separate from `Index.ts` so that `Loess.ts` can use it without creating a circular dependency.

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [BasicInterpolationMethod](../wiki/BasicInterpolators.TypeAlias.BasicInterpolationMethod) | The names of the basic interpolation methods (all methods except LOESS). |

## Functions

| Function | Description |
| ------ | ------ |
| [createBasicInterpolator](../wiki/BasicInterpolators.Function.createBasicInterpolator) | Returns an interpolating function for a dataset, using the specified basic interpolation method. |
| [createBasicInterpolatorWithFallback](../wiki/BasicInterpolators.Function.createBasicInterpolatorWithFallback) | Returns an interpolating function for a dataset, using the specified basic interpolation method or a simpler method if there are too few points (see [getFallbackInterpolationMethod](../wiki/BasicInterpolators.Function.getFallbackInterpolationMethod)). |
| [getFallbackInterpolationMethod](../wiki/BasicInterpolators.Function.getFallbackInterpolationMethod) | Degrades an interpolation method when there are too few points for it. |
