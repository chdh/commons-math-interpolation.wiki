[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / checkMonotonicallyIncreasing

# Function: checkMonotonicallyIncreasing()

```ts
function checkMonotonicallyIncreasing(a): void;
```

Defined in: [Utils.ts:117](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L117)

Checks that all values of a number sequence are finite and that the sequence is monotonically
increasing (non-decreasing). Adjacent values may be equal.

## Parameters

### a

`ArrayLike`\<`number`\>

The number sequence to be checked.

## Returns

`void`

## Throws

Error
   If a value is not finite or if the sequence is not monotonically increasing.
