# Practice 8 — Docker multi-stage build + Docker Compose (Spring Boot + PostgreSQL)

Простой REST-сервис (CRUD задач `/api/tasks`) на Spring Boot 3.4 / Java 21,
который собирается multi-stage Dockerfile'ом и запускается через Docker Compose вместе с PostgreSQL.

## Структура

```
practice8/
├── Dockerfile            # multi-stage: maven build -> JRE alpine runtime
├── docker-compose.yml    # app + postgres (healthcheck, volume)
├── .dockerignore
├── .env.example          # переменные для БД (скопируй в .env при желании)
├── pom.xml
└── src/main/...          # Spring Boot приложение
```

## Dockerfile (multi-stage)

1. **build** — `maven:3.9-eclipse-temurin-21`: сначала копируется `pom.xml` и скачиваются
   зависимости (отдельный кешируемый слой), потом `src` и `mvn package`. Jar распаковывается
   на слои через `-Djarmode=tools`.
2. **runtime** — `eclipse-temurin:21-jre-alpine`: только JRE, без Maven и исходников,
   запуск от непривилегированного пользователя `spring`, есть `HEALTHCHECK` через actuator.

В итоговый образ не попадают Maven, исходники и кеш `.m2` — только JRE и приложение.

## Запуск

```bash
docker compose up -d --build
docker compose ps          # оба сервиса должны быть healthy
docker compose logs -f app
```

`app` стартует только после того, как `db` прошёл healthcheck (`depends_on: condition: service_healthy`).
Данные БД хранятся в volume `pgdata`.

## Проверка

```bash
curl http://localhost:8080/actuator/health
curl -X POST http://localhost:8080/api/tasks -H "Content-Type: application/json" -d "{\"title\":\"Learn Docker\"}"
curl http://localhost:8080/api/tasks
```

PowerShell:

```powershell
Invoke-RestMethod -Method Post http://localhost:8080/api/tasks -ContentType "application/json" -Body '{"title":"Learn Docker"}'
Invoke-RestMethod http://localhost:8080/api/tasks
```

## Остановка

```bash
docker compose down        # остановить
docker compose down -v     # остановить и удалить данные БД
```

## Endpoints

| Метод  | URL               | Описание         |
|--------|-------------------|------------------|
| GET    | /api/tasks        | список задач     |
| GET    | /api/tasks/{id}   | задача по id     |
| POST   | /api/tasks        | создать          |
| PUT    | /api/tasks/{id}   | обновить         |
| DELETE | /api/tasks/{id}   | удалить          |
| GET    | /actuator/health  | healthcheck      |
