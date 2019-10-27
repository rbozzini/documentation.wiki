- [Inizializzazione di un progetto Springboot](#inizializzazione-di-un-progetto-springboot)
- [Expose RESTfull APIS with Spring Data REST](#Expose-RESTfull-APIS-with-Spring-Data-REST)
  * [Spring data JPA repository interfaces](#spring-data-JPA-repository-interfaces)
  * [Service](#service)
  * [Hypermedia-Driven RESTful](#Hypermedia-DrivenRESTful)
  * [Invoke RESTful APIs](#Invoke-RESTful-APIs)
  * [Paginazione e sort](#Paginazione-e-sort)
- [Expose RESTfull APIS with Spring MVC](#Expose-RESTfull-APIS-with-Spring-MVC)
  * [Declare a new RestController](#Declare-a-new-RestController)
  * [Create RestController HTTP POST method](#Create RestController HTTP POST method)

# Inizializzazione di un progetto Springboot

https://start.spring.io

# Expose RESTfull APIS with Spring Data REST

## Spring data JPA repository interfaces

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

## Service

```java
@Service
public class TourPackageService {
    private TourPackageRepository tourPackageRepository;

    @Autowired
    public TourPackageService(TourPackageRepository tourPackageRepository) {
        this.tourPackageRepository = tourPackageRepository;
    }

    public TourPackage createTourPackage(String code, String name) {
        if (tourPackageRepository.findOne(code) == null) {
            return tourPackageRepository.save(new TourPackage(code, name));
        } else {
            return null;
        }
    }
    public Iterable<TourPackage> lookup(){
        return tourPackageRepository.findAll();
    }
    public long total() {
        return tourPackageRepository.count();
    }
}
```

Inject del servizio nella applicazione:

```java
@SpringBootApplication
public class ExplorecaliApplication implements CommandLineRunner {

	@Autowired
	private TourPackageService tourPackageService;
```

## Hypermedia-Driven RESTful

[Guida](https://spring.io/guides/gs/rest-hateoas/)

## Invoke RESTful APIs

`GET - localhost:8080/tourPackages`

Rende l'elenco dei TourPackage:

```json
{
  "_embedded": {
    "tourPackages": [
      {
        "name": "Backpack Cal",
        "_links": {
          "self": {
            "href": "http://localhost:8080/tourPackages/BC"
          },
          "tourPackage": {
            "href": "http://localhost:8080/tourPackages/BC"
          }
        }
      },
      ...
    ]
  }
}
```

`GET - localhost:8080/tourPackages/BC`

dove `BC` è l'id dell'entity `TourPackage` (attributo `code`) rende la singola entity:

```json
{
  "name": "Backpack Cal",
  "_links": {
    "self": {
      "href": "http://localhost:8080/tourPackages/BC"
    },
    "tourPackage": {
      "href": "http://localhost:8080/tourPackages/BC"
    }
  }
}
```

`POST - localhost:8080/tourPackages`

Body:
```json
{
  "code":"ZC",
  "name": "Zany Cali"
}
```

Inserisce una nuova istanza di TourPackage eseguendo la persistenza sul db.

Rename di Zany Cali in California Zoos:

`PUT - localhost:8080/tourPackages/ZC`

Body:

```json
{
  "name": "California Zoos"
}
```

Cancellazione:

`DELETE - localhost:8080/tourPackages/ZC`

## Search resource

`GET - localhost:8080/tourPackages/search`

Mostra la lista dei metodi creati nell'interfaccia TourPackagesRepository:

```json
{
  "_links": {
    "findByName": {
      "href": "http://localhost:8080/tourPackages/search/findByName"
    },
    "self": {
      "href": "http://localhost:8080/tourPackages/search"
    }
  }
}
```

Lanciando  `GET - localhost:8080/tourPackages/findByName` otteniamo un errore perché findByName richiede un parametro name, ma affinché l'API sia in grado di rilevarlo dobbiamo aggiungere una annotation:

```java
public interface TourPackageRepository extends CrudRepository<TourPackage, String> {
    TourPackage findByName(@Param("name") String name);
}
```

A questo punto invocando nuovamente search:

```json
`GET - localhost:8080/tourPackages/search`
{
  "_links": {
    "findByName": {
      "href": "http://localhost:8080/tourPackages/search/findByName{?name}",
      "templated": true
    },
    "self": {
      "href": "http://localhost:8080/tourPackages/search"
    }
  }
}
```

`GET - localhost:8080/tourPackages/search/findByName?name=Backpack%20Cal`

```json
{
  "name": "Backpack Cal",
  "_links": {
    "self": {
      "href": "http://localhost:8080/tourPackages/BC"
    },
    "tourPackage": {
      "href": "http://localhost:8080/tourPackages/BC"
    }
  }
}
```

## Paginazione e sort

Per gestire la paginazione è necessario: 

- che le interfacce repository estendano `PagingAndSortingRepository` invece di CrudRepository
- che renda un oggetto `Page<T>` (invece di una lista) 
- che accetti un parametro `Pageable`

```java
public interface TourRepository extends PagingAndSortingRepository<Tour,Integer> {

    Page<Tour> findByTourPackageCode(@Param("code") String code, Pageable pageable);
```

La chiamata REST accetta i seguenti parametri:

- ?size=x (default = 20)
- ?page=y (default = 0)
- ?sort=title,asc (default=entity ID,asc)

Ad esempio la chiamata 

`GET - http://localhost:8080/tours/?size=3&page=1&sort=title,asc`

Renderà 3 item della seconda pagina, ordinati per title, e i link per la navigazione:

```json
  "_links": {
    "first": {
      "href": "http://localhost:8080/tours?page=0&size=3&sort=title,asc"
    },
    "prev": {
      "href": "http://localhost:8080/tours?page=0&size=3&sort=title,asc"
    },
    "self": {
      "href": "http://localhost:8080/tours"
    },
    "next": {
      "href": "http://localhost:8080/tours?page=2&size=3&sort=title,asc"
    },
    "last": {
      "href": "http://localhost:8080/tours?page=9&size=3&sort=title,asc"
    },
    "profile": {
      "href": "http://localhost:8080/profile/tours"
    },
    "search": {
      "href": "http://localhost:8080/tours/search"
    }
  },
  "page": {
    "size": 3,
    "totalElements": 30,
    "totalPages": 10,
    "number": 1
  }
```

## Control API exposure

### Impedire l'accesso alle API

A livello di **classe** > `@RepositoryRestResource(exported=false)`
A livello di **metodo** > `@RestResource(exported=false)`

Ad esempio vogliamo impedire la cancellazione:

```java
//Not exposed by Spring Data REST
@Override
@RestResource(exported = false)
void delete(TourPackage tourPackage);
```

Proviamo a cancellare:

```json
DELETE - http://localhost:8080/packages/CC
```

otteniamo `405 Method Not Allowed`.

### Override del nome dell'API

```java
@RepositoryRestResource(collectionResourceRel = "packages", path = "packages")
public interface TourPackageRepository extends CrudRepository<TourPackage, String> {
   ...
}
```

quindi possiamo invocare l'API con packages invece di tourPackages:

```json
GET - http://localhost:8080/packages/CC
```

# Expose RESTfull APIS with Spring MVC

L'annotation @RestController permette di indicare una classe come servizio REST. Perché utilizzare Spring MVC?

- Non si vuole utilizzare Spring Data (JPA, Mongo, ...)
- Le API lanciano algoritmi e non si limitano ad accedere ad un'entity
- Quando si voglia nascondere il data model
- Se abbiamo bisogno di uno strato di business service.


## Declare a new RestController

Vediamo un esempio. L'entity `TourRating` ha tre attributi: `TourRatingPk` (EmbeddedId), `score` e ``comment``.

L'interfaccia `TourRatingRepository` non è esposta all'esterno e ha tre metodi di ricerca:

```java
@RepositoryRestResource(exported = false)
public interface TourRatingRepository extends CrudRepository<TourRating, TourRatingPk> {

    List<TourRating> findByPkTourId(Integer tourId);
    Page<TourRating> findByPkTourId(Integer tourId, Pageable pageable);
    TourRating findByPkTourIdAndPkCustomerId(Integer tourId, Integer customerId);
}
```

E' necessario fornire anche una classe controller:

```java
@RestController
@RequestMapping(path = "/tours/{tourId}/ratings")
public class TourRatingController
```

La RequestMapping mostra come il servizio viene mappato. Il controller ha bisogno dell'injection di TourRatingRepository e TourRepository tourRepository:

```java
    TourRatingRepository tourRatingRepository;
    TourRepository tourRepository;

    @Autowired
    public TourRatingController(TourRatingRepository tourRatingRepository, TourRepository tourRepository) {
        this.tourRatingRepository = tourRatingRepository;
        this.tourRepository = tourRepository;
    }
```

## Create RestController HTTP POST method

Abbiamo visto che TourRating ha come ID una istanza di `TourRatingPk`, che contiene un costomerId. Definiamo una classe RatingDto:

```java
public class RatingDto {

    @Min(0)
    @Max(5)
    private Integer score;

    @Size(max = 255)
    private String comment;

    @NotNull
    private Integer customerId;
```

Definiamo adesso un metodo del controller:

```java
    @RequestMapping(method = RequestMethod.POST)
    @ResponseStatus(HttpStatus.CREATED)
    public void createTourRating(@PathVariable(value = "tourId") int tourId, @RequestBody @Validated RatingDto ratingDto) {
        Tour tour = verifyTour(tourId);
        tourRatingRepository.save(new TourRating( new TourRatingPk(tour, ratingDto.getCustomerId()),
                ratingDto.getScore(), ratingDto.getComment()));
    }
```
