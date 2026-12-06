# zoo — Spring Framework: бины, внедрение зависимостей, @Primary и @Lazy

Учебное задание по **Spring Core** (без Spring Boot): зоопарк, где сервисы кормят животных и убирают вольеры.

## Что показывает проект

- **Java-конфигурация:** `ProjectConfig` с `@Configuration`, `@ComponentScan`, `@Bean`.
- **Несколько бинов одного типа:** утренний и вечерний `CleaningService` и `FeedingService`.
- **`@Primary`** — какой бин берётся по умолчанию.
- **`@Lazy`** — бин создаётся только при первом обращении (видно по выводу «Eager…» / «Lazy…»).
- **Интерфейсы и реализации:**
  - `Feed` → `FeedMammals`, `FeedFish`;
  - `Clean` → `CleanCage`, `CleanAquarium`.
- **Модели:** `Animals` (имя, возраст), `Premises` (вольер: название, тип животных, количество).

## Структура

```
org.example/
├── Main.java            # создаёт контекст, получает бины, кормит и убирает
├── ProjectConfig.java   # конфигурация бинов
├── model/               # Animals, Premises
├── proxy/               # Feed, Clean и их реализации
├── repository/          # ZooRepository
└── service/             # ZooService, FeedingService, CleaningService
```

## Технологии

Java · Spring Context · Maven

## Запуск

Открыть в IntelliJ IDEA и запустить `Main.java`. Результат выводится в консоль.
