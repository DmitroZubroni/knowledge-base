# 13 — Modern Java (Java 10–21)

> **Теги:** #java #programming #modern-java #records #sealed #patterns #virtual-threads #конспект

> [!abstract] Связи
> [[main]] | [[main Java]] | [[JAVA]]

---

## 🔹 Карта фич по версиям

| Версия | Фича | Статус |
|--------|------|--------|
| 10 | `var` для локальных переменных | ✅ |
| 11 (LTS) | `String.isBlank/strip/lines/repeat`, `Files.readString`, `HttpClient` | ✅ |
| 14 | switch expressions, helpful NullPointerException | ✅ |
| 15 | text blocks | ✅ |
| 16 | records, pattern matching `instanceof`, `Stream.toList()` | ✅ |
| 17 (LTS) | sealed classes | ✅ |
| 21 (LTS) | pattern matching в `switch`, record patterns, virtual threads, sequenced collections | ✅ |
| 21 | string templates, unnamed `_`, structured concurrency | preview (templates позже убраны) |
| 22 | unnamed variables `_` | ✅ |

> [!tip] Что спрашивают на собеседовании
> records, sealed, pattern matching, virtual threads — «что это и зачем». Знать, в какой LTS появилось.

---

## 🔹 var — вывод типа локальной переменной (Java 10)

```java
var list = new ArrayList<String>();       // ArrayList<String>
var map = new HashMap<String, List<Integer>>();
for (var entry : map.entrySet()) { /* ... */ }

try (var in = Files.newBufferedReader(Path.of("a.txt"))) { /* ... */ }
```

> [!warning] Ограничения
> - только **локальные** переменные (не поля, не параметры, не return type)
> - нужен инициализатор: `var x;` — ошибка, `var x = null;` — ошибка
> - `var list = new ArrayList<>();` → `ArrayList<Object>` — diamond теряет тип
> - тип выводится **на этапе компиляции**: это не динамическая типизация

---

## 🔹 Text blocks (Java 15)

```java
String json = """
    {
      "id": 1,
      "name": "Alice"
    }
    """;   // отступ считается от самой левой строки (включая закрывающие кавычки)

String sql = """
    SELECT id, name
    FROM users
    WHERE status = 'ACTIVE' \
    AND age > 18
    """;   // \ в конце строки — без перевода строки

String filled = """
    Hello, %s!
    """.formatted("Bob");
```

---

## 🔹 Records (Java 16)

> [!note] Определение
> **Record** — неизменяемый класс-носитель данных. Компилятор генерирует `private final` поля, канонический конструктор, accessors `x()`, `equals/hashCode/toString`.

```java
public record Point(int x, int y) { }

Point p = new Point(3, 7);
p.x();                         // 3 — accessor без get
p.equals(new Point(3, 7));     // true — сравнение по полям
System.out.println(p);         // Point[x=3, y=7]
```

```java
public record Money(BigDecimal amount, String currency) {
    // компактный конструктор — валидация и нормализация
    public Money {
        Objects.requireNonNull(amount);
        if (amount.signum() < 0) throw new IllegalArgumentException("negative");
        currency = currency.toUpperCase();
    }

    public static Money rub(String value) { return new Money(new BigDecimal(value), "RUB"); }

    public Money plus(Money other) {   // «изменение» = новый объект
        return new Money(amount.add(other.amount), currency);
    }
}
```

> [!warning] Подводные камни
> - record **final**, не может наследовать класс (неявно `extends Record`), но может реализовывать интерфейсы
> - неизменяемость **поверхностная**: `record Team(List<String> members)` — список можно менять снаружи → копируй `List.copyOf(members)` в компактном конструкторе
> - не подходит для JPA-entity (нужен no-args конструктор, изменяемость, прокси); для DTO — идеально

---

## 🔹 Pattern matching для instanceof (Java 16)

```java
// ❌ было
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// ✅ стало — проверка + приведение + переменная
if (obj instanceof String s && !s.isEmpty()) {
    System.out.println(s.length());
}

// в equals
@Override
public boolean equals(Object o) {
    return o instanceof Point other && x == other.x && y == other.y;
}
```

---

## 🔹 Switch expressions (Java 14)

```java
// switch как выражение: стрелки, без break, без fall-through
String type = switch (day) {
    case SATURDAY, SUNDAY -> "weekend";
    case MONDAY -> {
        log.info("start of week");
        yield "work";                // yield — вернуть значение из блока
    }
    default -> "work";
};
```

> [!tip] Exhaustiveness
> Switch-**выражение** обязано покрыть все варианты. Для `enum` без `default` компилятор проверит, что перечислены все константы — добавишь константу, и код перестанет компилироваться (это хорошо).

---

## 🔹 Sealed classes (Java 17)

> [!note] Определение
> **sealed** — класс/интерфейс, который явно перечисляет своих наследников. Иерархия закрыта: компилятор знает все подтипы.

```java
public sealed interface Shape permits Circle, Square, Rectangle { }

public record Circle(double radius) implements Shape { }
public record Square(double side) implements Shape { }
public non-sealed class Rectangle implements Shape {   // можно наследовать дальше
    private final double width, height;
    public Rectangle(double width, double height) { this.width = width; this.height = height; }
    public double width()  { return width; }
    public double height() { return height; }
}
```

Наследник обязан быть `final` (records — final автоматически), `sealed` или `non-sealed`.

