# getAuthenticatedUser

Retrieves the currently authenticated user.

## Usage

```ts
import { getAuthenticatedUser } from '@heybrostudio/lemonsqueezy.js'

const { error, data, statusCode } = await getAuthenticatedUser()
```

## Type Declarations

```ts
/**
 * Retrieve the authenticated user.
 *
 * @returns A user object.
 */
declare function getAuthenticatedUser(): Promise<{
  statusCode: number | null
  error: Error | null
  data: {
    jsonapi: {
      version: string
    }
    links: {
      self: string
    }
    meta: {
      test_mode: boolean
    }
    data: {
      type: string
      id: string
      attributes: {
        /**
         * The name of the user.
         */
        name: string
        /**
         * The email address of the user.
         */
        email: string
        /**
         * A randomly generated hex color code for the user. We use this internally as the background color of an avatar if the user has not uploaded a custom avatar.
         */
        color: string
        /**
         * A URL to the avatar image for this user. If the user has not uploaded a custom avatar, this will point to their Gravatar URL.
         */
        avatar_url: string
        /**
         * Has the value `true` if the user has uploaded a custom avatar image.
         */
        has_custom_avatar: boolean
        /**
         * An [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was created.
         * e.g. "2021-05-24T14:08:31.000000Z"
         */
        createdAt: string
        /**
         * An [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was last updated.
         * e.g. "2021-08-26T13:24:54.000000Z"
         */
        updatedAt: string
      }
      links: {
        self: string
      }
    }
  } | null
}>
```

## Source

[Source](https://github.com/heybrostudio/lemonsqueezy.js/blob/main/src/users/index.ts) ~ [Type](https://github.com/heybrostudio/lemonsqueezy.js/blob/main/src/users/types.ts) ~ [Test](https://github.com/heybrostudio/lemonsqueezy.js/blob/main/test/users/index.test.ts)