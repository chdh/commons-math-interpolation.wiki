[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / createDomainRestrictedUniFunction

# Function: createDomainRestrictedUniFunction()

```ts
function createDomainRestrictedUniFunction(
   f, 
   xMin, 
   xMax
): UniFunction;
```

Defined in: [Utils.ts:235](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L235)

Wraps a function in another function that returns `NaN` when the argument is outside
the domain `xMin ... xMax`.

## Parameters

### f

[`UniFunction`](../wiki/Utils.TypeAlias.UniFunction)

The function to be wrapped.

### xMin

`number`

The lower bound of the domain (inclusive).

### xMax

`number`

The upper bound of the domain (inclusive).

## Returns

[`UniFunction`](../wiki/Utils.TypeAlias.UniFunction)

A function that returns `f(x)` for `xMin <= x <= xMax` and otherwise `NaN`,
   including when `x` is `NaN`.
