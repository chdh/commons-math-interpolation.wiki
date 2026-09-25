[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / trimPoly

# Function: trimPoly()

```ts
function trimPoly(c): Float64Array;
```

Defined in: [Utils.ts:100](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L100)

Removes the zero-valued coefficients of the highest orders from a polynomial.

At least one coefficient is kept, so a zero polynomial is returned as `[0]`.

## Parameters

### c

`Float64Array`

The polynomial coefficients in ascending order.

## Returns

`Float64Array`

`c` itself if its highest-order coefficient is not zero (or if `c` is empty).
   Otherwise a `subarray()` view of `c`, which shares the same buffer.
