# createCustomer

Create a customer.

## Usage

```ts
import { type NewCustomer, Type Customer, createCustomer } from '@heybrostudio/lemonsqueezy.js'

const storeId = 123456
const newCustomer: NewCustomer = { name: 'test', email: 'test@example.com' } 
const { statusCode, error, data } = await createCustomer(storeId, newCustomer)
```

## Type Declarations

```ts
/**
 * Create a customer.
 *
 * @param storeId (Required)The Store ID.
 * @param customer (Required) The new customer information.
 * @param customer.name (Required) The name of the customer.
 * @param customer.email (Required) The email of the customer.
 * @param customer.city (Optional) The city of the customer.
 * @param customer.region (Optional) The region of the customer.
 * @param customer.country (Optional) The [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) two-letter country code for the customer (e.g. `US`, `GB`, etc).
 * @returns A customer object.
 */
declare function createCustomer(storeId: number | string, customer: NewCustomer): Promise<FetchResponse<Customer>>
```

## Returns

```ts
{
  statusCode: number | null
  error: Error | null
  data: Customer | null
}
```

## Source

[Source](https://github.com/heybrostudio/lemonsqueezy.js/blob/08f0717cd4d37ff6fc543740dceea1a0c4cb25f9/src/customers/index.ts#L23-L43) ~ [Type](https://github.com/heybrostudio/lemonsqueezy.js/blob/08f0717cd4d37ff6fc543740dceea1a0c4cb25f9/src/customers/types.ts#L96) ~ [Test](https://github.com/heybrostudio/lemonsqueezy.js/blob/08f0717cd4d37ff6fc543740dceea1a0c4cb25f9/test/customers/index.test.ts#L23-L115)

# updateCustomer

Update a customer.

## Usage

## Type Declarations

## Returns

## Source

[Source]() ~ [Type]() ~ [Test]()

# archiveCustomer

Archive a customer.

## Usage

## Type Declarations

## Returns

## Source

[Source]() ~ [Type]() ~ [Test]()

# getCustomer

Retrieve a customer.

## Usage

## Type Declarations

## Returns

## Source

[Source]() ~ [Type]() ~ [Test]()

# listCustomers

List all customers.

## Usage

## Type Declarations

## Returns

## Source

[Source]() ~ [Type]() ~ [Test]()