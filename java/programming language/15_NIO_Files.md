# 15 — NIO.2 / Files API

> **Теги:** #java #programming #nio #files #io #конспект

> [!abstract] Связи
> [[main]] | [[main Java]] | [[JAVA]]

---

## 🔹 Path — путь, а не файл

> [!note] Определение
> `Path` (Java 7, NIO.2) — путь в файловой системе. Создание `Path` **не трогает диск**: файл может не существовать. Операции с диском — статические методы класса `Files`.

```java
Path p = Path.of("logs", "app.log");          // logs/app.log (Java 11; раньше Paths.get)
Path abs = p.toAbsolutePath();                 // /home/user/project/logs/app.log
p.getFileName();                               // app.log
p.getParent();                                 // logs
p.resolve("archive");                          // logs/app.log/archive — дописать
p.resolveSibling("err.log");                   // logs/err.log — соседний
Path.of("a/./b/../c").normalize();             // a/c
Path.of("/a/b").relativize(Path.of("/a/c/d")); // ../c/d

// Совместимость со старым API
File legacy = p.toFile();
Path back = legacy.toPath();
```

> [!warning] Path traversal
> Путь от пользователя: `base.resolve(userInput)` при `userInput = "../../etc/passwd"` выйдет за пределы `base`. Проверяй:
> ```java
> Path target = base.resolve(userInput).normalize();
> if (!target.startsWith(base)) throw new SecurityException("outside base dir");
> ```

---

## 🔹 Чтение и запись

```java
Path p = Path.of("data.txt");

// Маленькие файлы — целиком (UTF-8 по умолчанию)
String text = Files.readString(p);                      // Java 11
List<String> lines = Files.readAllLines(p);
byte[] bytes = Files.readAllBytes(p);

Files.writeString(p, "hello\n");                        // CREATE + TRUNCATE_EXISTING по умолчанию
Files.writeString(p, "more\n", StandardOpenOption.CREATE, StandardOpenOption.APPEND);
Files.write(p, List.of("a", "b"));                      // строки с переводами строк

// Большие файлы — потоково, не загружая в память
try (Stream<String> s = Files.lines(p)) {               // Stream держит файл открытым → try-with-resources
    long errors = s.filter(l -> l.contains("ERROR")).count();
}

try (BufferedReader r = Files.newBufferedReader(p);
     BufferedWriter w = Files.newBufferedWriter(Path.of("out.txt"))) {
    String line;
    while ((line = r.readLine()) != null) {
        w.write(line.toUpperCase());
        w.newLine();
    }
}
```

> [!tip] Кодировка
> Методы `Files.*` по умолчанию используют **UTF-8** (а с Java 18 UTF-8 — default charset для всего JDK, JEP 400). Старые `FileReader/FileWriter` до Java 18 брали кодировку ОС — частый источник «кракозябр».

---

## 🔹 Создание, копирование, удаление

```java
Files.createDirectories(Path.of("a/b/c"));    // как mkdir -p, не падает если есть
Files.createFile(p);                           // FileAlreadyExistsException если есть
Path tmp = Files.createTempFile("upload-", ".tmp");

Files.copy(src, dst);                                          // FileAlreadyExistsException если dst есть
Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.move(src, dst, StandardCopyOption.ATOMIC_MOVE);          // атомарно в пределах одной ФС

Files.delete(p);              // NoSuchFileException если нет; для непустой папки — DirectoryNotEmptyException
Files.deleteIfExists(p);      // boolean

Files.exists(p);  Files.isDirectory(p);  Files.isRegularFile(p);
Files.size(p);    Files.getLastModifiedTime(p);
```

> [!tip] Атомарная запись файла
> Чтобы читатели не увидели полузаписанный файл: пишем во временный файл **в той же папке**, затем `Files.move(tmp, target, ATOMIC_MOVE, REPLACE_EXISTING)`.

---

## 🔹 Обход дерева

```java
// Все файлы рекурсивно
try (Stream<Path> s = Files.walk(Path.of("src"))) {
    s.filter(Files::isRegularFile)
     .filter(f -> f.toString().endsWith(".java"))
     .forEach(System.out::println);
}

// Только текущая папка
try (Stream<Path> s = Files.list(Path.of("."))) {
    s.forEach(System.out::println);
}

// Поиск по условию с атрибутами
try (Stream<Path> s = Files.find(Path.of("logs"), 3,
        (path, attrs) -> attrs.isRegularFile() && attrs.size() > 10_000_000)) {
    s.forEach(System.out::println);
}

// Удалить папку рекурсивно: сначала содержимое, потом сама папка → обратный порядок
try (Stream<Path> s = Files.walk(dir)) {
    s.sorted(Comparator.reverseOrder()).forEach(path -> {
        try { Files.delete(path); }
        catch (IOException e) { throw new UncheckedIOException(e); }
    });
}
```

---

## 🔹 WatchService — следить за изменениями

```java
WatchService watcher = FileSystems.getDefault().newWatchService();
Path dir = Path.of("config");
dir.register(watcher, StandardWatchEventKinds.ENTRY_MODIFY, StandardWatchEventKinds.ENTRY_CREATE);

while (true) {
    WatchKey key = watcher.take();                 // блокируется до события
    for (WatchEvent<?> event : key.pollEvents()) {
        Path changed = dir.resolve((Path) event.context());
        System.out.println(event.kind() + ": " + changed);
    }
    if (!key.reset()) break;                       // папку удалили — выходим
}
```

---

## 🔹 java.io.File vs NIO.2

| | `java.io.File` | `Path` + `Files` |
|---|----------------|------------------|
| Ошибки | `delete()` возвращает `false` — без причины | исключение с причиной (`NoSuchFileException`, `AccessDeniedException`) |
| Симлинки, атрибуты, права | почти нет | есть (`Files.readAttributes`, POSIX permissions) |
| Обход дерева | вручную | `walk`, `find`, `walkFileTree` |
| Кодировка | default ОС (до Java 18) | UTF-8 |

---

## 🔹 Итог

```
Шпаргалка NIO.2:
─────────────────────────────────────────
Path.of(...)                    → путь, диск не трогает
resolve / normalize / relativize
Files.readString / writeString  → маленькие файлы, UTF-8
Files.lines / newBufferedReader → большие файлы, try-with-resources!
createDirectories               → mkdir -p
copy / move (REPLACE_EXISTING, ATOMIC_MOVE)
delete vs deleteIfExists
walk / list / find              → Stream, закрывать!
normalize + startsWith(base)    → защита от path traversal
```
