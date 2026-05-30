# Roadmap

This roadmap describes the planned step-by-step development of StoryGraph.

The project will grow incrementally. The goal is to avoid premature overengineering while still building toward a serious backend system.

## Long-Term Vision

StoryGraph may eventually support a versioned narrative graph.

The long-term idea is to let an author create alternative branches of a story by changing a key event and then analyzing which later events, relationships, motivations, knowledge states, and plotlines are affected.

This is not part of the first MVP, but it is one of the main reasons for modeling a novel as structured data rather than only as text.

## Phase 0: Repository Setup

Goal: prepare the public repository.

Deliverables:

- `README.md`
- `ROADMAP.md`
- initial project description
- public/private data policy later

Status: planned

## Phase 1: Controlled Demo Dataset

Goal: create a small synthetic narrative dataset for testing the domain model.

Demo story: `Neon Harbor`

Deliverables:

- story bible
- characters
- locations
- plotlines
- narrative events
- causal links
- knowledge states
- expected queries
- short manuscript text generated from the structured data

Out of scope:

- real manuscript data
- public domain novels
- AI extraction
- backend implementation

Status: planned

## Phase 2: Narrative Graph Core API

Goal: implement the first backend MVP.

Deliverables:

- ASP.NET Core Web API solution
- PostgreSQL database
- EF Core migrations
- Novel entity
- Chapter entity
- Scene entity
- Character entity
- Plotline entity
- NarrativeEvent entity
- EventParticipant relation
- basic CRUD endpoints
- query events by character
- query events by plotline
- integration tests with PostgreSQL

Out of scope:

- queues
- AI extraction
- frontend
- alternative timelines
- microservices

Status: planned

## Phase 3: Testing and Verification

Goal: make the MVP reliable enough to discuss in interviews.

Deliverables:

- unit tests for domain rules
- integration tests with Testcontainers
- API tests
- seed data based on Neon Harbor
- GitHub Actions CI
- documented verification commands

Expected commands:

```bash
dotnet build
dotnet test
```

Status: planned

## Phase 4: Review and Canonical Data Workflow

Goal: distinguish unverified extracted data from approved story facts.

Deliverables:

- extraction candidate model
- review statuses
- approve/reject/correct workflow
- canonical data rules
- audit trail for reviewed facts

Key rule:

Only manually created or human-approved facts become canonical.

Status: planned

## Phase 5: Asynchronous Analysis Pipeline

Goal: add background processing for manuscript analysis.

Deliverables:

- analysis job model
- background worker
- message queue integration
- retry policy
- idempotency strategy
- job status API
- structured logging

Possible technologies:

- RabbitMQ or Kafka
- Outbox pattern
- OpenTelemetry

Status: planned

## Phase 6: AI-Assisted Extraction

Goal: use AI to propose structured narrative data from text.

Deliverables:

- text chunking
- prompt versioning
- structured extraction schema
- extracted characters
- extracted events
- extracted relationships
- confidence scores
- human review integration

Important constraint:

AI output must be treated as candidate data, not truth.

Status: planned

## Phase 7: Advanced Narrative Queries

Goal: expose useful analytical queries for authors.

Possible queries:

- character connection graph
- plotline timeline
- event causality chain
- unresolved plotlines
- character appearance gaps
- knowledge state at event
- relationship changes over time
- impact analysis for a selected event

Status: planned

## Phase 8: Alternative Timelines and Scenario Branching

Goal: model what-if story branches based on changes to canonical narrative events.

This phase explores the idea of a versioned narrative graph, where the canonical timeline can be branched at a specific event.

Example questions:

- What later events become invalid if this event does not happen?
- Which character motivations break after a changed event?
- Which relationships are affected by this branch?
- Which plotlines need to be rewritten?
- Which knowledge states become inconsistent?
- How does an alternative version differ from the canonical timeline?

Deliverables:

- timeline versions
- branch points
- copied or projected event chains
- changed events
- affected event analysis
- canonical vs alternative timeline comparison
- API for creating and querying scenario branches

Out of scope:

- automatic generation of a complete new novel
- literary quality evaluation
- fully autonomous plot rewriting

Status: future

## Phase 9: Visualization Layer

Goal: make narrative structure visible.

Possible deliverables:

- character graph endpoint
- plotline flow endpoint
- timeline endpoint
- causality graph endpoint
- alternative timeline comparison view
- exported diagrams
- frontend prototype

Status: planned
