# Практическая работа №6, часть 2. Мониторинг, журналирование и контроль работоспособности

Стенд наблюдения за учебным HTTP-сервисом: Nginx → Blackbox Exporter → Prometheus → Grafana + Alertmanager.

## Архитектура стенда

```
Пользователь ──► app (Nginx, :8080)
                      ▲
Prometheus (:9090) ──┤  каждые 5s опрашивает
       │              Blackbox Exporter (:9115) ──► HTTP-проверка app
       ├─► Alertmanager (:9093) — принимает активные alerts
Grafana (:3000) ──► визуализирует метрику probe_success из Prometheus
```

| Сервис | Назначение |
|---|---|
| app (Nginx) | Учебное приложение, http://localhost:8080 |
| Blackbox Exporter | Внешняя HTTP-проверка приложения, метрика probe_success |
| Prometheus | Сбор метрик (scrape_interval: 5s), вычисление alerting rule |
| Grafana | Дашборд с панелью probe_success |
| Alertmanager | Приём и отображение активных тревог |

## Запуск (WSL 2, Docker + Docker Compose)

```bash
cd ~/devops-practice6-part2
docker compose up -d
docker compose ps
```

Интерфейсы: приложение http://localhost:8080 · Prometheus http://localhost:9090 · Alertmanager http://localhost:9093 · Grafana http://localhost:3000 (admin / devops).

## Проверка

```bash
curl http://localhost:8080                  # HTTP 200
curl http://localhost:8080/not-found        # HTTP 404
docker compose logs --tail=30 app           # журналы
```

В Prometheus (Graph): `probe_success{job="blackbox-http"}` → 1 при работающем сервисе. Status → Targets: job blackbox-http = UP.

## Учебный инцидент

```bash
docker stop devops-monitor-app    # отказ: probe_success 0, alert pending → firing
# наблюдение: Prometheus → Alerts, Alertmanager, Grafana
# диагностика: docker compose ps && docker compose logs --tail=50 app && curl -I http://localhost:8080
docker start devops-monitor-app   # восстановление: probe_success 1, alert inactive
```

Полный разбор инцидента — в REPORT.md.

## Остановка

```bash
docker compose down      # том Grafana сохраняется
docker compose down -v   # полное удаление учебных данных
```
