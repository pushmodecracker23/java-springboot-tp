# TP 2 — Architecture hexagonale avec Spring Boot 4

API REST de catalogue de cafés organisée en ports et adaptateurs.

Spring Boot 4.1.1 · Java 25 · Maven · Spring Data JPA · Flyway · H2 · MapStruct 1.6.3 · JSpecify · springdoc-openapi 3.1.0

## Structure

```
org.formation.coffee
├── CoffeeHexaSimpleApplication.java
├── domain                      Java pur : modèle et règles métier
│   ├── model                   Coffee, CoffeeId, ReviewId, Price, Review
│   └── exception               DomainException, DomainValidationException, CoffeeNotFoundException
├── application                 dépend du domaine uniquement
│   ├── port.in                 ListCoffeesQuery, GetCoffeeQuery, CreateCoffeeUseCase, UpdateCoffeeUseCase, commandes
│   ├── port.out                LoadCoffeePort, SaveCoffeePort, TransactionRunner
│   └── service                 CoffeeApplicationService
├── adapter
│   ├── in.web                  CoffeeController, CoffeeWebMapper, RestExceptionHandler, dto
│   └── out
│       ├── persistence         entités JPA, repository, mapper, CoffeePersistenceAdapter
│       └── transaction         SpringTransactionRunner
└── config                      UseCaseConfig (seul point de câblage Spring du service)
```

## Lancer

```bash
./mvnw clean test        # BUILD SUCCESS
./mvnw spring-boot:run   # profil dev par défaut
```

| Appel | Résultat |
|---|---|
| `GET /api/coffees` | les 3 cafés de démo avec leurs avis, en une seule requête SQL |
| `GET /api/coffees/999` | 404 problem details |
| `POST /api/coffees` `{"name":"Yirgacheffe","price":25}` | 201 + en-tête `Location` |
| `POST /api/coffees` `{"name":"Gold","price":500}` | 422 `Business rule violated` |
| `POST /api/coffees` `{"name":" "}` | 400 |
| `PATCH /api/coffees/1` `{"price":12}` | seul le prix change |
| en-tête `API-Version: 2` | 400 `Invalid API version` |

Outils (profil dev) : Swagger UI http://localhost:8080/swagger-ui/index.html · Console H2 http://localhost:8080/h2-console (`jdbc:h2:mem:coffee`, `sa`, mot de passe vide) · Santé http://localhost:8080/actuator/health

## Questions

**Pourquoi le domaine n'importe-t-il ni Spring ni JPA ? Que gagne-t-on concrètement pour les tests ?**
Le domaine porte les règles métier, qui ne doivent pas dépendre d'un choix technique. Sans Spring ni JPA, `Coffee`, `Price` ou `Review` se testent avec JUnit seul : un `new Price(500)` qui lève une exception, sans contexte Spring, sans base, en quelques millisecondes. On peut aussi changer de framework ou de base sans toucher au métier.

**Pourquoi le service applicatif n'a-t-il ni `@Service` ni `@Transactional` ? Qui ouvre et ferme les transactions ?**
Pour que la couche application reste du Java pur, testable avec de faux ports et indépendante de Spring. Le service exprime seulement le besoin d'une transaction via le port `TransactionRunner`. C'est l'adaptateur `SpringTransactionRunner` qui ouvre, valide ou annule la transaction avec un `TransactionTemplate`. Le service est déclaré comme bean dans `UseCaseConfig`.

**Pourquoi garder deux classes distinctes `Coffee` et `CoffeeJpaEntity` au lieu d'annoter directement le domaine ?**
JPA impose des contraintes contraires à un bon modèle métier : constructeur sans argument, setters, identifiant `Long` nullable, collections mutables, chargement paresseux. `Coffee` garde ses invariants (constructeur privé, fabriques, pas de setter, liste immuable, identifiants typés), et le schéma de base peut évoluer sans toucher au domaine. Le mapper MapStruct fait la traduction entre les deux.

**La règle « prix entre 0 et 200 » est vérifiée dans le domaine et dans une contrainte SQL, mais pas dans le DTO. Pourquoi ?**
Une règle métier s'écrit une seule fois, dans le domaine (`Price`), pour s'appliquer quelle que soit l'entrée (REST, batch, autre adaptateur). Le DTO ne vérifie que la forme de la requête (champ présent, non vide). La contrainte SQL `check` est une dernière ligne de défense si quelqu'un écrit en base sans passer par l'application.

**Pourquoi un prix de 500 donne-t-il un 422 alors qu'un nom vide donne un 400 ?**
Un nom vide est une requête mal formée : `@NotBlank` sur le DTO échoue avant d'entrer dans l'application, et Spring répond 400. Un prix de 500 est une requête bien formée mais qui viole une règle métier : `Price` lève une `DomainValidationException`, que `RestExceptionHandler` traduit en 422 (Unprocessable Content).

**Que se passerait-il sans `@EntityGraph` sur le repository ? Comment l'observer dans les logs ?**
Hibernate chargerait d'abord les cafés, puis exécuterait une requête de plus par café au premier accès à ses avis (problème N+1). Avec `logging.level.org.hibernate.SQL=debug`, un `GET /api/coffees` afficherait 1 `select ... from coffee` puis un `select ... from review where coffee_id=?` par café, au lieu d'un seul `select ... from coffee left join review`.

**Quels fichiers faudrait-il modifier pour remplacer H2 par PostgreSQL ? Le domaine et l'application changent-ils ?**
Le `pom.xml` (driver `org.postgresql:postgresql` à la place de `h2`, et le module `flyway-database-postgresql`), et la configuration (`spring.datasource.url`, utilisateur, mot de passe dans un profil comme `application-prod.properties`). Éventuellement le SQL des migrations si une syntaxe diffère. Le domaine, l'application et même les adaptateurs Java ne changent pas.

**On ajoute un champ `origin` à `Coffee`. Que faut-il modifier, et dans quel ordre, avant puis après le premier déploiement en recette ?**
Ordre de l'intérieur vers l'extérieur : `Coffee` (champ, validation, fabriques), les commandes et le service si `origin` est modifiable, `CoffeeJpaEntity`, les mappers (MapStruct échoue à la compilation si un champ est oublié), les DTO, puis le schéma. Avant le premier déploiement, on modifie directement `V1__create_coffee_schema.sql`, puisque la base de dev est en mémoire. Après le déploiement en recette, `V1` ne doit plus changer : on ajoute `V2__add_origin_to_coffee.sql` (`alter table coffee add column origin ...`). Dans les deux cas, `ddl-auto=validate` empêche le démarrage si l'entité et le schéma divergent.
