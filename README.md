# StoryGraph

StoryGraph is a backend platform for converting long-form fiction into a validated narrative graph.

The project is designed as a practical .NET backend portfolio project. It focuses on domain modeling, PostgreSQL schema design, graph-like queries, asynchronous processing, testing, observability, and AI-assisted development workflows.

The core idea is simple:

> Manuscript text → chapters → scenes → narrative events → characters → relationships → plotlines → timelines → analytical queries.

This repository intentionally contains only public code, documentation, and synthetic demo data. Real manuscript data must stay outside this repository.

## Why This Project Exists

Large novels often contain many characters, timelines, locations, secrets, motivations, and plotlines. As the manuscript grows, structural defects become harder to detect manually.

StoryGraph is intended to help answer questions such as:

- Which characters are connected, directly or indirectly?
- Which events caused later events?
- Which plotlines have no clear resolution?
- Which characters disappear for too long?
- Which facts are known by which characters at a given point in the story?
- Which scenes do not change the state of the story world?
- What breaks if a key event is changed?

The long-term goal is not to let AI write the novel. The goal is to build a structural analysis tool for the author.

## Portfolio Goals

This project is intended to demonstrate backend engineering skills relevant to .NET backend roles:

- ASP.NET Core Web API design
- PostgreSQL schema design
- EF Core migrations
- Clean Architecture / modular monolith structure
- Domain-driven modeling
- Background processing
- Message queues
- Idempotent job execution
- Human-in-the-loop data validation
- Integration testing with PostgreSQL
- Observability and structured logging
- Performance-conscious read models
- AI-assisted coding workflow with review and verification

## Core Idea

A novel cannot be fully reduced to a graph. Style, voice, rhythm, atmosphere, ambiguity, and emotional impact belong to the text itself.

However, the structural layer of a novel can be modeled:

- narrative events
- characters
- relationships
- locations
- plotlines
- causal links
- character states
- knowledge states
- timeline versions

The central entity is `NarrativeEvent`, because plot movement is caused by changes in the story world.

## Long-Term Vision

StoryGraph may eventually support a versioned narrative graph.

The long-term idea is to let an author create alternative branches of a story by changing a key event and then analyzing which later events, relationships, motivations, knowledge states, and plotlines are affected.

This is not part of the first MVP, but it is one of the main reasons for modeling a novel as structured data rather than only as text.

## Planned Technology Stack

Initial implementation:

- .NET 9 or .NET 10
- ASP.NET Core Web API
- PostgreSQL
- EF Core
- Docker Compose
- xUnit
- Testcontainers
- Serilog
- OpenAPI / Swagger

Planned later additions:

- RabbitMQ or Kafka
- Redis
- OpenTelemetry
- pgvector
- AI extraction workers
- Scenario branching engine
- Frontend visualization layer

## Architecture Approach

StoryGraph will start as a modular monolith.

The project may later evolve toward microservices, but only after the domain boundaries are clear and there is a concrete reason to split services.

Initial modules may include:

- manuscript ingestion
- narrative graph
- review and validation
- query API
- analysis pipeline
- scenario branching

## Conceptual Architecture

```mermaid
flowchart LR
    Client[API Client / UI] --> API[ASP.NET Core API]

    API --> DB[(PostgreSQL)]
    API --> Queue[Message Queue]

    Queue --> Worker[Analysis Worker]
    Worker --> DB

    DB --> ReadModels[Read Models]
    API --> ReadModels

    Review[Human Review] --> API
```

## Domain Overview

Core entities:

- Novel
- Chapter
- Scene
- TextChunk
- Character
- Location
- Plotline
- NarrativeEvent
- EventParticipant
- Relationship
- CausalLink
- CharacterState
- KnowledgeState
- TimelineVersion
- ExtractionJob
- ExtractionResult

Most analysis starts from narrative events and their links to characters, locations, plotlines, states, and causes.

## MVP Scope

The first MVP should implement the Narrative Graph Core.

In scope:

- create a novel
- create chapters and scenes
- create characters and plotlines
- create narrative events
- link events to characters
- link events to plotlines
- query character connections
- query plotline timelines
- run unit and integration tests

Out of scope for MVP 1:

- automatic AI extraction
- real-time collaboration
- frontend visualization
- alternative timelines
- microservice split
- Kubernetes deployment
- authentication

## Demo Data

The first demo dataset will be a synthetic tech-noir story called `Neon Harbor`.

It is not intended to be a publishable literary work. It exists as a controlled test dataset for validating the StoryGraph domain model.

The demo dataset should eventually include:

- story bible
- characters
- locations
- plotlines
- narrative events
- causal links
- knowledge states
- expected queries
- short manuscript text generated from the structured data

Real unpublished manuscript data must not be stored in this public repository.

## Public and Private Data Policy

Allowed in this repository:

- source code
- synthetic demo novel fragments
- sample seed data
- documentation
- architecture decisions
- public prompts
- public screenshots based on demo data

Forbidden in this repository:

- real manuscript chapters
- real character names if unpublished
- real plot summaries
- private worldbuilding notes
- private AI extraction results
- `.env` files
- API keys
- database dumps containing real data

## Development Workflow

Initial implementation is intentionally not included yet.

Recommended workflow:

1. Review the project vision and roadmap.
2. Ask a coding agent to propose an implementation plan.
3. Generate the project structure in a small first iteration.
4. Run build and tests.
5. Review the diff before committing.

A good first coding-agent task:

```text
Inspect this repository and propose a small implementation plan for the first StoryGraph backend iteration.

Do not write code yet.

Focus on:
- ASP.NET Core Web API
- PostgreSQL
- EF Core
- Novel entity
- basic create/read API
- unit and integration tests
- verification commands
```

## Verification Strategy

Every implementation iteration should be verified with:

```bash
dotnet build
dotnet test
docker compose up -d
git diff
```

No code generated by an AI coding agent should be merged without review.

## Roadmap

See [`ROADMAP.md`](ROADMAP.md).

## Status

Early planning stage.
