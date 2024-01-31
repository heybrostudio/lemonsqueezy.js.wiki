# getFile

Retrieves the file with the given ID.

## Usage

```ts
import { type File, getFile } from '@heybrostudio/lemonsqueezy.js'

const fileId = 234567
const { statusCode, error, data } = await getFile(fileId)
```

With related resources:

```ts
import { type GetFileParams, type File, getFile } from '@heybrostudio/lemonsqueezy.js'

const fileId = 234567
const { statusCode, error, data } = await getFile(priceId, { include: ['variant'] })
```

## Type Declarations

```ts
/**
 * Retrieve a file.
 *
 * @param fileId The given file id
 * @param [params] (Optional) Additional parameters.
 * @param [params.include] (Optional) Related resources.
 * @returns A file object.
 */
declare function getFile(fileId: number | string, params?: GetFileParams): Promise<FetchResponse<File>>
```

## Returns

Returns a file object.

```ts
{
  statusCode: number | null
  error: Error | null
  data: File | null
}
```
## Source

[Source](https://github.com/heybrostudio/lemonsqueezy.js/blob/81528faaf2cc87136ec0341b0fbe234d6e96625f/src/files/index.ts#L12-L17) ~ [Type](https://github.com/heybrostudio/lemonsqueezy.js/blob/81528faaf2cc87136ec0341b0fbe234d6e96625f/src/files/types.ts#L63) ~ [Test](https://github.com/heybrostudio/lemonsqueezy.js/blob/81528faaf2cc87136ec0341b0fbe234d6e96625f/test/files/index.test.ts#L14-L119)

# listFiles

Returns a paginated list of files.

## Usage

```ts
import { type ListFiles, listFiles } from '@heybrostudio/lemonsqueezy.js'

const { statusCode, error, data } = await listFiles()
```

With filter:

```ts
import { type ListFiles, type ListFilesParams, listFiles } from '@heybrostudio/lemonsqueezy.js'

const { statusCode, error, data } = await listFiles({ filter: { variantId: 234567 } })
```

With pagination:

```ts
import { type ListFiles, type ListFilesParams, listFiles } from '@heybrostudio/lemonsqueezy.js'

const { statusCode, error, data } = await listFiles({ page: { number: 1, size: 10 } })
```

With related resources:

```ts
import { type ListFiles, type ListFilesParams, listFiles } from '@heybrostudio/lemonsqueezy.js'

const { statusCode, error, data } = await listFiles({ include: ['variant'] })
```

## Type Declarations

```ts
/**
 * List all files.
 *
 * @param [params] (Optional) Additional parameters.
 * @param [params.filter] (Optional) Filter parameters.
 * @param [params.filter.variantId] (Optional) Only return files belonging to the variant with this ID.
 * @param [params.page] (Optional) Custom paginated queries.
 * @param [params.page.number] (Optional) The parameter determine which page to retrieve.
 * @param [params.page.size] (Optional) The parameter to determine how many results to return per page.
 * @param [params.include] (Optional) Related resources.
 * @returns A paginated list of file objects ordered by `sort`.
 */
declare function listFiles(params?: ListFilesParams): Promise<FetchResponse<ListFiles>>
```

## Returns

Returns a paginated list of file objects ordered by `sort`.

```ts
{
  statusCode: number | null
  error: Error | null
  data: ListFiles | null
}
```

## Source

[Source](https://github.com/heybrostudio/lemonsqueezy.js/blob/81528faaf2cc87136ec0341b0fbe234d6e96625f/src/files/index.ts#L31-L35) ~ [Type](https://github.com/heybrostudio/lemonsqueezy.js/blob/81528faaf2cc87136ec0341b0fbe234d6e96625f/src/files/types.ts#L64) ~ [Test](https://github.com/heybrostudio/lemonsqueezy.js/blob/81528faaf2cc87136ec0341b0fbe234d6e96625f/test/files/index.test.ts#L121-L239)