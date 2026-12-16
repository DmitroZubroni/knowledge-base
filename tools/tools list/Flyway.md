# Flyway (Schema Migrations)

> **Теги:** #tools #flyway #конспект  

> [!abstract] Связи
> [[main]] | [[main Tools]]

---

## 🔹 Зачем миграции схемы

> [!warning] ddl-auto: update в production
> Hibernate `update` может добавить колонку, но **не удалит** лишнее, не откатит, не версионирует. Разные окружения расходятся.

**Schema as Code:**
- SQL в Git — как исходники приложения
- Воспроизводимый deploy: dev = staging = prod (по схеме)
- Code review миграций

---

## 🔹 Flyway vs Liquibase

| | Flyway | Liquibase |
|---|--------|-----------|
| Формат | SQL-first (`.sql`) | XML/YAML/JSON + SQL |
| Простота | ✅ Минимум абстракций | Больше возможностей |
| Откат | Undo — только в платной редакции; обычно compensating-миграция | rollback changesets |
| Когда Flyway | Spring Boot default, SQL-команда | Сложные conditional changes |

---

## 🔹 Структура миграций

```
src/main/resources/db/migration/
    V1__create_users.sql
    V1_1__add_index_on_email.sql
    V2__create_orders.sql
    R__refresh_report_view.sql      ← repeatable
```

| Префикс | Поведение |
|---------|-----------|
| `V{version}__{desc}.sql` | Версионная, один раз |
| `R__{desc}.sql` | Repeatable — переприменяется при изменении checksum |
| `U{version}__` | Undo (платная редакция Flyway) |

> [!warning] Нельзя менять применённую миграцию
> Flyway хранит checksum — изменение `V1` после deploy сломает migrate.

---

## 🔹 Версионирование

```
V1__init.sql
V2__add_orders.sql
V2_1__add_index.sql   ← допустимо между V2 и V3
V3__add_payments.sql
```

**Семантика:** версия делится на числовые части по `_` / `.` и сравнивается по частям **как числа**: `V1_10` > `V1_9`, `V10` > `V9` (не как строки).

---

## 🔹 Конфигурация в Spring Boot

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true   # БД уже с таблицами — пометить baseline
    schemas: public
    clean-disabled: true        # ❌ flyway clean на prod
```

```gradle
implementation 'org.flywaydb:flyway-core'
// + flyway-database-postgresql — с Flyway 10 (Boot 3.3+) нужен для любой версии PostgreSQL
```

> [!tip] Порядок старта
> Flyway migrate **до** Hibernate `validate` — схема актуальна перед JPA.

---

## 🔹 Таблица flyway_schema_history

| Колонка | Смысл |
|---------|-------|
| `installed_rank` | Порядок применения |
| `version` | V1, V2, ... |
| `description` | из имени файла |
| `script` | имя файла |
| `checksum` | хеш содержимого |
| `success` | применена ли |
| `installed_on` | timestamp |

---

## 🔹 Типичные ситуации

**Добавить колонку:**

```sql
-- V3__add_phone_to_users.sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
-- nullable OK для существующих строк
```

**Новая NOT NULL колонка (PostgreSQL 11+):**

```sql
-- V4__add_tier_to_users.sql
-- с константным DEFAULT это мгновенно: значение хранится в метаданных, таблица не переписывается
ALTER TABLE users ADD COLUMN tier VARCHAR(20) NOT NULL DEFAULT 'FREE';
```

**NOT NULL для существующей колонки на большой таблице (PostgreSQL 12+):**

```sql
-- V5__tier_not_null.sql
-- 1. проверка без полного сканирования под блокировкой
ALTER TABLE users ADD CONSTRAINT users_tier_not_null CHECK (tier IS NOT NULL) NOT VALID;
-- 2. проверка существующих строк — без блокировки записи
ALTER TABLE users VALIDATE CONSTRAINT users_tier_not_null;
-- 3. SET NOT NULL видит валидный CHECK и не сканирует таблицу
ALTER TABLE users ALTER COLUMN tier SET NOT NULL;
ALTER TABLE users DROP CONSTRAINT users_tier_not_null;
```

Заполнять NULL-значения (`UPDATE`) на миллионах строк лучше пачками и отдельно от DDL.

**Переименовать колонку (без downtime):**

```text
Схема expand → contract:
V6__add_email_new.sql     → ADD email_new
   deploy кода: пишет в обе колонки, читает старую
V7__backfill_email.sql    → UPDATE ... SET email_new = email (пачками)
   deploy кода: читает и пишет только email_new
V8__drop_email.sql        → DROP email (когда старых версий приложения уже нет)
```

> [!warning] Блокировки DDL в PostgreSQL
> Почти любой `ALTER TABLE` берёт ACCESS EXCLUSIVE lock. Если он ждёт долгую транзакцию, за ним в очередь встают **все** запросы к таблице. В миграции ставь `SET lock_timeout = '5s';` — лучше упасть и повторить, чем положить сервис.

**Rollback:** compensating migration `V9__revert_v8.sql`, не править V8.

---

## 🔹 Flyway в тестах

```yaml
# application-test.yml
spring:
  flyway:
    clean-disabled: false  # только тесты!
  jpa:
    hibernate:
      ddl-auto: validate
```

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = NONE)
@Testcontainers
class OrderRepositoryIT {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");
    // Flyway применяется автоматически при старте контекста
}
```

---

## 🔹 Итог

1. Миграции — единственный способ менять prod-схему.
2. `V{version}__{desc}.sql` — неизменяемые после apply.
3. Flyway + `ddl-auto: validate` в Spring Boot.
4. Большие ALTER на PG — поэтапно (NOT VALID → VALIDATE), с `lock_timeout`.
5. Testcontainers + Flyway = prod-like тесты.

```
Шпаргалка Flyway:
─────────────────────────────────────────
db/migration/V1__desc.sql        → versioned
R__view.sql                      → repeatable
❌ edit applied migration         → checksum fail
baseline-on-migrate              → existing DB
flyway_schema_history            → audit trail
ddl-auto: validate + Flyway      → prod pattern
compensating V{n+1}__revert      → rollback strategy
```
