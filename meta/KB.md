# Схема базы знаний

```
Obsidian Vault/
│
├── main.md
├── meta/
│   └── KB.md
│
├── algorithms/
│   ├── main Algorithms.md
│   └── 01_Complexity … 12_Greedy_DP.md
│
├── interviews/
│   ├── Interviews.md
│   ├── java-core/     01_Memory_JVM … 08_Generics
│   ├── spring-jpa/    09_Spring … 12_JPA_Hibernate
│   ├── database/      13_SQL_DB
│   ├── architecture/  14_OOP_SOLID … 17_SystemDesign
│   └── tools/         18_HTTP_Network … 21_Maven_Build
│
├── java/
│   ├── main Java.md  →  JAVA | Spring_Index | Library
│   ├── programming language/
│   │   ├── JAVA.md
│   │   ├── 01_Basics.md
│   │   ├── 02_OOP_Core.md
│   │   ├── 03_OOP_Advanced.md
│   │   ├── 04_OOP_Principles.md
│   │   ├── 05_Exceptions.md
│   │   ├── 06_collections/
│   │   │   ├── Collections_Index.md
│   │   │   ├── 06_Collections.md
│   │   │   └── ArrayList, LinkedList, HashMap, LinkedHashMap, TreeMap,
│   │   │       Set, Queue, Deque, ArrayDeque, PriorityQueue
│   │   ├── 07_Generics.md
│   │   ├── 08_Functional.md
│   │   ├── 08_Functional/
│   │   │   ├── Functional_Index.md
│   │   │   ├── 01_Lambda_FunctionalInterfaces.md
│   │   │   ├── 02_StreamAPI.md
│   │   │   ├── 03_Optional.md
│   │   │   └── 04_MethodReferences.md
│   │   ├── 09_Multithreading/
│   │   │   ├── Concurrency_Index.md
│   │   │   └── 01_Process_Thread … 11_Locks.md
│   │   ├── 10_SOLID.md
│   │   ├── 11_JVM_Internals.md
│   │   ├── 12_Design_Patterns.md   ← GoF + Spring mapping
│   │   ├── 13_Modern_Java.md
│   │   ├── 14_JPMS.md
│   │   ├── 15_NIO_Files.md
│   │   ├── 16_Reflection_Annotations.md
│   │   └── 17_Serialization.md
│   └── framework and library/
│       ├── framework/
│       │   ├── Spring_Index.md
│       │   ├── Spring_Core, Spring_Boot, Spring_Web_REST, Hibernate,
│       │   └── Spring_Data_JPA, Spring_Security, Spring_Test
│       └── library/
│           ├── Library.md
│           └── Jackson, Lombok, MapStruct
│
├── api/                      ← в корне, не внутри internet networks
│   ├── main API.md
│   └── Rest Api, OAuth2_JWT, Grpc, OpenApi, Swagger
│
├── data base/
│   ├── main SQL DB.md
│   ├── SQL data base/
│   │   ├── JDBC_JPA.md
│   │   ├── sql/         SQL.md (hub), SQL_DDL, SQL_DML, SQL_Joins, SQL_Advanced
│   │   ├── postgreSQL/  PostgreSQL.md (hub), PG_Architecture, PG_DataTypes,
│   │   │                PG_Indexes, PG_Transactions, PG_Performance, PG_Advanced
│   │   └── MySQL/       MySQL.md (hub), MySQL_Architecture, MySQL_DataTypes,
│   │                    MySQL_Indexes, MySQL_Transactions, MySQL_Performance, MySQL_Advanced
│   └── NOSQL/
│       ├── NoSQL_DB.md
│       ├── Redis.md
│       └── Mongo.md
│
├── frontend/
│   ├── main Frontend.md
│   ├── base/
│   │   ├── 01_HTML/        HTML_Index + Basics, DOM, Forms, Semantic
│   │   ├── 02_CSS/         CSS_Index + Basics, Flexbox, Grid, Animations
│   │   └── 03_JavaScript/  JS_Index + Basics, Functions, OOP, Async, Modules, TypeScript
│   ├── framework/
│   │   ├── React/    React_Index + Core, Hooks, State, Router
│   │   ├── Vue/      Vue_Index + Core, Pinia, Router
│   │   └── Angular/  Angular_Index + Core, RxJS
│   └── tools/        Tools_Index + Bootstrap, Tailwind, ESLint_Prettier, npm_yarn, Vite_Webpack
│
├── tools/
│   ├── main Tools.md
│   ├── docker/      main Docker.md + info/1 … 5
│   ├── kubernetes/  main Kubernetes.md + info/1 … 3
│   └── tools list/
│       └── Git, GitHub_Actions, Maven, Gradle, Flyway, Kafka, Nginx,
│           JUnit_Mockito, Logging_SLF4J_Logback
│
├── linux/
│   ├── main Linux.md
│   ├── info/
│   │   ├── 1 Знакомство_с_Linux.md
│   │   ├── 2 Права_доступа_и_процессы.md
│   │   ├── 3 Управление_сервисами_и_bash.md
│   │   ├── 4 Сеть_и_SSH.md
│   │   ├── 5 Основы_безопасности.md
│   │   ├── 6 Работа_с_устройствами.md
│   │   ├── 7 Веб_серверы_и_утилиты.md
│   │   └── 8 Сетевой_фильтр_iptables_nftables.md
│   └── terminal/
│       ├── comand.md
│       └── Terminal Linux Remote Access.md
│
└── internet networks/
    ├── main Internet Networks.md
    └── 1 OSI TCPIP … 8 Load balancing.md   ← файлы лежат прямо в папке
```

