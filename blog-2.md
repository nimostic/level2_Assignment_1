# How `Pick` and `Omit` Keep TypeScript Code DRY

## Introduction

`Pick` and `Omit` help create smaller versions of an interface without rewriting code.

This keeps code clean and DRY (Don’t Repeat Yourself).

## Using `Pick`

`Pick` selects specific properties from a type.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type LoginUser = Pick<User, "email" | "password">;
```

Here, `LoginUser` only contains `email` and `password`.

## Using `Omit`

`Omit` removes specific properties from a type.

```ts
type PublicUser = Omit<User, "password">;
```

Now `PublicUser` contains everything except `password`.

## Why They Are Useful

- Reduce code duplication
- Reuse one main interface
- Make code easier to maintain

If the main interface changes, related types update automatically.

## Conclusion

- `Pick` selects needed properties.
- `Omit` removes unnecessary properties.
- Both help keep TypeScript code reusable and DRY.