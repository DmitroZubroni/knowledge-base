# TLS / mTLS

> **Теги:** #networks #tls #mtls #https #security #конспект

> [!abstract] Связи
> [[main]] | [[main Internet Networks]]

---

## 🔹 Что даёт TLS

**TLS (Transport Layer Security)** — протокол поверх TCP (в QUIC — встроен), который даёт три гарантии:

| Гарантия | Что значит | Чем обеспечивается |
|----------|-----------|--------------------|
| **Конфиденциальность** | посредник видит только шум | симметричное шифрование (AES-GCM, ChaCha20-Poly1305) |
| **Целостность** | данные нельзя незаметно изменить | AEAD-шифры (шифрование + проверка) |
| **Аутентификация** | сервер — тот, за кого себя выдаёт | сертификат X.509 + подпись в handshake |

> [!note] SSL — устаревшее имя
> SSL 2.0/3.0 и TLS 1.0/1.1 запрещены (RFC 8996, 2021). Сейчас используются **TLS 1.2** (2008) и **TLS 1.3** (2018). Говорят «SSL-сертификат» по привычке — на деле это сертификат для TLS.

---

## 🔹 Handshake TLS 1.3

```text
Клиент                                          Сервер
  │── ClientHello ─────────────────────────────────►│
  │   версии, шифры, key_share (ECDHE),             │
  │   SNI = имя хоста, ALPN = [h2, http/1.1]        │
  │                                                 │
  │◄──────────────────────────────── ServerHello ───│
  │   key_share сервера                             │
  │   ── дальше всё уже зашифровано ──              │
  │   Certificate        (цепочка сертификатов)     │
  │   CertificateVerify  (подпись приватным ключом) │
  │   Finished                                      │
  │                                                 │
  │── Finished ────────────────────────────────────►│
  │══════════ HTTP-данные (зашифрованы) ═══════════│
```

- **1-RTT**: в TLS 1.2 нужно было 2 round-trip, в 1.3 — один
- **ECDHE** (Диффи — Хеллман на эллиптических кривых): обе стороны вычисляют общий ключ, сам ключ по сети не передаётся
- **Forward secrecy**: ключи сессии одноразовые — утечка приватного ключа сервера не раскрывает прошлый записанный трафик. В TLS 1.3 обмен ключами через RSA убран, поэтому forward secrecy есть всегда
- **SNI** (Server Name Indication) — имя хоста в ClientHello, чтобы на одном IP жили много сайтов. Передаётся открыто (шифрует его только ECH)
- **ALPN** — договорённость о протоколе приложения (`h2` = HTTP/2)
- **0-RTT** (resumption) — данные в первом же пакете при повторном подключении, но их можно переиграть (replay) → только для идемпотентных запросов

---

## 🔹 Сертификаты и цепочка доверия

```text
Root CA (самоподписанный, лежит в trust store ОС / браузера / JDK)
   │ подписывает
   ▼
Intermediate CA
   │ подписывает
   ▼
Leaf-сертификат: api.example.com  ← отдаёт сервер (вместе с intermediate)
```

Клиент проверяет:
1. Каждая подпись в цепочке верна и цепочка доходит до доверенного root
2. Сертификат не истёк (`notBefore` / `notAfter`)
3. Имя хоста есть в **SAN** (Subject Alternative Name); поле CN браузеры не смотрят
4. Сертификат не отозван (OCSP / CRL; сервер может приложить ответ OCSP сам — *OCSP stapling*)

| Формат | Что внутри | Где встречается |
|--------|-----------|-----------------|
| `.pem` / `.crt` | Base64 между `-----BEGIN ...-----` | Nginx, Linux, Spring Boot (PEM bundle) |
| `.der` | то же в бинарном виде | Windows, Java |
| `.p12` / `.pfx` | сертификат + приватный ключ, под паролем | Java keystore (PKCS12 — формат по умолчанию) |
| `.jks` | устаревший формат Java keystore | старые Java-проекты |

> [!tip] Keystore vs truststore (Java)
> **Keystore** — «кто я»: свой сертификат + приватный ключ. **Truststore** — «кому я верю»: сертификаты CA. JDK по умолчанию доверяет `$JAVA_HOME/lib/security/cacerts`.

---

## 🔹 mTLS — взаимная аутентификация

В обычном TLS сертификат предъявляет только сервер. В **mTLS** сервер дополнительно присылает `CertificateRequest`, и клиент тоже отвечает сертификатом + подписью.

