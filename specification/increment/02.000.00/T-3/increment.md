# Инкремент T-3 — Тёмная тема оформления

## Статус

Выполнено

## Контекст

Оформление собрано в одном месте — `frontend/src/ui/theme.ts`: палитра, шкала теней и радиусов
выставляются в CSS-переменные на `:root` (см. `applyTheme`), `styles.css` читает только `var(--...)`,
графики отчёта берут цвета из того же модуля. Палитра при этом одна, светлая: тёмной темы у
приложения нет — это было явно вне рамок инкремента T-2 (см.
`specification/absolut/01-personal-finance/design.md`, раздел «Тёмная тема»).

Что мешало добавить её «поверх» готовой основы:

- `applyTheme(root)` выставлял один набор токенов и не знал, какая тема выбрана: при переключении
  токены пришлось бы перевыставлять целиком, иначе остались бы «хвосты» от предыдущей темы;
- цвета графиков приходили из констант `palette` и `chartPalette` и не зависели от темы — на тёмном
  фоне сектора диаграммы остались бы светлыми;
- два цвета были зашиты в `styles.css` мимо палитры: белый текст на залитой кнопке
  (`button.primary`) и затемнение под модальным окном (`.modal-backdrop`);
- выбранная тема нигде не хранилась: в `finance.settings` были только код валюты и версия формата
  (см. `specification/absolut/01-personal-finance/storage.md`, раздел «Формат данных»);
- нативные элементы управления (выпадающие списки, полосы прокрутки) не знали о теме и выбивались
  из оформления.

Бизнес-логика, состав экранов, набор полей форм, логика отчёта и формат выгрузки CSV/Excel при
этом не меняются — меняется только слой оформления.

## Решения по ходу реализации

- **Тема — поле настроек, а не отдельное хранилище**: в `Settings` добавлено поле `theme`
  (`light` | `dark`). Выбор темы — такая же настройка, как валюта: она сохраняется тем же
  репозиторием и переживает перезагрузку страницы.
- **Тема в настройках читается с дефолтом**: `getSettings()` собирает настройки из сохранённых
  значений и значений по умолчанию, а тему берёт как `dark` только при точном значении `dark` —
  иначе светлая. Старые настройки без поля темы (версия формата 1) читаются без ошибки.
- **Токены темы выставляются целиком, а не дописываются**: `applyTheme(root, theme)` перезаписывает
  весь набор CSS-переменных, поэтому переключение не оставляет «хвостов» от предыдущей темы.
- **Цвета графиков — из палитры темы, а не из CSS-переменных**: `var(--...)` в атрибутах SVG
  (`fill="var(--income)"`) поддерживается не во всех браузерах, поэтому `recharts` получает цвета
  напрямую из `palettes[theme]`. Итог: у графиков один источник цветов с остальным интерфейсом.
- **Тема применяется до первого рендера**: `main.tsx` читает сохранённую тему напрямую из
  localStorage и выставляет токены до монтирования React — иначе тёмный интерфейс мигал бы светлым.
  Дальше тему применяет `AppProvider` при смене настроек.
- **Переключатель — в двух местах**: кнопка в боковом меню (видна с любого экрана) и список «Тема» в
  настройках. Кнопка в меню показывает, какая тема включена, и переключает её; список в настройках
  выбирает тему явно.
- **Зашитые цвета переведены на токены**: цвет текста на залитой кнопке — `var(--on-accent)`,
  затемнение под модальным окном — `var(--overlay)`; оба токена свои в каждой теме.
- **Нативные элементы следуют за темой**: `color-scheme` выставляется на корневой элемент, поэтому
  выпадающие списки, полосы прокрутки и поля ввода выглядят частью интерфейса.
- **Серверная часть не трогается**: правки целиком в `frontend/`.

## Цель

1. В приложении две темы — светлая и тёмная; переключение видно с любого экрана: кнопка в боковом
   меню и список «Тема» в настройках.
2. При переключении перекрашивается всё: фоны, поверхности, границы, текст, смысловые цвета
   (доход, расход, перевод, ошибка), плашки, таблицы, подложки денежных ячеек, графики отчёта и
   точки легенды; ни один элемент не остаётся в «светлом» виде.
3. Выбор темы сохраняется в настройках и восстанавливается при следующем открытии приложения;
   тёмный интерфейс не мигает светлым при загрузке.
4. Смысл операций не читается только цветом: знаки `+` / `−` / `→` и подписи плашек сохраняются.
5. Правила учёта, состав экранов, состав отчёта и формат выгрузки CSV/Excel — как были.

