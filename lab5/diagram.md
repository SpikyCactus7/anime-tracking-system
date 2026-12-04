# Component-діаграма системи трекінгу аніме

```mermaid
flowchart TD
    User["Користувач / гість"]

    subgraph SystemBoundary["Межа системи"]
        WebUI["«component» WebUI<br/>Клієнтський інтерфейс"]

        Backend["«component» Backend API<br/>Єдина точка входу REST API"]

        IStatusApi(["«interface» IStatusApi<br/>updateStatus(...)"])
        IStatusService(["«interface» IStatusService<br/>управління USER_ANIME_STATUS"])
        IAuthService(["«interface» IAuthService<br/>validateSession(...)"])
        IUserRepo(["«interface» IUserRepo"])
        IAnimeRepo(["«interface» IAnimeRepo"])
        IStatusRepo(["«interface» IStatusRepo"])

        Auth["«component» AuthService<br/>Перевірка сесії та USER<br/>Trace: lab2 FR-4, FR-8; lab3"]
        Status["«component» StatusService<br/>UC-2: валідність та оновлення статусу<br/>Trace: lab2 FR-3/4/8; lab3; lab4"]
        DAL["«component» Data Access Layer<br/>Репозиторії USER, ANIME,<br/>USER_ANIME_STATUS"]
        Database["«database» Database<br/>USER | ANIME | USER_ANIME_STATUS<br/>Trace: lab1/model.md"]
    end

    OAuth["«external» OAuth / Identity Provider"]
    AnimeAPI["«external» External Anime API"]
    IOAuth(["«interface» IOAuthProvider"])
    IAnimeCatalog(["«interface» IAnimeCatalogApi"])

    User -->|"обирає статус"| WebUI
    WebUI -. "requires" .-> IStatusApi
    Backend -. "provides" .-> IStatusApi
    Backend -. "requires" .-> IStatusService
    Status -. "provides" .-> IStatusService

    Status -. "requires" .-> IAuthService
    Auth -. "provides" .-> IAuthService

    Auth -. "requires" .-> IUserRepo
    Status -. "requires" .-> IAnimeRepo
    Status -. "requires" .-> IStatusRepo

    DAL -. "provides" .-> IUserRepo
    DAL -. "provides" .-> IAnimeRepo
    DAL -. "provides" .-> IStatusRepo

    DAL -->|"SQL / repository calls"| Database

    Auth -. "requires" .-> IOAuth
    OAuth -. "provides" .-> IOAuth

    Status -. "requires" .-> IAnimeCatalog
    AnimeAPI -. "provides" .-> IAnimeCatalog
```
