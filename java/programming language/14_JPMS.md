# 14 — JPMS (Java Platform Module System)

> **Теги:** #java #programming #jpms #modules #конспект

> [!abstract] Связи
> [[main]] | [[main Java]] | [[JAVA]]

---

## 🔹 Зачем появились модули (Java 9)

> [!note] Определение
> **Модуль** — именованный набор пакетов с явным описанием: что он **требует** (`requires`) и что **отдаёт наружу** (`exports`). Описание — в `module-info.java` в корне исходников.

Проблемы classpath, которые решает JPMS:

| Проблема classpath | Как решает JPMS |
|--------------------|-----------------|
| `public` = виден всем, даже «внутренние» классы | наружу видны только `exports`-пакеты |
| забытая зависимость → `NoClassDefFoundError` в рантайме | отсутствующий модуль → ошибка **при старте** |
| два jar с одним пакетом (split package) — молча берётся первый | split package запрещён |
| огромный JDK целиком | JDK сам разбит на модули → `jlink` собирает урезанный runtime |

---

## 🔹 module-info.java

```java
module com.example.orders {
    requires java.sql;                          // зависимость
    requires transitive com.example.common;     // и моим клиентам тоже доступен common
    requires static lombok;                     // нужен только при компиляции

    exports com.example.orders.api;             // публичный API модуля
    exports com.example.orders.spi to com.example.plugins;   // qualified export — только им

    opens com.example.orders.entity;            // глубокая reflection (private-поля) для всех
    opens com.example.orders.dto to com.fasterxml.jackson.databind;

    uses com.example.orders.spi.PaymentProvider;        // потребляю сервис
    provides com.example.orders.spi.PaymentProvider     // предоставляю реализацию
        with com.example.orders.internal.CardProvider;
}
```

| Директива | Смысл |
|-----------|-------|
| `requires` | читаю этот модуль |
| `requires transitive` | кто читает меня — читает и его |
| `requires static` | только compile-time (опциональная зависимость) |
| `exports` | публичные типы пакета видны другим модулям (compile + runtime) |
| `opens` | разрешить **reflection** к пакету, включая `private` (Spring, Hibernate, Jackson) |
| `uses` / `provides ... with` | ServiceLoader — плагины без жёсткой зависимости |

> [!warning] exports ≠ opens
> `exports` даёт доступ к `public`-членам при компиляции. `opens` даёт **рефлексивный** доступ ко всему, но ничего не открывает для компиляции. Фреймворкам с `setAccessible(true)` нужен именно `opens`, иначе `InaccessibleObjectException`.

---

## 🔹 Виды модулей

| Вид | Откуда | Особенности |
|-----|--------|-------------|
| **Named** | jar с `module-info.class` на module-path | строгие правила |
| **Automatic** | обычный jar на module-path | имя из `Automatic-Module-Name` в MANIFEST или из имени файла; экспортирует всё, читает всё |
| **Unnamed** | всё, что на classpath | читает все модули, но named-модули его **не видят** |

Миграция обычно идёт снизу вверх: библиотеки добавляют `Automatic-Module-Name`, потом полноценный `module-info`.

---

## 🔹 Сборка и запуск

```bash
javac -d out --module-source-path src -m com.example.orders
java --module-path out:libs -m com.example.orders/com.example.orders.Main

# Свой минимальный runtime — только нужные модули JDK
jdeps --print-module-deps app.jar          # какие модули JDK реально используются
jlink --add-modules java.base,java.sql --output runtime --strip-debug --no-header-files
./runtime/bin/java -jar app.jar            # образ в разы меньше полного JDK
```

Обход ограничений для legacy-кода (временная мера):

```bash
java --add-opens java.base/java.lang=ALL-UNNAMED -jar app.jar
java --add-exports java.base/sun.nio.ch=ALL-UNNAMED -jar app.jar
```

> [!tip] Strong encapsulation JDK
> С Java 16–17 внутренности JDK (`sun.*`, private-поля `java.*`) закрыты по умолчанию. Ошибка `InaccessibleObjectException: module java.base does not "opens" java.lang` у старой библиотеки → обнови библиотеку или временно `--add-opens`.

---

## 🔹 JPMS и Spring Boot

- Spring Boot-приложения почти всегда работают на **classpath** (unnamed module) — `module-info.java` не нужен.
- Fat jar Spring Boot не совместим с module-path напрямую.
- Где JPMS реально полезен: библиотеки с чётким API, desktop/CLI-приложения, минимальные образы через `jlink`.
- Даже без JPMS стоит знать про `--add-opens` — встречается при обновлении Java.

---

## 🔹 Итог

```
Шпаргалка JPMS:
─────────────────────────────────────────
module-info.java          → описание модуля
requires [transitive|static]
exports pkg [to m]        → API для компиляции
opens pkg [to m]          → reflection (Spring/Hibernate/Jackson)
uses / provides ... with  → ServiceLoader
classpath = unnamed module (обычный Spring Boot)
jlink                     → урезанный runtime
InaccessibleObjectException → нужен opens / --add-opens
```