## Изменения в коде

### Frontend — оформление

`frontend/src/ui/theme.ts` — две палитры (`light`, `dark`) вместо одной:

```ts
export interface Palette {
  bg: string; surface: string; surfaceMuted: string;
  border: string; borderStrong: string;
  text: string; muted: string;
  accent: string; accentDark: string; accentSoft: string;
  income: string; incomeSoft: string;
  expense: string; expenseSoft: string;
  transfer: string; transferSoft: string;
  danger: string; dangerSoft: string; dangerBorder: string;
  onAccent: string;   // цвет текста на залитой акцентом поверхности
  overlay: string;    // затемнение под модальным окном
  chart: readonly string[]; // цвета секторов диаграммы
  shadow: { sm: string; md: string; lg: string };
}

export const palettes: Record<ThemeName, Palette> = { light: lightPalette, dark: darkPalette };

export function applyTheme(root: HTMLElement, theme: ThemeName): void { /* перезаписывает токены */ }
export function chartColor(theme: ThemeName, index: number): string { /* цвет сектора и точки легенды */ }
```

`frontend/src/domain/types.ts` — тип темы и поле в настройках:

```ts
export type ThemeName = 'light' | 'dark';

export interface Settings {
  currency: string;
  theme: ThemeName;
  version: number;
}
```

`frontend/src/ui/ThemeToggle.tsx` (новый) — кнопка переключения темы в боковом меню:
вызывает `toggleTheme`, `aria-pressed` показывает включённую тему.

`frontend/src/App.tsx` — кнопка переключения в шапке бокового меню.

`frontend/src/features/settings/SettingsPage.tsx` — список «Тема» (светлая / тёмная) в настройках,
выбор применяется сразу и сохраняется.

`frontend/src/state/AppProvider.tsx`, `frontend/src/state/appContext.ts` — действия `setTheme` и
`toggleTheme` в API контекста; тема применяется к корневому элементу в `useEffect` при смене
настроек.

`frontend/src/data/localStorageRepository.ts` — чтение темы из настроек с дефолтом; версия формата
настроек поднята до 2 (в версии 1 поля темы не было).

`frontend/src/main.tsx` — применение сохранённой темы до рендера:

```ts
applyTheme(document.documentElement, readStoredTheme());
```

`frontend/src/features/report/ReportPage.tsx` — цвета графиков берутся из палитры текущей темы
(`palettes[settings.theme]`, `chartColor(settings.theme, index)`) вместо константных цветов.

`frontend/src/styles.css` — `button.primary` использует `var(--on-accent)`, `.modal-backdrop` —
`var(--overlay)`; добавлены стили `.sidebar__head` и `.theme-toggle`, плавный переход фона и цвета
при смене темы.

### Тесты

- `frontend/src/__tests__/theme.test.ts` — палитры светлой и тёмной темы различаются; `applyTheme`
  выставляет токены выбранной темы и помечает корневой элемент;
- `frontend/src/__tests__/app.test.tsx` — переключение темы применяется к корневому элементу и
  сохраняется в настройках;
- `frontend/src/data/__tests__/localStorageRepository.test.ts` — тема сохраняется; настройки без
  поля `theme` читаются как светлые.

## Совместимость

- Настройки, сохранённые до появления темы (версия формата 1), читаются без ошибки: тема
  досчитывается как светлая, код валюты не теряется. При следующем сохранении настроек версия
  формата становится 2.
- Данные пользователя (счета, категории, операции) не затрагиваются: ключи и формат записей не
  меняются.
- Старые сборки приложения читают настройки с полем `theme` без проблем — лишнее поле в JSON
  игнорируется.

## Затронутые файлы

- `frontend/src/domain/types.ts`
- `frontend/src/ui/theme.ts`
- `frontend/src/ui/ThemeToggle.tsx`
- `frontend/src/App.tsx`
- `frontend/src/features/settings/SettingsPage.tsx`
- `frontend/src/features/report/ReportPage.tsx`
- `frontend/src/state/AppProvider.tsx`
- `frontend/src/state/appContext.ts`
- `frontend/src/data/localStorageRepository.ts`
- `frontend/src/main.tsx`
- `frontend/src/styles.css`
- `frontend/src/__tests__/theme.test.ts`
- `frontend/src/__tests__/app.test.tsx`
- `frontend/src/data/__tests__/localStorageRepository.test.ts`
- `specification/absolut/01-personal-finance/design.md`
- `specification/absolut/01-personal-finance/storage.md`
