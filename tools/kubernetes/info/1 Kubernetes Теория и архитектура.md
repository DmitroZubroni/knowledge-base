# Kubernetes — Теория и архитектура

> **Теги:** #kubernetes #theory #architecture #pods #конспект

> [!abstract] Связи
> [[main]] | [[main Tools]] | [[main Kubernetes]]

---

## 🔹 Что такое Kubernetes

> [!note] Определение
> **Kubernetes (K8s)** — оркестратор контейнеров: запускает контейнеры на кластере машин, держит нужное число копий, перезапускает упавшие, раскатывает новые версии, даёт сервисам стабильные адреса.

Docker запускает контейнеры на **одной** машине ([[main Docker]]). Kubernetes решает задачи уровня кластера:

| Задача | Как решает K8s |
|--------|---------------|
| На какой машине запустить | Scheduler выбирает ноду по ресурсам и ограничениям |
| Контейнер упал | перезапуск (kubelet) / пересоздание Pod (контроллер) |
| Нода умерла | Pod'ы пересоздаются на других нодах |
| Новая версия без простоя | rolling update в Deployment |
| Как найти сервис | Service + встроенный DNS |
| Нагрузка выросла | HorizontalPodAutoscaler добавляет реплики |

### Декларативная модель

```text
Ты описываешь ЖЕЛАЕМОЕ состояние (YAML-манифест):
  "Deployment order-service: 3 реплики образа order-service:1.4.2"
        │ kubectl apply
        ▼
API Server сохраняет его в etcd
        │
        ▼
Контроллеры в цикле (reconciliation loop) сравнивают:
  желаемое (spec) ↔ фактическое (status)
  2 Pod'а работают, нужно 3 → создать ещё один
```

Ты не говоришь «запусти контейнер», ты говоришь «должно быть так» — и кластер постоянно к этому приводит.

---

## 🔹 Архитектура кластера

```text
┌──────────────────────── Control Plane ─────────────────────────┐
│                                                                │
│  kube-apiserver ◄── kubectl, контроллеры, kubelet — все       │
│       │              общаются только через API                 │
│       ▼                                                        │
│     etcd           ← key-value хранилище всего состояния       │
│                                                                │
│  kube-scheduler    ← выбирает ноду для нового Pod              │
│  kube-controller-manager ← контроллеры: Deployment, ReplicaSet,│
│                            Node, Job …                         │
└────────────────────────────────────────────────────────────────┘
          │                              │
┌─────────▼──────── Node 1 ──┐  ┌────────▼──────── Node 2 ───┐
│ kubelet   ← запускает Pod'ы │  │ kubelet                    │
│ containerd ← runtime        │  │ containerd                 │
│ kube-proxy ← правила        │  │ kube-proxy                 │
│              Service        │  │                            │
│ [Pod] [Pod] [Pod]           │  │ [Pod] [Pod]                │
└─────────────────────────────┘  └────────────────────────────┘
```

| Компонент | Где | Роль |
|-----------|-----|------|
| **kube-apiserver** | control plane | единственная точка входа, валидация, RBAC |
| **etcd** | control plane | хранит всё состояние кластера (бэкапить!) |
| **kube-scheduler** | control plane | назначает Pod на ноду (ресурсы, affinity, taints) |
| **kube-controller-manager** | control plane | крутит контроллеры reconciliation |
| **kubelet** | каждая нода | получает Pod'ы от API и запускает их через runtime, выполняет probes |
| **container runtime** | каждая нода | containerd / CRI-O (Docker Engine как runtime убран в 1.24 — образы из Docker работают как раньше) |
| **kube-proxy** | каждая нода | правила iptables/IPVS, чтобы IP Service вёл на Pod'ы |

---

## 🔹 Pod — минимальная единица

```text
┌───────────── Pod (IP 10.244.1.17) ─────────────┐
│  ┌──────────────┐     ┌──────────────────────┐  │
│  │ app          │     │ sidecar (log agent,   │  │
│  │ :8080        │     │ proxy)                │  │
│  └──────────────┘     └──────────────────────┘  │
│   общий network namespace (localhost) + volumes │
└─────────────────────────────────────────────────┘
```

