# Oleg Temnov — Lead Architect at C Teleport

## Role Overview

Lead Architect responsible for technical strategy and team leadership at C Teleport — the industry-focused B2B travel platform with 70+ microservices powering 24/7 booking operations.

At C Teleport since March 2023. Leading a remote-first engineering team of 4–11 members.

## Key Responsibilities

- Architecture design and governance for a distributed microservices platform (.NET Core, MongoDB, RabbitMQ, Redis, Elasticsearch)
- Technical leadership of a development team (4–11 engineers), remote-first
- Analyzing business requirements and translating them into scalable technical solutions
- Defining and enforcing coding standards, best practices, and development workflows
- Infrastructure architecture decisions across multi-cloud environments (AWS, Hetzner, Kubernetes)
- Architecture documentation using C4 Model and PlantUML
- Observability and monitoring strategy (Elastic APM)
- Promoting BDD/Gherkin-based testing practices

## Key Achievements

- Contributed to the platform migration from Docker Swarm to Kubernetes using an incremental migration strategy (VPC tunnel between clusters + Consul service discovery), minimizing downtime and risk
- Improved RabbitMQ consumer reliability: fixed concurrency issues and message body reuse bugs in the distributed transaction framework (dotnetcore/CAP)
- Optimized MongoDB performance through index cleanup and safe index creation procedures
- Addressed security vulnerabilities in the distributed transaction layer
- Scaled the platform architecture to support 2.5× growth targets
- Architected multi-cloud infrastructure spanning AWS and Hetzner environments

## Open Source Contributions

- Active contributor to [dotnetcore/CAP](https://github.com/dotnetcore/CAP) (7.1k+ stars) — distributed transaction framework for .NET microservices using the Outbox pattern
  - 6 PRs submitted, 3 merged
  - Fixed RabbitMQ consumer concurrency (safe async body handling)
  - Fixed RabbitMQ consuming body reuse issue
  - Implemented MongoDB index cleanup and deprecated index removal
  - Security vulnerability fixes
- Arctic Code Vault Contributor
- GitHub achievements: Pair Extraordinaire ×4, Pull Shark ×4

## Technical Expertise

C#/.NET Core | Microservices Architecture | Distributed Transactions (Outbox Pattern) | RabbitMQ | MongoDB | Redis | Elasticsearch | Docker | Kubernetes | AWS | Hetzner | Consul | Elastic APM | C4 Model | PlantUML | BDD/Gherkin
