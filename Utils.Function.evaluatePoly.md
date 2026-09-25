[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / evaluatePoly

# Function: evaluatePoly()

```ts
function evaluatePoly(c, x): number;
```

Defined in: [Utils.ts:77](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L77)

Evaluates a polynomial, using Horner's method.

## Parameters

### c

`ArrayLike`\<`number`\>

The polynomial coefficients in ascending order,
   i.e. the polynomial is `c[0] + c[1] * x + c[2] * x^2 + ...`.

### x

`number`

The argument value.

## Returns

`number`

The value of the polynomial at `x`, or 0 if `c` is empty.