- Pod — один или несколько контейнеров, которые всегда живут вместе на одной ноде
- Контейнеры Pod'а делят IP и порты (общаются через `localhost`) и могут делить тома
- Pod **эфемерен**: пересозданный Pod получает новое имя и новый IP → обращаться к Pod'ам напрямую нельзя, только через Service
- Голые Pod'ы руками не создают — их создаёт контроллер (Deployment, StatefulSet, Job)

---

## 🔹 Основные объекты

| Объект | Назначение |
|--------|-----------|
| **Namespace** | логическая изоляция: `dev`, `prod`, команда |
| **Deployment** → ReplicaSet → Pod | stateless-приложения, rolling update |
| **StatefulSet** | stateful: стабильные имена (`db-0`, `db-1`) и свой диск у каждой реплики |
| **DaemonSet** | по одному Pod на каждой ноде (агенты логов, мониторинга) |
| **Job / CronJob** | разовая / периодическая задача до завершения |
| **Service** | стабильный IP и DNS-имя для группы Pod'ов |
| **Ingress / Gateway** | HTTP-вход снаружи: host / path → Service |
| **ConfigMap / Secret** | конфигурация и секреты для Pod'ов |
| **PersistentVolumeClaim** | запрос диска, который переживёт Pod |
| **HorizontalPodAutoscaler** | масштабирование реплик по CPU / метрикам |

Подробнее — [[2 Kubernetes Workloads]] и [[3 Kubernetes Networking и Ingress]].

---

## 🔹 Манифест: общая структура

```yaml
apiVersion: v1            # группа/версия API (apps/v1 для Deployment)
kind: Pod                 # тип объекта
metadata:
  name: debug
  namespace: dev
  labels:                 # метки — по ним объекты находят друг друга
    app: debug
spec:                     # желаемое состояние — пишешь ты
  containers:
    - name: shell
      image: busybox:1.36
      command: ["sleep", "3600"]
# status: …               # фактическое состояние — заполняет кластер
```

> [!tip] Labels и selectors — клей Kubernetes
> Deployment находит свои Pod'ы, а Service — Pod'ы для трафика **по меткам**, а не по именам. Опечатка в `selector` → Service без endpoints, трафик никуда не идёт.

---

## 🔹 kubectl — шпаргалка

```bash
kubectl config get-contexts               # кластеры / контексты
kubectl config use-context prod           # переключиться (осторожно!)
kubectl get pods -n dev                   # список Pod'ов в namespace
kubectl get pods -A -o wide               # во всех namespace + нода и IP
kubectl get deploy,svc,ingress -n dev     # несколько типов сразу

kubectl apply -f k8s/                     # применить манифесты (декларативно)
kubectl diff -f k8s/                      # что изменится
kubectl delete -f k8s/                    # удалить

kubectl describe pod order-7d9f-abc -n dev   # события: почему не стартует
kubectl logs -f deploy/order-service -n dev  # логи
kubectl logs order-7d9f-abc --previous -n dev # логи упавшего контейнера
kubectl exec -it order-7d9f-abc -n dev -- sh  # зайти внутрь
kubectl port-forward svc/order-service 8080:80 -n dev  # локальный доступ

kubectl top pods -n dev                   # CPU / память (нужен metrics-server)
kubectl get events -n dev --sort-by=.lastTimestamp
```

> [!tip] Локальный кластер
> Для экспериментов: **kind** (кластер в Docker-контейнерах), **minikube**, **k3d**, встроенный Kubernetes в Docker Desktop.

---

## 🔹 Итог

```text
Шпаргалка K8s basics:
─────────────────────────────────────────
Декларативно: spec (желаемое) → контроллеры → status (фактическое)
Control plane: apiserver, etcd, scheduler, controller-manager
Нода: kubelet, containerd, kube-proxy
Pod = 1+ контейнеров с общим IP; эфемерен, руками не создают
Deployment → ReplicaSet → Pods (stateless)
StatefulSet / DaemonSet / Job / CronJob — особые случаи
Service = стабильный endpoint; Ingress/Gateway = HTTP снаружи
Labels + selectors связывают объекты
kubectl get / describe / logs / exec / apply / port-forward
```
