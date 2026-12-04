# Component-діаграма системи трекінгу аніме

```mermaid
flowchart TD
    User["Користувач / гість"]

    subgraph SystemBoundary["Межа системи"]
        WebUI["<<component>> WebUI<br/>Клієнтський інтерфейс"]

        Backend["<<component>> Backend API<br/>Єдина точка входу REST API"]

        IStatusApi(["<<interface>> IStatusApi<br/>updateStatus(...)"])
        IStatusService(["<<interface>> IStatusService<br/>управління USER_ANIME_STATUS"])
        IAuthService(["<<interface>> IAuthService<br/>validateSession(...)"])
        IUserRepo(["<<interface>> IUserRepo"])
        IAnimeRepo(["<<interface>> IAnimeRepo"])
        IStatusRepo(["<<interface>> IStatusRepo"])

        Auth["<<component>> AuthService<br/>Перевірка сесії та USER<br/>Trace: lab2 FR-4, FR-8; lab3"]
        Status["<<component>> StatusService<br/>UC-2: валідність та оновлення статусу<br/>Trace: lab2 FR-3/4/8; lab3; lab4"]
        DAL["<<component>> Data Access Layer<br/>Репозиторії USER, ANIME,<br/>USER_ANIME_STATUS"]
        Database["<<database>> Database<br/>USER | ANIME | USER_ANIME_STATUS<br/>Trace: lab1/model.md"]
    end

    subgraph ExternalBoundary["Зовнішні інтеграції"]
        OAuth["<<external>> OAuth / Identity Provider"]
        AnimeAPI["<<external>> External Anime API"]
        IOAuth(["<<interface>> IOAuthProvider"])
        IAnimeCatalog(["<<interface>> IAnimeCatalogApi"])
    end

    User -->|"обирає статус"| WebUI
    WebUI -. "requires" .-> IStatusApi
    IStatusApi -. "provided by" .-> Backend

    IStatusApi -->|"updateStatus()"| Backend
    Backend -. "requires" .-> IStatusService
    IStatusService -. "provided by" .-> Status

    Status -. "requires" .-> IAuthService
    IAuthService -. "provided by" .-> Auth

    Auth -. "requires" .-> IUserRepo
    Status -. "requires" .-> IAnimeRepo
    Status -. "requires" .-> IStatusRepo

    IUserRepo -. "provided by" .-> DAL
    IAnimeRepo -. "provided by" .-> DAL
    IStatusRepo -. "provided by" .-> DAL

    DAL -->|"SQL / repository calls"| Database

    Auth -. "requires" .-> IOAuth
    IOAuth -. "provided by" .-> OAuth

    Status -. "requires" .-> IAnimeCatalog
    IAnimeCatalog -. "provided by" .-> AnimeAPI
```
