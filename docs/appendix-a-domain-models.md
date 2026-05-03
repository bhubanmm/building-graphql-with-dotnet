# Appendix A — Domain Data Models for GraphQL API Design

> *This appendix is a companion reference to the main article series.
> It maps real-world domain data models to GraphQL schema patterns,
> giving architects a starting point for their own industry context.*

---

## Why Domain Choice Matters

The data model you choose shapes every architectural decision downstream — schema complexity, resolver depth, authorization boundaries, and subscription design. A product catalog is a good tutorial. But it doesn't stress-test the things that matter in enterprise GraphQL: hierarchical ownership, multi-scope data access, time-series emissions, life cycle aggregation across org boundaries.

The examples below cover six domains. Each maps its core entities to a representative GraphQL schema fragment, identifies the hardest architectural challenge that domain presents, and notes where GraphQL is a natural fit versus where it requires deliberate design.

---

## 1. Manufacturing — Product Catalog & Order Management

*This is the primary domain used throughout the article series.*

**Core entities:** Product, Category, Supplier, Order, LineItem, Customer, Inventory

**Domain characteristics:** Relatively stable master data, transactional order workflows, nested product-to-supplier relationships, inventory state that changes frequently.

**GraphQL fit:** Strong. Clients (mobile, web, ERP integrations) need different projections of the same product data. Nested resolvers map naturally to product → category → supplier chains. Mutations cover order creation and status transitions cleanly.

**Hardest challenge:** Inventory is high-write, high-read. Exposing live inventory counts via GraphQL queries is fine. Using subscriptions for real-time stock alerts adds WebSocket complexity that may not be warranted — evaluate whether polling or a separate event stream is more appropriate.

```graphql
type Product {
  id: ID!
  sku: String!
  name: String!
  description: String
  price: Decimal!
  category: Category!
  supplier: Supplier
  inventory: InventoryStatus!
}

type Order {
  id: ID!
  status: OrderStatus!
  customer: Customer!
  lineItems: [LineItem!]!
  totalAmount: Decimal!
  placedAt: DateTime!
}

type LineItem {
  product: Product!
  quantity: Int!
  unitPrice: Decimal!
}

enum OrderStatus {
  DRAFT
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
}
```

---

## 2. Sustainability — The Open Footprint Data Model

*Based on the Open Footprint® Data Model Standard (The Open Group, Document S242, Version 1.0 Snapshot 1, 2024). The Open Footprint® standard is developed by The Open Group Open Footprint Forum.*

**Why this model is architecturally interesting**

Most enterprise data models are transactional — create, update, fetch. The Open Footprint model is primarily about measurement, attribution, and aggregation across organizational and value chain boundaries. That changes the GraphQL design in ways worth understanding.

**What the Open Footprint model covers**

The standard defines a data model for emissions reporting that spans four domains:

- **Organizational Structures and Assets** — Organizations, facilities, equipment, location hierarchies, and the equity/control boundaries that determine which emissions an organization is accountable for
- **Product Life Cycle** — How emissions are recorded along a product's value chain, from raw materials through production and use, enabling Product Carbon Footprint (PCF) declarations
- **Emission Calculation and Recording** — The calculation models, activity data, emission factors, and resulting emission statements
- **Reporting** — How emission statements aggregate into reports aligned with GHG Protocol, ISO 14064, GRI 305, and other recognized frameworks

The model distinguishes three categories of data: master data (facilities, equipment, organizations), reference data (countries, units of measure, emission factor sources), and work product data (the actual emission recordings and calculations). This distinction matters for GraphQL caching and authorization design.

**GraphQL schema fragment**

```graphql
type Organization {
  id: ID!
  name: String!
  type: OrganizationType!
  parentOrganization: Organization
  childOrganizations: [Organization!]!
  locations: [OrganizationAddress!]!
  industrySectors: [IndustrySector!]!
  boundaries: [OrganizationalBoundary!]!
  emissionInventories: [EmissionInventory!]!
}

type OrganizationalBoundary {
  id: ID!
  name: String!
  consolidationApproach: ConsolidationApproach!
  organization: Organization!
  emissionActivities: [EmissionActivity!]!
}

enum ConsolidationApproach {
  EQUITY_SHARE
  FINANCIAL_CONTROL
  OPERATIONAL_CONTROL
}

type Facility {
  id: ID!
  name: String!
  location: Location!
  organization: Organization!
  equipment: [Equipment!]!
  emissionActivities: [EmissionActivity!]!
}

type EmissionActivity {
  id: ID!
  name: String!
  type: EmissionActivityType!
  scope: EmissionScope!
  category: EmissionActivityCategory!
  facility: Facility
  inventory: EmissionInventory!
  statements: [EmissionStatement!]!
}

enum EmissionScope {
  SCOPE_1
  SCOPE_2
  SCOPE_3
}

type EmissionStatement {
  id: ID!
  activity: EmissionActivity!
  quantity: Float!
  unit: UnitOfMeasure!
  calculationModel: EmissionCalculationModel
  reportingPeriod: DateRange!
}

type ProductFootprint {
  id: ID!
  product: Product!
  lifeCycleStages: [LifeCycleStage!]!
  declaredUnit: UnitOfMeasure!
  carbonFootprintTotal: Float!
  calculatedAt: DateTime!
}

type EmissionReport {
  id: ID!
  organization: Organization!
  reportingPeriod: DateRange!
  framework: ReportingFramework!
  statements: [EmissionStatement!]!
  totalScope1: Float!
  totalScope2: Float!
  totalScope3: Float!
}

type Query {
  organization(id: ID!): Organization
  facility(id: ID!): Facility
  emissionReport(organizationId: ID!, period: DateRangeInput!): EmissionReport
  productFootprint(productId: ID!): ProductFootprint
}
```

