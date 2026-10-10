<!-- Generated from the main repository. Edit the canonical docs file, not this Wiki page. -->

# BSDM-Proxy Wiki

Актуальная эксплуатационная база знаний для BSDM-Proxy **`1.0.0-rc.1`**.
Канонические тексты находятся в основном репозитории; Wiki предоставляет
структурированную навигацию и обновляется автоматически.

## Быстрый выбор

| Задача | Начать отсюда |
|---|---|
| Развернуть пилот | [Пилот на 100 пользователей](Pilot-100-Users) |
| Проверить зрелость функции | [Project status](Project-Status) |
| Понять архитектуру | [Architecture & design](Architecture-and-Design) |
| Настроить политики | [Security & policy](Security-and-Policy) |
| Подключить аналитику | [Analytics & detection](Analytics-and-Detection) |
| Эксплуатировать платформу | [Operations](Operations) |
| Найти любой документ | [Полный индекс](Documentation-Index) |

## Референсный пилот

| Параметр | Значение |
|---|---:|
| Пользователи | до 100 |
| Рекомендуемый хост | 12 vCPU / 24 GiB RAM / 200 GB NVMe |
| Сеть | 1 Gbit/s |
| Retention | до 5 суток |
| Не входит | DLP, reverse proxy, ICAP, ClamAV, HA |

Профиль является инженерной отправной точкой и требует собственного load test.
Подробности и критерии приёмки: [Pilot-100-Users](Pilot-100-Users).

## Рекомендуемый порядок

1. Прочитать [Project status](Project-Status) и ограничения функций.
2. Выполнить [пилотный runbook](Pilot-100-Users).
3. Закрыть [control-plane security](Control-Plane-Security) и CA lifecycle.
4. Проверить [backup/restore](Backup-and-Restore) и нагрузочный профиль.
5. Только после измерений переходить к HA или расширению модулей.

## Разделы

- [Начало работы и пилот](Getting-Started)
- [Архитектура и дизайн](Architecture-and-Design)
- [Безопасность и политики](Security-and-Policy)
- [Аналитика и detection](Analytics-and-Detection)
- [Эксплуатация](Operations)
- [Architecture Decision Records](ADR-Index)
- [История релизов](Release-History)

> Wiki — представление канонической документации, а не отдельный источник истины.
> Изменения вносятся в `docs/` и публикуются генератором.