```text
Обычный TLS:   клиент проверяет сервер
mTLS:          клиент проверяет сервер  +  сервер проверяет клиента
```

| Где используется | Зачем |
|-----------------|-------|
| Межсервисное общение (service-to-service) | сервис доказывает, кто он, без паролей и токенов |
| Service mesh (Istio, Linkerd) | sidecar-прокси делают mTLS автоматически, сертификаты ротируются сами |
| B2B / банковские API | партнёр получает клиентский сертификат вместо API-ключа |
| IoT-устройства | у каждого устройства свой сертификат |

> [!warning] mTLS — это аутентификация, не авторизация
> mTLS говорит, **кто** пришёл (из сертификата: SAN / subject). Что этому клиенту можно — решает приложение.

---

## 🔹 Spring Boot: HTTPS и mTLS

SSL bundles (Boot 3.1+) — один способ настроить сертификаты и для сервера, и для клиентов:

```yaml
spring:
  ssl:
    bundle:
      pem:
        server:
          keystore:
            certificate: "classpath:certs/server.crt"
            private-key: "classpath:certs/server.key"
          truststore:
            certificate: "classpath:certs/ca.crt"     # кому доверяем среди клиентов
        client:
          keystore:
            certificate: "classpath:certs/client.crt"
            private-key: "classpath:certs/client.key"
          truststore:
            certificate: "classpath:certs/ca.crt"

server:
  port: 8443
  ssl:
    bundle: "server"
    client-auth: need        # none — обычный TLS, want — по желанию, need — mTLS обязателен
```

Клиент с сертификатом для mTLS-вызова другого сервиса:

```java
@Configuration
class PaymentClientConfig {

    @Bean
    RestClient paymentClient(RestClient.Builder builder, RestClientSsl ssl) {
        return builder
                .baseUrl("https://payments.internal:8443")
                .apply(ssl.fromBundle("client"))   // свой сертификат + truststore
                .build();
    }
}
```

---

## 🔹 Команды для диагностики

```bash
# посмотреть цепочку и параметры соединения
openssl s_client -connect example.com:443 -servername example.com </dev/null

# срок действия и SAN сертификата сервера
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -ext subjectAltName

# разобрать сертификат из файла
openssl x509 -in server.crt -noout -text

# самоподписанный сертификат для локальной разработки
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout server.key -out server.crt -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost"

# mTLS-запрос через curl
curl --cert client.crt --key client.key --cacert ca.crt https://api.internal:8443/health

# импорт CA в truststore Java
keytool -importcert -alias corp-ca -file ca.crt -keystore truststore.p12 -storetype PKCS12
```

---

## 🔹 Типичные ошибки

| Симптом | Причина |
|---------|---------|
| `PKIX path building failed` (Java) | CA сервера нет в truststore, или сервер не отдаёт intermediate |
| `certificate has expired` | забыли продлить — ставь мониторинг сроков / автопродление (Let's Encrypt, cert-manager) |
| `hostname mismatch` / `No subject alternative names` | имени, по которому обращаемся, нет в SAN |
| В браузере работает, в Java/curl — нет | браузер сам докачал intermediate; другие клиенты так не умеют → настрой полную цепочку на сервере |
| `bad certificate` при mTLS | клиент не прислал сертификат или его CA нет в truststore сервера |

### ❌ Отключать проверку сертификатов

```java
// ❌ TrustManager, который доверяет всем, — то же самое, что HTTP без TLS:
// любой MITM подставит свой сертификат
// ✅ добавь нужный CA в truststore (SSL bundle / keytool)
```

То же касается `curl -k` / `--insecure` в скриптах и `verify=False` в Python.

---

## 🔹 Итог

```text
Шпаргалка TLS:
─────────────────────────────────────────
HTTPS = HTTP + TLS; версии — только 1.2 и 1.3
TLS 1.3: 1-RTT handshake, ECDHE → forward secrecy всегда
Сертификат: leaf → intermediate → root (trust store)
Проверка: подписи, срок, SAN = hostname, отзыв (OCSP)
SNI — имя хоста в ClientHello; ALPN — выбор h2/http1.1
mTLS: клиент тоже предъявляет сертификат → service-to-service, mesh
Java: keystore (кто я) / truststore (кому верю); Boot — SSL bundles
TLS обычно терминируют на Ingress / Nginx / LB
Никогда не отключай проверку сертификатов
```
