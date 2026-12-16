# Kubernetes — Workloads

> **Теги:** #kubernetes #deployment #configmap #secret #конспект

> [!abstract] Связи
> [[main]] | [[main Tools]] | [[main Kubernetes]]

---

## 🔹 Deployment — полный манифест Spring Boot сервиса

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: shop
  labels:
    app: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service          # какие Pod'ы принадлежат Deployment
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                 # максимум +1 Pod сверх replicas во время выката
      maxUnavailable: 0           # не опускаться ниже replicas
  template:                       # шаблон Pod'а
    metadata:
      labels:
        app: order-service        # должно совпадать с selector
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
      containers:
        - name: app
          image: registry.example.com/order-service:1.4.2   # конкретный тег, не latest
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=75.0"
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: order-db
                  key: password
          envFrom:
            - configMapRef:
                name: order-config
          resources:
            requests:
              cpu: "500m"
              memory: "768Mi"
            limits:
              memory: "768Mi"
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            periodSeconds: 5
            failureThreshold: 24      # до 2 минут на старт
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: http
            periodSeconds: 5
          lifecycle:
            preStop:                  # sleep-действие — K8s 1.30+; раньше exec: ["sleep", "5"]
              sleep:
                seconds: 5            # дать Service убрать Pod из endpoints до SIGTERM
```

> [!warning] `selector` неизменяем
> `spec.selector` Deployment после создания поменять нельзя — только пересоздать объект. И он обязан совпадать с `template.metadata.labels`.

---

## 🔹 Ресурсы: requests и limits

| | **requests** | **limits** |
|--|-------------|-----------|
| Для чего | планирование: scheduler ищет ноду, где столько свободно | потолок во время работы |
| CPU | гарантированная доля | превышение → **throttling** (замедление) |
| Память | гарантированный объём | превышение → **OOMKilled** (exit code 137) |

> [!tip] JVM в контейнере
> - JVM видит лимиты контейнера (с JDK 10+). Heap задают **долей** памяти: `-XX:MaxRAMPercentage=75.0`, а не жёстким `-Xmx` — остальное уходит на metaspace, стеки потоков, direct buffers
> - Память: `requests = limits` — меньше сюрпризов с OOM
> - CPU limit часто не ставят: throttling тормозит GC и JIT на старте; достаточно requests

QoS-классы: **Guaranteed** (requests = limits для CPU и памяти) выселяется последним, **BestEffort** (ничего не задано) — первым.

---

## 🔹 Probes

| Probe | Вопрос | Провал → |
|-------|--------|----------|
| **startupProbe** | приложение уже запустилось? | пока не прошла, остальные не проверяются; провал до конца — рестарт |
| **livenessProbe** | процесс жив, не завис? | **рестарт** контейнера |
| **readinessProbe** | готов принимать трафик? | Pod убирается из endpoints Service (без рестарта) |

Spring Boot отдаёт готовые endpoints (`/actuator/health/liveness`, `/actuator/health/readiness`). В Kubernetes они включаются автоматически, локально — так:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
```

> [!warning] Не проверяй зависимости в liveness
> Если liveness смотрит на БД, то при падении БД Kubernetes перезапустит **все** Pod'ы — проблема станет хуже. Зависимости — только в readiness (и то осторожно).

---

## 🔹 Rolling update и откат

```bash
kubectl set image deploy/order-service app=registry.example.com/order-service:1.4.3 -n shop
kubectl rollout status deploy/order-service -n shop     # ждать завершения
kubectl rollout history deploy/order-service -n shop
kubectl rollout undo deploy/order-service -n shop       # откат на предыдущую ревизию
kubectl rollout restart deploy/order-service -n shop    # перезапустить Pod'ы (например, после смены Secret)
kubectl scale deploy/order-service --replicas=5 -n shop
```

```text
Остановка Pod'а:
1. Pod помечается Terminating, убирается из endpoints Service
2. preStop (sleep 5) — пока kube-proxy / Ingress обновят маршруты
3. SIGTERM → Spring graceful shutdown дорабатывает текущие запросы
4. Через terminationGracePeriodSeconds — SIGKILL
```

