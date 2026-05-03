# Part 2 — Foundations: The GraphQL Mental Model

> *This is Part 2 of [Building GraphQL APIs with .NET — An Architect's Practical Guide](#).
> We use a Product Catalog & Order Management domain throughout the series.
> If you haven't read [Part 1](./part-01-why-graphql.md), the context on when to use GraphQL is worth reviewing first.*

---

Before writing a single line of .NET code, you need a solid mental model of how GraphQL actually works. Not the syntax — the mechanics. Architects who skip this step build APIs that work fine in demos and fall apart under real load.

This part covers four foundational concepts: schema-first thinking, the resolver pattern, the N+1 problem, and introspection. Each one has direct consequences for how you design, secure, and operate your API.

---

## 2.1 Schema-First Thinking — Types, Queries, Mutations, Subscriptions

GraphQL is a typed query language. Everything starts with the schema — a contract that describes what data exists, what operations are available, and what types those operations return. Before any resolver is written, before any database is connected, the schema defines the surface area of your API.

### Two ways to build a schema

In .NET, you have two approaches: **schema-first** and **code-first**.

**Schema-first** means you write the SDL (Schema Definition Language) directly — the GraphQL type definitions in `.graphql` files — and then wire resolvers to them. The schema is the source of truth, and the code follows.

```graphql
# schema.graphql
type Product {
  id: ID!
  sku: String!
  name: String!
  price: Decimal!
  category: Category!
}

type Query {
  product(id: ID!): Product
  products(filter: ProductFilterInput): [Product!]!
}

type Mutation {
  createProduct(input: CreateProductInput!): Product!
  updateProductPrice(id: ID!, price: Decimal!): Product!
}
```

**Code-first** means you define types and resolvers in C#, and the schema is generated from that code. In Hot Chocolate, this looks like:

```csharp
public class ProductType : ObjectType<Product>
{
    protected override void Configure(IObjectTypeDescriptor<Product> descriptor)
    {
        descriptor.Field(p => p.Id).Type<NonNullType<IdType>>();
        descriptor.Field(p => p.Sku).Type<NonNullType<StringType>>();
        descriptor.Field(p => p.Name).Type<NonNullType<StringType>>();
        descriptor.Field(p => p.Price).Type<NonNullType<DecimalType>>();
        descriptor.Field(p => p.Category).Type<NonNullType<CategoryType>>();
    }
}

public class QueryType : ObjectType
{
    protected override void Configure(IObjectTypeDescriptor descriptor)
    {
        descriptor
            .Field("product")
            .Argument("id", a => a.Type<NonNullType<IdType>>())
            .Resolve(ctx => /* resolver logic */);
    }
}
```

### Tradeoffs, honestly

| | Schema-first | Code-first |
|---|---|---|
| Schema visibility | Explicit, standalone `.graphql` files | Generated — need tooling to inspect |
| Team collaboration | Designers, frontend, backend align on SDL | Backend-centric |
| Refactoring | Schema changes require coordinated updates | Rename a C# property, schema updates automatically |
| Type safety | Resolver-schema mismatches caught at runtime | Caught at compile time |
| Tooling in .NET | Less native support; requires manual wiring | Hot Chocolate is built around code-first |
| Suitable for | API-first teams, cross-functional schema design | .NET-native teams, rapid iteration |

Neither is universally better. Schema-first is often the right choice when multiple teams — frontend, mobile, backend — are co-designing the API contract. The SDL becomes the shared language. Code-first makes more sense when the team is primarily .NET engineers and the schema is downstream of the domain model, not upstream of it.

This series uses **code-first** because it maps more naturally to C# and is better supported by Hot Chocolate. But the architectural concepts apply equally to both approaches.

### The four root operation types

Every GraphQL schema has up to four root types. Understanding what each is for — and what it isn't for — matters before you start designing.

**Query** — for reads. Queries are expected to be side-effect free. Clients use them to fetch data. They can be executed in parallel.

**Mutation** — for writes. Mutations are executed serially. A mutation changes state and typically returns the modified object. This is where you create orders, update product prices, assign cases.

**Subscription** — for real-time events. A client subscribes to a stream; the server pushes data as events occur. Order status changes, queue updates, live inventory alerts. Not every API needs subscriptions — we cover them in depth in Part 8.

**[Subscription is optional]** — a schema with only Query and Mutation is perfectly complete for most use cases.

One thing worth being explicit about: GraphQL does not have a concept of REST-style resources. There is no `/products` or `/orders/123`. There is a single endpoint (typically `/graphql`), and the operation type plus field name determine what happens. This is a shift in thinking for teams coming from REST, and it affects how you approach routing, monitoring, and rate limiting.

### Nullability — a design decision, not a default

In GraphQL, every field is nullable by default. A `String` field can return `null` if no value exists. A `String!` (with the exclamation mark) is non-null — the server guarantees it will never return null for that field.

This matters architecturally because your nullability decisions shape how clients handle errors. If a resolver fails on a non-null field, GraphQL propagates the null upward through the response tree, potentially nulling out the entire parent object. Aggressive non-null marking in your schema can cause partial responses to collapse further than intended.

A practical rule: mark fields non-null when you can genuinely guarantee the value will always be present — IDs, required fields, collection types when an empty list is preferable to null. Be conservative with nested objects.

```graphql
type Order {
  id: ID!                     # Always present — non-null
  status: OrderStatus!        # Always present — non-null
  customer: Customer!         # Always present — non-null
  lineItems: [LineItem!]!     # Empty list is fine, but not null
  shippedAt: DateTime         # Nullable — order may not be shipped yet
  trackingNumber: String      # Nullable — may not exist
}
```

---

## 2.2 The Resolver Pattern — What It Is and Why It Matters

The resolver is the function that provides the data for a field. Every field in a GraphQL schema can have a resolver. When a client sends a query, GraphQL executes the resolvers for each requested field and assembles the result.

This is where GraphQL's power comes from — and where most performance problems originate.

### The execution model

Consider this query against our Product Catalog domain:

```graphql
query {
  order(id: "ord-42") {
    status
    customer {
      displayName
    }
    lineItems {
      product {
        name
        price
        category {
          name
        }
      }
    }
  }
}
```

GraphQL executes this as a tree of resolver calls:

```
Query.order(id: "ord-42")
  └── Order.status          → scalar, no resolver needed
  └── Order.customer        → resolver fetches Customer by customerId
  │     └── Customer.displayName → scalar
  └── Order.lineItems       → resolver fetches LineItems for this order
        └── LineItem.product → resolver fetches Product by productId
              └── Product.name  → scalar
              └── Product.price → scalar
              └── Product.category → resolver fetches Category by categoryId
                    └── Category.name → scalar
```

Each non-scalar field needs a resolver. Scalars (strings, numbers, booleans, IDs, DateTimes) resolve themselves from the parent object — no separate fetch required.

### What a resolver looks like in Hot Chocolate

In Hot Chocolate (code-first), resolvers are typically defined as methods on a type extension class:

```csharp
[ExtendObjectType(typeof(Order))]
public class OrderResolvers
{
    // Resolver for Order.customer
    // 'parent' is the Order object from the parent resolver
    public async Task<Customer> GetCustomer(
        [Parent] Order order,
        [Service] ICustomerRepository customerRepo,
        CancellationToken cancellationToken)
    {
        return await customerRepo.GetByIdAsync(order.CustomerId, cancellationToken);
    }

    // Resolver for Order.lineItems
    public async Task<IEnumerable<LineItem>> GetLineItems(
        [Parent] Order order,
        [Service] IOrderRepository orderRepo,
        CancellationToken cancellationToken)
    {
        return await orderRepo.GetLineItemsAsync(order.Id, cancellationToken);
    }
}
```

The `[Parent]` attribute gives the resolver access to the already-resolved parent object — in this case, the `Order` that was returned by `Query.order`. The `[Service]` attribute injects dependencies from the DI container. This maps cleanly to .NET's standard DI patterns.

### The resolver context

Every resolver receives a context object that carries the full execution state: the parent value, arguments, services, the user's identity, HTTP context, and the selection set (which fields the client actually requested). The selection set is particularly useful for optimizing database queries — you can inspect which fields were asked for and avoid loading data that won't be used.

```csharp
public async Task<Product> GetProduct(
    [Parent] LineItem lineItem,
    [Service] IProductRepository productRepo,
    IResolverContext context,
    CancellationToken cancellationToken)
{
    // Check if the client asked for category — avoid the join if not
    bool categoryRequested = context.Selection.IsSelected("category");

    return await productRepo.GetByIdAsync(
        lineItem.ProductId,
        includeCategory: categoryRequested,
        cancellationToken);
}
```

This pattern — using the selection set to optimize resolver behavior — is one of the more powerful things GraphQL enables and one of the things REST can't easily replicate.

### Default field resolution

Not every field needs an explicit resolver. If a field name on the GraphQL type matches a property name on the C# class (case-insensitive), Hot Chocolate resolves it automatically. You only need to write resolvers for fields that require data fetching, transformation, or joining across types.

This means your `Order.status`, `Order.id`, and `Product.name` fields likely need no resolver code at all — they resolve from the object returned by the root resolver. Resolver code is only needed when crossing a type boundary (Order → Customer, LineItem → Product) or applying computation.

---

## 2.3 The N+1 Problem — Understanding It Before You Write a Single Line

This is the problem that catches most teams the first time they build a GraphQL API. Understanding it conceptually now will shape how you think about resolver design throughout the rest of this series.

### What it is

Consider the order list query:

```graphql
query {
  orders {
    id
    status
    customer {
      displayName
    }
  }
}
```

The naive execution path:

1. `Query.orders` — fetches 50 orders → **1 database query**
2. `Order.customer` — for each of the 50 orders, fetches the customer → **50 database queries**

Total: **51 queries** to answer one GraphQL request. That's the N+1 problem. One query to get N records, then N more queries to resolve a related field on each one.

It gets worse with nesting:

```graphql
query {
  orders {          # 1 query → 50 orders
    lineItems {     # 50 queries → say 3 items each = 150 line items
      product {     # 150 queries → 150 products
        category {  # 150 queries → 150 categories
        }
      }
    }
  }
}
```

A single query with four levels of nesting can produce hundreds of database round trips. The client sent one HTTP request. The server issued hundreds of SQL queries.

### Why it doesn't surface in development

In a dev environment with a few seed records, 51 queries complete in milliseconds. You won't notice. Under production load with real data volumes, those 51 queries become 5,100 (100 orders), latency climbs, connection pools saturate, and the database becomes a bottleneck. By then the API is deployed and the query is in use by clients.

This is why you need to understand the problem before you write code, not after you observe it in production traces.

### The solution exists — and it's well-understood

GraphQL's answer to N+1 is the **DataLoader** pattern. Instead of each resolver fetching its own record immediately, DataLoaders collect a batch of requests within a single execution tick, then issue one query for all of them.

The 50 individual customer fetches become a single `SELECT * FROM customers WHERE id IN (...)`. The problem is solved.

We cover DataLoader implementation in full in [Part 5](./part-05-n-plus-one.md) — including batch loaders, cache behavior, and measuring the before/after impact. For now, the principle to carry forward is this: **every resolver that crosses a type boundary and could be called in a loop is a DataLoader candidate**. Keep that in mind as you design your schema in Parts 3 and 4.

---

## 2.4 Introspection, SDL, and Why Your Schema Is Your Contract

GraphQL schemas are introspectable. Any client can send a special introspection query to the API and receive a complete description of every type, field, argument, and operation the schema exposes. This is what tools like GraphQL Playground, Insomnia, and Apollo Studio use to generate documentation and enable autocompletion.

```graphql
# The introspection query — sent automatically by most GraphQL clients
query {
  __schema {
    types {
      name
      kind
      fields {
        name
        type {
          name
          kind
        }
      }
    }
  }
}
```

### Why this matters architecturally

**Your schema is a machine-readable contract.** Unlike OpenAPI specs that developers sometimes forget to update, GraphQL schemas are always current — they describe exactly what the running server exposes. Client generators, documentation tools, and schema validators all work from this live introspection.

**Schema changes are detectable.** Tools like `graphql-inspector` can diff two versions of a schema and flag breaking changes — removed fields, changed argument types, nullability changes on non-null fields. This belongs in your CI pipeline before deploying schema changes, especially if other teams depend on your API.

```
# Example graphql-inspector output
✖ Field 'unitPrice' was removed from object type 'LineItem'   ← Breaking
✖ Type of field 'price' changed from 'Float' to 'Decimal'    ← Breaking
✔ Field 'discountAmount' was added to object type 'LineItem'  ← Non-breaking
```

**Versioning strategy shifts.** In REST, breaking changes typically require a new API version (`/v2/products`). In GraphQL, the strategy is schema evolution: add new fields freely (non-breaking), deprecate old ones explicitly, and avoid removing or changing existing fields. The `@deprecated` directive is built into the language for this:

```graphql
type Product {
  id: ID!
  name: String!
  price: Decimal!

  # Deprecated — use 'price' instead
  unitCost: Float @deprecated(reason: "Use 'price' field. Will be removed in Q3 2025.")
}
```

Clients that query `unitCost` still get a response. Tooling highlights the deprecation. You have a migration window without a versioning cliff.

### Introspection in production

By default, introspection is enabled. For a public-facing API, this is a security consideration — it exposes your full schema to anyone who can reach the endpoint, which simplifies reconnaissance for an attacker mapping your API surface.

The practical guidance: disable introspection in production for public APIs, or gate it behind authentication. Internal and partner APIs can leave it enabled — the schema visibility is a feature, not a liability, in a controlled environment. We cover this in the security section in [Part 7](./part-07-security.md).

In Hot Chocolate, disabling introspection is one line of configuration:

```csharp
builder.Services
    .AddGraphQLServer()
    .AddQueryType<QueryType>()
    .ModifyRequestOptions(opt =>
        opt.EnableSchemaIntrospection =
            builder.Environment.IsDevelopment()); // disabled in production
```

---

## Summary

The four concepts from this part connect directly to decisions you'll make when building the API in Parts 3 through 11:

| Concept | What it determines |
|---|---|
| Schema-first vs code-first | How your team collaborates on type design and where the source of truth lives |
| Resolver pattern | How you structure data fetching, what gets injected, and how you optimize per-request |
| N+1 problem | Which resolvers need DataLoaders — design for this before writing resolver code |
| Introspection & SDL | Your versioning strategy, CI schema validation, and production security posture |

---

## What's Next

In Part 3 we get hands-on. We pick our .NET stack, set up the project structure, bootstrap Hot Chocolate in ASP.NET Core 8, and define the first types for the Product Catalog domain — Product, Category, Order, and Customer.

[→ Part 3: Setting Up the .NET Project](./part-03-project-setup.md)

---

*Found an error or have a question? Open an issue on [GitHub](https://github.com/bhubanmm).*
