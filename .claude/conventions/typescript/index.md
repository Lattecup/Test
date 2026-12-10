# TypeScript — правила написания кода

[← Назад](../index.md)

Правила для frontend-модулей (React 19 + TypeScript + Vite + Tailwind).
Правила сгруппированы по сути, не по файлам — файл применим везде, где
есть соответствующий слой или объект.

## Правила

- [api-client.md](api-client.md) — вызовы backend API, типизация ответов,
  обработка ошибок HTTP
- [components.md](components.md) — React-компоненты, структура фичи, стили
- [routing.md](routing.md) — маршруты, guards, ленивая загрузка
- [testing.md](testing.md) — Vitest, рендеринг компонентов, моки

Сквозные правила (комментарии, тесты, коммиты, обработка ошибок) — в
[shared/](../shared/index.md).
