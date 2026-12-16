# Maven

> **Теги:** #tools #maven #build #конспект

> [!abstract] Связи
> [[main]] | [[main Tools]]

---

## 🔹 Maven vs Gradle

| | Maven | Gradle |
|---|-------|--------|
| Конфиг | `pom.xml` (XML, декларативно) | `build.gradle.kts` (Kotlin DSL, программируемо) |
| Модель | Convention over configuration, фиксированный lifecycle | Граф задач, гибче |
| Производительность | Стабильно, но медленнее | Daemon + build cache быстрее |
| Порог входа | Ниже: один способ сделать всё | Выше: много способов |

Подробно про Gradle — [[Gradle]]. Теория для собеседования (фазы, scope, BOM, multi-module) — [[21_Maven_Build]].

---

## 🔹 `pom.xml` Spring Boot сервиса

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.4.0</version>
    <relativePath/>
  </parent>

  <groupId>com.example</groupId>
  <artifactId>order-service</artifactId>
  <version>1.0.0-SNAPSHOT</version>

  <properties>
    <java.version>21</java.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.projectlombok</groupId>
      <artifactId>lombok</artifactId>
      <optional>true</optional>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

| Элемент | Зачем |
|---------|-------|
| `parent` | версии зависимостей и плагинов из Spring Boot BOM + настройки компилятора |
| `groupId:artifactId:version` | координаты артефакта (GAV) |
| `java.version` | версия Java для компиляции (свойство Spring Boot parent) |
| зависимости без `<version>` | версию задаёт BOM — так меньше конфликтов |
| `spring-boot-maven-plugin` | без него `mvn package` соберёт обычный jar, а не исполняемый fat jar |

---

## 🔹 Lifecycle и команды

`validate → compile → test → package → verify → install → deploy`

Вызов фазы выполняет и все предыдущие: `mvn package` = compile + test + package.

```bash
./mvnw clean package              # сборка (mvnw — wrapper, версия Maven зафиксирована в проекте)
./mvnw clean verify               # + интеграционные тесты (failsafe) и проверки
./mvnw package -DskipTests        # без запуска тестов (компилируются)
./mvnw test -Dtest=OrderServiceTest           # один тестовый класс
./mvnw spring-boot:run            # запустить приложение
./mvnw install                    # положить артефакт в ~/.m2/repository
./mvnw -pl order-api -am package  # один модуль + то, от чего он зависит
./mvnw -U clean package           # принудительно обновить SNAPSHOT-зависимости
./mvnw -T 1C package              # параллельная сборка модулей (1 поток на ядро)
```

> [!tip] Maven Wrapper
> `mvnw` / `mvnw.cmd` + `.mvn/wrapper/maven-wrapper.properties` коммитят в репозиторий — у всех разработчиков и в CI одна версия Maven. Создать: `mvn wrapper:wrapper`.

---

## 🔹 Конфликты зависимостей

```bash
./mvnw dependency:tree                              # всё дерево
./mvnw dependency:tree -Dincludes=com.fasterxml.jackson.core   # откуда пришла библиотека
./mvnw dependency:analyze                           # объявлены, но не используются / используются, но не объявлены
```

> [!note] Как Maven выбирает версию
> **Nearest wins**: побеждает версия, которая ближе к корню дерева; при равной глубине — объявленная раньше. Это не «самая новая» — можно незаметно получить старую библиотеку.

```xml
<!-- исключить транзитивную зависимость -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
  <exclusions>
    <exclusion>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-tomcat</artifactId>
    </exclusion>
  </exclusions>
</dependency>

<!-- переопределить версию из Spring Boot BOM — через свойство -->
<properties>
  <jackson-bom.version>2.18.2</jackson-bom.version>
</properties>
```

---

## 🔹 Scope

| Scope | Компиляция | Тесты | В runtime / fat jar | Пример |
|-------|:---------:|:-----:|:-------------------:|--------|
| `compile` (default) | ✅ | ✅ | ✅ | spring-boot-starter-web |
| `provided` | ✅ | ✅ | ❌ (даст контейнер) | servlet API для WAR |
| `runtime` | ❌ | ✅ | ✅ | JDBC-драйвер PostgreSQL |
| `test` | ❌ | ✅ | ❌ | spring-boot-starter-test |

Lombok — `<optional>true</optional>` (или `provided`): нужен только при компиляции.

---

## 🔹 Профили

```xml
<!-- в основных <properties>: <skipITs>true</skipITs> — локально интеграционные тесты пропускаем -->
<profiles>
  <profile>
    <id>ci</id>
    <properties>
      <skipITs>false</skipITs>
    </properties>
  </profile>
</profiles>
```

```bash
./mvnw verify -Pci
```

> [!warning] Maven-профили ≠ Spring-профили
> `-P` меняет **сборку**. Конфигурацию приложения под окружение меняют Spring-профили (`SPRING_PROFILES_ACTIVE`) — один артефакт для всех окружений.

---

## 🔹 Итог

```text
Шпаргалка Maven:
─────────────────────────────────────────
pom.xml: parent (Spring Boot BOM) + GAV + java.version + boot plugin
Зависимости без версий — версии из BOM
validate → compile → test → package → verify → install → deploy
./mvnw clean package / verify / spring-boot:run
-DskipTests, -Dtest=..., -pl module -am, -U, -T 1C
dependency:tree — откуда пришла версия; nearest wins
exclusions + свойства BOM для переопределения версий
scope: compile / provided / runtime / test
~/.m2/repository — локальный кэш
```
