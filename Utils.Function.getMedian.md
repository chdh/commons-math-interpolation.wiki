[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / getMedian

# Function: getMedian()

```ts
function getMedian(a): number;
```

Defined in: [Utils.ts:206](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L206)

Returns the median of an array of numbers.

If the number of values is even, the mean of the two middle values is returned.
The passed array is not modified.

## Parameters

### a

`ArrayLike`\<`number`\>

The values. They should not contain `NaN`, otherwise the result is meaningless.

## Returns

`number`

The median, or `NaN` if the array is empty.
