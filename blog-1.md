# Why `any` is Dangerous and `unknown` is Safer in TypeScript

## Introduction

In TypeScript, both `any` and `unknown` are used for uncertain data. But they are not equally safe.

## Why `any` is Called a “Type Safety Hole”

`any` disables TypeScript checking completely.

```ts
let value: any = 10;

console.log(value.toUpperCase());
```

This compiles, but crashes at runtime because numbers do not have `toUpperCase()`.

That’s why `any` is called a **type safety hole**.

## Why `unknown` is Safer

`unknown` is safer because TypeScript forces you to check the type first.

```ts
let value: unknown = "Hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

This process is called **type narrowing**.

Type narrowing helps TypeScript understand the exact type before allowing operations.

## Conclusion

- `any` removes type safety.
- `unknown` keeps code safer.
- Type narrowing prevents runtime errors.

In most cases, `unknown` is the better choice.