**Architectural challenges this domain exposes**

*Hierarchical ownership and boundary resolution.* An organization's emission inventory depends on which boundaries apply — equity share, financial control, or operational control. Resolving this correctly in GraphQL means your resolvers need to understand the boundary context before fetching emission activities. This is not a simple parent-child join. Consider passing boundary context as a query argument rather than computing it silently inside resolvers.

*Time-bounded data.* Emission statements belong to reporting periods. Almost every query in this domain has an implicit time dimension. Design your schema with `DateRange` inputs as first-class arguments on emission-related queries from the start — retrofitting temporal filtering later is painful.

*Cross-organization value chain queries.* Scope 3 emissions require querying data from supplier organizations that may use different systems. GraphQL Federation (Part 9 of this series) is worth considering here — each organization's emissions data lives in its own subgraph, and a federated gateway composes them for cross-value-chain reporting.

*Calculation model transparency.* The standard captures not just emission quantities but the calculation model used. Your GraphQL schema should expose this — consumers need to audit how a number was derived, not just what it is. An `EmissionStatement` that returns only a quantity without its calculation context is incomplete for regulatory reporting.

---

## 3. Healthcare — Patient & Clinical Data

**Core entities:** Patient, Encounter, ClinicalObservation, Medication, Provider, CarePlan

**Domain characteristics:** Highly regulated (HIPAA), deeply hierarchical data, time-series clinical observations, complex access control at field level.

**GraphQL fit:** Good for internal clinical applications and care coordination platforms. Less suitable as a public-facing API where REST + FHIR is the established standard.

**Hardest challenge:** Field-level authorization. A patient's diagnosis codes are accessible to their treating physician but not to a billing clerk. GraphQL's field resolution model makes per-field authorization possible, but it adds complexity to every resolver. Plan your authorization middleware before you design your schema — it shapes everything.

```graphql
type Patient {
  id: ID!
  mrn: String!
  demographics: PatientDemographics!   # PHI — restricted
  encounters: [Encounter!]!
  activeMedications: [Medication!]!
  carePlans: [CarePlan!]!
}

type Encounter {
  id: ID!
  patient: Patient!
  provider: Provider!
  type: EncounterType!
  occurredAt: DateTime!
  observations: [ClinicalObservation!]!
  diagnoses: [Diagnosis!]!             # PHI — restricted
}

type ClinicalObservation {
  id: ID!
  code: String!                        # LOINC or SNOMED
  value: Float
  unit: String
  status: ObservationStatus!
  observedAt: DateTime!
}
```

**Note for architects:** FHIR R4 defines a REST API specification that is widely adopted in healthcare interoperability. If you're building a greenfield internal platform, GraphQL is viable. If you're integrating with external healthcare systems or payers, expect FHIR REST to be the required interface. Both can coexist — GraphQL as your internal experience API, FHIR as your external interoperability layer.

---

## 4. Utilities — Smart Grid & Energy Management

**Core entities:** Meter, MeterReading, GridNode, ServicePoint, Customer, TariffPlan, ConsumptionAlert

**Domain characteristics:** High-volume time-series data from meters, geographic network topology, real-time consumption monitoring, tiered pricing calculations.

**GraphQL fit:** Mixed. GraphQL works well for the configuration and customer-facing layers — account management, tariff queries, historical usage reporting. For the high-frequency meter data itself (readings every 15 minutes from millions of meters), GraphQL is not the right transport. Use a time-series database and dedicated streaming pipeline; surface aggregated results through GraphQL.

**Hardest challenge:** The volume problem. Don't expose raw meter readings through a GraphQL query without strict pagination and aggregation controls. A query for 12 months of 15-minute readings for a single meter is 35,040 records. Multiply by 100 concurrent users and you have a problem. Design aggregation into the schema from the start.

```graphql
type Meter {
  id: ID!
  serialNumber: String!
  servicePoint: ServicePoint!
  type: MeterType!
  status: MeterStatus!
  # Aggregated readings — never raw time-series without limits
  consumption(period: DateRangeInput!, granularity: Granularity!): ConsumptionSummary!
  recentAlerts(limit: Int = 10): [ConsumptionAlert!]!
}

enum Granularity {
  HOURLY
  DAILY
  MONTHLY
}

type ConsumptionSummary {
  period: DateRange!
  granularity: Granularity!
  totalKwh: Float!
  dataPoints: [ConsumptionDataPoint!]!
  peakDemandKw: Float!
}

type ConsumptionAlert {
  id: ID!
  type: AlertType!
  threshold: Float!
  measuredValue: Float!
  triggeredAt: DateTime!
}
```

