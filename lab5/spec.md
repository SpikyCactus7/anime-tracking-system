# Специфікація архітектури (UML Component Diagram)

## Намір
Побудувати компонентну модель системи трекінгу аніме, яка інтегрує артефакти попередніх завдань (ER-модель із lab1, вимоги UC-2 із lab2, взаємодію із lab3 та бізнес-процес із lab4), визначивши компоненти, provided/required-інтерфейси, залежності та чітку межу системи.

## Обраний синтаксис
Mermaid (`flowchart TD`) із позначенням стереотипів `<<component>>`, `<<interface>>`, `<<database>>`, `<<external>>` та виділенням межі системи через `subgraph`.

## Модулі всередині межі системи
1. UI:
   - `WebUI` - клієнтський інтерфейс користувача/гостя (вибір статусу, відображення результатів та помилок).
2. API / Backend:
   - `Backend API` - єдина точка входу (REST API), що приймає запити від `WebUI` та делегує їх внутрішнім сервісам.
3. Сервіси:
   - `AuthService` - перевірка активних сесій (`validateSession`) та наявності користувача `USER`.
   - `StatusService` - обробка UC-2 (валідація статусу, перевірка `ANIME`, оновлення/створення `USER_ANIME_STATUS`).
4. Data Access:
   - `Data Access Layer` - шар доступу до даних (репозиторії для `USER`, `ANIME`, `USER_ANIME_STATUS`), який інкапсулює роботу з БД.
5. База даних:
   - `Database` - реляційна БД із таблицями `USER`, `ANIME`, `USER_ANIME_STATUS` (відповідно до `lab1/model.md`).

## Зовнішні інтеграції (поза межею системи)
- `External Anime API` - зовнішній сервіс метаданих аніме для синхронізації каталогу `ANIME`.
- `OAuth / Identity Provider` - зовнішній провайдер автентифікації користувачів для `AuthService`.

## Інтерфейси (provided / required) та ключові залежності
- `Backend API` надає (`provided`) інтерфейс `IStatusApi` (`updateStatus`) для `WebUI` (`required`).
- `AuthService` надає (`provided`) інтерфейс `IAuthService` (`validateSession`) для `StatusService` (`required`).
- `StatusService` надає (`provided`) інтерфейс `IStatusService` для `Backend API` (`required`).
- `Data Access Layer` надає (`provided`) інтерфейси доступу до даних (`IUserRepo`, `IAnimeRepo`, `IStatusRepo`) для `AuthService` та `StatusService` (`required`) і залежить від `Database`.
- `AuthService` використовує (`required`) інтерфейс `IOAuthProvider` від зовнішнього `OAuth / Identity Provider`.
- `StatusService` (або шар синхронізації) використовує (`required`) інтерфейс `IAnimeCatalogApi` від `External Anime API`.

## Критерії прийняття
- Одна валідна Mermaid-діаграма із чіткою межею системи та зовнішніми інтеграціями поза нею. Показати лише UC-2 з сутностями `USER`, `ANIME`, `USER_ANIME_STATUS`.
- Явно показані `provided` та `required` інтерфейси й напрямки залежностей між шарами (UI -> API -> Services -> Data Access -> DB).
- Кожен компонент і залежність трасуються до `lab1/model.md`, `lab2/model.md`, `lab3/diagrams.md` та `lab4/diagram.md`.
- Напрямки `provided`, `required` уніфіковані без дублюючих стрілок викликів поверх інтерфейсів (`provided` веде від компонента до інтерфейсу).
- Зовнішні системи та їхні інтерфейси розташовані безпосередньо поза `subgraph` межі системи без об'єднання в окремий підсистемний блок.