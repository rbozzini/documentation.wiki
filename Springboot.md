- [Inizializzazione di un progetto Springboot](#inizializzazione-di-un-progetto-springboot)
- [Spring data JPA repository interfaces](#spring-data-JPA-repository-interfaces)
  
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

```java
<S extends T> S save(S entity)
<S extends T> Iterable<S> saveAll(Iterable<S> entities)
Optional<T> findById(ID id)
boolean existsById(ID id)
Iterable<T> findAll()
long count()
void deleteById(ID id)
void delete(T entity)
void deleteAll(Iterable<? extends T> entities)
void deleteAll()
```

E' poi possibile esporre interfacce per query personalizzate:

```java
public interface TourPackageRepository extends CrudRepository<TourPackage, String> {
    TourPackage findByName(String name);
}
```

Non è necessario implementare il metodo. 