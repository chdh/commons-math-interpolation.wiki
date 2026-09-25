[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / checkFinite

# Function: checkFinite()

```ts
function checkFinite(a): void;
```

Defined in: [Utils.ts:148](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L148)

Checks that all values of a number sequence are finite.

## Parameters

### a

`ArrayLike`\<`number`\>

The number sequence to be checked.

## Returns

`void`

## Throws

Error
   If a value is not a finite number (e.g. `NaN`, `Infinity`, `-Infinity` or a non-number).
