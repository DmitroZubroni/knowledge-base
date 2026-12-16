# 16 — Reflection и Annotations

> **Теги:** #java #programming #reflection #annotations #spring #конспект

> [!abstract] Связи
> [[main]] | [[main Java]] | [[JAVA]]

---

## 🔹 Reflection — что это

> [!note] Определение
> **Reflection** — API для исследования и изменения классов **в рантайме**: узнать поля, методы, аннотации, вызвать метод по имени, создать объект, прочитать `private`-поле. Основа Spring, Hibernate, Jackson, JUnit, Mockito.

```java
// Три способа получить Class
Class<?> c1 = UserService.class;                       // compile-time
Class<?> c2 = service.getClass();                       // runtime-тип объекта
Class<?> c3 = Class.forName("com.example.UserService"); // по имени (ClassNotFoundException)

c1.getName();          // com.example.UserService
c1.getSimpleName();    // UserService
c1.getSuperclass();    // class java.lang.Object
c1.getInterfaces();    // реализованные интерфейсы
Modifier.isAbstract(c1.getModifiers());
```

---

## 🔹 Поля, методы, конструкторы

```java
Class<User> c = User.class;

// getXxx()         — только public, включая унаследованные
// getDeclaredXxx() — все (private тоже), но только объявленные в ЭТОМ классе
Field[] fields   = c.getDeclaredFields();
Method[] methods = c.getMethods();

// Создать объект
User user = c.getDeclaredConstructor(String.class).newInstance("alice");
// c.newInstance() — deprecated с Java 9: пробрасывает checked-исключения конструктора в обход компилятора

// Вызвать метод
Method m = c.getMethod("rename", String.class);
m.invoke(user, "bob");                 // user.rename("bob")
Method st = Math.class.getMethod("max", int.class, int.class);
st.invoke(null, 3, 5);                 // static → target = null; результат 5 (Integer)

// Прочитать/записать private-поле
Field f = c.getDeclaredField("password");
f.setAccessible(true);                 // снять проверку доступа
String pwd = (String) f.get(user);
f.set(user, "secret");
```

> [!warning] Исключения reflection
> - `NoSuchMethodException` / `NoSuchFieldException` — опечатка в имени или не те типы параметров
> - `IllegalAccessException` — нет доступа (не вызвали `setAccessible`)
> - `InvocationTargetException` — **сам метод** бросил исключение; настоящая причина в `getCause()`
> - `InaccessibleObjectException` — пакет модуля не `opens` (см. [[14_JPMS]])

---

## 🔹 Аннотации — свои

```java
@Retention(RetentionPolicy.RUNTIME)      // видна через reflection в рантайме
@Target({ElementType.METHOD})            // куда можно ставить
@Documented
public @interface Timed {
    String value() default "";           // элементы — только примитивы, String, Class, enum, аннотации и массивы из них
    long warnAboveMs() default 1000;
}
```

| `@Retention` | Где живёт | Пример |
|--------------|-----------|--------|
| `SOURCE` | только в исходнике, компилятор выбрасывает | `@Override`, Lombok |
| `CLASS` (default) | в `.class`, но не видна reflection | инструменты байткода |
| `RUNTIME` | доступна через reflection | `@Component`, `@Entity`, `@Test` |

Мета-аннотации: `@Target`, `@Retention`, `@Documented`, `@Inherited` (наследуется подклассами — только для классов), `@Repeatable`.

---

## 🔹 Обработка аннотации через reflection

```java
public class Service {
    @Timed(value = "load", warnAboveMs = 200)
    public void load() { /* ... */ }
}

// Мини-«фреймворк»: найти методы с @Timed и вызвать с замером
for (Method m : Service.class.getDeclaredMethods()) {
    Timed t = m.getAnnotation(Timed.class);       // null, если нет (или Retention не RUNTIME)
    if (t == null) continue;

    long start = System.nanoTime();
    m.invoke(new Service());
    long ms = (System.nanoTime() - start) / 1_000_000;
    if (ms > t.warnAboveMs()) System.out.println(t.value() + " slow: " + ms + " ms");
}
```

---

## 🔹 Dynamic Proxy — как работает Spring AOP

```java
interface OrderService { void place(String id); }

OrderService target = id -> System.out.println("placing " + id);

OrderService proxy = (OrderService) Proxy.newProxyInstance(
    OrderService.class.getClassLoader(),
    new Class<?>[]{OrderService.class},
    (p, method, args) -> {                         // InvocationHandler
        System.out.println("BEGIN tx");            // «@Transactional»
        try {
            Object result = method.invoke(target, args);
            System.out.println("COMMIT");
            return result;
        } catch (InvocationTargetException e) {
            System.out.println("ROLLBACK");
            throw e.getCause();
        }
    });

proxy.place("42");   // BEGIN tx → placing 42 → COMMIT
```

> [!tip] JDK Proxy vs CGLIB
> `java.lang.reflect.Proxy` умеет проксировать **только интерфейсы**. Для классов Spring генерирует подкласс (CGLIB/ByteBuddy) — поэтому `final`-классы и `final`/`private`-методы не проксируются, а вызов `this.method()` внутри бина обходит прокси (см. [[Spring_Core]]).

---

## 🔹 Где это в Spring

| Что делает Spring | Механизм |
|-------------------|----------|
| находит `@Component` | сканирование classpath + чтение аннотаций (через ASM, без загрузки класса) |
| `@Autowired` в конструктор | reflection: `getDeclaredConstructors()`, `newInstance` |
| `@Transactional`, `@Cacheable`, `@Async` | прокси (JDK или CGLIB) |
| `@RequestMapping` | reflection: методы контроллера → handler |
| Jackson / Hibernate | доступ к полям/сеттерам, создание объектов |

---

## 🔹 Цена reflection

> [!warning] Минусы
> - **медленнее** прямого вызова (JIT частично компенсирует; с Java 18 core reflection переписан на method handles, JEP 416)
> - **нет проверок компилятора**: опечатка в имени метода → ошибка только в рантайме
> - **ломает инкапсуляцию** (`setAccessible`)
> - мешает **GraalVM native image** — нужна конфигурация reflection (Spring AOT генерирует её сам)

Альтернативы: `MethodHandle` (быстрее, проверки при lookup), генерация кода на этапе компиляции (annotation processors: Lombok, MapStruct).

---

## 🔹 Итог

```
Шпаргалка Reflection:
─────────────────────────────────────────
X.class / obj.getClass() / Class.forName
getMethods (public+inherited) vs getDeclaredMethods (все свои)
getDeclaredConstructor().newInstance()
method.invoke(target, args)    → InvocationTargetException.getCause()
field.setAccessible(true)
@Retention(RUNTIME) — иначе getAnnotation() вернёт null
@Target — куда ставить
Proxy.newProxyInstance         → только интерфейсы (Spring: + CGLIB)
минусы: скорость, нет compile-time проверок, native image
```
