# DEFENSE — Завдання 5: Компонентна архітектура (UML Component Diagram)

**1. Що я просив у AI:** 
Проаналізувати spec.md на прогалини, поставити уточнювальні питання, а потім згенерувати Mermaid Component-діаграму. Промпти: `ai/`.

**2. Топ-3 розбіжності, які я знайшов і виправив** (spec ↔ вихід AI):

| # | Що було не так (проти якого пункту spec) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
| - | ---------------------------------------- | -------------------------------------- | ------------------- |
| 1 | Стереотипи `<<component>>`, `<<interface>>` неправильно сприймалися парсером Mermaid і вирізались до `<>` | `ai/prompt-2.md` · уточнив використання лапок `«»` у spec.md | `5b1899e` |
| 2 | Між `IStatusApi` і `Backend API` дублювалася зайва суцільна стрілка `updateStatus()` поверх інтерфейсу, а напрямок `provided` був інвертований від інтерфейсу до компонента | `ai/prompt-2.md` · уточнив напрямок `provides` від компонента до інтерфейсу без дублювання в spec.md | `5b1899e` |
| 3 | Зовнішні інтеграції (`OAuth / Identity Provider`, `External Anime API`) та їхні інтерфейси були об'єднані в окремий `subgraph ExternalBoundary`, що розмивало межу системи | `ai/prompt-2.md` · додав вимогу розміщувати зовнішні системи поза `SystemBoundary` у spec.md | `5b1899e` |

**3. Ключове рішення:** 
Обрав компонентну архітектуру з виділенням шару `Data Access Layer` та розділенням доменних сервісів `AuthService` і `StatusService` через явні `provided/required`-інтерфейси (`adr/0001-component-architecture.md`). Межа системи `SystemBoundary` охоплює `WebUI`, `Backend API`, сервіси, `DAL` і `Database`, залишаючи зовнішніх провайдерів поза нею.

**4. Перевірка:**
- Компонент `Database` і репозиторії `IUserRepo`, `IAnimeRepo`, `IStatusRepo` у `Data Access Layer` точно відповідають таблицям `USER`, `ANIME` та `USER_ANIME_STATUS`.
- `AuthService` покриває вимоги автентифікації та перевірки користувача (`FR-4`, `FR-8`), а `StatusService` реалізує сценарій оновлення статусу перегляду `UC-2` (`FR-3`, `FR-4`, `FR-8`).
- Усі компоненти й операції (`WebUI`, `Backend API`, `AuthService.validateSession`, `StatusService.updateStatus`, звернення до `Database`) узгоджені між Sequence, Activity та Component-діаграмами.
- Діаграма рендериться без помилок.