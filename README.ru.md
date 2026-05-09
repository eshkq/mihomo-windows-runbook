[English](./README.md) · [Русский](#)
# Mihomo на Windows - ранбук

Запуск прокси-ядра Mihomo на Windows как фоновой службы. Приложения подключаются к локальному SOCKS5/HTTP прокси на `127.0.0.1:7890`. Системный трафик и игры идут напрямую - без прокси.

---

## Что получишь

- SOCKS5/HTTP прокси на `127.0.0.1:7890`
- Балансировка между нодами с автопереключением
- Гибкий роутинг по приложениям и доменам
- Веб-дашборд (Zashboard) на `http://127.0.0.1:9090/ui`
- Система и игры - напрямую, без прокси

---

## Требования

- Windows 10/11 x64
- Права администратора (только для установки службы)

---

## Установка

### 1. Создай папку

```
C:\mihomo\
```

### 2. Скачай Mihomo

```
https://github.com/MetaCubeX/mihomo/releases/latest
```

Скачай `mihomo-windows-amd64-vX.X.X.zip`, распакуй `mihomo.exe` в `C:\mihomo\`.

### 3. Добавь конфиг

Скопируй `config.yaml` из этого репозитория в `C:\mihomo\`. Открой и настрой ноды - два варианта:

**Вариант А - Ссылка подписки (рекомендуется)**

Вставь ссылку подписки:

```yaml
proxy-providers:
  my-subscription:
    url: "https://..."   # ← ссылка на подписку
```

Ноды загружаются и обновляются автоматически.

**Вариант Б - Ручное добавление VLESS ноды**

Раскомментируй нужный шаблон в секции `proxies:` и заполни поля. Два типа транспорта:

*xhttp + Reality* - современный транспорт, маскирует трафик под HTTP/2:

```yaml
proxies:
  - name: "Моя нода"
    type: vless
    server: ""              # ← IP или домен сервера
    port: 443
    uuid: ""                # ← UUID
    encryption: "none"
    network: xhttp
    tls: true
    alpn: [h2]
    servername: ""          # ← SNI (домен-прикрытие)
    client-fingerprint: chrome
    reality-opts:
      public-key: ""        # ← публичный ключ Reality
      short-id: ""          # ← short ID (может быть пустым)
    xhttp-opts:
      path: "/path"         # ← путь (задаётся на сервере)
      host: ""
      mode: packet-up
```

*tcp + Reality* - классический транспорт, проще в настройке:

```yaml
proxies:
  - name: "Моя нода"
    type: vless
    server: ""              # ← IP или домен сервера
    port: 443
    uuid: ""                # ← UUID
    encryption: "none"
    network: tcp
    tls: true
    servername: ""          # ← SNI (домен-прикрытие)
    client-fingerprint: chrome
    reality-opts:
      public-key: ""        # ← публичный ключ Reality
      short-id: ""          # ← short ID (может быть пустым)
```

После добавления ручных нод - добавь их имена в группы `Proxy` и `Auto` в `proxy-groups`.

### 4. Первый запуск (проверка)

Открой PowerShell в `C:\mihomo\`:

```powershell
.\mihomo.exe -d .
```

Подожди 5–10 секунд, открой: `http://127.0.0.1:9090/ui`

Убедись что ноды видны и Auto группа пингуется.

### 5. Установка как служба Windows (автозапуск)

**WinSW** запускает любой `.exe` как службу Windows.

1. Скачай `WinSW-x64.exe`: `https://github.com/winsw/winsw/releases/latest`
2. Положи в `C:\mihomo\`, переименуй в `mihomo-svc.exe`
3. Создай `mihomo-svc.xml`:

```xml
<service>
  <id>mihomo</id>
  <name>Mihomo Proxy</name>
  <description>Mihomo local proxy</description>
  <executable>C:\mihomo\mihomo.exe</executable>
  <arguments>-d C:\mihomo</arguments>
  <workingdirectory>C:\mihomo</workingdirectory>
  <startmode>Automatic</startmode>
  <log mode="none"/>
</service>
```

4. Открой PowerShell **от администратора**:

```powershell
cd C:\mihomo
.\mihomo-svc.exe install
.\mihomo-svc.exe start
```

```powershell
.\mihomo-svc.exe status    # статус
.\mihomo-svc.exe stop      # остановить
.\mihomo-svc.exe uninstall # удалить
```

---

## Настройка приложений

### Telegram

Настройки → Конфиденциальность и безопасность → Тип подключения → Использовать прокси:

- Тип: `SOCKS5`
- Сервер: `127.0.0.1`
- Порт: `7890`

### Браузер - FoxyProxy

FoxyProxy направляет через прокси только нужные сайты, остальное идёт напрямую.

1. Установи **FoxyProxy** из магазина расширений
2. Открой FoxyProxy → Proxies → Add:
   - Type: `SOCKS5`
   - Hostname: `127.0.0.1`
   - Port: `7890`
3. Перейди в **Patterns** → добавь URL-паттерны нужных сайтов
4. Установи режим **By Patterns**

Для простого глобального роутинга - режим **Proxy All**.

> Добавь exclude-паттерны для `127.0.0.*` и `localhost` чтобы локальный трафик не шёл через прокси.

### Браузер - Proxy SwitchyOmega (альтернатива)

Установи → создай профиль, тип `SOCKS5`, хост `127.0.0.1`, порт `7890`.

### Discord - discord-voice-proxy

Discord игнорирует системные настройки прокси для голосового трафика. [discord-voice-proxy](https://github.com/runetfreedom/discord-voice-proxy) заворачивает весь трафик Discord, включая голос, через SOCKS5 с помощью DLL-инъекции.

**Установка:**

1. Перейди на [страницу релизов](https://github.com/runetfreedom/discord-voice-proxy/releases/latest), скачай `DWrite.dll` и `force-proxy.dll`
2. Открой `%LocalAppData%\Discord` в Проводнике
3. Найди папку `app-X.X.XXXX` с последней версией, положи туда оба DLL файла
4. Создай в той же папке файл `proxy.txt`:

```
SOCKS5_PROXY_ADDRESS=127.0.0.1
SOCKS5_PROXY_PORT=7890
```

С авторизацией:

```
SOCKS5_PROXY_ADDRESS=127.0.0.1
SOCKS5_PROXY_PORT=7890
SOCKS5_PROXY_LOGIN=login
SOCKS5_PROXY_PASSWORD=password
```

5. Перезапусти Discord

> **После каждого обновления Discord:** создаётся новая папка `app-X.X.XXXX`. Скопируй DLL файлы и `proxy.txt` в новую папку и перезапусти Discord.

### curl / любой CLI инструмент

```bash
curl -x socks5://127.0.0.1:7890 https://ifconfig.me
```

---

## Дашборд

```
http://127.0.0.1:9090/ui
```

- Переключать ноды вручную
- Смотреть пинг и статус нод
- **Вкладка Connections** - все активные соединения в реальном времени: куда идёт трафик, какое правило сработало, какая группа, какой процесс. Незаменимо для отладки - если что-то идёт через прокси неожиданно, сразу видно какое правило поменять
- **Перезагрузка конфига** - после изменения `config.yaml` (добавил rule-set, поменял правило) нажми кнопку reload config в дашборде. Перезапускать службу не нужно - Mihomo применяет новый конфиг на лету

---

## Правила

### Как работают правила

Правила обрабатываются сверху вниз. Первое совпадение выигрывает. Каждое правило направляет трафик в группу или на `DIRECT`.

```yaml
- RULE-SET,youtube@domain,YouTube    # YouTube → группа YouTube
- RULE-SET,github@domain,GitHub      # GitHub → группа GitHub
- RULE-SET,refilter@domain,Proxy     # заблокированные домены → Proxy
- MATCH,Proxy                        # всё остальное → Proxy
```

Используй вкладку **Connections** в Zashboard чтобы видеть какое правило срабатывает для каждого соединения - это самый быстрый способ отладить роутинг.

### Где искать rule-sets

Основной источник - **MetaCubeX/meta-rules-dat**:

```
https://github.com/MetaCubeX/meta-rules-dat
```

Все доступные имена перечислены в README репо. Зная имя, URL строится по шаблону:

```
https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/<имя>.mrs
```

Популярные имена: `youtube`, `telegram`, `discord`, `github`, `google`, `spotify`, `reddit`, `twitch`, `netflix`, `openai`, `apple`, `microsoft`.

IP-based rule-sets (для сервисов где одних доменов недостаточно):

```
https://github.com/zxc-rv/zkeenip-rulesets
```

Подборка для сервисов часто ограниченных в России:

```
https://github.com/legiz-ru/mihomo-rule-sets
```

### Добавить конкретный домен или IP вручную

```yaml
rules:
  - DOMAIN,example.com,Proxy
  - DOMAIN-SUFFIX,example.com,Proxy      # домен + все поддомены
  - DOMAIN-KEYWORD,example,Proxy         # любой домен содержащий слово
  - IP-CIDR,1.2.3.0/24,DIRECT,no-resolve
```

### Добавить готовый rule-set (HTTP)

1. Добавь в `rule-providers`:

```yaml
rule-providers:
  netflix@domain:
    type: http
    format: mrs
    behavior: domain
    interval: 86400
    url: "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/netflix.mrs"
```

2. Добавь группу и подключи в `rules`:

```yaml
proxy-groups:
  - name: "Netflix"
    type: select
    proxies:
      - Auto
      - DIRECT

rules:
  - RULE-SET,netflix@domain,Netflix
```

После добавления - нажми reload config в Zashboard, перезапуск не нужен.

### Создать свой локальный список доменов

Вместо того чтобы прописывать домены по одному в `rules` - вынеси их в отдельный файл. Два формата на выбор:

**Вариант А - `domain` behavior (простой список)**

Файл `C:\mihomo\rules\my-domains.yaml`:

```yaml
payload:
  - example.com
  - another-site.com
  - subdomain.example.org
```

Файл - просто список доменов. Куда они идут (Proxy/DIRECT) задаётся в `rules`, не в файле - все домены из списка попадают в одну группу.

```yaml
rule-providers:
  my-domains@domain:
    type: file
    format: yaml
    behavior: domain
    path: ./rules/my-domains.yaml

rules:
  - RULE-SET,my-domains@domain,Proxy   # все домены из файла → Proxy
```

**Вариант Б - `classical` behavior (полные правила в каждой строке)**

Файл `C:\mihomo\rules\my-domains.yaml`:

```yaml
payload:
  - DOMAIN,example.com,Proxy
  - DOMAIN-SUFFIX,another-site.com,Proxy      # домен + все поддомены
  - DOMAIN-KEYWORD,keyword,DIRECT             # разное действие для каждой строки
  - IP-CIDR,1.2.3.0/24,DIRECT
```

Каждая строка - полное правило со своим действием. Можно смешивать DOMAIN, DOMAIN-SUFFIX, DOMAIN-KEYWORD и IP-CIDR в одном файле. Группа в `rules` всё равно указывается.

```yaml
rule-providers:
  my-domains@classical:
    type: file
    format: text
    behavior: classical
    path: ./rules/my-domains.yaml

rules:
  - RULE-SET,my-domains@classical,Proxy   # группа всё равно указывается
```

**Что выбрать:** `domain` проще когда все домены идут в одну группу. `classical` гибче - разные действия для разных записей, можно миксовать домены и IP в одном файле.

### OR правила - домен + IP одновременно

Некоторые сервисы требуют матчинг и по домену и по IP (Telegram, Google, Meta):

```yaml
- OR,((RULE-SET,telegram@domain),(RULE-SET,telegram@ipcidr,no-resolve)),Telegram
```

`no-resolve` - не делать DNS-запрос для соединений уже совпавших по IP.

---

## Опция: TUN-режим

> TUN перехватывает весь трафик на уровне сетевого интерфейса. Основные сценарии: приложения без поддержки прокси, и игры на инфраструктуре с плохой маршрутизацией в твоём регионе (например AWS) - можно пустить конкретный `.exe` через прокси без какой-либо настройки в самом приложении.

> **При активном TUN не нужны браузерные расширения (FoxyProxy, SwitchyOmega) и discord-voice-proxy.** Весь трафик перехватывается на уровне ОС до того как он дойдёт до любого приложения - роутинг полностью управляется правилами Mihomo по домену, IP или имени процесса. Достаточно настроить `rules` и больше ничего на стороне приложений делать не нужно.

### Дополнительно скачай

Скачай `wintun.dll` с `https://www.wintun.net/` (Download → `amd64`), положи рядом с `mihomo.exe`.

### Изменения в конфиге

**1. Включи TUN:**

```yaml
tun:
  enable: true
  stack: mixed
  dns-hijack:
    - any:53
  auto-route: true
  auto-detect-interface: true
```

**2. Включи DNS:**

```yaml
dns:
  enable: true
  nameserver:
    - 1.1.1.1
    - 8.8.8.8
```

**3. Добавь PROCESS-NAME правила в самое начало `rules`** (до любых RULE-SET):

```yaml
rules:
  # Игры на AWS или другой инфраструктуре с плохой маршрутизацией → через прокси
  - PROCESS-NAME,game-on-aws.exe,Proxy

  # Соревновательные игры на нормальных серверах → напрямую, без лишней задержки
  - PROCESS-NAME,cs2.exe,DIRECT
  - PROCESS-NAME,dota2.exe,DIRECT

  # ... остальные правила без изменений ...
  - MATCH,DIRECT    # ← изменить с MATCH,Proxy при TUN
```

**Почему DIRECT для некоторых игр:** даже при активном TUN роутинг игрового трафика через прокси добавляет задержку. Для игр на серверах с хорошей прямой маршрутизацией `DIRECT` даёт меньший и стабильный пинг. Используй Zashboard → Connections чтобы проверить куда идёт трафик игры и при необходимости скорректировать правила.

> Имя процесса: Диспетчер задач → Подробности → колонка Имя. Или смотри Zashboard → Connections.

---

## Опция: Блокировка рекламы

Добавь в `rule-providers`:

```yaml
  reject@domain:
    type: http
    format: mrs
    behavior: domain
    interval: 86400
    url: "https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/category-ads-all.mrs"
```

Добавь **первой строкой** в `rules`:

```yaml
  - RULE-SET,reject@domain,REJECT
```

---

## Обслуживание

### Обновление ядра Mihomo

```powershell
cd C:\mihomo
.\mihomo-svc.exe stop
# замени mihomo.exe на новую версию
.\mihomo-svc.exe start
```

### Обновление панели Zashboard

Zashboard → Settings → Update UI. Или вручную:

```powershell
cd C:\mihomo
.\mihomo-svc.exe stop
Remove-Item -Recurse -Force .\ui\
.\mihomo-svc.exe start
```

### Перезагрузка конфига без рестарта

После любых изменений в `config.yaml` - нажми кнопку **reload config** в Zashboard. Mihomo применяет новый конфиг сразу, без перезапуска службы и потери активных соединений.

Полный перезапуск службы нужен только при изменении базовых настроек - портов или TUN режима:

```powershell
cd C:\mihomo
.\mihomo-svc.exe restart
```

### Принудительное обновление подписок и rule-sets

Zashboard → Providers → кнопка обновления напротив провайдера.

---

## Структура директории

```
C:\mihomo\
  mihomo.exe
  mihomo-svc.exe       # WinSW обёртка
  mihomo-svc.xml       # WinSW конфиг
  config.yaml
  wintun.dll           # только для TUN-режима
  rules\
    my-domains.yaml    # локальные rule-sets (опционально)
  providers\
    subscription.yaml  # скачивается автоматически
  ui\                  # скачивается автоматически при первом запуске
```

---

## Как это работает

### Proxy-режим vs TUN-режим

```
Proxy-режим:  приложение → 127.0.0.1:7890 (явно) → правило → прокси/напрямую
TUN-режим:    приложение → wintun интерфейс (прозрачно) → правило → прокси/напрямую
```

В proxy-режиме через Mihomo идут только приложения с явной поддержкой SOCKS5. В TUN-режиме весь трафик перехватывается на уровне ОС - настройка на стороне приложения не нужна.

### Порядок обработки правил

```
PROCESS-NAME   ← высший приоритет (только TUN - должны стоять первыми)
RULE-SET       ← матчинг по доменам и IP
MATCH          ← ловит всё остальное (всегда последнее)
```

PROCESS-NAME правила должны стоять до RULE-SET. Если RULE-SET совпадёт раньше - правило процесса ниже никогда не будет достигнуто.

### DNS в TUN-режиме

Без DNS Mihomo видит только IP назначения. Правила `DOMAIN` и `DOMAIN-SUFFIX` не могут совпасть с IP. С `dns-hijack: any:53` Mihomo перехватывает все DNS-запросы и разрешает их сам - доменный роутинг работает корректно.

### Форматы rule-set

| Формат | Содержимое | Совпадает по |
|---|---|---|
| `domain` | Доменные имена | Имя хоста запроса |
| `ipcidr` | IP-диапазоны | IP назначения |
| `classical` | Смешанный (домены, IP, порты) | Зависит от типа |

`.mrs` - бинарный формат, быстрее загружается чем plain text. Для локальных файлов используй `.yaml` со списком `payload:`.

---

## Частые проблемы

**Zashboard не открывается** - проверь `.\mihomo-svc.exe status`.

**Ноды не подключаются** - проверь поля `server`, `uuid`, `public-key` в `config.yaml`.

**TUN не работает** - `wintun.dll` должен лежать в `C:\mihomo\`, служба должна быть запущена от администратора.

**Правило не срабатывает** - PROCESS-NAME правила должны стоять до RULE-SET. Открой Zashboard → Connections для диагностики в реальном времени.

**Пинг в игре выше чем без прокси** - добавь `.exe` игры в PROCESS-NAME с `DIRECT`. Проверь через Zashboard → Connections что трафик идёт напрямую.

**Голос Discord всё равно не через прокси** - проверь что DLL файлы в правильной папке `app-X.X.XXXX`. После обновления Discord папка меняется - скопируй файлы в новую.

**FoxyProxy направляет локальный трафик через прокси** - добавь exclude-паттерны для `127.0.0.*` и `localhost`.