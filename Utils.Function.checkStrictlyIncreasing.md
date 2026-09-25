[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / checkStrictlyIncreasing

# Function: checkStrictlyIncreasing()

```ts
function checkStrictlyIncreasing(a): void;
```

Defined in: [Utils.ts:133](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L133)

Checks that all values of a number sequence are finite and that the sequence is strictly increasing.
Adjacent values must not be equal.

## Parameters

### a

`ArrayLike`\<`number`\>

The number sequence to be checked.

## Returns

`void`

## Throws

Error
   If a value is not finite or if the sequence is not strictly increasing.
