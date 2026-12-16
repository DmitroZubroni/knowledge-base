# Docker

> **Теги:** #interviews #tools #docker #конспект

> [!abstract] Связи
> [[main]] | [[Interviews]]

---

## 🔹 Image vs Container

### Image (Образ)

**Image** — read-only шаблон для создания контейнеров.

```dockerfile
# Dockerfile — инструкция для создания image
# образ openjdk на Docker Hub deprecated и не обновляется
FROM eclipse-temurin:21-jre
COPY target/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Характеристики:**
- Read-only
- Состоит из слоёв
- Хранится в Docker Registry (Docker Hub)

### Container (Контейнер)

**Container** — запущенный экземпляр image.

```bash
# Запуск контейнера из image
docker run -p 8080:8080 my-app:1.0
```

**Характеристики:**
- Read-write слой поверх image
- Изолированное окружение
- Может быть остановлен, запущен, удалён

### Сравнение

| Характеристика | Image | Container |
|----------------|-------|-----------|
| Чтение/запись | Read-only | Read-write |
| Состояние | Неизменяемый | Может меняться |
| Запуск | Нет | Да |
| Слои | Только image слои | Image слои + RW слой |

---

## 🔹 Слои и кэш

### Docker слои

Слой файловой системы создают `RUN`, `COPY`, `ADD` (и `WORKDIR`, если папки ещё нет). `ENV`, `EXPOSE`, `CMD`, `ENTRYPOINT` меняют только метаданные.

```dockerfile
# слои базового образа
FROM maven:3.9-eclipse-temurin-21
WORKDIR /app
# слой: pom.xml
COPY pom.xml .
# слой: зависимости в ~/.m2
RUN mvn dependency:go-offline
# слой: исходники
COPY src ./src
# слой: target/app.jar
RUN mvn package -DskipTests
# только метаданные
ENTRYPOINT ["java", "-jar", "target/app.jar"]
```

### Кэширование слоёв

Docker кэширует слои. Если слой не изменился — используется кэш.

```dockerfile
# ПЛОХО — каждый раз пересобирается
COPY . .
RUN mvn package

# ХОРОШО — кэшируется если pom.xml не изменился
COPY pom.xml .
# кэшируется
RUN mvn dependency:go-offline
# пересобирается только если src изменился
COPY src ./src
RUN mvn package
```

### Layer ordering (порядок слоёв)

Правило: часто меняющиеся инструкции — в конце.

```dockerfile
# ХОРОШО
FROM maven:3.9-eclipse-temurin-21
WORKDIR /app
COPY pom.xml .
# редко меняется
RUN mvn dependency:go-offline
# часто меняется
COPY src ./src
# часто меняется
RUN mvn package
```

> [!tip] Порядок важен
- Сначала редко меняющиеся файлы (pom.xml, requirements.txt)
- Потом часто меняющиеся (src, код)
- В конце — ENTRYPOINT/CMD

---

## 🔹 COPY vs ADD

### COPY

```dockerfile
COPY src /app/src
COPY file.txt /app/
```

**Характеристики:**
- Копирует файлы/директории из host в container
- Простой и предсказуемый
- Рекомендуется для обычного копирования

### ADD

```dockerfile
ADD src /app/src
# автоматически распаковывает
ADD archive.tar.gz /app/
# может скачивать по URL
ADD http://example.com/file /app/
```

**Характеристики:**
- Копирует файлы/директории
- Автоматически распаковывает локальные tar-архивы (zip — нет)
- Может скачивать по URL
- Рекомендуется только для распаковки/URL

### Сравнение

| Характеристика | COPY | ADD |
|----------------|------|-----|
| Копирование | ✅ | ✅ |
| Распаковка tar | ❌ | ✅ |
| Скачивание по URL | ❌ | ✅ |
| Рекомендация | ✅ Для обычного копирования | ✅ Для распаковки/URL |

> [!tip] Используйте COPY по умолчанию, ADD только для распаковки/URL

---

## 🔹 Volume

**Volume** — хранилище данных, независимое от контейнера.

### Типы volumes

#### 1. Named volume

```bash
# Создание volume
docker volume create my-data

# Использование
docker run -v my-data:/app/data my-app
```

#### 2. Bind mount

```bash
# Монтирование директории host в container
docker run -v /host/path:/container/path my-app
```

#### 3. Anonymous volume

```bash
# Создаётся автоматически со случайным именем;
# удаляется вместе с контейнером только при --rm или docker rm -v
docker run -v /container/path my-app
```

### Примеры

```dockerfile
# Dockerfile
# объявляет volume (но не создаёт)
VOLUME /app/data
```

```bash
# Запуск с volume
docker run -v my-data:/app/data my-app

# Запуск с bind mount
docker run -v $(pwd)/data:/app/data my-app
```

### Когда использовать

| Тип | Когда использовать |
|-----|-------------------|
| **Named volume** | Постоянное хранение данных |
| **Bind mount** | Разработка (hot reload), конфиги |
| **Anonymous volume** | Временные данные |

---

## 🔹 Dockerfile best practices

### 1. Использовать .dockerignore

```dockerignore
# .dockerignore
target/
*.log
.git/
node_modules/
```

### 2. Минимизировать слои

```dockerfile
# ПЛОХО — много слоёв
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git

# ХОРОШО — один слой
RUN apt-get update && \
    apt-get install -y curl git && \
    rm -rf /var/lib/apt/lists/*
```

### 3. Использовать multi-stage builds

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package -DskipTests

# Runtime stage — JRE, без компилятора и Maven
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Преимущества:**
- Меньший размер final image
- Без build инструментов в runtime

### 4. Не запускать от root

```dockerfile
# ПЛОХО
USER root

# ХОРОШО (Debian/Ubuntu-образ; в Alpine: adduser -D -u 1000 appuser)
RUN useradd --system --uid 1000 appuser
USER appuser
```

### 5. Использовать конкретные теги

```dockerfile
# ПЛОХО — может измениться в любой момент
FROM eclipse-temurin:latest

# ЛУЧШЕ — зафиксирована мажорная версия
FROM eclipse-temurin:21-jre

# ХОРОШО — точная версия (или ещё и digest: @sha256:...)
FROM eclipse-temurin:21.0.5_11-jre
```

---

## 🔹 Итог

> [!tip] Шпаргалка
> - **Image** — read-only шаблон, **Container** — запущенный экземпляр
> - **Слои:** каждая инструкция создаёт слой, кэшируется если не изменился
> - **Layer ordering:** редко меняющиеся — в начале, часто меняющиеся — в конце
> - **COPY** — обычное копирование, **ADD** — распаковка/URL
> - **Volume:** Named (постоянное), Bind mount (разработка), Anonymous (временное)
> - **Best practices:** .dockerignore, минимизация слоёв, multi-stage builds, не root

```
Image vs Container:
Image → read-only, шаблон
Container → read-write, запущенный экземпляр

Слои и кэш:
Каждая инструкция → новый слой
Кэш → если слой не изменился
Layer ordering → редко меняющиеся в начале

COPY vs ADD:
COPY → обычное копирование
ADD → распаковка tar/zip, скачивание по URL

Volume:
Named volume → постоянное хранение
Bind mount → разработка, конфиги
Anonymous → временные данные

Best practices:
.dockerignore → исключить ненужное
Минимизация слоёв → && в одной RUN
Multi-stage builds → меньше размер
Не root → безопасность
```
