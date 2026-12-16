# main Internet Networks

> **Теги:** #networks #hub #layer-main  

> [!abstract] Навигация
> [[main]]

---

## 🔹 Общая информация

> [!tip] Навигация по конспектам
> Все темы связаны между собой. Начни с **OSI/TCP-IP** — это фундамент всего остального.

---

## 🔹 Карта тем

```
                    ┌─────────────────────┐
                    │   🌍 ИНТЕРНЕТ        │
                    └────────┬────────────┘
                             │
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
   │ HTTP/HTTPS  │   │     DNS     │   │    DHCP     │
   │ TLS · URL   │   │ Домены·IP   │   │ IP-адреса   │
   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
          │                 │                  │
          └─────────────────┼──────────────────┘
                            ▼
                   ┌─────────────────┐
                   │  Модель OSI     │
                   │  TCP/IP стек    │
                   └────────┬────────┘
                            │
               ┌────────────┼────────────┐
               ▼            ▼            ▼
          ┌─────────┐  ┌────────┐  ┌──────────┐
          │   Хаб   │  │Switch  │  │ Роутер   │
          │ L1      │  │  L2    │  │   L3     │
          └─────────┘  └────────┘  └──────────┘
```

---

## 🔹 Файлы конспектов

| Файл | Темы | Уровень OSI |
|------|------|-------------|
| [[1 OSI TCPIP]] | Модели OSI и TCP/IP, уровни, протоколы | Все уровни |
| [[2 HTTP HTTPS]] | HTTP, HTTPS, TLS, URL, методы, заголовки, версии | L7 Прикладной |
| [[3 DNS]] | DNS, иерархия, типы запросов, кэш | L7 Прикладной |
| [[4 DHCP]] | DHCP, выдача IP, пул адресов, аренда | L7 Прикладной |
| [[5 Devices]] | Хаб, Коммутатор, Маршрутизатор, MAC, IP | L1–L3 |
| [[6 TLS и mTLS]] | Handshake, сертификаты, взаимная аутентификация | L6/L7 |
| [[7 WebSockets]] | Upgrade, full-duplex, ping/pong | L7 Прикладной |
| [[8 Load balancing]] | L4/L7 балансировка, алгоритмы, health checks | L4–L7 |
| [[main API]] | REST, gRPC, OAuth2/JWT, OpenAPI | L7 Прикладной |

---

## 🔹 Ключевые понятия (быстрый глоссарий)

| Термин | Расшифровка | Суть |
|--------|-------------|------|
| **OSI** | Open Systems Interconnection | 7-уровневая модель сети |
| **TCP/IP** | Transmission Control Protocol / Internet Protocol | Реальный стек протоколов интернета |
| **HTTP** | HyperText Transfer Protocol | Передача гипертекста |
| **HTTPS** | HTTP Secure | HTTP + TLS шифрование |
| **TLS** | Transport Layer Security | Протокол шифрования |
| **DNS** | Domain Name System | Перевод домена → IP |
| **DHCP** | Dynamic Host Configuration Protocol | Автоматическая выдача IP |
| **IP** | Internet Protocol | Адрес устройства в сети |
| **MAC** | Media Access Control | Физический адрес сетевой карты |
| **URL** | Uniform Resource Locator | Адрес ресурса в интернете |

---

## 🔹 Разделы
[[1 OSI TCPIP]]
[[2 HTTP HTTPS]]
[[3 DNS]]
[[4 DHCP]]
[[5 Devices]]
[[6 TLS и mTLS]]
[[7 WebSockets]]
[[8 Load balancing]]
[[main API]]
