# Part 3 — Setting Up the .NET Project

> *This is Part 3 of [Building GraphQL APIs with .NET — An Architect's Practical Guide](#).
> We use a Product Catalog & Order Management domain throughout the series.
> Source code for this part is on the [companion repository](#) — tag `part-03`.*

---

This part gets hands-on. We pick our stack, structure the project for a real API (not a tutorial toy), bootstrap Hot Chocolate in ASP.NET Core 8, wire up EF Core with SQLite, and define the first domain types. By the end, you have a running GraphQL endpoint returning real data that you can query in a browser.

Everything built here becomes the foundation for Parts 4 through 11. The decisions made in this part — project structure, registration patterns, type organization — compound over time. It's worth understanding the reasoning, not just copying the code.

---

## 3.1 Tech Stack Choices

### Why Hot Chocolate

Three GraphQL libraries exist for .NET with meaningful adoption: **Hot Chocolate**, **GraphQL.NET**, and **Strawberry Shake** (Hot Chocolate's client-side counterpart, not a server library).

**GraphQL.NET** is older and more established. It maps closely to the GraphQL spec and is well-documented. Its fluent API is solid.

**Hot Chocolate** has become the more actively maintained option. It has deeper integration with ASP.NET Core conventions, built-in support for DataLoader, pagination, filtering, sorting, and subscriptions — features you would otherwise build yourself. Its fluent API is expressive and composable. For a new API in 2024, it's the pragmatic choice.

This series uses **Hot Chocolate v14** on **ASP.NET Core 8 LTS**.

> **Attribute alternative:** Hot Chocolate supports both a fluent API and an attribute-based style (`[QueryType]`, `[UsePaging]`, `[UseFiltering]`). This series uses the fluent API because every behavior is an explicit method call — nothing happens off-screen. Where the attribute equivalent is meaningfully different or worth knowing, it appears in a callout like this one.

### Runtime versions

```
.NET SDK:       8.0 (LTS)
ASP.NET Core:   8.0
Hot Chocolate:  14.x
EF Core:        8.0
SQLite:         via Microsoft.EntityFrameworkCore.Sqlite
```

Verify your SDK version:

```bash
dotnet --version
# Should output 8.x.x
```

---

## 3.2 Project Structure for a Real API

Most GraphQL tutorials start with a single project and a `Program.cs` that grows without structure. That works for 200 lines. It doesn't work for a production API that a team maintains over time.

The structure below separates concerns cleanly and scales as the domain grows.

```
ProductCatalog.sln
│
├── src/
│   ├── ProductCatalog.Api/              # ASP.NET Core host — entry point
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   └── appsettings.Development.json
│   │
│   ├── ProductCatalog.Domain/           # Domain models — no framework dependencies
│   │   ├── Entities/
│   │   │   ├── Product.cs
│   │   │   ├── Category.cs
│   │   │   ├── Order.cs
│   │   │   ├── LineItem.cs
│   │   │   └── Customer.cs
│   │   └── Enums/
│   │       └── OrderStatus.cs
│   │
│   ├── ProductCatalog.Infrastructure/   # EF Core, repositories, external services
│   │   ├── Data/
│   │   │   ├── AppDbContext.cs
│   │   │   ├── Migrations/
│   │   │   └── Seed/
│   │   │       └── DatabaseSeeder.cs
│   │   └── Repositories/
│   │       ├── IProductRepository.cs
│   │       ├── ProductRepository.cs
│   │       ├── IOrderRepository.cs
│   │       └── OrderRepository.cs
│   │
│   └── ProductCatalog.GraphQL/          # All GraphQL schema concerns
│       ├── Types/
│       │   ├── ProductType.cs
│       │   ├── CategoryType.cs
│       │   ├── OrderType.cs
│       │   ├── LineItemType.cs
│       │   └── CustomerType.cs
│       ├── Queries/
│       │   ├── ProductQueries.cs
│       │   └── OrderQueries.cs
│       ├── Mutations/
│       │   └── OrderMutations.cs
│       ├── InputTypes/
│       │   ├── CreateOrderInput.cs
│       │   └── ProductFilterInput.cs
│       └── Extensions/
│           └── GraphQLServiceExtensions.cs
│
└── tests/
    ├── ProductCatalog.Api.Tests/
    └── ProductCatalog.GraphQL.Tests/
```

**Why separate `ProductCatalog.Domain` from `ProductCatalog.GraphQL`?**

Your domain entities (`Product`, `Order`, `Customer`) should have no knowledge of GraphQL. They're plain C# classes that represent your business model. The GraphQL layer — types, resolvers, input types — maps those domain concepts to the API contract. Keeping them separate means you can change your GraphQL schema without touching your domain model, and your domain model doesn't carry a dependency on a GraphQL library.

This separation also becomes important in Part 9 when we discuss federation — subgraph schemas compose cleanly when the domain model is independent of the schema layer.

### Create the solution

```bash
# Create solution
dotnet new sln -n ProductCatalog

# Create projects
dotnet new webapi -n ProductCatalog.Api -o src/ProductCatalog.Api --no-openapi
dotnet new classlib -n ProductCatalog.Domain -o src/ProductCatalog.Domain
dotnet new classlib -n ProductCatalog.Infrastructure -o src/ProductCatalog.Infrastructure
dotnet new classlib -n ProductCatalog.GraphQL -o src/ProductCatalog.GraphQL

# Create test projects
dotnet new xunit -n ProductCatalog.Api.Tests -o tests/ProductCatalog.Api.Tests
dotnet new xunit -n ProductCatalog.GraphQL.Tests -o tests/ProductCatalog.GraphQL.Tests

# Add all projects to the solution
dotnet sln add src/ProductCatalog.Api
dotnet sln add src/ProductCatalog.Domain
dotnet sln add src/ProductCatalog.Infrastructure
dotnet sln add src/ProductCatalog.GraphQL
dotnet sln add tests/ProductCatalog.Api.Tests
dotnet sln add tests/ProductCatalog.GraphQL.Tests

# Wire up project references
dotnet add src/ProductCatalog.Api reference src/ProductCatalog.GraphQL
dotnet add src/ProductCatalog.Api reference src/ProductCatalog.Infrastructure
dotnet add src/ProductCatalog.GraphQL reference src/ProductCatalog.Domain
dotnet add src/ProductCatalog.GraphQL reference src/ProductCatalog.Infrastructure
dotnet add src/ProductCatalog.Infrastructure reference src/ProductCatalog.Domain
dotnet add tests/ProductCatalog.GraphQL.Tests reference src/ProductCatalog.GraphQL
```

---

## 3.3 Bootstrapping Hot Chocolate in ASP.NET Core 8

### Install packages

```bash
# Hot Chocolate
dotnet add src/ProductCatalog.Api package HotChocolate.AspNetCore --version 14.*
dotnet add src/ProductCatalog.GraphQL package HotChocolate.Data --version 14.*

# EF Core + SQLite
dotnet add src/ProductCatalog.Infrastructure package Microsoft.EntityFrameworkCore.Sqlite --version 8.*
dotnet add src/ProductCatalog.Infrastructure package Microsoft.EntityFrameworkCore.Design --version 8.*

# EF tools (global, if not already installed)
dotnet tool install --global dotnet-ef
```

### Program.cs — the registration entry point

This is where everything connects. The structure below keeps `Program.cs` readable by delegating GraphQL registration to an extension method in the `ProductCatalog.GraphQL` project.

```csharp
// src/ProductCatalog.Api/Program.cs

using ProductCatalog.Infrastructure.Data;
using ProductCatalog.GraphQL.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Infrastructure — EF Core with SQLite
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")));

// Repositories
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();

// GraphQL — delegated to extension method
builder.Services.AddProductCatalogGraphQL();

var app = builder.Build();

// Seed the database in development
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    await DatabaseSeeder.SeedAsync(scope.ServiceProvider);
}

// Map the GraphQL endpoint
app.MapGraphQL();

// Redirect root to the Banana Cake Pop IDE in development
if (app.Environment.IsDevelopment())
    app.MapGet("/", () => Results.Redirect("/graphql"));

app.Run();
```

```json
// src/ProductCatalog.Api/appsettings.Development.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=productcatalog.db"
  }
}
```

### GraphQL service registration — the extension method

Centralizing GraphQL registration in one place keeps `Program.cs` clean and makes it easy to see exactly what the schema is composed of as it grows across parts.

```csharp
// src/ProductCatalog.GraphQL/Extensions/GraphQLServiceExtensions.cs

using HotChocolate.Execution.Configuration;
using ProductCatalog.GraphQL.Queries;
using ProductCatalog.GraphQL.Mutations;
using ProductCatalog.GraphQL.Types;

namespace ProductCatalog.GraphQL.Extensions;

public static class GraphQLServiceExtensions
{
    public static IServiceCollection AddProductCatalogGraphQL(
        this IServiceCollection services)
    {
        services
            .AddGraphQLServer()

            // Root operation types
            .AddQueryType(d => d.Name("Query"))
            .AddTypeExtension<ProductQueries>()
            .AddTypeExtension<OrderQueries>()

            .AddMutationType(d => d.Name("Mutation"))
            .AddTypeExtension<OrderMutations>()

            // Object types
            .AddType<ProductType>()
            .AddType<CategoryType>()
            .AddType<OrderType>()
            .AddType<LineItemType>()
            .AddType<CustomerType>()

            // Schema behavior
            .AddFiltering()
            .AddSorting()
            .ModifyRequestOptions(opt =>
            {
                // Disable introspection in production (Part 7)
                opt.EnableSchemaIntrospection =
                    Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT")
                    == "Development";
            });

        return services;
    }
}
```

The pattern here — `AddQueryType` with a name, then `AddTypeExtension` for each query group — is idiomatic Hot Chocolate fluent API. It lets you split query resolvers across multiple classes (one per domain area) without merging them all into a single massive `QueryType` class. As the schema grows through Parts 4 to 8, you'll add more `AddTypeExtension` calls here without changing the structure.

---

## 3.4 Defining Your First Types

### Domain entities

These live in `ProductCatalog.Domain` with no GraphQL dependencies — plain C# classes.

```csharp
// src/ProductCatalog.Domain/Entities/Category.cs
namespace ProductCatalog.Domain.Entities;

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public ICollection<Product> Products { get; set; } = new List<Product>();
}
```

```csharp
// src/ProductCatalog.Domain/Entities/Product.cs
namespace ProductCatalog.Domain.Entities;

public class Product
{
    public int Id { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public int CategoryId { get; set; }
    public Category Category { get; set; } = null!;
    public ICollection<LineItem> LineItems { get; set; } = new List<LineItem>();
}
```

```csharp
// src/ProductCatalog.Domain/Entities/Customer.cs
namespace ProductCatalog.Domain.Entities;

public class Customer
{
    public int Id { get; set; }
    public string DisplayName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public ICollection<Order> Orders { get; set; } = new List<Order>();
}
```

```csharp
// src/ProductCatalog.Domain/Enums/OrderStatus.cs
namespace ProductCatalog.Domain.Enums;

public enum OrderStatus
{
    Draft,
    Confirmed,
    Shipped,
    Delivered,
    Cancelled
}
```

```csharp
// src/ProductCatalog.Domain/Entities/Order.cs
using ProductCatalog.Domain.Enums;

namespace ProductCatalog.Domain.Entities;

public class Order
{
    public int Id { get; set; }
    public OrderStatus Status { get; set; } = OrderStatus.Draft;
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public ICollection<LineItem> LineItems { get; set; } = new List<LineItem>();
    public DateTime PlacedAt { get; set; } = DateTime.UtcNow;
}
```

```csharp
// src/ProductCatalog.Domain/Entities/LineItem.cs
namespace ProductCatalog.Domain.Entities;

public class LineItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public Order Order { get; set; } = null!;
    public int ProductId { get; set; }
    public Product Product { get; set; } = null!;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}
```

### EF Core DbContext

```csharp
// src/ProductCatalog.Infrastructure/Data/AppDbContext.cs
using Microsoft.EntityFrameworkCore;
using ProductCatalog.Domain.Entities;

namespace ProductCatalog.Infrastructure.Data;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<LineItem> LineItems => Set<LineItem>();
    public DbSet<Customer> Customers => Set<Customer>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(entity =>
        {
            entity.HasKey(p => p.Id);
            entity.Property(p => p.Sku).IsRequired().HasMaxLength(50);
            entity.Property(p => p.Name).IsRequired().HasMaxLength(200);
            entity.Property(p => p.Price).HasPrecision(18, 2);
            entity.HasOne(p => p.Category)
                  .WithMany(c => c.Products)
                  .HasForeignKey(p => p.CategoryId);
        });

        modelBuilder.Entity<Order>(entity =>
        {
            entity.HasKey(o => o.Id);
            entity.Property(o => o.Status)
                  .HasConversion<string>(); // store enum as string
            entity.HasOne(o => o.Customer)
                  .WithMany(c => c.Orders)
                  .HasForeignKey(o => o.CustomerId);
        });

        modelBuilder.Entity<LineItem>(entity =>
        {
            entity.HasKey(li => li.Id);
            entity.Property(li => li.UnitPrice).HasPrecision(18, 2);
            entity.HasOne(li => li.Order)
                  .WithMany(o => o.LineItems)
                  .HasForeignKey(li => li.OrderId);
            entity.HasOne(li => li.Product)
                  .WithMany(p => p.LineItems)
                  .HasForeignKey(li => li.ProductId);
        });
    }
}
```

### Seed data

```csharp
// src/ProductCatalog.Infrastructure/Data/Seed/DatabaseSeeder.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using ProductCatalog.Domain.Entities;
using ProductCatalog.Domain.Enums;

namespace ProductCatalog.Infrastructure.Data;

public static class DatabaseSeeder
{
    public static async Task SeedAsync(IServiceProvider services)
    {
        var db = services.GetRequiredService<AppDbContext>();
        await db.Database.MigrateAsync();

        if (await db.Products.AnyAsync()) return; // already seeded

        var electronics = new Category { Name = "Electronics", Description = "Electronic components and devices" };
        var industrial  = new Category { Name = "Industrial",  Description = "Industrial machinery parts" };
        db.Categories.AddRange(electronics, industrial);

        var widget = new Product { Sku = "ELC-001", Name = "Precision Sensor",    Price = 149.99m, Category = electronics };
        var motor  = new Product { Sku = "IND-001", Name = "Servo Motor 24V",     Price = 349.00m, Category = industrial  };
        var panel  = new Product { Sku = "ELC-002", Name = "Control Panel Unit",  Price = 899.00m, Category = electronics };
        db.Products.AddRange(widget, motor, panel);

        var customer = new Customer { DisplayName = "Cummins Engine Division", Email = "procurement@cummins.example" };
        db.Customers.Add(customer);

        var order = new Order
        {
            Status   = OrderStatus.Confirmed,
            Customer = customer,
            PlacedAt = DateTime.UtcNow.AddDays(-3),
            LineItems = new List<LineItem>
            {
                new() { Product = widget, Quantity = 10, UnitPrice = widget.Price },
                new() { Product = motor,  Quantity = 2,  UnitPrice = motor.Price  }
            }
        };
        db.Orders.Add(order);

        await db.SaveChangesAsync();
    }
}
```

### Run the migration

```bash
cd src/ProductCatalog.Api

dotnet ef migrations add InitialCreate \
  --project ../ProductCatalog.Infrastructure \
  --startup-project .

dotnet ef database update \
  --project ../ProductCatalog.Infrastructure \
  --startup-project .
```

### GraphQL type definitions

Now the GraphQL layer. These live in `ProductCatalog.GraphQL/Types/` and map domain entities to schema types using the fluent API.

```csharp
// src/ProductCatalog.GraphQL/Types/CategoryType.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;

namespace ProductCatalog.GraphQL.Types;

public class CategoryType : ObjectType<Category>
{
    protected override void Configure(IObjectTypeDescriptor<Category> descriptor)
    {
        descriptor.Description("A product category.");

        descriptor.Field(c => c.Id)
            .Type<NonNullType<IdType>>()
            .Description("The unique identifier for this category.");

        descriptor.Field(c => c.Name)
            .Type<NonNullType<StringType>>()
            .Description("The display name of the category.");

        descriptor.Field(c => c.Description)
            .Type<StringType>()
            .Description("An optional description of the category.");

        // Exclude the navigation collection — expose via a dedicated resolver
        // if needed. Avoids accidental over-fetching on category queries.
        descriptor.Field(c => c.Products).Ignore();
    }
}
```

```csharp
// src/ProductCatalog.GraphQL/Types/ProductType.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;
using ProductCatalog.Infrastructure.Repositories;

namespace ProductCatalog.GraphQL.Types;

public class ProductType : ObjectType<Product>
{
    protected override void Configure(IObjectTypeDescriptor<Product> descriptor)
    {
        descriptor.Description("A product available for order.");

        descriptor.Field(p => p.Id)
            .Type<NonNullType<IdType>>();

        descriptor.Field(p => p.Sku)
            .Type<NonNullType<StringType>>()
            .Description("The stock-keeping unit identifier.");

        descriptor.Field(p => p.Name)
            .Type<NonNullType<StringType>>();

        descriptor.Field(p => p.Description)
            .Type<StringType>();

        descriptor.Field(p => p.Price)
            .Type<NonNullType<DecimalType>>();

        // CategoryId is an implementation detail — hide it
        descriptor.Field(p => p.CategoryId).Ignore();

        // Category is resolved via the navigation property — EF handles it.
        // In Part 5, we replace this with a DataLoader.
        descriptor.Field(p => p.Category)
            .Type<NonNullType<CategoryType>>();

        // LineItems navigation is not exposed on Product —
        // you navigate Order → LineItem → Product, not the reverse.
        descriptor.Field(p => p.LineItems).Ignore();
    }
}
```

```csharp
// src/ProductCatalog.GraphQL/Types/CustomerType.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;

namespace ProductCatalog.GraphQL.Types;

public class CustomerType : ObjectType<Customer>
{
    protected override void Configure(IObjectTypeDescriptor<Customer> descriptor)
    {
        descriptor.Description("A customer who places orders.");

        descriptor.Field(c => c.Id).Type<NonNullType<IdType>>();
        descriptor.Field(c => c.DisplayName).Type<NonNullType<StringType>>();
        descriptor.Field(c => c.Email).Type<NonNullType<StringType>>();

        // Orders navigation — excluded here, exposed on OrderQueries
        descriptor.Field(c => c.Orders).Ignore();
    }
}
```

```csharp
// src/ProductCatalog.GraphQL/Types/LineItemType.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;

namespace ProductCatalog.GraphQL.Types;

public class LineItemType : ObjectType<LineItem>
{
    protected override void Configure(IObjectTypeDescriptor<LineItem> descriptor)
    {
        descriptor.Description("A single product line within an order.");

        descriptor.Field(li => li.Id).Type<NonNullType<IdType>>();

        descriptor.Field(li => li.Product)
            .Type<NonNullType<ProductType>>()
            .Description("The product ordered.");

        descriptor.Field(li => li.Quantity)
            .Type<NonNullType<IntType>>();

        descriptor.Field(li => li.UnitPrice)
            .Type<NonNullType<DecimalType>>()
            .Description("The price at time of order — may differ from current product price.");

        // Hide FK fields and back-references
        descriptor.Field(li => li.ProductId).Ignore();
        descriptor.Field(li => li.OrderId).Ignore();
        descriptor.Field(li => li.Order).Ignore();
    }
}
```

```csharp
// src/ProductCatalog.GraphQL/Types/OrderType.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;

namespace ProductCatalog.GraphQL.Types;

public class OrderType : ObjectType<Order>
{
    protected override void Configure(IObjectTypeDescriptor<Order> descriptor)
    {
        descriptor.Description("A customer order.");

        descriptor.Field(o => o.Id).Type<NonNullType<IdType>>();

        descriptor.Field(o => o.Status)
            .Type<NonNullType<EnumType<OrderStatus>>>()
            .Description("The current status of the order.");

        descriptor.Field(o => o.Customer)
            .Type<NonNullType<CustomerType>>();

        descriptor.Field(o => o.LineItems)
            .Type<NonNullType<ListType<NonNullType<LineItemType>>>>()
            .Description("The products included in this order.");

        descriptor.Field(o => o.PlacedAt)
            .Type<NonNullType<DateTimeType>>();

        // Computed field — not on the domain entity
        descriptor
            .Field("totalAmount")
            .Type<NonNullType<DecimalType>>()
            .Description("The sum of all line items (quantity × unit price).")
            .Resolve(ctx =>
            {
                var order = ctx.Parent<Order>();
                return order.LineItems.Sum(li => li.Quantity * li.UnitPrice);
            });

        descriptor.Field(o => o.CustomerId).Ignore();
    }
}
```

### Query resolvers

```csharp
// src/ProductCatalog.GraphQL/Queries/ProductQueries.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;
using ProductCatalog.Infrastructure.Data;

namespace ProductCatalog.GraphQL.Queries;

[ExtendObjectType("Query")]
public class ProductQueries
{
    public async Task<Product?> GetProductAsync(
        int id,
        [Service] AppDbContext db,
        CancellationToken cancellationToken)
    {
        return await db.Products
            .Include(p => p.Category)
            .FirstOrDefaultAsync(p => p.Id == id, cancellationToken);
    }

    public IQueryable<Product> GetProducts([Service] AppDbContext db)
    {
        // Returning IQueryable lets Hot Chocolate apply filtering,
        // sorting, and pagination at the database level — covered in Part 6.
        return db.Products.Include(p => p.Category);
    }
}
```

```csharp
// src/ProductCatalog.GraphQL/Queries/OrderQueries.cs
using HotChocolate.Types;
using ProductCatalog.Domain.Entities;
using ProductCatalog.Infrastructure.Data;

namespace ProductCatalog.GraphQL.Queries;

[ExtendObjectType("Query")]
public class OrderQueries
{
    public async Task<Order?> GetOrderAsync(
        int id,
        [Service] AppDbContext db,
        CancellationToken cancellationToken)
    {
        return await db.Orders
            .Include(o => o.Customer)
            .Include(o => o.LineItems)
                .ThenInclude(li => li.Product)
                    .ThenInclude(p => p.Category)
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);
    }

    public IQueryable<Order> GetOrders([Service] AppDbContext db)
    {
        return db.Orders
            .Include(o => o.Customer)
            .Include(o => o.LineItems)
                .ThenInclude(li => li.Product);
    }
}
```

> **Note on eager loading vs DataLoader:** The `.Include()` calls above load related data upfront via EF Core joins. This works correctly for single-record queries and is fine for now. For list queries (`GetOrders`), this approach can hit the N+1 problem at scale — each order's line items and products are loaded in one query, but if consumers add more nesting, the join depth grows. Part 5 replaces these with DataLoaders for batch loading. The `IQueryable` return from `GetProducts` and `GetOrders` is intentional — it defers execution to the database and enables server-side filtering and pagination in Part 6.

---

## Running It

```bash
cd src/ProductCatalog.Api
dotnet run
```

Navigate to `http://localhost:5000/graphql` — Hot Chocolate's Banana Cake Pop IDE opens in the browser.

Try your first query:

```graphql
query {
  products {
    id
    sku
    name
    price
    category {
      name
    }
  }
}
```

And a nested order query:

```graphql
query {
  order(id: 1) {
    status
    placedAt
    totalAmount
    customer {
      displayName
    }
    lineItems {
      quantity
      unitPrice
      product {
        name
        sku
      }
    }
  }
}
```

Both should return real data from the seeded SQLite database. The `totalAmount` field on `Order` is a computed field resolved in C# — not stored in the database — and should return the correct sum.

---

## What We Have

At this point the project has:

- A clean four-project solution structure separating domain, infrastructure, GraphQL, and API host
- Hot Chocolate wired up with a fluent registration pattern that scales as the schema grows
- EF Core with SQLite, migrations, and seed data
- Five domain types mapped to GraphQL object types with explicit field configuration and nullability
- Two query classes returning live data, with `IQueryable` ready for filtering and pagination
- A computed field (`totalAmount`) demonstrating resolver logic beyond direct property mapping
- Introspection disabled in production by default

---

## What's Next

In Part 4 we build out the full schema — mutations for order creation and status updates, nested resolvers across the full entity graph, input types, enums, and error handling patterns.

[→ Part 4: Building the Schema Ground Up](./part-04-building-the-schema.md)

---

*Found an error or have a question? Open an issue on [GitHub](https://github.com/bhubanmm).*
