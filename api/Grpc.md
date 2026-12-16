# gRPC

> **Теги:** #api #grpc #конспект  

> [!abstract] Связи
> [[main]] | [[main Internet Networks]] | [[main API]]

---

## 🔹 Что такое gRPC

> [!note] Определение
> **gRPC** (Google RPC) — фреймворк RPC поверх **HTTP/2** с сериализацией **Protocol Buffers (Protobuf)**. Контракт задаётся в `.proto` файле.

| | REST (JSON) | gRPC (Protobuf) |
|---|-------------|-----------------|
| Протокол | HTTP/1.1 (часто) | HTTP/2 |
| Формат | JSON (текст) | Binary Protobuf |
| Контракт | OpenAPI (опционально) | `.proto` (обязательно) |
| Streaming | Long polling / SSE | Native bidirectional |
| Browser | ✅ Native | ❌ Нужен gRPC-Web |
| Human-readable | ✅ | ❌ (нужны tools) |
| Performance | Хорошо | Выше (меньше payload, multiplexing) |

---

## 🔹 Protocol Buffers

```protobuf
// user.proto
syntax = "proto3";

package com.example.user;

option java_package = "com.example.user.grpc";
option java_multiple_files = true;

message GetUserRequest {
  int64 id = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
}

message UserResponse {
  int64 id = 1;
  string email = 2;
  string name = 3;
}

service UserService {
  rpc GetUser(GetUserRequest) returns (UserResponse);
  rpc ListUsers(ListUsersRequest) returns (stream UserResponse);
}
```

> [!tip] Поля numbered
> Номера полей (`= 1`) — часть wire format: в бинарном сообщении передаётся номер, а не имя. Имя поля можно менять, номер — нельзя. После удаления поля резервируй номер и имя, чтобы их не заняли повторно:
> ```protobuf
> message UserResponse {
>   reserved 3;
>   reserved "name";
> }
> ```

```bash
# генерация Java stubs
protoc --java_out=src/main/java user.proto
# или через protobuf-maven-plugin / gradle plugin
```

---

## 🔹 Типы вызовов (RPC modes)

| Mode | Client → Server | Пример |
|------|-----------------|--------|
| **Unary** | 1 request → 1 response | `GetUser` |
| **Server streaming** | 1 request → N responses | `ListUsers stream` |
| **Client streaming** | N requests → 1 response | Upload chunks |
| **Bidirectional streaming** | N ↔ N | Chat, real-time sync |

```
Unary:           Client ──req──► Server ──res──► Client

Server stream:   Client ──req──► Server ──res──►
                                      ──res──►
                                      ──res──►

Client stream:   Client ──req──►
                 Client ──req──► Server ──res──► Client

Bidi stream:     Client ◄──────────────────────► Server
```

---

## 🔹 gRPC vs REST — когда что

| Выбирай **gRPC** | Выбирай **REST** |
|------------------|------------------|
| Микросервисы internal | Public API, партнёры |
| High throughput, low latency | Простота интеграции |
| Streaming (real-time) | Кэширование HTTP, CDN |
| Строгий контракт proto | Браузер, mobile без proxy |
| Polyglot с codegen | OpenAPI ecosystem |

> [!warning] Public API
> Внешним клиентам чаще **REST + OpenAPI**. gRPC — между своими сервисами в private network.

---

## 🔹 Spring gRPC

> [!note] Два стартера
> `net.devh:grpc-spring-boot-starter` — популярный community-стартер (аннотации `@GrpcService` / `@GrpcClient`, примеры ниже). У Spring есть и официальный проект **Spring gRPC** (`org.springframework.grpc`) — для новых проектов стоит посмотреть его.

```gradle
implementation("net.devh:grpc-spring-boot-starter:3.1.0.RELEASE")
implementation("io.grpc:grpc-protobuf")
implementation("io.grpc:grpc-stub")
```

```java
@GrpcService
public class UserGrpcService extends UserServiceGrpc.UserServiceImplBase {

    @Override
    public void getUser(GetUserRequest request,
                        StreamObserver<UserResponse> responseObserver) {
        User user = userService.find(request.getId());
        UserResponse response = UserResponse.newBuilder()
            .setId(user.getId())
            .setEmail(user.getEmail())
            .build();
        responseObserver.onNext(response);
        responseObserver.onCompleted();
    }
}
```

```yaml
grpc:
  server:
    port: 9090
```

**gRPC client:**

```java
@GrpcClient("user-service")
private UserServiceGrpc.UserServiceBlockingStub userStub;

public UserResponse loadUser(long id) {
    return userStub
        .withDeadlineAfter(2, TimeUnit.SECONDS) // всегда задавай deadline — иначе вызов может висеть вечно
        .getUser(GetUserRequest.newBuilder().setId(id).build());
}
```

---

## 🔹 Status codes и ошибки

gRPC использует свои коды (не HTTP status в теле):

| Code | Аналог HTTP | Когда |
|------|-------------|-------|
| `OK` | 200 | Успех |
| `INVALID_ARGUMENT` | 400 | Невалидный запрос |
| `NOT_FOUND` | 404 | Ресурс не найден |
| `UNAUTHENTICATED` | 401 | Нет auth |
| `PERMISSION_DENIED` | 403 | Нет прав |
| `DEADLINE_EXCEEDED` | 504 | Timeout |
| `RESOURCE_EXHAUSTED` | 429 | Лимит / квота превышены |
| `INTERNAL` | 500 | Ошибка сервера |
| `UNAVAILABLE` | 503 | Сервис недоступен (можно повторить) |

```java
responseObserver.onError(
    Status.NOT_FOUND.withDescription("User not found").asRuntimeException()
);
```

---

## 🔹 Итог

1. gRPC = HTTP/2 + Protobuf + `.proto` contract.
2. Unary / streaming — native, без костылей.
3. Internal microservices — gRPC; public — REST.
4. Spring: `grpc-spring-boot-starter`, `@GrpcService`, `@GrpcClient`.

```
Шпаргалка gRPC:
─────────────────────────────────────────
.proto → protoc / gradle plugin
Unary / Server stream / Client stream / Bidi
HTTP/2 + binary Protobuf
@GrpcService / UserServiceImplBase
Status.NOT_FOUND, DEADLINE_EXCEEDED
Internal MS → gRPC | Public API → REST
```
