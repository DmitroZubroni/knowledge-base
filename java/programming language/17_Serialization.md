# 17 — Сериализация (JSON vs Java Serialization)

> **Теги:** #java #programming #serialization #json #jackson #конспект

> [!abstract] Связи
> [[main]] | [[main Java]] | [[JAVA]]

---

## 🔹 Что такое сериализация

> [!note] Определение
> **Сериализация** — превращение объекта в последовательность байт/текст (чтобы сохранить или передать по сети). **Десериализация** — обратный процесс.

| | Java Serialization | JSON (Jackson) | Protobuf / Avro |
|---|-------------------|----------------|-----------------|
| Формат | бинарный, Java-специфичный | текст | бинарный, по схеме |
| Interop | только Java | любой язык | любой язык |
| Читаемость | нет | да | нет |
| Размер / скорость | большой / медленно | средний | **маленький / быстро** |
| Эволюция схемы | хрупкая (`serialVersionUID`) | гибкая (игнор неизвестных полей) | явные правила совместимости |
| Безопасность | **опасна** (RCE-гаджеты) | безопаснее (без default typing) | безопасно |
| Где | legacy, кэши старых систем | REST API, конфиги | gRPC, Kafka |

---

## 🔹 Java Serialization — Serializable

```java
public class User implements Serializable {          // маркерный интерфейс, методов нет
    @Serial                                          // Java 14+: проверка сигнатуры компилятором
    private static final long serialVersionUID = 1L; // версия класса

    private String name;
    private transient String password;               // transient — НЕ сериализуется (после чтения = null)
    private Address address;                         // тоже должен быть Serializable, иначе NotSerializableException
}

// Запись
try (var out = new ObjectOutputStream(Files.newOutputStream(Path.of("user.bin")))) {
    out.writeObject(user);
}

// Чтение
try (var in = new ObjectInputStream(Files.newInputStream(Path.of("user.bin")))) {
    User restored = (User) in.readObject();          // ClassNotFoundException — checked
}
```

> [!warning] serialVersionUID
> Если не объявить — JVM вычислит по структуре класса. Добавил поле → другой UID → `InvalidClassException` при чтении старых данных. Объявляй явно.

Тонкости:
- при десериализации **конструктор класса не вызывается** (вызывается no-arg конструктор первого не-Serializable предка) → инварианты конструктора не проверяются
- `static`-поля не сериализуются (принадлежат классу)
- singleton ломается: десериализация создаёт второй экземпляр → нужен `readResolve()` (или singleton через `enum`)
- **records** сериализуются через канонический конструктор — валидация в нём срабатывает ✅

---

## 🔹 Почему Java Serialization опасна

> [!warning] Десериализация недоверенных данных = удалённое выполнение кода
> `readObject()` создаёт объекты **любых** классов из classpath и вызывает их методы (`readObject`, `hashCode`, `equals`...). Цепочки «гаджетов» в популярных библиотеках (Commons Collections и др.) позволяют выполнить произвольный код. Так были взломаны многие Java-серверы.

```java
// ✅ если без неё никак — фильтр разрешённых классов (Java 9+, JEP 290)
ObjectInputFilter filter = ObjectInputFilter.Config.createFilter(
    "com.example.dto.*;java.base/*;!*");             // разрешить эти пакеты, остальное запретить
in.setObjectInputFilter(filter);
```

Правило: **не принимать Java-сериализованные данные извне**. Для API — JSON/Protobuf.

---

## 🔹 JSON через Jackson

```java
ObjectMapper mapper = JsonMapper.builder()
    .addModule(new JavaTimeModule())                 // LocalDate, Instant
    .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)  // новые поля от сервера не ломают клиента
    .build();

String json = mapper.writeValueAsString(new UserDto(1L, "a@b.c"));  // {"id":1,"email":"a@b.c"}
UserDto dto = mapper.readValue(json, UserDto.class);

// Generic-типы — через TypeReference (стирание типов)
List<UserDto> list = mapper.readValue(jsonArray, new TypeReference<List<UserDto>>() { });
```

Подробно — [[Jackson]].

> [!warning] Polymorphic typing
> `mapper.activateDefaultTyping(...)` / `@JsonTypeInfo(use = Id.CLASS)` → JSON сам указывает класс для создания → та же уязвимость, что у Java Serialization. Используй `Id.NAME` + явный список `@JsonSubTypes`.

---

## 🔹 Частые ошибки

```java
// ❌ JPA Entity наружу
@GetMapping("/users/{id}")
public User get(@PathVariable Long id) { return repo.findById(id).orElseThrow(); }
// → LazyInitializationException, бесконечная рекурсия User ↔ Order, утечка полей (password)

// ✅ DTO
public record UserDto(Long id, String email) {
    static UserDto from(User u) { return new UserDto(u.getId(), u.getEmail()); }
}
```

- **циклические ссылки** (`Parent ↔ Child`) → `StackOverflowError` / `JsonMappingException`; лечится DTO или `@JsonManagedReference`/`@JsonBackReference`
- **версионирование**: удалять/переименовывать поля в API — breaking change; добавлять — безопасно (если клиент игнорирует неизвестные)
- **деньги и даты**: `BigDecimal` как строка или число без потери точности, даты — ISO-8601 (`WRITE_DATES_AS_TIMESTAMPS` выключен)

---

## 🔹 Итог

```
Шпаргалка Serialization:
─────────────────────────────────────────
REST / внешние API   → JSON (Jackson), DTO вместо Entity
межсервисно, быстро  → Protobuf / Avro
Serializable         → legacy; serialVersionUID явно; transient для секретов
readObject() недоверенных данных → RCE! (ObjectInputFilter, а лучше не использовать)
default typing Jackson           → та же опасность
циклы / lazy-поля    → DTO
```
