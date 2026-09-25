[commons-math-interpolation](../wiki/Home) / [Utils](../wiki/Utils) / assert

# Function: assert()

```ts
function assert(cond, msg?): asserts cond;
```

Defined in: [Utils.ts:27](https://github.com/chdh/commons-math-interpolation/blob/380d2d5e09e91fa3ab56de38a07317ef700456d3/src/Utils.ts#L27)

Throws an exception if the passed condition is not `true`.

This is a TypeScript assertion function. After a call, the compiler narrows `cond` to `true`.

## Parameters

### cond

`boolean`

The condition to be checked.

### msg?

`string`

An optional message for the exception.

## Returns

`asserts cond`

## Throws

Error
   If `cond` is not `true`.
