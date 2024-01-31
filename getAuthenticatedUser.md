# getAuthenticatedUser

Retrieves the currently authenticated user.

## Usage

```ts
import { type User, getAuthenticatedUser } from '@heybrostudio/lemonsqueezy.js'

const { error, data, statusCode } = await getAuthenticatedUser()
```

## Type Declarations

```ts
/**
 * Retrieve the authenticated user.
 *
 * @returns A user object.
 */
declare function getAuthenticatedUser(): Promise<FetchResponse<User>>
```

## Returns

```ts
{
  statusCode: number | null
  error: Error | null
  data: User | null
}
```

## Source

[Source](https://github.com/heybrostudio/lemonsqueezy.js/blob/main/src/users/index.ts) ~ [Type](https://github.com/heybrostudio/lemonsqueezy.js/blob/main/src/users/types.ts) ~ [Test](https://github.com/heybrostudio/lemonsqueezy.js/blob/main/test/users/index.test.ts)