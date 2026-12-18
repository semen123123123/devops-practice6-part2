# Отчёт по практической работе №6, часть 2

Дата выполнения: 18.12.2026. Среда: Ubuntu в WSL 2, Docker + Docker Compose.

## 1. Схема стенда

Пользователь → app (Nginx :8080). Мониторинг: Prometheus → Blackbox Exporter → HTTP-проверка app. Визуализация: Grafana → Prometheus. Тревоги: Prometheus → Alertmanager.

## 2. Файлы конфигурации

compose.yaml, monitoring/prometheus.yml, monitoring/blackbox.yml, monitoring/alerts.yml, monitoring/alertmanager.yml — в репозитории.

## 3. Состояние после запуска (docker compose ps)

```
NAME                  IMAGE                           STATUS          PORTS
devops-alertmanager   prom/alertmanager:latest        Up              0.0.0.0:9093->9093/tcp
devops-blackbox       prom/blackbox-exporter:latest   Up              0.0.0.0:9115->9115/tcp
devops-grafana        grafana/grafana:latest          Up              0.0.0.0:3000->3000/tcp
devops-monitor-app    nginx:alpine                    Up              0.0.0.0:8080->80/tcp
devops-prometheus     prom/prometheus:latest          Up              0.0.0.0:9090->9090/tcp
```

## 4. Журналы приложения

Успешный запрос (HTTP 200):
```
172.18.0.1 - - [18/Dec/2026:13:44:30 +0000] "GET / HTTP/1.1" 200 244 "-" "curl/8.5.0" "-"
```
Запрос отсутствующего пути (HTTP 404):
```
172.18.0.1 - - [18/Dec/2026:13:44:30 +0000] "GET /not-found HTTP/1.1" 404 154 "-" "curl/8.5.0" "-"
```
Строка журнала отвечает на вопрос «что произошло»: кто (IP), когда (время), какой запрос (GET /), с каким кодом ответа (200/404).

## 5. Prometheus

- Targets: job blackbox-http — UP.
- probe_success{job="blackbox-http"} = 1 при работающем приложении.

## 6. Grafana

Дашборд «Practice 6 Part 2», панель time series с запросом probe_success{job="blackbox-http"}. Источник данных: Prometheus (http://prometheus:9090).

## 7. Состояние alert до сбоя

ApplicationUnavailable — не firing, в Alertmanager активных alerts нет.

## 8. Учебный инцидент

Команда: docker stop devops-monitor-app. Через 20–30 секунд:
- probe_success = 0;
- Prometheus → Alerts: ApplicationUnavailable перешёл из pending в firing;
- Alertmanager: появился активный alert «Учебное приложение недоступно»;
- Grafana: на панели видно падение значения с 1 до 0.

## 9. Диагностика

```
docker compose ps        # контейнер app остановлен (Exited)
docker compose logs --tail=50 app
curl -I http://localhost:8080   # нет ответа
```

Вывод: сервис недоступен, потому что контейнер app остановлен.

## 10. Восстановление

Команда: docker start devops-monitor-app. Проверка: curl вернул HTTP 200, probe_success = 1, alert — inactive, активных alerts в Alertmanager — 0.

## 11. Таблица разбора инцидента

| Поле | Значение |
|---|---|
| Время начала | 18.12.2026, остановка контейнера app |
| Симптом | HTTP-сервис недоступен; probe_success = 0 |
| Сигнал | Alert ApplicationUnavailable → firing, виден в Alertmanager |
| Диагностика | docker compose ps, docker compose logs, curl |
| Причина | Контейнер app остановлен в рамках учебной проверки |
| Действие | docker start devops-monitor-app |
| Проверка восстановления | probe_success = 1, alert inactive, HTTP 200 |

## 12. Ответы на контрольные вопросы

1. Чем журнал отличается от метрики? Журнал — текстовые события «что произошло» (запрос, время, код ответа). Метрика — числовой показатель во времени, по нему удобно смотреть тенденцию.
2. Зачем уровни DEBUG, INFO, WARN, ERROR? Чтобы разделять сообщения по важности и фильтровать шум: DEBUG — отладка, INFO — штатные события, WARN — подозрительно, ERROR — ошибки.
3. Что делает docker compose logs? Показывает журналы контейнеров сервиса (опции: --tail=N последние строки, --since=2m за период, -f в реальном времени).
4. Что такое временной ряд (time series)? Последовательность значений одной метрики с временными метками и набором меток (labels).
5. Роль Prometheus? Регулярно собирает метрики с целей (scrape), хранит их, вычисляет alerting rules и отправляет тревоги в Alertmanager.
6. Зачем Blackbox Exporter? Выполняет внешнюю проверку сервиса «как пользователь» (HTTP-запрос) и отдаёт результат в метриках, например probe_success.
7. probe_success = 1 и 0? 1 — проверка успешна (HTTP 2xx), 0 — проверка неуспешна, сервис недоступен.
8. Что такое scrape_interval? Интервал, с которым Prometheus опрашивает цели (у нас 5s).
9. Что делает Grafana и откуда данные? Визуализирует метрики в дашбордах; получает данные из источника данных — Prometheus.
10. Что такое alerting rule? Условие на метрике, при выполнении которого Prometheus формирует тревогу (наша: probe_success == 0).
11. Зачем for: 20s? Условие должно держаться истинным не менее 20 секунд — защита от ложных срабатываний на краткий сбой.
12. pending vs firing? pending — условие истинно, но длительность for ещё не набрана; firing — правило сработало полностью, тревога активна.
13. Роль Alertmanager? Принимает активные alerts от Prometheus, группирует, глушит и маршрутизирует оповещения; в учебном стенде показывает их состояние.
14. Признаки диагностики сбоя? docker compose ps (контейнер Exited), журналы app, curl без ответа, probe_success = 0, firing alert.
15. Как проверить восстановление? curl возвращает HTTP 200, probe_success = 1, alert inactive, в Alertmanager 0 активных тревог.
16. Почему одного мониторинга без журналов недостаточно? Метрика говорит ЧТО случилось (упало до 0), но не ПОЧЕМУ — причину ищут в журналах.
17. Что фиксируется в отчёте об инциденте? Время начала, симптом, сигнал тревоги, шаги диагностики, причина, действие по восстановлению, подтверждение восстановления.
