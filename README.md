# AeroTracker Web — «Самолёты над страной»: веб-сервис мониторинга воздушного трафика

Проект семестра (SkyPro, «Python-разработчик», 2 курс), декабрь 2026 — март 2027.
Развитие курсовой работы [«Самолёты над страной»](https://github.com/vladkalasnikov8005-create/aeroplanes_tracker)
в веб-сервис: REST API на FastAPI, хранение данных в PostgreSQL, веб-страница с поиском и фильтрами.

**Статус:** Этап 1 — проектирование (схема БД, спецификация API, структура приложения).

## Задача

Сервис получает данные о самолётах из OpenSky Network (границы страны определяются
через Nominatim / OpenStreetMap), сохраняет историю наблюдений в базу данных и отдаёт
по API выборки: топ-N самолётов по высоте, самолёты по стране регистрации, самолёты
по диапазону высот. Курсовая решает ту же задачу «в консоли и на файле JSON» —
проект превращает её в работающее приложение с API и базой данных.

## Схема БД (PostgreSQL, проектирование)

```
countries
  id            SERIAL PRIMARY KEY
  name          VARCHAR(100) UNIQUE NOT NULL   -- например, Spain
  bbox_south    DOUBLE PRECISION NOT NULL      -- границы из Nominatim
  bbox_north    DOUBLE PRECISION NOT NULL
  bbox_west     DOUBLE PRECISION NOT NULL
  bbox_east     DOUBLE PRECISION NOT NULL
  updated_at    TIMESTAMP NOT NULL DEFAULT now()

aeroplanes
  id             SERIAL PRIMARY KEY
  icao24         VARCHAR(10) UNIQUE NOT NULL   -- код борта
  callsign       VARCHAR(20)
  origin_country VARCHAR(100)                  -- страна регистрации
  first_seen     TIMESTAMP NOT NULL DEFAULT now()

observations
  id             BIGSERIAL PRIMARY KEY
  aeroplane_id   INTEGER NOT NULL REFERENCES aeroplanes(id) ON DELETE CASCADE
  velocity       DOUBLE PRECISION              -- скорость, м/с (>= 0)
  baro_altitude  DOUBLE PRECISION              -- высота, м (>= 0)
  longitude      DOUBLE PRECISION              -- -180…180
  latitude       DOUBLE PRECISION              -- -90…90
  on_ground      BOOLEAN NOT NULL DEFAULT FALSE
  observed_at    TIMESTAMP NOT NULL DEFAULT now()

  INDEX (observed_at), INDEX (aeroplane_id)
```

## REST API (спецификация)

| Метод и путь | Описание |
|---|---|
| `GET /aeroplanes?country=Spain` | самолёты по стране регистрации (без учёта регистра) |
| `GET /aeroplanes/top?n=10` | топ-N по высоте, по убыванию (без высоты — не попадают) |
| `GET /aeroplanes?altitude_from=9000&altitude_to=12000` | самолёты в диапазоне высот, метры |
| `POST /refresh` | загрузить свежие данные из OpenSky (границы страны — Nominatim), сохранить наблюдения в БД |

Ошибки валидации — `422`, страна не найдена — `404`, внешний API недоступен — `502`
(программа не падает, сообщает об ошибке). Автодокументация — Swagger `/docs`.

## Структура приложения (план)

```
app/
  main.py        -- точка входа FastAPI
  api/           -- роутеры (aeroplanes, refresh)
  services/      -- бизнес-логика: фильтры, топ-N (перенос из курсовой)
  models/        -- SQLAlchemy-модели: Country, Aeroplane, Observation
  schemas/       -- Pydantic-схемы запросов и ответов
  storage/       -- работа с БД (сессии, репозитории)
tests/           -- автотесты API и сервисов (unittest/pytest, сеть замокана)
```

## Стек

Python 3.12+, FastAPI, PostgreSQL, SQLAlchemy, requests, unittest/pytest, Git, Docker (по возможности).

## Этапы и сроки

- **Этап 1 (декабрь 2026 — январь 2027)** — проектирование: схема БД, структура
  FastAPI-приложения, перенос класса Aeroplane и сервисов из курсовой. *(текущий этап)*
- **Этап 2 (февраль 2027)** — API: эндпоинты выше, хранение в PostgreSQL (SQLAlchemy),
  миграции.
- **Этап 3 (март 2027)** — интерфейс и качество: веб-страница с таблицей и фильтрами
  (HTML + JS или Jinja2), тесты (покрытие не ниже 80 %), README с инструкцией запуска,
  деплой на бесплатный хостинг (Render / Railway).

## Ожидаемый результат

- работающий веб-сервис с открытой ссылкой;
- API-документация (Swagger);
- код и тесты в этом репозитории;
- обновлённые портфолио и резюме.
