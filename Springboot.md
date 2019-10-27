- [Inizializzazione di un progetto Springboot](#inizializzazione-di-un-progetto-springboot)
- [Expose RESTfull APIS with Spring Data REST](#Expose-RESTfull-APIS-with-Spring-Data-REST)
  * [Spring data JPA repository interfaces](#spring-data-JPA-repository-interfaces)
  * [Service](#service)
  * [Hypermedia-Driven RESTful](#Hypermedia-DrivenRESTful)
  * [Invoke RESTful APIs](#Invoke-RESTful-APIs)
  * [Paginazione e sort](#Paginazione-e-sort)
- [Expose RESTfull APIS with Spring MVC](#Expose-RESTfull-APIS-with-Spring-MVC)
  * [Declare a new RestController](#Declare-a-new-RestController)
  * [Create RestController HTTP POST method](#Create-RestController-HTTP-POST-method)
  * [Create RestController HTTP GET method](#Create-RestController-HTTP-GET-method)
  * [Create RestController HTTP PUT, PATCH, DELETE methods](#Create-RestController-HTTP-PUT,-PATCH,-DELETE-methods)
  * [Paging and sorting DTOs](#Paging-and-sorting-DTOs)
- [Next steps](#Next-steps)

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

Creiamo la request POST /tours/1/ratings che crea una nuova istanza di TourRating e la persiste nel db.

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

Si tratta di una `POST` che riceve in ingresso il parametro `tourId`, e un body che contiene i dati necessari per costruire una istanza validata di `RatingDto`.

Il metodo `verifyTour` verifica se il tour con id tourId esiste. Se non esiste, solleva una eccezione che viene intercettata dal metodo `return400` che invia un HttpStatus 400:

```java
    private Tour verifyTour(int tourId) throws NoSuchElementException {
        Tour tour = tourRepository.findOne(tourId);
        if (tour == null) {
            throw new NoSuchElementException("Tour does not exist " + tourId);
        }
        return tour;
    }

    @ResponseStatus(HttpStatus.NOT_FOUND)
    @ExceptionHandler(NoSuchElementException.class)
    public String return400(NoSuchElementException ex) {
        return ex.getMessage();

    }
```

La POST sarà quindi:

`PUT - localhost:8080/tours/1/ratings`

Body:

```json
{
  "score": 5,
  "comment": "I thought it was great",
  "customerId": 1
}
```

## Create RestController HTTP GET method

Creiamo la request `GET /tours/1/ratings` che chiede tutti i commenti del Tour che ha tourId=1. E una GET che richiede Lamezia delle votazioni `GET /tours/1/ratings/average`:

```java
    @RequestMapping(method = RequestMethod.GET)
    public List<RatingDto> getAllRatingsForTour(@PathVariable(value = "tourId") int tourId) {
        Tour tour = verifyTour(tourId);
        Page<TourRating> tourRatingPage = tourRatingRepository.findByPkTourId(tour.getId(), pageable);
        return tourRatingPage.getContent().stream().map(tourRating -> toDto(tourRating)).collect(Collectors.toList());
    }

    @RequestMapping(method = RequestMethod.GET, path = "/average")
    public AbstractMap.SimpleEntry<String, Double> getAverage(@PathVariable(value = "tourId") int tourId) {
        Tour tour = verifyTour(tourId);
        List<TourRating> ratings = tourRatingRepository.findByPkTourId(tourId);
        OptionalDouble average = ratings.stream().mapToInt(TourRating::getScore).average();
        double result = average.isPresent() ? average.getAsDouble():null;
        return new AbstractMap.SimpleEntry<String, Double>("average", result);
    }
```

`path = "/average"` indica il mapping della richiesta.

## Create RestController HTTP PUT, PATCH, DELETE methods

PUT > update all non-key attributes
PATCH > update one or more non-key attributes

```java

    // PUT
    @RequestMapping(method = RequestMethod.PUT)
    public RatingDto updateWithPut(@PathVariable(value = "tourId") int tourId, @RequestBody @Validated RatingDto ratingDto) {
        TourRating rating = verifyTourRating(tourId, ratingDto.getCustomerId());
        rating.setScore(ratingDto.getScore());
        rating.setComment(ratingDto.getComment());
        return toDto(tourRatingRepository.save(rating));
    }
    
    // PATCH
    @RequestMapping(method = RequestMethod.PATCH)
    public RatingDto updateWithPatch(@PathVariable(value = "tourId") int tourId, @RequestBody @Validated RatingDto ratingDto) {
        TourRating rating = verifyTourRating(tourId, ratingDto.getCustomerId());
        if (ratingDto.getScore() != null) {
            rating.setScore(ratingDto.getScore());
        }
        if (ratingDto.getComment() != null) {
            rating.setComment(ratingDto.getComment());
        }
        return toDto(tourRatingRepository.save(rating));
    }

    // DELETE
    @RequestMapping(method = RequestMethod.DELETE, path = "/{customerId}")
    public void delete(@PathVariable(value = "tourId") int tourId, @PathVariable(value = "customerId") int customerId) {
        TourRating rating = verifyTourRating(tourId, customerId);
        tourRatingRepository.delete(rating);
    }

```

## Paging and sorting DTOs

Modifichiamo il metodo getAllRatingsForTour in modo che renda un risultato patinato:

```java
    @RequestMapping(method = RequestMethod.GET)
    public Page<RatingDto> getAllRatingsForTour(@PathVariable(value = "tourId") int tourId, Pageable pageable) {
        Tour tour = verifyTour(tourId);
        Page<TourRating> tourRatingPage = tourRatingRepository.findByPkTourId(tour.getId(), pageable);
        List<RatingDto> ratingDtoList = tourRatingPage.getContent().stream().map(tourRating -> toDto(tourRating)).collect(Collectors.toList());
        return new PageImpl<RatingDto>(ratingDtoList, pageable, tourRatingPage.getTotalPages());
    }
```

# Next steps

Corsi:



[Spring: Spring Data 2](https://www.linkedin.com/learning/spring-spring-data-2/welcome?u=2170953). 
[Extending, Securing, and Dockerizing Spring Boot Microservices](https://www.linkedin.com/learning/extending-securing-and-dockerizing-spring-boot-microservices/elevate-a-microservice?u=2170953). 

 