---

## 🔹 Pattern matching в switch + record patterns (Java 21)

```java
sealed interface Result<T> permits Ok, Err { }
record Ok<T>(T value) implements Result<T> { }
record Err<T>(String message) implements Result<T> { }

static <T> String describe(Result<T> r) {
    return switch (r) {                       // default не нужен: sealed → все варианты известны
        case Ok<T>(var value)    -> "ok: " + value;       // record pattern — деструктуризация
        case Err<T>(var message) -> "error: " + message;
    };
}
```

```java
static double area(Shape s) {
    return switch (s) {
        case Circle c          -> Math.PI * c.radius() * c.radius();
        case Square(double a)  -> a * a;
        case Rectangle r       -> r.width() * r.height();
    };
}

// guard — when
String classify(Object o) {
    return switch (o) {
        case null                       -> "null";        // без case null → NPE
        case Integer i when i > 100     -> "big int";
        case Integer i                  -> "int";
        case String s when s.isBlank()  -> "blank string";
        case String s                   -> "string";
        default                         -> "other";
    };
}
```

> [!tip] Зачем всё это вместе
> sealed + records + pattern matching = **алгебраические типы данных**. Добавил новый подтип в `permits` → все `switch` без `default` перестали компилироваться → компилятор показывает, что нужно доделать. Замена паттерну Visitor.

---

## 🔹 Virtual threads (Java 21)

> [!note] Определение
> **Virtual thread** — лёгкий поток, управляемый JVM, а не ОС. Миллионы штук, создание — копейки. При блокирующем I/O виртуальный поток **отцепляется** (unmount) от carrier-потока ОС, и тот выполняет другие задачи.

```java
// один виртуальный поток на задачу — пул не нужен
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> futures = urls.stream()
        .map(url -> executor.submit(() -> httpGet(url)))   // 10 000 блокирующих запросов — ок
        .toList();
    for (Future<String> f : futures) {
        process(f.get());
    }
}   // close() ждёт завершения всех задач

Thread.ofVirtual().name("worker").start(() -> System.out.println("hi"));
Thread.startVirtualThread(() -> doWork());
```

```yaml
# Spring Boot 3.2+: Tomcat и @Async на виртуальных потоках
spring:
  threads:
    virtual:
      enabled: true
```

| | Platform thread | Virtual thread |
|---|-----------------|----------------|
| Управляет | ОС | JVM |
| Стек | ~1 МБ заранее | растёт в куче по мере нужды |
| Сколько | тысячи | миллионы |
| Пул | нужен | **не нужен** — создавай на задачу |
| Подходит для | CPU-bound | **I/O-bound** (HTTP, БД) |

> [!warning] Подводные камни
> - **не ускоряют CPU-bound** задачи — ядер больше не стало
> - **pinning**: в Java 21–23 блокировка внутри `synchronized` не отцепляет поток от carrier → используйте `ReentrantLock` (исправлено в Java 24, JEP 491)
> - не пулить виртуальные потоки; ограничивать параллелизм — `Semaphore`, а не размером пула
> - `ThreadLocal` с тяжёлыми объектами × миллион потоков = много памяти

---

## 🔹 Sequenced collections (Java 21)

Общий интерфейс для коллекций с определённым порядком: `List`, `Deque`, `LinkedHashSet`, `LinkedHashMap`, `TreeMap`...

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.getFirst();      // 1   (раньше list.get(0))
list.getLast();       // 3   (раньше list.get(list.size() - 1))
list.addFirst(0);     // [0, 1, 2, 3]
list.reversed();      // [3, 2, 1, 0] — view, не копия

LinkedHashMap<String, Integer> map = new LinkedHashMap<>();
map.put("a", 1);
map.put("b", 2);
map.firstEntry();     // a=1
map.pollLastEntry();  // b=2 — удалить и вернуть
```

---

## 🔹 Мелочи, которые стоит знать

```java
// Stream.toList() (Java 16) — неизменяемый список
List<String> names = users.stream().map(User::name).toList();

// String (Java 11)
"  ".isBlank();             // true
" hi ".strip();             // "hi" (Unicode-aware trim)
"ab".repeat(3);             // "ababab"
"a\nb\nc".lines().count();  // 3

// Helpful NPE (Java 14+): сообщение говорит, ЧТО было null
// Cannot invoke "String.length()" because "user.address.city" is null

// Фабрики неизменяемых коллекций (Java 9)
List.of(1, 2);  Set.of("a");  Map.of("k", 1);  // null внутри → NPE

// HttpClient (Java 11)
HttpClient client = HttpClient.newHttpClient();
HttpResponse<String> resp = client.send(
    HttpRequest.newBuilder(URI.create("https://example.com")).build(),
    HttpResponse.BodyHandlers.ofString());
```

---

## 🔹 Итог

```
Шпаргалка Modern Java:
─────────────────────────────────────────
var                     → локальные переменные (10)
text blocks """         → многострочные строки (15)
record                  → неизменяемый DTO, equals/hashCode даром (16)
instanceof String s     → проверка + каст (16)
switch ->, yield        → switch-выражение (14)
sealed ... permits      → закрытая иерархия (17)
switch + record pattern → case Ok(var v) -> ... (21)
case X x when ...       → guard
virtual threads         → I/O-bound, без пула, осторожно с synchronized (21)
getFirst/getLast/reversed → sequenced collections (21)
```
