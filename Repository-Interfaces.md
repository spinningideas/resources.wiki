
## What is a Repository Interface?

A repository interface defines the contract between an application and its data-access layer. It abstracts the details of how data is stored or queried, exposing only the operations the application needs—such as create, read, update, and delete. Implementations of the interface can then be swapped without changing the business logic.

## History

The repository pattern has roots in software architecture research that predates many modern frameworks. One of the earliest published descriptions appears in *An Introduction to Software Architecture* by David Garlan and Mary Shaw (1994), where a repository is discussed as a central data store accessed by independent components.

The pattern later gained widespread attention through:

- **Patterns of Enterprise Application Architecture** by Martin Fowler (2003) — Fowler described the Repository as a layer that mediates between the domain and data-mapping layers, presenting a collection-like interface for accessing domain objects and concentrating query construction code in one place.
- **Domain-Driven Design** by Eric Evans (2004) — Evans positioned the Repository as a tactical building block that models access to aggregates as if they were in-memory collections, keeping persistence concerns out of the domain layer.

Using an interface for a repository became common practice because it decouples the domain/application code from the concrete persistence technology, making the system easier to test, replace, and evolve.

---

# Examples

- https://github.com/topics/repository-pattern

## TypeScript

```typescript
export interface IRepository<T, TKey = string> {
  findById(id: TKey): Promise<T | null>;
  findAll(): Promise<T[]>;
  findOne(filter: Partial<T>): Promise<T | null>;
  add(entity: T): Promise<T>;
  update(id: TKey, entity: Partial<T>): Promise<T | null>;
  delete(id: TKey): Promise<boolean>;
}
```

### Examples

- https://github.com/ErickWendel/generic-repository-nodejs-typescript-article/blob/master/repositories/base/BaseRepository.ts

## Python

```python
from abc import ABC, abstractmethod
from typing import Generic, TypeVar, List, Optional

T = TypeVar('T')
K = TypeVar('K')

class IRepository(ABC, Generic[T, K]):
    @abstractmethod
    def find_by_id(self, id: K) -> Optional[T]: ...
    @abstractmethod
    def find_all(self) -> List[T]: ...
    @abstractmethod
    def add(self, entity: T) -> T: ...
    @abstractmethod
    def update(self, id: K, entity: T) -> Optional[T]: ...
    @abstractmethod
    def delete(self, id: K) -> bool: ...
```

### Examples

- https://gist.github.com/Greyvend/b56baa53b96e5bbfa7b650c3e6b69d40

## Java

```java
public interface IRepository<T, K> {
    T findById(K id);
    List<T> findAll();
    T save(T entity);
    T update(K id, T entity);
    boolean delete(K id);
}
```

### Examples

- https://github.com/JAVA-MSDT/repository-design-pattern

## Rust

```rust
pub trait Repository<T, K> {
    fn find_by_id(&self, id: K) -> Option<T>;
    fn find_all(&self) -> Vec<T>;
    fn add(&mut self, entity: T) -> T;
    fn update(&mut self, id: K, entity: T) -> Option<T>;
    fn delete(&mut self, id: K) -> bool;
}
```

## Go

```go
type Repository[T any, K comparable] interface {
    FindById(id K) (T, bool)
    FindAll() []T
    Add(entity T) T
    Update(id K, entity T) (T, bool)
    Delete(id K) bool
}
```

### Examples

- https://github.com/2yuri/repository-pattern-go
- https://github.com/hendratommy/repository-pattern

### c#

https://github.com/threenine/Threenine.Data/tree/master/src

```c#
public interface IRepository<T> : IDisposable where T : class
{
        Task<T> FindOne(Expression<Func<T, bool>> predicate = null;

        Task<IPagedList<T>> FindManyPagedOrdered(Expression<Func<T, bool>> predicate = null,
            Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null,
            Func<IQueryable<T>, IIncludableQueryable<T, object>> include = null,
            int pageNumber = 1,
            int pageSize = 20,
            CancellationToken cancellationToken = default);

	IQueryable<T> FindManyQuery(string sql, params object[] parameters);
	
	IQueryable<T> Search(params object[] keyValues);
		
	void Add(T entity);
	void Add(params T[] entities);
	void Add(IEnumerable<T> entities);

	void Delete(T entity);
	void Delete(object id);
	void Delete(params T[] entities);
	void Delete(IEnumerable<T> entities);	
	
	void Update(T entity);
	void Update(params T[] entities);
	void Update(IEnumerable<T> entities);
}
```

### Examples

- https://www.codeguru.com/csharp/repository-pattern-c-sharp/
- https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application

## Node.js

### Examples

- https://github.com/blugavere/node-repositories
- https://github.com/claclacla/Building-a-Node-Express.js-Rest-API-server-using-a-repository-pattern

## Elf

### Examples

- https://ngneat.github.io/elf/docs/repository/