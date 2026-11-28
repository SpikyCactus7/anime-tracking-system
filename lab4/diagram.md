# Activity-діаграма UC-2: Оновити статус перегляду

```mermaid
flowchart TD
    start((Початок))
    finish((Кінець))

    subgraph UserGuest["User / Guest"]
        chooseStatus["chooseStatus(animeId, status)"]
        showAuthPrompt["promptSignInOrRegister()"]
        showAuthTimeout["Показати помилку: спробуйте пізніше"]
        showInvalidStatus["Показати invalidStatus()"]
        showAnimeMissing["Показати animeNotFound()"]
        showResult["Показати statusUpdated(status)"]
    end

    subgraph WebUI["WebUI"]
        sendUpdate["send updateStatus(sessionId, animeId, status)"]
        receiveRejected["receive statusChangeRejected()"]
        receiveTimeout["receive authTimeout()"]
        receiveInvalid["receive invalidStatus()"]
        receiveAnimeMissing["receive animeNotFound()"]
        receiveUpdated["receive statusUpdated(status)"]
    end

    subgraph StatusService["StatusService"]
        sendValidate["send validateSession(sessionId)"]
        waitAuth["Чекати відповідь AuthService"]
        authDecision{"Відповідь отримано вчасно?"}
        authorizedDecision{"Авторизація пройшла?"}
        forkValidation(("Fork"))
        validateStatus["validateStatus(status)"]
        joinValidation(("Join"))
        validationDecision{"Результати обох перевірок?"}
        statusDecision{"status є одним із: дивлюсь, в планах, переглянуто?"}
        rejectUnauthorized["statusChangeRejected()"]
        sendAuthTimeout["authTimeout()"]
        rejectInvalid["invalidStatus()"]
        findStatus["findStatus(userId, animeId)"]
        statusExists{"USER_ANIME_STATUS існує?"}
        updateStatus["updateStatus(id, status, last_updated)"]
        insertStatus["insertStatus(userId, animeId, status, last_updated)"]
        sendUpdated["send statusUpdated(status)"]
    end

    subgraph AuthService["AuthService"]
        receiveValidate["receive validateSession(sessionId)"]
        authCheck["checkActiveSession(sessionId)"]
        activeDecision{"Активна сесія?"}
        findUser["findUserById(userId)"]
        userExists{"USER існує?"}
        sendUnauthorized["send unauthorized"]
        sendAuthorized["send authorized(userId)"]
    end

    subgraph Database["Database"]
        receiveFindUser["receive findUserById(userId)"]
        receiveFindAnime["receive findAnimeById(animeId)"]
        animeExists{"ANIME існує?"}
        receiveFindStatus["receive findStatus(userId, animeId)"]
        receiveUpdate["receive updateStatus(id, status, last_updated)"]
        receiveInsert["receive insertStatus(userId, animeId, status, last_updated)"]
    end

    start --> chooseStatus
    chooseStatus --> sendUpdate
    sendUpdate --> sendValidate
    sendValidate --> receiveValidate
    receiveValidate --> authCheck
    authCheck --> activeDecision

    activeDecision -->|"Так"| findUser
    findUser --> receiveFindUser
    receiveFindUser --> userExists
    userExists -->|"Так"| sendAuthorized
    userExists -->|"Ні"| sendUnauthorized

    activeDecision -->|"Ні"| sendUnauthorized

    sendAuthorized --> waitAuth
    sendUnauthorized --> waitAuth
    waitAuth --> authDecision
    authDecision -->|"Відповідь: unauthorized"| authorizedDecision
    authDecision -->|"Відповідь: authorized(userId)"| authorizedDecision
    authDecision -->|"Немає відповіді: таймаут"| sendAuthTimeout

    authorizedDecision -->|"Ні: гість або відсутній USER"| rejectUnauthorized
    authorizedDecision -->|"Так"| forkValidation

    rejectUnauthorized --> receiveRejected
    receiveRejected --> showAuthPrompt
    showAuthPrompt --> finish

    sendAuthTimeout --> receiveTimeout
    receiveTimeout --> showAuthTimeout
    showAuthTimeout --> finish

    forkValidation --> validateStatus
    forkValidation -->|"Паралельна перевірка"| receiveFindAnime
    validateStatus --> statusDecision

    receiveFindAnime --> animeExists
    statusDecision -->|"Некоректний"| joinValidation
    statusDecision -->|"Коректний"| joinValidation
    animeExists -->|"Не знайдено"| joinValidation
    animeExists -->|"Знайдено"| joinValidation

    joinValidation --> validationDecision
    validationDecision -->|"status некоректний"| rejectInvalid
    validationDecision -->|"ANIME не знайдено"| receiveAnimeMissing
    validationDecision -->|"Обидві перевірки успішні"| findStatus

    rejectInvalid --> receiveInvalid
    receiveInvalid --> showInvalidStatus
    showInvalidStatus --> finish

    receiveAnimeMissing --> showAnimeMissing
    showAnimeMissing --> finish
    findStatus --> receiveFindStatus
    receiveFindStatus --> statusExists
    statusExists -->|"Так"| updateStatus
    statusExists -->|"Ні"| insertStatus

    updateStatus --> receiveUpdate
    receiveUpdate --> sendUpdated
    insertStatus --> receiveInsert
    receiveInsert --> sendUpdated
    sendUpdated --> receiveUpdated
    receiveUpdated --> showResult
    showResult --> finish
```

## Узгоджені неточності спеку

- Для таймауту перевірки сесії додано окреме повідомлення `authTimeout()`: `WebUI` показує помилку та пропонує повторити спробу пізніше.
- Для відмови в авторизації гостя або для відсутнього запису `USER` діаграма завершується після `unauthorized`: `StatusService` надсилає `statusChangeRejected()`, а `WebUI` показує `promptSignInOrRegister()`.
- Паралельні перевірки статусу та наявності `ANIME` завершується через вузол `Join`; подальша зміна запису виконується лише після успіху обох перевірок.
- Усі повідомлення та сутності узгоджені з [spec.md](./spec.md), [lab2/model.md](../lab2/model.md), [lab3/diagrams.md](../lab3/diagrams.md) та ER-моделлю.