---

## 🔹 ConfigMap и Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
  namespace: shop
data:
  SPRING_PROFILES_ACTIVE: "prod"
  APP_PAYMENT_URL: "http://payment-service.shop.svc.cluster.local"
---
apiVersion: v1
kind: Secret
metadata:
  name: order-db
  namespace: shop
type: Opaque
stringData:                 # открытым текстом; в etcd ляжет в data как base64
  password: "change-me"
```

```bash
kubectl create secret generic order-db --from-literal=password='s3cr3t' -n shop
kubectl get secret order-db -n shop -o jsonpath='{.data.password}' | base64 -d
```

> [!danger] Secret — это не шифрование
> Значения Secret хранятся в **base64** — любой с правом `get secret` их прочитает. Нужны: RBAC на секреты, шифрование etcd at rest, и не класть Secret-манифесты в Git — использовать **External Secrets Operator** (Vault, AWS Secrets Manager), **Sealed Secrets** или SOPS.

| Способ передачи | Обновление при изменении |
|-----------------|-------------------------|
| `env` / `envFrom` | только после рестарта Pod'а (`kubectl rollout restart`) |
| смонтированный файл (volume) | файл обновится сам через ~минуту (кроме `subPath`) |

---

## 🔹 Другие workloads

| Объект | Когда | Особенности |
|--------|-------|-------------|
| **StatefulSet** | БД, Kafka, ZooKeeper | имена `kafka-0`, `kafka-1`; свой PVC у каждой реплики; порядок запуска; нужен headless Service |
| **DaemonSet** | агент на каждой ноде | Fluent Bit, node-exporter, CNI |
| **Job** | разовая задача до успеха | миграция, импорт; `backoffLimit` — число повторов |
| **CronJob** | по расписанию | `schedule: "0 3 * * *"`; `concurrencyPolicy: Forbid`, чтобы запуски не наслаивались |

> [!tip] БД в Kubernetes
> Запустить PostgreSQL в StatefulSet можно, но бэкапы, failover и обновления — на тебе (или на операторе: CloudNativePG, Zalando). Часто проще managed-БД облака.

---

## 🔹 Автомасштабирование (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service
  namespace: shop
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # % от requests.cpu
```

Нужен metrics-server; процент считается **от requests** — без requests HPA по CPU не работает.

---

## 🔹 Диагностика: частые статусы Pod'а

| Статус | Причина | Что смотреть |
|--------|---------|-------------|
| `Pending` | нет ноды с нужными ресурсами / PVC не привязан | `kubectl describe pod` → Events |
| `ImagePullBackOff` | неверный образ/тег или нет доступа к registry | имя образа, `imagePullSecrets` |
| `CrashLoopBackOff` | контейнер стартует и падает | `kubectl logs <pod> --previous` |
| `OOMKilled` (exit 137) | превышен memory limit | limits, `MaxRAMPercentage`, утечки |
| `Running`, но не `Ready` | readiness не проходит | endpoint readiness, зависимости |
| `CreateContainerConfigError` | нет ConfigMap / Secret / ключа | имена в `envFrom` / `secretKeyRef` |

---

## 🔹 Итог

```text
Шпаргалка Workloads:
─────────────────────────────────────────
Deployment: replicas + selector (= labels шаблона) + template
RollingUpdate: maxSurge / maxUnavailable; rollout status / undo / restart
requests — планирование, limits — потолок (CPU throttle, память OOMKilled)
JVM: -XX:MaxRAMPercentage=75, память requests = limits
startup → liveness (рестарт) / readiness (вывод из трафика)
Spring: /actuator/health/liveness и /readiness
ConfigMap — конфиг, Secret — base64, не шифрование
env из ConfigMap/Secret меняется только после рестарта
StatefulSet (stateful), DaemonSet (на каждую ноду), Job/CronJob
HPA autoscaling/v2: считает % от requests
Отладка: describe → Events, logs --previous
```
