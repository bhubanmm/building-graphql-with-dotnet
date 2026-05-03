# Part 1 — Why GraphQL (and Why It's an Architectural Decision)

> *This is Part 1 of [Building GraphQL APIs with .NET — An Architect's Practical Guide](#).
> We use a Product Catalog & Order Management domain throughout the series.*

---

## 1.1 The Problem with REST at Scale

REST works. Let's be clear about that up front. Hundreds of thousands of APIs run on it, and most of them are fine. The trouble starts when your consumers multiply, your domain grows, and your teams stop being the same people who built the original API.

Here's a situation most architects recognize.

A mobile team needs to show a product card: name, price, and primary image. The available endpoint returns a full product object — descriptions, metadata, audit fields, nested category trees, supplier details. The mobile team fetches it all and throws away 80% of it. That's **over-fetching**. It wastes bandwidth, adds latency on constrained networks, and couples the consumer to a response shape they didn't ask for.

The same team builds an order summary screen. It needs product names, customer display names, and order statuses. There's no endpoint that returns all three together. So they call `/orders`, then `/products/{id}` for each line item, then `/customers/{id}`. That's **under-fetching** — or more precisely, the waterfall problem. Three round trips for one screen.

```
Client                API
  |                    |
  |-- GET /orders ---> |
  |<-- order list ---- |
  |                    |
  |-- GET /products/1 >|   ← sequential,
  |-- GET /products/2 >|     not parallel
  |-- GET /customers/1>|
  |                    |
```

Teams deal with this in predictable ways: custom "view endpoints" (`/order-summary`), BFF (Backend for Frontend) layers, or just shipping the over-fetched payload and accepting the cost. Each of these is a workaround, not a solution.

Then comes versioning. A consumer needs a field renamed. Another consumer depends on the old name. You add `/v2/products`. Now you maintain two versions of the same logic. Eventually you have `/v3` and a graveyard of `/v1` endpoints you're afraid to delete.

None of this means REST is broken. It means REST puts the data shape decision on the server, and as consumers diversify, that becomes harder to get right for everyone.

---

## 1.2 What GraphQL Actually Solves

GraphQL shifts the data shape decision to the client. The consumer declares exactly what it needs in a typed query, and the API returns exactly that — nothing more, nothing less.

The mobile product card query looks like this:

```graphql
query ProductCard($id: ID!) {
  product(id: $id) {
    name
    price
    primaryImage {
      url
      altText
    }
  }
}
```

The order summary screen query:

```graphql
query OrderSummary($orderId: ID!) {
  order(id: $orderId) {
    status
    lineItems {
      product {
        name
      }
    }
    customer {
      displayName
    }
  }
}
```

One endpoint. One request. The response matches the query shape exactly.

This matters architecturally for a few reasons beyond just convenience:

**Schema as contract.** Your GraphQL schema is typed, introspectable, and version-controlled. Consumers know what fields exist and what types they carry. Breaking changes are detectable before deployment. Adding fields is non-breaking by default.

**Decoupling frontend evolution from backend evolution.** A consumer can request new fields as they're added without waiting for a new API version. Unused fields can be deprecated without breaking existing consumers.

**A single graph over multiple data sources.** GraphQL doesn't care where your data comes from. A single query can resolve data from a relational database, a microservice, and a cache — transparently to the consumer.

That said, GraphQL introduces its own complexity. Resolvers need to be efficient. Queries can be arbitrarily deep and expensive. The N+1 problem is real and will bite you if you ignore it (we cover that in Part 5). Security posture changes — you can't just rate-limit by endpoint anymore.

These are solvable problems. But they're your problems now.

---

## 1.3 REST vs GraphQL vs gRPC

These three are often presented as competing choices. They're not, really. They solve different problems, and the honest answer is that most mature platforms end up using more than one.

```
┌─────────────────┬──────────────────────┬──────────────────────┬──────────────────────┐
│                 │        REST          │      GraphQL         │        gRPC          │
├─────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│ Contract        │ Implicit (OpenAPI)   │ Explicit (SDL)       │ Explicit (.proto)    │
│ Data shaping    │ Server-defined       │ Client-defined       │ Server-defined       │
│ Transport       │ HTTP/1.1+            │ HTTP/1.1+            │ HTTP/2               │
│ Best for        │ Public APIs,         │ Multi-consumer APIs, │ Internal services,   │
│                 │ simple resources     │ complex domains      │ high-throughput      │
│ Versioning      │ URL / headers        │ Schema evolution     │ Proto versioning     │
│ Tooling         │ Mature, universal    │ Good, growing        │ Strong, narrower     │
│ Learning curve  │ Low                  │ Medium               │ Medium-High          │
│ Caching         │ HTTP-native          │ Requires work        │ Limited              │
└─────────────────┴──────────────────────┴──────────────────────┴──────────────────────┘
```

A common pattern in enterprise platforms: gRPC between internal services (performance-sensitive, contract-strict), GraphQL for the experience layer (multiple clients, complex queries), REST for public or partner-facing APIs (simplicity, universal tooling, CDN-friendly caching).

None of these is universally right. The question is what problem you're actually solving.

---

## 1.4 When an Architect Should *Not* Choose GraphQL

This matters as much as the case for GraphQL.

**You have a simple, stable domain.** If your API has a handful of well-defined resources and consumers don't vary much, REST is simpler to build, cache, secure, and operate. Adding GraphQL to a CRUD API for an internal tool is overhead without payoff.

**Caching is critical.** REST GET requests are HTTP-cacheable by nature — CDNs, browser caches, and reverse proxies understand them. GraphQL queries are typically POST requests, which breaks HTTP caching. You can work around this with persisted queries and GET-based query execution, but it's not free.

**Your consumers are external and uncontrolled.** Public APIs benefit from the predictability and simplicity of REST. GraphQL exposes your schema to anyone who can introspect it, and arbitrary query depth can be a DoS surface if not rate-limited by cost.

**Your team is small and moving fast.** The resolver pattern, DataLoader, schema design, query complexity analysis — these have a real learning curve. On a small team under delivery pressure, REST might ship faster and cause fewer surprises.

**You're integrating with existing infrastructure that expects REST.** API gateways, monitoring tools, and partner systems often have REST assumptions baked in. GraphQL is not universally transparent to infrastructure.

The point isn't to avoid GraphQL. It's to choose it for the right reasons — not because it's newer or sounds better in a design review. The best architectural decisions are boring to defend: the tradeoffs are clear, the fit is obvious, and there's not much to argue about.

---

## Summary

| Question | Guidance |
|---|---|
| Multiple clients with different data needs? | GraphQL is worth evaluating |
| Complex domain with many related entities? | GraphQL resolves this naturally |
| Performance-sensitive internal service mesh? | gRPC first |
| Simple, stable, public API? | REST is probably fine |
| Need HTTP-native caching? | REST or persisted queries in GraphQL |
| Small team, fast iteration? | Consider REST until the domain warrants GraphQL |

---

## What's Next

In Part 2, we get into the GraphQL mental model before writing a line of code — schema-first thinking, the resolver pattern, and why the N+1 problem deserves attention before you design your first type.

[→ Part 2: Foundations — The GraphQL Mental Model](#)

---

*Found an error or have a question? Open an issue on [GitHub](https://github.com/bhubanmm).*
