- [Inizializzazione di un progetto Springboot](#inizializzazione-di-un-progetto-springboot)
  
  * [Personalizzare i comandi](#personalizzare-i-comandi)
  * [Alias utili](#alias-utili)

# Inizializzazione di un progetto Springboot

https://start.spring.io

# Spring data JPA repository interfaces

```
public interface MyEntityRepository extends CrudRepository<MyEntity,MyIdType>
```

Esempio (per l'entità Tour):

```
public interface TourRepository extends CrudRepository<Tour,Integer>
```

L'interfaccia non ha necessità di essere implementata. Fornisce automaticamente (o magicamente?) i seguenti metodi:

```
<S extends T> S save(S entity) → Saves a given entity.
<S extends T> Iterable<S> saveAll(Iterable<S> entities) → Saves all given entities.
Optional<T> findById(ID id) → Retrieves an entity by its id.
boolean existsById(ID id) → Returns whether an entity with the given id exists.
Iterable<T> findAll() → Returns all instances of the type.
Iterable<T> findAllById(Iterable<ID> ids) → Returns all instances of the type with the given IDs.
long count() → Returns the number of entities available.
void deleteById(ID id) → Deletes the entity with the given id.
void delete(T entity) → Deletes a given entity.
void deleteAll(Iterable<? extends T> entities) → Deletes the given entities.
void deleteAll() → Deletes all entities managed by the repository.
```