# Визуальный подбор в web и Mini App

Профиль для продукта, где человек рассматривает предложения, выбирает жестом или эквивалентным действием, читает подробности и отправляет запрос. Это профиль требований, не генератор приложения и не готовый дизайн.

## Состав

Подключите [модуль подбора](../standards/ui/discovery-interface/standard.md) и выберите правила по реальному сценарию:

- [interface.content-first](../standards/ui/discovery-interface/rules/content-first.md) — Первый экран: содержание и решение.
- [interface.continuous-detail](../standards/ui/discovery-interface/rules/continuous-detail.md) — Подробности как продолжение страницы.
- [interface.cross-input-gestures](../standards/ui/discovery-interface/rules/cross-input-gestures.md) — Жесты на сенсоре, мыши и клавиатуре.
- [interface.host-safe-viewport](../standards/ui/discovery-interface/rules/host-safe-viewport.md) — Полный экран и безопасные области приложения.
- [interface.filter-commit](../standards/ui/discovery-interface/rules/filter-commit.md) — Отдельный фильтр и явное применение.
- [interface.media-preload](../standards/ui/discovery-interface/rules/media-preload.md) — Качество фото и очередь предзагрузки.
- [interface.live-recommendations](../standards/ui/discovery-interface/rules/live-recommendations.md) — Актуальная выдача без скачков при пересчете.
- [interface.discovery-outcomes](../standards/ui/discovery-interface/rules/discovery-outcomes.md) — Формы и завершение подбора без тупика.
- [interface.journey-measurement](../standards/ui/discovery-interface/rules/journey-measurement.md) — Метрики пути с определенным смыслом событий.

Дополнительно: [состояния frontend](../standards/frontend/next/rules/states.md), [идемпотентность](../standards/api/openapi-modular/rules/idempotency.md), [поправки как проверки](../standards/agent/base/rules/feedback-regression.md) и [регрессия](../standards/testing/tdd-strict/rules/regression.md). Выберите безопасность, правила персональных данных и backend по фактическому стеку; этот профиль не требует Next.js или конкретной базы.

## Решения проекта

До реализации зафиксируйте набор первого экрана, карту жестов и альтернатив, направления прокрутки, отдельные экраны, доступные хосты, словарь событий, договоренность о свежести и бюджет изображений. Образец — [кейс Adventure Discover](../../docs/cases/adventure-discover-interface.md), а не универсальный набор туристических текстов.

Полноэкранное содержание не обязано получать общую шапку, логотип и постоянную панель действий. Если они нужны в других частях приложения, применяйте соответствующие правила там. Отдельный фильтр имеет выход; непрерывные подробности не становятся диалогом только ради кнопки закрытия.

## Приемка и версия

Заполните [матрицу](../../templates/discovery-acceptance.md) на конкретной ревизии приложения. Укажите полный commit корпуса и выбранные ID. Зафиксируйте реальные устройства, хосты и способы ввода, выполненные проверки и непроверенные условия. Смена документации не обновляет работающие проекты автоматически и не доказывает рост продаж.
