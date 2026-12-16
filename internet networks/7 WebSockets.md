# WebSockets

> **Теги:** #networks #websockets #realtime #http #конспект

> [!abstract] Связи
> [[main]] | [[main Internet Networks]]

---

## 🔹 Зачем: сервер должен писать первым

HTTP устроен как «запрос → ответ»: сервер не может сам прислать данные клиенту. Для чатов, уведомлений и live-дашбордов есть четыре подхода:

| Подход | Как работает | Направление | Минусы |
|--------|-------------|-------------|--------|
| **Polling** | клиент спрашивает каждые N секунд | клиент → сервер | задержка до N сек, много пустых запросов |
| **Long polling** | сервер держит запрос, пока не появятся данные | клиент → сервер | новое соединение на каждое событие |
| **SSE** (Server-Sent Events) | один долгий HTTP-ответ, сервер дописывает события | только сервер → клиент | только текст, только одно направление |
| **WebSocket** | постоянное двунаправленное соединение | в обе стороны (full-duplex) | своё состояние, сложнее масштабировать |

> [!tip] Что выбрать
> Нужно только получать обновления (уведомления, прогресс, курс валют) → **SSE**: обычный HTTP, авто-переподключение в браузере. Клиент тоже часто шлёт (чат, игры, совместное редактирование) → **WebSocket**.

---

## 🔹 Handshake: HTTP Upgrade

WebSocket начинается как обычный HTTP/1.1-запрос, а потом то же TCP-соединение переключается на другой протокол:

```http
GET /ws/chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com
```

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

- `101 Switching Protocols` — дальше по этому соединению идут уже не HTTP-сообщения, а WebSocket-кадры
- `Sec-WebSocket-Accept` = Base64(SHA-1(key + фиксированный GUID)) — доказывает, что сервер понимает WebSocket (это не защита)
- Схемы URL: `ws://` (порт 80) и `wss://` (порт 443, поверх TLS) — в проде только `wss://`

---

## 🔹 Кадры (frames)

| Тип кадра | Назначение |
|-----------|-----------|
| **text** | UTF-8 текст (обычно JSON) |
| **binary** | бинарные данные (protobuf, файлы) |
| **ping / pong** | проверка, что соединение живо; на ping обязаны ответить pong |
| **close** | закрытие с кодом: `1000` — нормально, `1001` — уходим (рестарт), `1006` — оборвалось без close-кадра |

> [!note] Heartbeat
> Прокси и балансировщики рвут «молчащие» соединения по таймауту (Nginx по умолчанию — 60 с). Поэтому сервер периодически шлёт **ping**. Браузер отвечает pong автоматически, но из JavaScript ping отправить нельзя — если нужен heartbeat с клиента, шлют обычное сообщение `{"type":"ping"}`.

---

## 🔹 Клиент в браузере

```javascript
const ws = new WebSocket("wss://example.com/ws/chat");

ws.addEventListener("open", () => {
  ws.send(JSON.stringify({ type: "join", room: "general" }));
});

ws.addEventListener("message", (event) => {
  const msg = JSON.parse(event.data);
  console.log(msg.from, msg.text);
});

ws.addEventListener("close", (event) => {
  console.log("closed", event.code, event.reason);
  // переподключение — вручную, с паузой (exponential backoff)
});
```

> [!warning] Переподключение — твоя задача
> В отличие от SSE (`EventSource`), WebSocket сам не переподключается. Нужен backoff (1 с, 2 с, 4 с… + случайный разброс), иначе после рестарта сервера все клиенты придут разом.

---

## 🔹 Spring: «сырой» WebSocket

```java
@Configuration
@EnableWebSocket
public class EchoWebSocketConfig implements WebSocketConfigurer {

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(new EchoHandler(), "/ws/echo")
                .setAllowedOrigins("https://example.com");   // защита от чужих сайтов
    }
}

class EchoHandler extends TextWebSocketHandler {

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
        session.sendMessage(new TextMessage("echo: " + message.getPayload()));
    }
}
```

