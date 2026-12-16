# Load Balancing

> **Теги:** #networks #load-balancing #nginx #proxy #high-availability #конспект

> [!abstract] Связи
> [[main]] | [[main Internet Networks]]

---

## 🔹 Зачем балансировка

```text
                    ┌──► Инстанс 1
Клиенты ──► LB ─────┼──► Инстанс 2
                    └──► Инстанс 3 ✗ (упал → LB перестал слать трафик)
```

- **Масштабирование** — нагрузку делят несколько инстансов
- **Отказоустойчивость** — упавший инстанс исключается по health check
- **Деплой без простоя** — инстансы выводятся из ротации и обновляются по очереди
- **Единая точка входа** — TLS, лимиты, логирование в одном месте

---

## 🔹 L4 vs L7

| | **L4** (транспортный) | **L7** (прикладной) |
|--|----------------------|---------------------|
| Что видит | IP, порт, TCP/UDP | HTTP: путь, заголовки, cookie, метод |
| Единица балансировки | соединение | запрос |
| TLS | пропускает насквозь (passthrough) | обычно терминирует сам |
| Маршрутизация | по IP/порту | `/api/*` → сервис A, `/static/*` → CDN, по заголовку, canary по cookie |
| Скорость | быстрее, меньше ресурсов | медленнее, но гибче |
| Примеры | AWS NLB, HAProxy (tcp), Nginx `stream`, IPVS, kube-proxy | Nginx `http`, HAProxy (http), Envoy, AWS ALB, Kubernetes Ingress |

> [!warning] L4 и долгие соединения
> L4 балансирует **соединения**, а не запросы. HTTP/2 и gRPC держат одно соединение и гонят по нему все запросы — и весь поток попадает на один инстанс. Для gRPC нужен L7-балансировщик (Envoy, Ingress с HTTP/2) или клиентская балансировка.

---

## 🔹 Алгоритмы

| Алгоритм | Как выбирает | Когда подходит |
|----------|-------------|----------------|
| **Round robin** | по кругу | одинаковые инстансы, короткие запросы (default в Nginx) |
| **Weighted round robin** | по кругу с весами | инстансы разной мощности, canary (вес 5%) |
| **Least connections** | где меньше активных соединений | запросы разной длительности, WebSocket |
| **IP hash** | хеш IP клиента → инстанс | простая «липкость» без cookie (ломается за NAT/прокси) |
| **Consistent hashing** | хеш ключа на кольце | кэши/шарды: при добавлении узла переезжает только ~1/N ключей |
| **Power of two choices** | два случайных → из них менее загруженный | большие кластеры, почти как least conn, но дешевле (Envoy, Nginx `random two`) |

---

## 🔹 Health checks

| Тип | Как работает | Пример |
|-----|-------------|--------|
| **Пассивные** | LB смотрит на ошибки реального трафика | Nginx: `max_fails=3 fail_timeout=30s` |
| **Активные** | LB сам опрашивает endpoint | HAProxy `option httpchk`, AWS target group, Kubernetes readiness probe |

```yaml
# Spring Boot: отдельные liveness / readiness
management:
  endpoint:
    health:
      probes:
        enabled: true      # /actuator/health/liveness и /actuator/health/readiness
```

> [!tip] Liveness ≠ readiness
> **Readiness** — «можно ли слать трафик» (БД доступна, кэш прогрет): провал → инстанс убирают из балансировки. **Liveness** — «жив ли процесс»: провал → перезапуск. Не проверяй внешние зависимости в liveness — упадёт БД, и перезапустятся все поды разом.

---

## 🔹 Nginx как балансировщик

```nginx
upstream backend {
    least_conn;
    server 10.0.0.11:8080 weight=3;
    server 10.0.0.12:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.13:8080 backup;            # только когда остальные недоступны
    keepalive 32;                            # пул соединений к бэкендам
}

server {
    listen 443 ssl;
    server_name api.example.com;

    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";              # нужно для keepalive
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_next_upstream error timeout http_502 http_503;   # повтор на другом инстансе
    }
}
```

Подробнее о конфигурации — [[Nginx]].

> [!warning] Повторы и идемпотентность
> `proxy_next_upstream` повторяет запрос на другом инстансе. По умолчанию Nginx не повторяет POST/PATCH, если запрос уже ушёл на бэкенд, — не включай `non_idempotent` без идемпотентных ключей.

### Spring Boot за прокси

Без настройки приложение видит IP балансировщика и `http://` вместо `https://` (ломаются redirect-URL и OAuth2):

```yaml
server:
  forward-headers-strategy: framework   # учитывать X-Forwarded-*
```

---

## 🔹 Sticky sessions vs stateless

| | Sticky sessions | Stateless |
|--|----------------|-----------|
| Как | LB привязывает клиента к инстансу (cookie / IP hash) | любой инстанс обслуживает любой запрос |
| Сессия | в памяти инстанса | в Redis (Spring Session) или в токене (JWT) |
| Упал инстанс | пользователи теряют сессию | ничего не теряется |
| Нагрузка | может перекоситься | распределяется ровно |

> [!tip] По умолчанию — stateless
> Sticky sessions — временный костыль для legacy. Состояние выносят в общее хранилище ([[Redis]]) или в токен.

---

## 🔹 Где ещё живёт балансировка

| Уровень | Как | Пример |
|---------|-----|--------|
| **DNS** | несколько A-записей / GeoDNS | грубо, зависит от кэша DNS (TTL) |
| **Anycast** | один IP объявлен из многих точек, BGP ведёт к ближайшей | CDN, 1.1.1.1 |
| **Серверная** | отдельный балансировщик перед инстансами | Nginx, HAProxy, ALB |
| **Клиентская** | клиент сам знает список инстансов и выбирает | Spring Cloud LoadBalancer, gRPC |
| **Kubernetes** | Service (L4, kube-proxy) + Ingress / Gateway (L7) | [[3 Kubernetes Networking и Ingress]] |

---

## 🔹 Graceful shutdown при деплое

```yaml
server:
  shutdown: graceful                       # дождаться текущих запросов
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

```text
1. Инстанс получает SIGTERM
2. Readiness → OUT_OF_SERVICE, LB перестаёт слать новые запросы
3. Текущие запросы дорабатывают (connection draining)
4. Процесс завершается
```

---

## 🔹 Итог

```text
Шпаргалка Load Balancing:
─────────────────────────────────────────
L4 — соединения (IP/порт), быстро; L7 — запросы (путь, заголовки), гибко
HTTP/2 и gRPC через L4 → весь поток на один инстанс
Алгоритмы: round robin, weighted, least conn, IP hash,
           consistent hashing (кэши), power of two choices
Health checks: пассивные (max_fails) + активные (readiness)
Liveness — перезапуск, readiness — вывод из ротации
Nginx: upstream + proxy_next_upstream (осторожно с POST)
За прокси: X-Forwarded-* + forward-headers-strategy
Stateless + сессии в Redis лучше sticky sessions
Деплой: graceful shutdown + connection draining
```
