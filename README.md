# arch-hexagonal-ddd

Six small Java projects that show hexagonal architecture and domain-driven design building blocks, with architecture rules enforced by tests so the boundaries cannot erode silently.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`ports-adapters`](./ports-adapters) | Inbound and outbound ports, a CLI driving adapter, an in-memory driven adapter | `mvn -q test` |
| [`aggregates-value-objects`](./aggregates-value-objects) | `Order` aggregate root and `Money` value object protecting invariants | `mvn -q test` |
| [`domain-events`](./domain-events) | An aggregate that records events and a small in-process publisher | `mvn -q test` |
| [`anti-corruption-layer`](./anti-corruption-layer) | Translating a legacy order record into a clean domain model | `mvn -q test` |
| [`archunit-enforced`](./archunit-enforced) | ArchUnit rules: framework-free domain and inward-pointing layers | `mvn -q test` |
| [`modulith-boundaries`](./modulith-boundaries) | Two modules that may only talk through public APIs, checked with ArchUnit | `mvn -q test` |

## Prerequisites

- Java 21
- Maven 3.8 or newer (each folder has its own `pom.xml`; run commands from inside the folder)

## Repository layout

```
arch-hexagonal-ddd/
  LICENSE
  README.md
  ports-adapters/           (pom.xml, src/main, src/test)
  aggregates-value-objects/ (pom.xml, src/main, src/test)
  domain-events/            (pom.xml, src/main, src/test)
  anti-corruption-layer/    (pom.xml, src/main, src/test)
  archunit-enforced/        (pom.xml, src/main, src/test)
  modulith-boundaries/      (pom.xml, src/main, src/test)
```

There is no parent POM: every folder is a standalone Maven project with its own `pom.xml` (release 21, JUnit Jupiter; the two ArchUnit folders also use `archunit-junit5`). Each folder README lists its files, goal, trade-offs and when not to use the pattern.

## Tests per folder

| Folder | Test class | Tests |
| --- | --- | --- |
| `ports-adapters` | `OrderServiceTest` | 2 |
| `aggregates-value-objects` | `OrderTest` | 7 |
| `domain-events` | `DomainEventsTest` | 3 |
| `anti-corruption-layer` | `AntiCorruptionLayerTest` | 4 |
| `archunit-enforced` | `ArchitectureTest` | 3 (2 `@ArchTest` rules + 1 fixture check) |
| `modulith-boundaries` | `ModuleBoundariesTest` | 3 |

## Run everything

From the repository root:

```
for d in */; do (cd "$d" && mvn -q test) || echo "FAILED: $d"; done
```

A silent run with no `FAILED` lines means every folder built and passed.

## How to read it

Start with `ports-adapters` for the basic shape, then `archunit-enforced` to see how the rules are checked. The other folders are independent and can be read in any order. They share a tiny Orders domain.