Подходит для простого протокола «точка-точка». Маршрутизацию по темам, подписки и рассылку всем придётся писать самому — для этого есть STOMP.

---

## 🔹 Spring: STOMP поверх WebSocket

**STOMP** — простой текстовый протокол сообщений поверх WebSocket: `SUBSCRIBE` на destination, `SEND` в destination. Spring маршрутизирует сообщения как обычные `@Controller`.

```java
@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOrigins("https://example.com");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app"); // клиент → @MessageMapping
        registry.enableSimpleBroker("/topic", "/queue");    // in-memory брокер одного инстанса
    }
}

@Controller
class ChatController {

    @MessageMapping("/chat")          // клиент шлёт в /app/chat
    @SendTo("/topic/messages")        // результат получают все подписчики /topic/messages
    public ChatMessage relay(ChatMessage message) {
        return message;
    }
}

record ChatMessage(String from, String text) {}
```

Отправить из любого сервиса (например, по событию из Kafka):

```java
@Service
class NotificationService {

    private final SimpMessagingTemplate messaging;

    NotificationService(SimpMessagingTemplate messaging) {
        this.messaging = messaging;
    }

    void orderPaid(String username, long orderId) {
        // личная очередь пользователя: клиент подписан на /user/queue/notifications
        messaging.convertAndSendToUser(username, "/queue/notifications", "Заказ " + orderId + " оплачен");
    }
}
```

---

## 🔹 Масштабирование

```text
Клиент A ──ws──► Инстанс 1      Клиент B ──ws──► Инстанс 2
                     │                               │
       simpleBroker знает только своих клиентов → B не получит сообщение от A
```

| Проблема | Решение |
|----------|---------|
| Сообщение надо доставить клиентам на других инстансах | внешний брокер: `enableStompBrokerRelay` (RabbitMQ / ActiveMQ) или Redis Pub/Sub |
| Соединения долгие — нагрузка распределяется неравномерно | лимит соединений на инстанс, балансировка по least connections |
| Деплой рвёт все соединения разом | graceful shutdown + клиентский backoff с разбросом |
| Прокси не пропускает Upgrade | настроить проксирование заголовков (ниже) |

> [!note] Sticky sessions
> Само WebSocket-соединение — одно TCP-соединение, оно и так остаётся на одном бэкенде. Sticky sessions нужны только для fallback-транспортов (SockJS, long polling), где клиент делает много отдельных HTTP-запросов.

Nginx перед WebSocket-сервисом (подробнее — [[Nginx]]):

```nginx
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;   # иначе молчащее соединение закроется через 60 с
}
```

---

## 🔹 Безопасность

- **Только `wss://`** — иначе трафик и токены идут открытым текстом
- **Проверяй `Origin`** (`setAllowedOrigins`) — браузер сам отправит cookie при handshake с чужого сайта (атака CSWSH, аналог CSRF)
- **Аутентификация — на handshake**: cookie сессии или токен. Токен в query-параметре (`?token=...`) попадает в логи прокси — лучше cookie или первое сообщение с токеном
- **Ограничивай размер сообщений и частоту** — одно соединение может завалить сервер

---

## 🔹 Итог

```text
Шпаргалка WebSocket:
─────────────────────────────────────────
Только сервер → клиент — SSE; в обе стороны — WebSocket
Handshake: GET + Upgrade: websocket → 101 Switching Protocols
Кадры: text, binary, ping/pong, close (1000, 1001, 1006)
Heartbeat обязателен: прокси рвут молчащие соединения
Браузерный клиент сам не переподключается → backoff
Spring: @EnableWebSocket (сырой) или STOMP (@MessageMapping, @SendTo)
Несколько инстансов → внешний брокер (RabbitMQ / Redis), не simpleBroker
Nginx: proxy_http_version 1.1 + Upgrade/Connection + read_timeout
Безопасность: wss://, проверка Origin, auth на handshake
```