**Связь разделов с корня:** `main.md` → `[[main Java]]` `[[main SQL DB]]` `[[main Algorithms]]` `[[Interviews]]` `[[main Tools]]` `[[main Linux]]` `[[main Internet Networks]]` `[[main Frontend]]` (`[[main API]]` — через `main Internet Networks`)

**Типы файлов:** `main *.md` — навигация · остальные — конспекты

---

## Граф связей (кровеносная система)

**Принцип:** только **иерархия снизу вверх** — без боковых ссылок между соседними конспектами в шапке. Тогда Graph View в Obsidian — дерево, а не «паутина».

```
                    [[main]]                    ← корень (единственная точка входа)
        ┌───────────┼───────────┬───────────┬───────────┐
   [[main Java]] [[main SQL DB]] [[main Tools]] [[main Linux]] ...
        │               │
   [[JAVA]]    [[main SQL DB]]              ← прослойка (SQL-ветка)
        │          ┌────┴────┐
   [[06_Collections]]  [[SQL]] → [[SQL_DDL]]
```

| Уровень | Файлы | Связи в шапке |
|---------|--------|----------------|
| **0 — корень** | `main.md` | → все `main *` (ветки) |
| **1 — ветка** | `main Java`, `main Internet Networks`, … | → только `[[main]]` |
| **2 — прослойка** | `main SQL DB`, `JAVA`, `Spring_Index` | → `main` + родительская ветка (+ при необходимости mid-layer) |
| **3 — конспект** | `06_Collections`, `Spring_Core`, … | → полная цепочка вверх |

**Примеры цепочек (только в `[!abstract]`):**

- Java: `[[main]] | [[main Java]] | [[JAVA]]`
- Spring: `[[main]] | [[main Java]] | [[Spring_Index]]`
- SQL: `[[main]] | [[main SQL DB]] | [[main SQL DB]] | [[SQL]]`
- Tools / Linux / Networks: `[[main]] | [[main …]]`

**Где ещё бывают ссылки:** в **теле hub-файлов** (таблицы, порядок изучения, списки) — звезда «hub → дети». Порядок изучения — текстом в hub, не в шапке каждого листа.

**Эталон связей:** `java/programming language/06_collections/06_Collections.md`  
**Эталон hub:** `java/programming language/JAVA.md`, `java/main Java.md`

---

## Теги (лимфатическая система)

Теги **не ведут по графу** — они маркируют смысл для фильтрации и поиска.

| Тип тега | Примеры | Зачем |
|----------|---------|--------|
| Раздел | `#java`, `#database`, `#docker` | Область знаний |
| Роль файла | `#hub`, `#layer-main`, `#layer-mid`, `#конспект` | Тип узла в vault |
| Микротема | `#collections`, `#ioc`, `#ddl` | Точечный фильтр |
| Уровень | `#middle`, `#basics` | Сложность |
| Статус (опционально) | `#черновик`, `#в-работе`, `#готово` | Прогресс, когда понадобится |

**Эталон тегов:** `tools/docker/info/2 Docker Команды.md`

---

## Стиль конспекта

**Язык:** русский. Термины на английском.

**Шапка (конспект):**
```markdown
# NN — Тема (English)

> **Теги:** #раздел #тема1 #тема2

> [!abstract] Связи
> [[main]] | [[main Java]] | [[JAVA]]
```

**Шапка (hub):**
```markdown
> **Теги:** #java #hub #programming
> [!abstract] Навигация
> [[main]] | [[main Java]]
```

**Шапка (ветка `main *`):**
```markdown
> [!abstract] Навигация
> [[main]]
```
Дочерние hub — списком в теле файла (`[[JAVA]]`, …).

**Связи:** только цепочка **вверх** до `main`. Смежные темы — через теги или раздел «См. также» в теле, не в шапке.

**Теги:** раздел + микротема + `#конспект` / `#hub`. Статус прогресса — отдельно, если нужен (`#черновик` и т.д.).

**Тело:**
- разделы: `## 🔹 Название`
- между блоками: `---`
- определения: `> [!note]`
- советы: `> [!tip]` · предупреждения: `> [!warning]`
- схемы: ASCII в ` ``` `
- сравнения: таблицы `| A | B |`
- код: ` ```java ` / `sql` / `yaml` — только **валидный** код этого языка
  (шпаргалку-перечень методов оформляй как вызовы с `;` и пояснением в `//`, псевдокод и схемы — ` ```text `)
- плохо/хорошо: `### ❌` и `### ✅`
- в конце: `## 🔹 Итог` + шпаргалка в ` ``` `

**Hub** (`main Java`, `main Algorithms`): таблица файлов + порядок `[[тема]] ↓ [[тема]]`, без кода.

---

## Базовые версии

Примеры пишутся под **одну базу**; всё, что отличается, помечается явно.

| Технология | База | Как помечать отличия |
|------------|------|----------------------|
| Java | **21 (LTS)** | `// Java 9+`, `// Java 16+`; новое после 21 — `// Java 22+ (preview в 21)` |
| Spring Boot | **3.4** (Spring Framework 6.2) | `// до Boot 3.4 — @MockBean`, `// Boot 2.x: javax.*` |
| Hibernate | **6.x** | `// Hibernate 5: ...` |
| JUnit / Mockito | **JUnit 5 / Mockito 5** | — |
| SLF4J / Logback | **SLF4J 2.x** | `// SLF4J 1.x: ...` |
| PostgreSQL / MySQL | **16 / 8.0+** | `-- PostgreSQL 15+` |
| Node / TypeScript | **Node 20+ / TS 5** | — |

> [!tip] Правило
> Если пример работает **только** в старой версии — либо обнови его, либо подпиши `// устарело с …, сейчас: …`.
