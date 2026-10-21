# TP 1 — Spring Modulith : deux modules communiquant par événement

Spring Boot 4.0.6 · Spring Modulith 2.0.6 · Java 25 · Maven · H2

## Structure

```
org.formation.shop
├── ShopApplication.java
├── catalog
│   ├── Catalog.java            (API : service public)
│   ├── CoffeeCreated.java      (API : événement publié hors du module)
│   ├── CatalogController.java  (déclencheur HTTP minimal)
│   └── internal
│       ├── CoffeeEntity.java
│       └── CoffeeRepository.java
└── inventory
    └── internal
        ├── StockEntity.java
        ├── StockRepository.java
        └── InventoryListener.java
```

## Lancer

```bash
./mvnw spring-boot:run
curl -X POST "http://localhost:8080/coffees?name=Espresso&price=10"
```

Console H2 : http://localhost:8080/h2-console (URL JDBC affichée dans les logs au démarrage).

- `select * from coffee_entity;` contient l'espresso.
- `select * from stock_entity;` contient la ligne de stock créée par `inventory`.
- `select * from event_publication;` contient la publication, au statut `COMPLETED`.

## Tests

```bash
./mvnw test
```

- `ModularityTests` : `ApplicationModules.verify()` vérifie les frontières entre modules. Si `InventoryListener` utilise `CoffeeRepository`, le test échoue avec `Module 'inventory' depends on non-exposed type ...CoffeeRepository within module 'catalog'`.
- `InventoryModuleTests` : `@ApplicationModuleTest` démarre seulement `inventory`, publie un `CoffeeCreated` avec `Scenario` et vérifie qu'un stock est créé.

## Questions

**Pourquoi `catalog` ne dépend-il pas de `inventory` ?**
`catalog` publie seulement un événement `CoffeeCreated` qui fait partie de sa propre API. Il ne sait pas qui l'écoute. C'est `inventory` qui dépend de `catalog` (il référence l'événement), pas l'inverse. On peut donc ajouter, retirer ou modifier des modules qui réagissent sans toucher `catalog`, et on évite les dépendances cycliques.

**Que change `@EnableAsync` sur le comportement du listener ?**
Sans `@EnableAsync`, la partie `@Async` de `@ApplicationModuleListener` ne fait rien : le listener s'exécute dans le thread de la requête, juste après le commit, dans sa propre transaction (`REQUIRES_NEW`). Avec `@EnableAsync`, il s'exécute dans un autre thread : la requête HTTP répond sans attendre le listener, et le stock apparaît un peu plus tard (cohérence à terme). Une erreur dans le listener n'affecte jamais la transaction de `catalog`, qui est déjà commitée.

**À quoi sert l'Event Publication Registry si le listener échoue ?**
La publication est enregistrée dans `event_publication` dans la même transaction que la création du café, puis marquée `COMPLETED` quand le listener réussit. Si le listener échoue, l'entrée reste incomplète : l'événement n'est pas perdu. On peut le rejouer, automatiquement au redémarrage avec `spring.modulith.events.republish-outstanding-events-on-restart=true`, ou à la main via les API du registre.

**En quoi cette organisation prépare-t-elle l'extraction future d'un module en microservice ?**
Les modules ne communiquent que par une API explicite et par des événements, et `verify()` garantit qu'aucun module n'accède à l'`internal` d'un autre. Pour extraire `inventory`, il suffit de transporter `CoffeeCreated` par un broker (Kafka, RabbitMQ… via l'externalisation d'événements de Spring Modulith) au lieu de l'envoyer en mémoire. Le code métier des deux modules ne change pas.
