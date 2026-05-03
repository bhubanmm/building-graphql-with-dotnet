# Building GraphQL APIs with .NET — An Architect's Practical Guide

An end-to-end guide to designing, building, and operating GraphQL APIs
with ASP.NET Core 8 and Hot Chocolate v14.

Targeted at architects evaluating GraphQL for enterprise projects —
covering schema design, resolver patterns, security, federation,
and production readiness.

## Domain

All examples use a **Product Catalog & Order Management** domain —
complex enough to be real, simple enough to stay focused on GraphQL mechanics.

## Article Series

| Part | Title | Status |
|------|-------|--------|
| [Part 1](docs/part-01-why-graphql.md) | Why GraphQL — and Why It's an Architectural Decision | ✅ Published |
| [Part 2](docs/part-02-graphql-mental-model.md) | Foundations: The GraphQL Mental Model | ✅ Published |
| [Part 3](docs/part-03-project-setup.md) | Setting Up the .NET Project | ✅ Published |
| Part 4 | Building the Schema Ground Up | 🚧 In Progress |
| Part 5 | The N+1 Problem, Solved | 🔜 Coming |
| Part 6 | Persistence Layer Integration | 🔜 Coming |
| Part 7 | Security & Access Control | 🔜 Coming |
| Part 8 | Subscriptions & Real-time Events | 🔜 Coming |
| Part 9 | Federation & API Composition | 🔜 Coming |
| Part 10 | Observability & Production Readiness | 🔜 Coming |
| Part 11 | Testing GraphQL APIs | 🔜 Coming |
| Part 12 | Architectural Retrospective | 🔜 Coming |
| [Appendix A](docs/appendix-a-domain-models.md) | Domain Reference: Data Models Across Industries | ✅ Published |

## Stack

- .NET 8 LTS / ASP.NET Core 8
- Hot Chocolate v14 (fluent API)
- EF Core 8 + SQLite
- xUnit for testing

## Companion Source Code

The `src/` folder contains a runnable .NET solution that evolves chapter by chapter.
Each part has a corresponding git tag (e.g. `part-03`) so you can check out
exactly the state of the code at any point in the series.

## Author

**Bhuban Mohan Mishra** — Senior Technology Architect
[linkedin.com/in/bhuban](https://linkedin.com/in/bhuban) · [github.com/bhubanmm](https://github.com/bhubanmm)
