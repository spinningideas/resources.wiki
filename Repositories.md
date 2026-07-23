# Repository Pattern

The repository pattern is a design pattern that isolates data access logic behind an abstraction, usually an interface or abstract class. It exposes data operations-such as querying, adding, updating, and deleting-through a collection-like API while hiding the underlying persistence technology. This separation keeps business logic independent of database details, making the code easier to test, maintain, and evolve.

---

# Ports and Adapters / Hexagonal Architecture

The repository pattern fits naturally into **Hexagonal Architecture** (also called **Ports and Adapters**), an architectural style formalized by Alistair Cockburn. The application core exposes *ports* (interfaces), and external concerns plug in through *adapters* (concrete implementations). A repository interface is a typical data-side port; SQL, file, or in-memory repositories are adapters.

## History

Cockburn first drew the hexagonal shape in the mid-1990s, wrote it up on the Portland Pattern Repository wiki around 2004, and formalized it as "Ports and Adapters" in 2005. The goal was to let an application be driven equally by users, automated tests, batch scripts, or other systems without changing the core domain logic.

## Relation to Repositories

By depending on repository *interfaces* rather than concrete data-access classes, the domain layer stays inside the hexagon and can be tested with in-memory adapters. When the real database is unavailable or the storage technology changes, only the adapter implementation changes.

## Repository Interfaces

For language-specific repository interface examples, see [Repository Interfaces](Repository-Interfaces.md).





















