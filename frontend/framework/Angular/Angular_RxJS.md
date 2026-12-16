# Angular — RxJS и Signals

> **Теги:** #frontend #angular #rxjs #signals #конспект

> [!abstract] Навигация
> [[main]] | [[main Frontend]] | [[Angular_Index]]

---

## 🔹 Observable — основа RxJS

```typescript
// RxJS 7.2+: и создатели, и операторы импортируются из 'rxjs'
import { Observable, of, from, interval, Subject, BehaviorSubject, ReplaySubject,
         map, filter, switchMap, mergeMap, debounceTime, distinctUntilChanged,
         takeUntil, catchError } from 'rxjs'

// Создание
const obs1$ = of(1, 2, 3)                          // из значений
const obs2$ = from([1, 2, 3])                      // из массива
const obs3$ = from(fetch('/api/users'))             // из Promise
const timer$ = interval(1000)                       // каждую секунду

// Подписка
const subscription = obs1$.subscribe({
  next: value => console.log(value),
  error: err => console.error(err),
  complete: () => console.log('done')
})
subscription.unsubscribe()  // обязательно отписаться!
```

---

## 🔹 Операторы RxJS

```typescript
// Трансформация
users$.pipe(
  map(users => users.filter(u => u.active)),  // преобразование
  filter(users => users.length > 0),          // фильтрация
)

// Типичный поиск: поток строк из инпута → HTTP-запросы
this.search.valueChanges.pipe(
  debounceTime(300),          // ждать 300мс после последнего ввода
  distinctUntilChanged(),     // только если строка изменилась
  switchMap(q => this.http.get<User[]>(`/api/users?q=${encodeURIComponent(q)}`).pipe(
    catchError(err => {
      console.error(err)
      return of([])           // ошибка гасится внутри — внешний поток не умирает
    })
  )),
  takeUntil(this.destroy$)    // автоотписка; в Angular 16+ проще takeUntilDestroyed()
)

// switchMap  — отменяет предыдущий запрос (поиск, автокомплит)
// mergeMap   — все запросы параллельно, порядок ответов не гарантирован
// concatMap  — по очереди, с сохранением порядка
// exhaustMap — игнорирует новые, пока идёт текущий (защита от двойного сабмита)
```

---

## 🔹 Subject — Observable + Observer

```typescript
// Subject — multicast, без начального значения
const subject$ = new Subject<string>()
subject$.next('hello')  // emit

// BehaviorSubject — хранит последнее значение
const state$ = new BehaviorSubject<User | null>(null)
state$.getValue()       // текущее значение без подписки
state$.next(user)       // обновить

// ReplaySubject — буферизирует N последних значений
const replay$ = new ReplaySubject<number>(3)
```

---

## 🔹 Angular Signals (Angular 16+, стабильны с 17)

Современная альтернатива RxJS для простых случаев:

```typescript
import { signal, computed, effect } from '@angular/core'

// Создание
const count = signal(0)
const users = signal<User[]>([])

// computed — реактивное вычисление
const doubleCount = computed(() => count() * 2)
const activeUsers = computed(() => users().filter(u => u.active))

// effect — сайд-эффекты при изменении (создаётся в injection context: конструктор/поле компонента)
effect(() => {
  console.log(`Count: ${count()}`)  // автоматически отслеживает зависимости
})

// Изменение
count.set(5)                        // установить
count.update(v => v + 1)            // обновить на основе предыдущего
users.update(list => [...list, newUser])  // новый массив (метод mutate удалён в Angular 17)

// В шаблоне — signals вызываются как функции
@Component({
  selector: 'app-counter',
  template: `<p>{{ count() }}</p><p>{{ doubleCount() }}</p>`
})
export class CounterComponent {
  count = signal(0)
  doubleCount = computed(() => this.count() * 2)
}
```

---

## 🔗 Смотри также
> - [[Angular_Core]] — компоненты и DI
> - [[JS_Async]] — Promise и async/await как альтернатива
