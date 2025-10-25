# Система бронирования отелей

Данный проект представляет собой многоузловой пример распределённого приложения на базе Spring Boot/Cloud. Предназначен для демонстрации практической реализации микросервисной архитектуры.

## Общая структура решения

В состав системы входят:

- **API Gateway** — маршрутизация и проксирование запросов между сервисами, реализация обработки JWT-токенов (Spring Cloud Gateway)
- **Booking Service** — сервис для управления бронированиями, обеспечение согласованности, аутентификация пользователей через JWT
- **Hotel Management Service** — сервис для CRUD операций по отелям и номерам, подсчёты агрегированных метрик
- **Eureka Server** — централизованный реестр для динамического обнаружения сервисов

Для хранения данных используется встроенная H2 база. Между сервисами взаимодействие построено на последовательности локальных транзакций — глобальные распределённые транзакции не применяются.

## Основной функционал

- Регистрация и авторизация пользователей (JWT) через сервис бронирований
- Бронирование с подтверждением в два этапа: создание, подтверждение/отмена с компенсацией
- Идемпотентность всех операций по уникальному `requestId`
- Автоматическая обработка повторных вызовов с backoff и таймаутами при межсервисной коммуникации
- Подсказки по выбору номеров (соритровка по популярности `timesBooked` и по `id`)
- Администрирование пользователей и управление объектами размещения (операции CRUD доступны администраторам)
- Агрегация статистики по популярности комнат
- Сквозная корреляция запросов через заголовок `X-Correlation-Id` для трассировки


## Архитектурная схема и порты

| Сервис | Название | Порт |
| :-- | :-- | :-- |
| Eureka Server | eureka-server | 8761 |
| API Gateway | api-gateway | 8080 |
| Hotel Service | hotel-service | случайный (0), Eureka |
| Booking Service | booking-service | случайный (0), Eureka |

API Gateway передаёт запросы сервисам по их именам (`serviceId`) через Eureka Discovery и хранит JWT в заголовке авторизации.

## Минимальные требования

- **Java 17+**
- **Maven 3.9+**


## Инструкции по сборке и запуску

### Шаги для старта:

1. Запустите Eureka Server:

```bash
mvn -pl eureka-server spring-boot:run
```

2. Запустите API Gateway:

```bash
mvn -pl api-gateway spring-boot:run
```

3. Запустите оба микросервиса (Hotel и Booking) в отдельных окнах:

```bash
mvn -pl hotel-service spring-boot:run
mvn -pl booking-service spring-boot:run
```


После запуска все сервисы появятся в Eureka (`http://localhost:8761`). Рекомендуется запускать каждый модуль в отдельном окне терминала.

## Настройка JWT

В демонстрационной сборке используется симметричный ключ HMAC, который прописывается в функции `security.jwt.secret` (стандартное значение — `dev-secret-please-change`) в файлах:

- `api-gateway/src/main/resources/application.yml`
- `hotel-service/src/main/resources/application.yml`
- `booking-service/src/main/resources/application.yml`

Для production-окружения — заменить секрет и/или внедрить внешний Identity Provider, например Keycloak/OAuth2.

## Быстрое взаимодействие с системой через API Gateway (порт 8080)

1. Регистрация пользователя:

```bash
curl -X POST http://localhost:8080/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"user1","password":"pass"}'
```

2. Получение JWT токена:

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"user1","password":"pass"}' | jq -r .access_token)
```

3. Создание новой гостиницы и номера (для администратора):

```bash
curl -X POST http://localhost:8080/hotels \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"Hotel A","city":"Moscow","address":"Red Square, 1"}'

curl -X POST http://localhost:8080/rooms \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"number":"101","capacity":2,"available":true}'
```

4. Получение подсказок по номерам:

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/bookings/suggestions
```

5. Оформление бронирования (требуется уникальный `requestId`):

```bash
curl -X POST http://localhost:8080/bookings \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"roomId":1, "startDate":"2025-10-20", "endDate":"2025-10-22", "requestId":"req-123"}'
```

6. Получение истории своих бронирований:

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/bookings
```


## Основные REST эндпойнты (через Gateway)

- Аутентификация: `/auth/register`, `/auth/login`
- Бронирования: `/bookings`, `/bookings/all`, `/bookings/suggestions`
- Пользователи (админ): `/admin/users/{id}`, `/admin/users` (GET, PUT, DELETE)
- Отели: `/hotels`, `/hotels/{id}`
- Номера: `/rooms`, `/rooms/{id}/hold`, `/rooms/{id}/confirm`, `/rooms/{id}/release`
- Статистика: `/stats/rooms/popular`

_(DTO схемы упрощены для наглядности.)_

## Ключевые решения (ADR)

- **Локальные транзакции** — каждая бизнес-операция выполняется строго в рамках одного сервиса с использованием аннотации `@Transactional`
- **Двухфазная логика бронирования** — сначала создаётся PENDING, далее выполняется HOLD/CONFIRM в Hotel, подтверждение или компенсация в случае ошибки (RELEASE, CANCELLED)
- **Идемпотентность операций** — по уникальному `requestId`, повторные запросы не влияют на состояние
- **Надёжность межсервисного взаимодействия** — используется backoff, таймауты, повторные попытки; X-Correlation-Id помогает строить трассировку для аудита
- **Конфигурируемая безопасность** — JWT хранится в application.yml, поддерживается интеграция с внешним IdP (Keycloak, OAuth2)
- **Развитие** — схема допускает расширение безопасности (Resilience4j), внедрение централизованного логирования, интеграцию с внешними Identity Providers


## Дополнительно

- **Консоль H2**: для Hotel Service доступна по адресу `/h2-console`, параметры подключения — в `application.yml`
- **Swagger / OpenAPI**:
    - Booking Service: `http://localhost:<booking-port>/swagger-ui.html`
    - Hotel Service: `http://localhost:<hotel-port>/swagger-ui.html`
    - Gateway: `http://localhost:8080/swagger-ui.html` (можно переключать спецификации)
- **Тесты**: запуск всех тестовых сценариев

```bash
mvn -q -DskipTests=false test
```


**Ограничения**: В учебной версии упрощены модели и проверки; для production стоит реализовать блокировки и версионирование на уровне базы, использовать внешние провайдеры авторизации, развивать отказоустойчивость через Circuit Breaker и централизованное логирование.


