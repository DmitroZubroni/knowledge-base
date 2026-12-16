# Сетевой фильтр — iptables / nftables

> **Теги:** #linux #network #iptables #nftables #firewall #security #конспект

> [!abstract] Связи
> [[main]] | [[main Linux]]

---

## 🔹 Netfilter

**Netfilter** — подсистема ядра, через которую проходит каждый пакет. `iptables` и `nftables` — две программы для управления её правилами; UFW и firewalld — обёртки над ними (базовые команды UFW — в [[5 Основы_безопасности]]).

```text
                    ┌──────────► INPUT ──► локальный процесс
входящий пакет ──► PREROUTING                    │
                    └──────────► FORWARD ──┐      ▼
                                           │   OUTPUT
                                           ▼      │
                                      POSTROUTING ◄┘ ──► в сеть
```

| Цепочка (hook) | Какие пакеты |
|----------------|-------------|
| `PREROUTING` | все входящие, до решения о маршруте (DNAT, проброс портов) |
| `INPUT` | адресованные этой машине |
| `FORWARD` | транзитные (роутер, Docker, Kubernetes) |
| `OUTPUT` | созданные локальными процессами |
| `POSTROUTING` | все исходящие (SNAT / MASQUERADE) |

| | iptables | nftables |
|--|----------|----------|
| Статус | legacy; в современных дистрибутивах `iptables` = `iptables-nft` (пишет в nftables) | современный стандарт (Debian 10+, RHEL 8+) |
| IPv4 / IPv6 | отдельно `iptables` и `ip6tables` | одна таблица `inet` для обоих |
| Применение изменений | правило за правилом | атомарно, весь файл сразу (`nft -f`) |

---

## 🔹 iptables: минимальный набор правил сервера

```bash
# 1. Сначала разрешающие правила
sudo iptables -A INPUT -i lo -j ACCEPT                                        # loopback — иначе ломаются локальные сервисы
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # ответы на наши соединения и текущая SSH-сессия
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A INPUT -p icmp -j ACCEPT

# 2. Только потом — политика по умолчанию
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP

# посмотреть с номерами и счётчиками
sudo iptables -L INPUT -n -v --line-numbers
```

> [!danger] Порядок важен
> Если первой командой поставить `iptables -P INPUT DROP` по SSH, пакеты текущей сессии начнут отбрасываться сразу — до того, как добавится правило `ESTABLISHED`. Сначала правила, потом политика. На удалённом сервере держи под рукой консоль провайдера.

> [!note] `-m state` → `-m conntrack`
> `-m state --state ...` — устаревший синтаксис, современный — `-m conntrack --ctstate ...`.

---

## 🔹 nftables: конфиг-файл

Правила удобнее держать в файле и применять атомарно — либо применяется весь набор, либо ничего:

```text
#!/usr/sbin/nft -f
# /etc/nftables.conf
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;

        iif "lo" accept
        ct state established,related accept
        ct state invalid drop

        tcp dport 22 accept
        tcp dport { 80, 443 } accept
        meta l4proto { icmp, ipv6-icmp } accept
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

```bash
sudo nft -c -f /etc/nftables.conf             # проверить синтаксис, не применяя
sudo nft -f /etc/nftables.conf                # применить атомарно
sudo systemctl enable --now nftables          # загружать при старте
sudo nft list ruleset                         # что сейчас действует

# разовое правило из командной строки
sudo nft add rule inet filter input tcp dport 8080 accept
```

---

## 🔹 Сохранение правил

| Инструмент | Как сохранить |
|-----------|---------------|
| iptables (Debian/Ubuntu) | `iptables-persistent`: `sudo netfilter-persistent save` |
| nftables | правила в `/etc/nftables.conf` + `systemctl enable nftables` |
| UFW / firewalld | сохраняют сами |

Правила, добавленные командами `iptables` / `nft add`, живут только до перезагрузки.

---

## 🔹 Docker и файрвол

Docker сам добавляет правила (цепочки `DOCKER`, `DOCKER-USER`) для проброса портов `-p`. Опубликованные порты обходят правила `INPUT` и UFW: трафик к контейнеру идёт через `FORWARD`.

- публикуй служебные порты только на localhost: `-p 127.0.0.1:5432:5432`
- собственные ограничения для контейнеров — в цепочке `DOCKER-USER`
- не делай `flush ruleset` / `iptables -F` на хосте с Docker — сломаешь сеть контейнеров (поможет `systemctl restart docker`)

---

## 🔹 Итог

```text
Шпаргалка firewall:
─────────────────────────────────────────
Netfilter: PREROUTING → INPUT / FORWARD → OUTPUT → POSTROUTING
iptables — legacy (часто это iptables-nft); nftables — современный
Базовый набор: lo, ESTABLISHED/RELATED, нужные порты, затем policy DROP
Сначала разрешающие правила, потом DROP — иначе потеряешь SSH
nftables: правила в файле, nft -c (проверка), nft -f (атомарно)
Правила из командной строки не переживают перезагрузку
Docker обходит INPUT/UFW → -p 127.0.0.1:... и DOCKER-USER
```
