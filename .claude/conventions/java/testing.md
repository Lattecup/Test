# Тесты (backend)

[← Назад](index.md)

Правила написания интеграционных тестов backend-модулей (Java 21, Spring Boot 4.1.0).
Общие правила — что покрывать и где проходит граница моков — в
[shared/testing.md](../shared/testing.md).

## Контекст и БД

1. Тесты поднимают **полный Spring Boot контекст**: `@SpringBootTest` с
   `webEnvironment = WebEnvironment.MOCK` (или `RANDOM_PORT`, если нужен реальный порт)
2. `@AutoConfigureMockMvc` в Spring Boot 4.x **нет** — аннотация удалена. `MockMvc`
   собирается руками из `WebApplicationContext`:
   ```java
   protected MockMvc mockMvc;
   // в @BeforeEach:
   mockMvc = MockMvcBuilders.webAppContextSetup(webApplicationContext)
           .apply(SecurityMockMvcConfigurers.springSecurity())
           .build();
   ```
3. В качестве БД — **embedded PostgreSQL** (`io.zonky.test:embedded-postgres`).
   Все модули реактора работают против **одного** сервера Postgres на весь Maven-реактор —
   модуль `java/test-infra/test-postgres` (`TestPostgres`): сервер живёт отдельным процессом,
   каждый модуль берёт свою базу на нём (`CREATE DATABASE`). Подключение — через
   `@DynamicPropertySource`, URL/логин/пароль подставляются динамически, а не из
   `application.yml`
4. Конфигурация тестового профиля — `src/test/resources/application-test.yml` (если модулю
   нужны профильные настройки). Значения, которые меняются от теста к тесту (JWT-секрет,
   ключ шифрования, URL БД), — через `@DynamicPropertySource`, а не через файл

## Вызов эндпоинтов

- Для HTTP-эндпоинтов — **MockMvc** (поле `mockMvc` в базовом классе, собирается вручную,
  см. п. 2 выше). `RestTemplate`/`WebTestClient` для контроллерных тестов не используются
- Ожидаемый ответ проверяется `jsonPath`-assertions:
  ```java
  mockMvc.perform(post("/api/tasks").content(body))
      .andExpect(status().isOk())
      .andExpect(jsonPath("$.key").value("AO-1"));
  ```

## Тела запросов — в файлах

- Тестовые JSON-тела запросов — в `src/test/resources/fixtures/<сюжет>/`. Имя файла
  отражает сценарий: `answer-request.json`, `set-watched-invalid-request.json`.
  Читаются через `ClassPathResource` (в backend-core — хелпер `readFixture(...)` базового
  класса)
- Файл ожидаемого ответа как отдельный артефакт не заводится: проверяются конкретные поля
  через `jsonPath`

## Покрытие

- Область покрытия (что обязательно, а что — нет) — в
  [shared/testing.md](../shared/testing.md). Здесь только backend-специфика: покрываются
  **только** контроллеры/эндпоинты, реально затронутые инкрементом
- Перед коммитом — **точечный** прогон затронутых тестов:
  ```bash
  ```bash
  mvn -pl <изменённый-модуль> test -Dtest='<КлассТеста>#<метод>'
  ```
  Несколько классов — через запятую: `-Dtest='<КлассA>,<КлассB>'`
