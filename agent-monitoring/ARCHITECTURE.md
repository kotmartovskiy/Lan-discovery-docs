# LAN Discovery Agent Monitoring — архитектура

## Компоненты

1. Существующий LAN Discovery на Orange Pi продолжает обнаруживать все сетевые устройства.
2. Resident Agent на управляемых устройствах хранит UUID, собирает/переиспользует health state и отправляет heartbeat.
3. Coordinator API — HTTP API каждого серверного агента, локальный SQLite registry.
4. Windows Monitor — отдельный Tkinter-клиент, отображающий записи реестра.
5. Android peer agent — Kotlin library с WorkManager; не поднимает постоянный HTTP listener.

## Реестр и статусы

SQLite keyed by UUID:
- agents — идентичность, состояние, last_seen, priority;
- agent_addresses — история IP/MAC.

Статус вычисляется по last_seen и health_status. Индивидуальный OFFLINE timeout: max(configured timeout, 3 * heartbeat_interval_sec). Linux/Windows: 60/180 секунд. Android: 900/2700 секунд.

## Discovery и coordinator

Серверные узлы отправляют UDP broadcast beacon на порт 37654. Beacon содержит UUID, имя, порт API и priority. Каждый серверный узел:
- принимает heartbeat на TCP 8766;
- хранит собственную запись в SQLite;
- реплицирует heartbeat известным peers с coordinator_capable=true;
- не отправляет HTTP heartbeat на Android peer-only узлы;
- выбирает предпочтительного координатора по минимальной паре (priority, UUID).

Orange Pi priority 10, Eng 20, Lenovo 30, Android peer 40. При разделении сети возможны несколько локальных координаторов: это не консенсусный кластер. После восстановления связи свежие состояния сходятся, но пропущенная во время изоляции история не восстанавливается.

UDP broadcast не пересекает маршрутизаторы/VLAN/VPN. Для таких сегментов нужны статические peer URLs.

## Протокол

- UDP beacon: 37654.
- HTTP API: TCP 8766.
- POST /v1/heartbeat.
- GET /v1/agents.
- GET /v1/agents/{uuid}.
- GET /v1/health.

Протокол plain HTTP/UDP без аутентификации и шифрования. allowed_subnets и host firewall ограничивают доступ доверенной домашней LAN. Не публиковать порты в Интернет.

## Health providers

- Orange Pi: GET http://127.0.0.1:8080/api/health.
- Eng: journalctl -u eng-health-check.service --grep=ENG_HEALTH; используется существующий timer.
- Lenovo: лёгкие системные показатели.
- Android: WorkManager раз в 15 минут; battery/storage; coordinator_capable=false.

## Android runtime

Android хранит UUID в app-private SharedPreferences. WorkManager выполняет initial one-shot и периодический запуск с интервалом 15 минут и constraint NetworkType.CONNECTED. При отсутствии IPv4 в разрешённой домашней подсети worker фиксирует outside_home_lan и не отправляет broadcast. На домашней сети он отправляет beacon, слушает серверные peers до 10 секунд и отправляет heartbeat на TCP 8766.

Android не держит foreground service, постоянный wake lock или HTTP listener. UI можно закрыть; WorkManager продолжает работу. Doze и OEM могут задерживать запуск; force-stop прекращает работу до повторного запуска приложения. Android не coordinator-capable в battery-saving профиле.

## Windows Monitor

Монитор подключается к локальному API Lenovo и при наличии выбирает текущего координатора. Резидентный агент работает независимо от окна. UI — компактная прозрачная капсула без фоновой плашки, с тонким контуром и объёмными сферами; сфера показывает последний октет IPv4. Видимое меню позволяет включать и убирать зарегистрированные агентами устройства из панели. Карточка по щелчку показывает имя, полный IP, MAC, тип, платформу, версию, время heartbeat и состояние. Отдельная строка «Проблемы:» содержит только краткий health_summary; сырые health_details/JSON не выводятся.
