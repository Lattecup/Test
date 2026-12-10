# Обработка ошибок

[← Назад](index.md)

## Иерархия исключений

- Доменные исключения живут в пакете `exception/` своего модуля и наследуются от
  `RuntimeException` — не от `IOException`/`SQLException`: модуль не должен зависеть от
  низкоуровневых API ради одного случая
- Исключение несёт **данные для клиента** в полях (идентификаторы, код), а не только в
  сообщении: `RepoProjectMismatchException` хранит `repoId`/`projectId`, чтобы хендлер
  положил их в тело ответа
- Сообщение исключения — **на английском**, тексты, которые видит пользователь, — на русском.
  Не смешивать в одном поле: `detail` в ответе идёт пользователю, `message` в логах — нет

## Маппинг в HTTP-коды

- Маппинг живёт в `@RestControllerAdvice` модуля: `GlobalExceptionHandler` в backend-core,
  `FsExceptionHandler` в fs-manager, `ProvisioningExceptionHandler` в
  internal-user-provisioning. Свои advice-классы — в пакете `exception/` рядом с доменными
  исключениями
- Тело ответа — **`ProblemDetail`** (RFC 7807), не самодельный JSON:
  `ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage())`
- Дополнительные поля ответа — через `pd.setProperty("code", ...)`, а не через отдельные
  поля верхнего уровня: клиент читает `detail`/`code` стандартным способом
- Коды по умолчанию:

  | Исключение | Код |
  |---|---|
  | `EntityNotFoundException` | 404 |
  | `MethodArgumentNotValidException`, `IllegalArgumentException`, `HttpMessageNotReadableException` | 400 |
  | `AccessDeniedException` | 403 |
  | `DataIntegrityViolationException` | 409 |
  | `UnboundTaskRepositoryException`, `GitOperationException` | 422 |
  | `AuthIntegrationUnavailableException` | 503 |
  | всё остальное | 500 |

- `ResponseStatusException` не подменяется: его код — это уже решение автора, хендлер
  обязан отдать `ex.getStatusCode()`, иначе код молча превращается в 500

## Непредвиденные исключения

- Catch-all `@ExceptionHandler(Exception.class)` логирует **со стектрейсом** на ERROR и
  отдаёт 500. Stacktrace не должен попадать в тело ответа — в `detail` только сообщение
- Если ответ уже закоммичен (SSE-поток упал посреди отдачи) — тело не пишется вовсе:
  вернуть `null` из хендлера, клиент увидит просто обрыв потока
- Штатные «клиент отвалился» разрывы (`AsyncRequestNotUsableException`,
  `AsyncRequestTimeoutException`) — не ошибки приложения: логируются на INFO/DEBUG без
  стектрейса, тело не пишется
