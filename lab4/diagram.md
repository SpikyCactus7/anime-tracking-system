# Activity-діаграма UC-2: Оновити статус перегляду

```mermaid
flowchart TD
    start((Початок))
    finish((Кінець))

    subgraph UserGuest["User / Guest"]
        chooseStatus["chooseStatus(animeId, status)"]
        showAuthPrompt["Показати promptSignInOrRegister()"]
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
        receiveWebUpdate["receive updateStatus(sessionId, animeId, status)"]
        sendValidate["send validateSession(sessionId)"]
        waitAuth["Очікувати відповідь AuthService"]
        receiveAuthorized["receive authorized(userId)"]
        receiveUnauthorized["receive unauthorized"]
        sendAuthTimeout["send authTimeout()"]
        sendRejected["send statusChangeRejected()"]
        forkValidation(("Fork"))
        validateStatus["validateStatus(status)"]
        sendFindAnime["send findAnimeById(animeId)"]
        joinValidation(("Join"))
        evaluateValidation{"Пріоритет результатів перевірок"}
        sendInvalid["send invalidStatus()"]
        sendAnimeMissing["send animeNotFound()"]
        sendFindStatus["send findStatus(userId, animeId)"]
        statusExists{"USER_ANIME_STATUS існує?"}
        sendUpdateStatus["send updateStatus(id, status, last_updated)"]
        sendInsertStatus["send insertStatus(userId, animeId, status, last_updated)"]
        sendUpdated["send statusUpdated(status)"]
    end

    subgraph AuthService["AuthService"]
        receiveValidate["receive validateSession(sessionId)"]
        checkSession["checkActiveSession(sessionId)"]
        sessionActive{"Сесію перевірено"}
        sendFindUser["send findUserById(userId)"]
        receiveUser["receive USER або not found"]
        sendUnauthorized["send unauthorized"]
        sendAuthorized["send authorized(userId)"]
    end

    subgraph Database["Database"]
        receiveFindUser["receive findUserById(userId)"]
        sendUser["send USER або not found"]
        receiveFindAnime["receive findAnimeById(animeId)"]
        sendAnime["send ANIME або not found"]
        receiveFindStatus["receive findStatus(userId, animeId)"]
        sendStatus["send USER_ANIME_STATUS або not found"]
        receiveDbUpdate["receive updateStatus(id, status, last_updated)"]
        sendUpdatedDb["send updatedStatus"]
        receiveInsert["receive insertStatus(userId, animeId, status, last_updated)"]
        sendCreatedDb["send createdStatus"]
    end

    start --> chooseStatus
    chooseStatus --> sendUpdate
    sendUpdate --> receiveWebUpdate
    receiveWebUpdate --> sendValidate
    sendValidate --> receiveValidate
    receiveValidate --> checkSession
    checkSession --> sessionActive

    sessionActive -->|"активна сесія"| sendFindUser
    sessionActive -->|"немає активної сесії"| sendUnauthorized
    sendFindUser --> receiveFindUser
    receiveFindUser --> sendUser
    sendUser --> receiveUser
    receiveUser -->|"USER знайдено"| sendAuthorized
    receiveUser -->|"USER не знайдено"| sendUnauthorized

    sendUnauthorized --> receiveUnauthorized
    sendAuthorized --> receiveAuthorized

    sendValidate --> waitAuth
    receiveUnauthorized --> sendRejected
    receiveAuthorized --> forkValidation

    waitAuth -->|"таймаут: відповіді немає"| sendAuthTimeout
    sendAuthTimeout --> receiveTimeout
    receiveTimeout --> showAuthTimeout
    showAuthTimeout --> finish

    sendRejected --> receiveRejected
    receiveRejected --> showAuthPrompt
    showAuthPrompt --> finish

    forkValidation --> validateStatus
    forkValidation --> sendFindAnime
    sendFindAnime --> receiveFindAnime
    receiveFindAnime --> sendAnime
    sendAnime --> joinValidation
    validateStatus --> joinValidation

    joinValidation --> evaluateValidation
    evaluateValidation -->|"1. status некоректний"| sendInvalid
    evaluateValidation -->|"2. ANIME не знайдено"| sendAnimeMissing
    evaluateValidation -->|"обидві перевірки пройдені"| sendFindStatus

    sendInvalid --> receiveInvalid
    receiveInvalid --> showInvalidStatus
    showInvalidStatus --> finish

    sendAnimeMissing --> receiveAnimeMissing
    receiveAnimeMissing --> showAnimeMissing
    showAnimeMissing --> finish

    sendFindStatus --> receiveFindStatus
    receiveFindStatus --> sendStatus
    sendStatus --> statusExists
    statusExists -->|"запис існує"| sendUpdateStatus
    statusExists -->|"запис відсутній"| sendInsertStatus

    sendUpdateStatus --> receiveDbUpdate
    receiveDbUpdate --> sendUpdatedDb
    sendUpdatedDb --> sendUpdated

    sendInsertStatus --> receiveInsert
    receiveInsert --> sendCreatedDb
    sendCreatedDb --> sendUpdated

    sendUpdated --> receiveUpdated
    receiveUpdated --> showResult
    showResult --> finish
```

## Узгоджені елементи

- Таймаут виходить безпосередньо з `StatusService/Очікувати відповідь AuthService` через `send authTimeout()` до `WebUI/receive authTimeout()`.
- Ромби після паралельних перевірок відсутні: обидва результати оцінюються лише один раз після `Join` із пріоритетом `invalidStatus()`.
- Усі міжкомпонентні повідомлення оформлено однаково: `send ...` у відправника та `receive ...` у отримувача.
- Назви повідомлень і сутностей узгоджені зі [spec.md](./spec.md), [lab2/model.md](../lab2/model.md) та [lab3/diagrams.md](../lab3/diagrams.md).
