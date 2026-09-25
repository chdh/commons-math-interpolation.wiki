[commons-math-interpolation](../wiki/Home) / Utils

# Utils

Utility functions and types used by the other modules of this package.

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [UniFunction](../wiki/Utils.TypeAlias.UniFunction) | A univariate numeric function, i.e. a function that maps a number to a number. |

## Functions

| Function | Description |
| ------ | ------ |
| [assert](../wiki/Utils.Function.assert) | Throws an exception if the passed condition is not `true`. |
| [binarySearch](../wiki/Utils.Function.binarySearch) | Searches a sorted array for a value, using the binary search algorithm. |
| [checkFinite](../wiki/Utils.Function.checkFinite) | Checks that all values of a number sequence are finite. |
| [checkMonotonicallyIncreasing](../wiki/Utils.Function.checkMonotonicallyIncreasing) | Checks that all values of a number sequence are finite and that the sequence is monotonically increasing (non-decreasing). Adjacent values may be equal. |
| [checkStrictlyIncreasing](../wiki/Utils.Function.checkStrictlyIncreasing) | Checks that all values of a number sequence are finite and that the sequence is strictly increasing. Adjacent values must not be equal. |
| [createDomainRestrictedUniFunction](../wiki/Utils.Function.createDomainRestrictedUniFunction) | Wraps a function in another function that returns `NaN` when the argument is outside the domain `xMin ... xMax`. |
| [evaluatePoly](../wiki/Utils.Function.evaluatePoly) | Evaluates a polynomial, using Horner's method. |
| [evaluatePolySegment](../wiki/Utils.Function.evaluatePolySegment) | Evaluates a piecewise polynomial function (e.g. a spline) at the specified argument value. |
| [getMedian](../wiki/Utils.Function.getMedian) | Returns the median of an array of numbers. |
| [trimPoly](../wiki/Utils.Function.trimPoly) | Removes the zero-valued coefficients of the highest orders from a polynomial. |