---

## 5. Customer Service — Support & Case Management

**Core entities:** Customer, Case, Interaction, Agent, Queue, KnowledgeArticle, Resolution

**Domain characteristics:** Workflow-driven state machines (case lifecycle), real-time agent assignment, multi-channel interactions (email, chat, phone), SLA tracking.

**GraphQL fit:** Strong, particularly for the agent-facing application. Agent dashboards need case data, customer history, and queue status in one view. GraphQL subscriptions are a natural fit for real-time case assignment and queue updates.

**Hardest challenge:** The state machine problem. A case moves through states (Open → In Progress → Escalated → Resolved → Closed) with business rules governing valid transitions. Your mutations should enforce these rules, not just accept any status value. Design mutations per transition rather than a generic `updateCase(status: CaseStatus)` — it makes the API self-documenting and the business rules explicit.

```graphql
type Case {
  id: ID!
  number: String!
  subject: String!
  status: CaseStatus!
  priority: Priority!
  customer: Customer!
  assignedAgent: Agent
  queue: Queue
  interactions: [Interaction!]!
  sla: SLAStatus!
  createdAt: DateTime!
  resolvedAt: DateTime
}

type Mutation {
  # Explicit state transitions — not a generic status update
  openCase(input: OpenCaseInput!): Case!
  assignCase(caseId: ID!, agentId: ID!): Case!
  escalateCase(caseId: ID!, reason: String!): Case!
  resolveCase(caseId: ID!, resolution: ResolutionInput!): Case!
}

type Subscription {
  caseAssigned(agentId: ID!): Case!
  queueUpdated(queueId: ID!): Queue!
}
```

---

## 6. Financial Services — Portfolio & Transaction Management

**Core entities:** Account, Portfolio, Position, Transaction, Instrument, PriceQuote, RiskMetric

**Domain characteristics:** Strict audit requirements, high-frequency price data, complex aggregation (portfolio-level P&L, risk), regulatory reporting obligations.

**GraphQL fit:** Good for portfolio views and reporting layers where clients need flexible aggregations. Not suited for real-time price feeds — use WebSockets or FIX protocol for that. GraphQL queries work well for point-in-time portfolio snapshots and historical analysis.

**Hardest challenge:** Audit and immutability. Financial transactions are immutable records. Your schema design should reflect this — no `updateTransaction` mutation, only `createTransaction` and `reverseTransaction` with explicit audit trail. Architects who add CRUD mutations to financial data schemas create compliance problems.

```graphql
type Portfolio {
  id: ID!
  name: String!
  owner: Account!
  positions: [Position!]!
  # Point-in-time snapshot, not live prices
  valuation(asOf: DateTime): PortfolioValuation!
  transactions(
    filter: TransactionFilterInput
    after: String
    first: Int
  ): TransactionConnection!
  riskMetrics: RiskMetrics!
}

type Transaction {
  id: ID!
  type: TransactionType!
  instrument: Instrument!
  quantity: Decimal!
  price: Decimal!
  executedAt: DateTime!
  settledAt: DateTime
  auditTrail: [AuditEntry!]!  # Immutable — append only
}

type Mutation {
  # No updateTransaction — financial records are immutable
  placeOrder(input: PlaceOrderInput!): Order!
  reverseTransaction(id: ID!, reason: String!): ReversalRecord!
}
```

---

## Summary Comparison

| Domain | GraphQL Fit | Primary Strength | Watch Out For |
|---|---|---|---|
| Manufacturing | Strong | Multi-client product data, order workflows | Inventory write frequency |
| Sustainability (Open Footprint) | Strong | Complex hierarchies, multi-org value chains | Temporal queries, boundary context |
| Healthcare | Moderate | Internal clinical apps, care coordination | Field-level PHI authorization |
| Utilities | Mixed | Config and reporting layers | Raw time-series volume |
| Customer Service | Strong | Agent dashboards, real-time queue | State machine enforcement in mutations |
| Financial Services | Moderate | Portfolio snapshots, reporting | Immutability, audit requirements |

---

## Choosing Your Domain for Learning

If you're building this API for the first time, stay with the **Manufacturing** domain used in the main series — it's complex enough to be real but simple enough to focus on the GraphQL mechanics.

If you're evaluating GraphQL for an enterprise platform, the **Sustainability / Open Footprint** domain is worth modeling in detail. It surfaces the architectural challenges — hierarchical ownership, temporal data, cross-org queries, calculation transparency — that stress-test your schema design before you've written production code.

---

*The Open Footprint® Data Model Standard is developed by The Open Group Open Footprint Forum.
Document reference: S242, Version 1.0 Snapshot 1 (2024). For the full specification, visit [opengroup.org](https://www.opengroup.org/library/s242).*

[← Back to Part 1: Why GraphQL](./part-01-why-graphql.md) | [→ Part 2: The GraphQL Mental Model](#)
