# Kubernetes — Networking и Ingress

> **Теги:** #kubernetes #networking #ingress #service #конспект

> [!abstract] Связи
> [[main]] | [[main Tools]] | [[main Kubernetes]]

---

## 🔹 Сетевая модель

- У каждого Pod'а свой IP
- Любой Pod достаёт до любого другого Pod'а напрямую, без NAT (даже на другой ноде)
- Реализует это **CNI-плагин**: Calico, Cilium, Flannel, облачный (AWS VPC CNI)
- IP Pod'а меняется при пересоздании → для стабильного адреса нужен **Service**

```text
Клиент (другой Pod) ──► order-service (Service, стабильный IP + DNS)
                              │  selector: app=order-service
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
                 Pod 10.244.1.7  10.244.2.3  10.244.3.9   ← endpoints
```

---

## 🔹 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: shop
spec:
  type: ClusterIP              # по умолчанию
  selector:
    app: order-service         # Pod'ы с этой меткой и в статусе Ready
  ports:
    - name: http
      port: 80                 # порт Service
      targetPort: http         # порт контейнера (имя или число 8080)
```

| Тип | Доступен | Когда |
|-----|----------|-------|
| **ClusterIP** | только внутри кластера | межсервисные вызовы (большинство Service) |
| **NodePort** | `<IP любой ноды>:30000–32767` | отладка, свой внешний балансировщик |
| **LoadBalancer** | внешний IP от облака | вход в кластер без Ingress (L4) |
| **ExternalName** | DNS CNAME на внешнее имя | внешняя БД под внутренним именем |
| **Headless** (`clusterIP: None`) | DNS отдаёт IP самих Pod'ов | StatefulSet (`kafka-0.kafka`), клиентская балансировка |

```bash
kubectl get endpointslices -n shop -l kubernetes.io/service-name=order-service
# пусто → selector не совпадает с метками Pod'ов или Pod'ы не Ready
```

> [!warning] Service балансирует соединения, а не запросы
> kube-proxy работает на L4. gRPC и HTTP/2 держат одно долгое соединение → вся нагрузка от клиента уходит в один Pod. Решения: headless Service + клиентская балансировка, или L7-прокси (service mesh, Envoy). См. [[8 Load balancing]].

---

## 🔹 DNS внутри кластера

```text
<service>.<namespace>.svc.cluster.local

order-service                              ← из того же namespace
order-service.shop                         ← из другого namespace
order-service.shop.svc.cluster.local       ← полное имя (FQDN)
kafka-0.kafka.shop.svc.cluster.local       ← конкретный Pod StatefulSet через headless Service
```

```yaml
# Spring Boot: вызов соседнего сервиса — просто по имени Service
app:
  payment-url: http://payment-service.shop
```

---

## 🔹 Ingress — HTTP снаружи

**Ingress** — правила маршрутизации HTTP(S) по host и path к Service. Сам по себе ничего не делает: нужен **Ingress Controller** (Traefik, HAProxy, облачный, NGINX-based), который читает правила и проксирует трафик.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: shop
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt   # cert-manager выпустит сертификат
spec:
  ingressClassName: traefik       # какой контроллер обрабатывает
  tls:
    - hosts: ["shop.example.com"]
      secretName: shop-tls        # Secret с сертификатом и ключом
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api/orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  name: http
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

```text
Internet → LoadBalancer → Ingress Controller (TLS termination)
             shop.example.com/api/orders → order-service:80 → Pod'ы
             shop.example.com/           → frontend:80
```

> [!note] ingress-nginx и Gateway API
> Популярный community-контроллер `kubernetes/ingress-nginx` выведен из поддержки — для новых кластеров выбирают другой контроллер или **Gateway API**. Специфичные настройки Ingress живут в аннотациях конкретного контроллера и не переносятся между ними.

---

## 🔹 Gateway API — преемник Ingress

Gateway API (GA с 2023) разделяет роли: платформа описывает `Gateway` (вход, TLS), команды — свои `HTTPRoute`. Умеет то, для чего в Ingress нужны были аннотации: веса для canary, заголовки, зеркалирование.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: orders
  namespace: shop
spec:
  parentRefs:
    - name: public-gateway
      namespace: infra
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api/orders
      backendRefs:
        - name: order-service
          port: 80
          weight: 90
        - name: order-service-canary
          port: 80
          weight: 10              # canary: 10% трафика
```

---

## 🔹 TLS

- Сертификат хранится в Secret типа `kubernetes.io/tls` (`tls.crt` + `tls.key`)
- **cert-manager** выпускает и продлевает сертификаты (Let's Encrypt, внутренний CA) сам — по аннотации на Ingress или объекту `Certificate`
- TLS обычно терминируется на Ingress / Gateway; внутри кластера — HTTP или mTLS через service mesh. См. [[6 TLS и mTLS]]

---

## 🔹 NetworkPolicy — файрвол между Pod'ами

По умолчанию **любой Pod может обратиться к любому**. NetworkPolicy ограничивает это (нужен CNI с поддержкой: Calico, Cilium).

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-only-from-order
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: postgres               # кого защищаем
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: order-service  # кому можно
      ports:
        - port: 5432
```

> [!tip] Default deny
> Хорошая практика: в namespace политика «запретить всё входящее» (`podSelector: {}` без правил `ingress`), а дальше разрешать нужные связи явно.

---

## 🔹 Отладка сети

```bash
kubectl get svc,endpointslices -n shop
kubectl port-forward svc/order-service 8080:80 -n shop     # доступ с ноутбука
kubectl run tmp --rm -it --image=busybox:1.36 -n shop -- sh # временный Pod
#   внутри: nslookup order-service ; wget -qO- http://order-service/actuator/health
kubectl describe ingress shop -n shop                       # правила и события
```

---

## 🔹 Итог

```text
Шпаргалка K8s Networking:
─────────────────────────────────────────
Каждый Pod — свой IP, Pod ↔ Pod без NAT (CNI)
Service: selector → endpoints (только Ready Pod'ы)
ClusterIP (внутри) / NodePort / LoadBalancer / Headless
Service = L4 → gRPC/HTTP2 не балансируется по запросам
DNS: <svc>.<ns>.svc.cluster.local
Ingress = правила host/path; нужен Ingress Controller
Gateway API — преемник Ingress (HTTPRoute, веса, роли)
TLS: Secret kubernetes.io/tls + cert-manager
NetworkPolicy: по умолчанию всё открыто → default deny
Отладка: endpointslices, port-forward, временный busybox
```
