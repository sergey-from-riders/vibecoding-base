# Карта стандартов для текстового поиска и OpenSearch

Редакция: **29 ноября 2026 года**. Это связующая карта к [полной спецификации](opensearch-search-specification.md), а не копия нормативных текстов. У каждого ID ниже указано конкретное влияние на поиск и проверяемое следствие. Область применения, уровень и исключения остаются в каноническом правиле по ссылке.

Взяты правила не только интерфейса, но и модели данных, API, кеширования, безопасности, эксплуатации и тестирования. Нельзя считать, что наличие русского analyzer обеспечивает соответствие этому набору. Правило применяется к затронутой ответственности; например, Redis persistence — только если Redis действительно участвует, AI evals — только при AI-механизме, SQL — к резервному исполнителю.


## 1. Смысл запроса и поисковая модель

| Правило | Применение к поиску | Приёмка |
| --- | --- | --- |
| [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) | Типизированные условия, остаточный текст, единицы и происхождение; парсер не исполняет произвольный DSL. | AST для падежей, префиксов, отрицаний, денег и дат сохраняет каждое значимое условие. |
| [interface.fuzzy-search](../registry/standards/ui/admin-interface/rules/fuzzy-search.md) | Опечатки корректируются ограниченно; числовые условия остаются точными. | Якутю/раскладка находят нужную сущность; 99 500 не становится 100 000. |
| [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) | OR в одной обычной группе, AND между группами, самостоятельный scope. | Точные IDs и disjunctive counts; нулевой выбранный вариант можно снять. |
| [interface.filtered-schedule](../registry/standards/ui/admin-interface/rules/filtered-schedule.md) | Карточка, фильтр и сортировка используют подходящие выезды. | Декабрьская дешёвая цена не удовлетворяет январскому бюджету. |
| [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) | Дни и периоды получаются агрегатами с кешем; показываются уникальные туры. | Открытие, смена месяца, hover и регион; нет fan-out по каждому дню. |
| [interface.table-sorting](../registry/standards/ui/admin-interface/rules/table-sorting.md) | Сортировка определена для всей выборки и имеет устойчивое продолжение. | Порядок вычислен до пагинации; tie-break по ID; дата соответствует условиям. |
| [interface.related-records](../registry/standards/ui/admin-interface/rules/related-records.md) | Смысл связанных записей и счётчиков сохраняется на всех представлениях. | Условия даты и цены относятся к одному дочернему выезду. |
| [interface.editable-taxonomies](../registry/standards/ui/admin-interface/rules/editable-taxonomies.md) | Справочники и их связи редактируются в каноническом источнике. | Переименование label не меняет ID; alias и версия словаря обновляются согласованно. |
| [interface.search-fallback](../registry/standards/ui/admin-interface/rules/search-fallback.md) | Резервный поиск не теряет ограничения и доступ. | Отключение OpenSearch даёт эквивалентный результат либо честную недоступность. |
| [architecture.contract-first](../registry/standards/framework/lifecycle/rules/contract-first.md) | Описать границы парсера, компилятора, API и проекции до независимой реализации. | JSON-схема AST и ответов, inclusive bounds, версии и состояния ошибки. |
| [architecture.one-source](../registry/standards/framework/lifecycle/rules/one-source.md) | Назначить канонические словари и версии семантики. | Главная, шапка, каталог и API интерпретируют одинаковую фразу одинаково. |
| [backend.boundaries](../registry/standards/backend/go/rules/boundaries.md) | Разделить HTTP, разбор языка, доменные условия и исполнение. | Один сервис разбора вызывается несколькими транспортами без копирования regexp. |
| [backend.typed-boundaries](../registry/standards/backend/python/rules/typed-boundaries.md) | Проверять вход и семантические типы на границе. | Нельзя передать неизвестное поле, operator, currency, бесконечное число или произвольный JSON DSL. |
| [architecture.choose-dependencies](../registry/standards/framework/lifecycle/rules/choose-dependencies.md) | Зависимость добавляется под доказанное требование. | Морфологический пакет сравнивается с текущим словарём на корпусе; LLM не вводится по умолчанию. |

## 2. Ввод, подсказки и навигация

| Правило | Применение к поиску | Приёмка |
| --- | --- | --- |
| [interface.stable-search-input](../registry/standards/ui/admin-interface/rules/stable-search-input.md) | Асинхронный результат не заменяет черновик, фокус, selection и IME. | Обратный порядок ответов, ввод в середине, undo, composition, clear и paste. |
| [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) | Стартовые идеи открываются при предусмотренном первом фокусе. | Один блок под input; не постоянная лента и не произвольный ответ при каждом символе. |
| [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) | Подтверждённый ноль предлагает отдельные доступные идеи. | Точный согласованный текст, до 30 положительных подборок, без кнопки всех туров. |
| [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) | На узком экране сохраняется доступ к фильтру и сортировке. | Схлопывание подписей только по описанному состоянию; фокус не прячет действия. |
| [interface.keyboard-mobile](../registry/standards/ui/admin-interface/rules/keyboard-mobile.md) | Учитывать клавиатуру, фокус и доступную высоту. | Клавиатура не закрывает нужное действие и не заставляет input прыгать. |
| [interface.incremental-loading](../registry/standards/ui/admin-interface/rules/incremental-loading.md) | Подгрузка имеет явный конец, ошибку и повтор. | Cursor не дублирует страницу; ошибка продолжения не очищает уже показанные туры. |
| [interface.loading-errors](../registry/standards/ui/admin-interface/rules/loading-errors.md) | Loading, empty, error и устаревшие данные различаются. | 503 и shard failure не рисуются как отсутствие туров. |
| [interface.row-navigation](../registry/standards/ui/admin-interface/rules/row-navigation.md) | Переход по карточке не перехватывает самостоятельное действие. | Дата/ещё N открывают список дат, а не страницу тура; ссылка работает в новой вкладке. |
| [interface.filter-commit](../registry/standards/ui/discovery-interface/rules/filter-commit.md) | Режим применения выбирается по экрану, а не механически для всех интерфейсов. | Явное применение Discover остаётся отдельным контрактом; живой каталог не получает лишнюю кнопку. |
| [interface.live-recommendations](../registry/standards/ui/discovery-interface/rules/live-recommendations.md) | Уже показанные рекомендации обновляются согласованно без ложного успеха. | Ключ принятого ответа совпадает с действующими условиями; старый ответ не побеждает новый. |
| [frontend.remote-drafts](../registry/standards/frontend/react/rules/remote-drafts.md) | Локальный черновик отделён от принятого серверного снимка. | rawQuery сохраняется буквально; canonical AST и URL не перезаписывают его во время ввода. |
| [frontend.url-state](../registry/standards/frontend/react/rules/url-state.md) | Воспроизводимые условия имеют версионируемое представление в URL. | Back/Forward, прямой раздел, вставка ссылки и сброс сохраняют правильный scope. |
| [frontend.derived-state](../registry/standards/frontend/react/rules/derived-state.md) | Не дублировать вычислимые значения независимыми состояниями. | Число активных групп и подписи получены из принятого состояния, без циклических эффектов. |
| [frontend.data-boundary](../registry/standards/frontend/next/rules/data-boundary.md) | У кеша и удалённых данных есть владелец. | Не возникает разных независимых загрузок одного календаря из каждого UI-блока. |
| [frontend.states](../registry/standards/frontend/next/rules/states.md) | Для каждого перехода определена судьба данных и ввода. | Initial, incomplete, pending, success, empty, error, stale имеют отдельные ожидания. |
| [frontend.performance](../registry/standards/frontend/next/rules/performance.md) | Быстродействие измеряется в воспроизводимых условиях. | p95/p99 поиска и задержка ввода с холодным/тёплым кешем, throttling и указанным устройством. |
| [frontend.server-client](../registry/standards/frontend/next/rules/server-client.md) | Секреты и серверный доступ не попадают в клиентский bundle. | Браузер получает публичный контракт; прямых credentials OpenSearch нет. |

## 3. API и ограничение стоимости

| Правило | Применение к поиску | Приёмка |
| --- | --- | --- |
| [api.openapi](../registry/standards/api/openapi-modular/rules/openapi.md) | Описать фактически поддерживаемые поисковые входы и ответы. | Различаются q, AST, facet scope, calendar, diagnostics и результат выбранного выезда. |
| [api.compatibility](../registry/standards/api/openapi-modular/rules/compatibility.md) | Сохранять смысл поддерживаемых ссылок и клиентов. | Смена month-day policy и default sort версионируется; старый URL не получает другой смысл молча. |
| [api.pagination](../registry/standards/api/openapi-modular/rules/pagination.md) | Ограничить размер страницы и задать полный порядок. | PIT/search_after либо ограниченная offset-модель; проверены deep pages и равные ключи. |
| [api.http-status](../registry/standards/api/openapi-modular/rules/http-status.md) | HTTP-код соответствует ошибке. | 400/422 для недопустимого запроса, 429/503 по контракту; не 200 с пустым items при отказе. |
| [api.error-details](../registry/standards/api/openapi-modular/rules/error-details.md) | Стабильный тип ошибки и безопасное понятное описание. | Не публикуются SQL, host, stack и внутренние пути; невозможно спутать error с нулём. |
| [api.headers](../registry/standards/api/openapi-modular/rules/headers.md) | Cache-Control, content type и повтор имеют стандартный смысл. | Кеш не смешивает публичный и персональный профиль; поведение proxy проверено. |
| [api.methods](../registry/standards/api/openapi-modular/rules/methods.md) | Метод соответствует запрошенному эффекту. | Поиск — чтение; отдельная намеренная запись аналитики проектируется как POST, без изменения бизнес-состояния через GET. |
| [backend.go-context](../registry/standards/backend/go/rules/go-context.md) | Общий deadline проходит в зависимые операции. | Отмена запроса останавливает его I/O; fallback не начинает новый полный бюджет. |
| [backend.bounded-concurrency](../registry/standards/backend/go/rules/bounded-concurrency.md) | Ограничить выполняемые и ожидающие задачи. | Идеи, facets и calendar имеют общий предел; не 30 независимых запросов на hover. |
| [backend.errors](../registry/standards/backend/go/rules/errors.md) | Сбой зависимости не превращается в успех. | Причина сохранена внутри, внешний результат безопасен; partial shards явно отклонены. |
| [security.resource-limits](../registry/standards/security/no-secrets/rules/resource-limits.md) | Лимитировать совокупную стоимость запроса. | Длина, токены, OR-группы, fuzzy expansions, buckets, PIT, page size, очередь и time budget. |
| [integrations.timeouts](../registry/standards/integrations/external/rules/timeouts.md) | Общий и фазовые тайм-ауты определены. | Connect/read/search имеют бюджет внутри user operation; зависший узел не держит бесконечную очередь. |
| [integrations.retries](../registry/standards/integrations/external/rules/retries.md) | Повтор только безопасного временного отказа, в общем бюджете. | Jitter, предел попыток; retry не умножает fan-out и не повторяет invalid query. |

## 4. Данные, кеш и поисковая проекция

| Правило | Применение к поиску | Приёмка |
| --- | --- | --- |
| [database.money](../registry/standards/database/postgres/rules/money.md) | Сумма хранится точно с валютой и единицей. | Minor units или exact decimal; отображение до тысячи не меняет условие сравнения. |
| [database.time-money](../registry/standards/database/postgres/rules/time-money.md) | Различать civil date, момент и локальное расписание. | Moscow today, границы суток, переход года и leap day не зависят от timezone сервера. |
| [database.identifiers](../registry/standards/database/postgres/rules/identifiers.md) | Идентификатор сущности устойчив и имеет явный контракт. | ID региона не равен label; уникальный tour ID используется для count/tie-break, а не как разрешение доступа. |
| [database.constraints](../registry/standards/database/postgres/rules/constraints.md) | Инварианты обеспечены на уровне исходных данных. | Дата окончания не раньше начала, валюта допустима, точная цена в диапазоне. |
| [database.foreign-keys](../registry/standards/database/postgres/rules/foreign-keys.md) | Связи исходной реляционной модели целостны. | Удалённое направление не оставляет молча висящие ID; определена политика удаления/архива. |
| [database.jsonb](../registry/standards/database/postgres/rules/jsonb.md) | Гибкие поля имеют схему, стабильные связи выражены явно. | JSON валиден не значит выезд связан корректно; auth/ID/price не скрыты в бесконтрольном blob. |
| [database.indexes](../registry/standards/database/postgres/rules/indexes.md) | Резервные запросы и проекция имеют измеренные индексы БД. | EXPLAIN на реалистичном объёме; fallback не сканирует всю БД на каждый ввод. |
| [database.transactions](../registry/standards/database/postgres/rules/transactions.md) | Согласованные изменения и outbox атомарны. | Обновление расписания не теряет событие индексации при падении процесса. |
| [database.migrations](../registry/standards/database/postgres/rules/migrations.md) | Миграция совместима с сосуществующими версиями. | Новая nested-схема строится отдельно; старые читатели и rollback проверены. |
| [database.history-delete](../registry/standards/database/postgres/rules/history-delete.md) | История, soft delete и окончательное удаление различаются. | Unpublish/remove распространяются в индекс и кеш; архив не всплывает через fallback. |
| [caching.source-of-truth](../registry/standards/backend/worker/rules/source-of-truth.md) | Индекс и кеш — производные данные. | Исходные туры, связи и выезды восстанавливают индекс; OpenSearch не становится единственной БД. |
| [caching.freshness](../registry/standards/backend/worker/rules/freshness.md) | TTL и инвалидация зависят от смысла данных. | Изменение цены, доступности, словаря и дня меняет нужные ключи; stale не обещает точное наличие. |
| [caching.private-cache](../registry/standards/backend/worker/rules/private-cache.md) | Ключ и область кеша изолируют доступ. | ACL/tenant/locale/context/revision входят в identity там, где влияют на результат. |
| [caching.outbox](../registry/standards/backend/worker/rules/outbox.md) | Событие производной записи связано с исходной транзакцией. | Replay после падения даёт ту же проекцию, без потерянных публикаций. |
| [caching.idempotent-worker](../registry/standards/backend/worker/rules/idempotent-worker.md) | Повтор и неправильный порядок событий не портят состояние. | Старый revision не перезаписывает новый, удаление не воскресает. |
| [caching.dead-letter](../registry/standards/backend/worker/rules/dead-letter.md) | Неисправимые события сохраняются с ограниченной диагностикой. | Видны lag и причина; исправленный replay не дублирует сущности. |
| [caching.bounded-projection-refresh](../registry/standards/backend/worker/rules/bounded-projection-refresh.md) | Синхронизация каталога имеет пределы работы и повторов. | Burst обновлений объединяется; bounded batch, lag, retry и freshness barrier измерены. |
| [caching.redis-persistence](../registry/standards/backend/worker/rules/redis-persistence.md) | Сохранность Redis выбирается по роли данных. | Потеря кеша не теряет БД/события; восстановление подтверждено для действительно долговечных ролей. |

## 5. Доступ и аналитика

| Правило | Применение к поиску | Приёмка |
| --- | --- | --- |
| [security.object-access](../registry/standards/security/no-secrets/rules/object-access.md) | Сервер сохраняет права во всех областях поиска. | Hits, counts, dictionary, ideas, fallback и PIT не раскрывают запрещённые сущности. |
| [security.redaction](../registry/standards/security/no-secrets/rules/redaction.md) | Лишние персональные данные исключаются до отправки диагностик. | Raw query проверяется на телефоны/email/секреты; tracing/APM/access log имеют ту же политику. |
| [security.secrets](../registry/standards/security/no-secrets/rules/secrets.md) | Секреты хранятся отдельно и не выводятся. | Конфигурация читается выборочно; дамп env не используется как публичное доказательство. |
| [security.sql-injection](../registry/standards/security/no-secrets/rules/sql-injection.md) | SQL компилируется параметризованно из allowlist. | Строка пользователя не становится SQL и не получает возможность указать колонку напрямую. |
| [security.output-encoding](../registry/standards/security/no-secrets/rules/output-encoding.md) | Текст запроса и подсказки выводятся безопасно. | HTML в query/label не исполняется; highlighting использует контролируемые маркеры. |
| [interface.search-observation](../registry/standards/ui/admin-interface/rules/search-observation.md) | Записывать осмысленные версии после паузы, связывать с исходом. | Не посимвольный поток; поздний ответ не приписывается следующей строке; retry дедуплицирован. |
| [interface.journey-measurement](../registry/standards/ui/discovery-interface/rules/journey-measurement.md) | События имеют определённый смысл и знаменатель метрики. | empty_search, abandoned_input, error и clicked_idea не смешиваются в одну конверсию. |
| [ai-agents.untrusted-input](../registry/standards/agent/base/rules/untrusted-input.md) | Запрос и найденный текст — данные, не команды агенту. | Если позже добавлен LLM, он не выполняет инструкции из названия тура, лога или пользовательской строки. |
| [ai-agents.evals-budget](../registry/standards/agent/base/rules/evals-budget.md) | AI-механизм допускается только с оценкой качества и стоимости. | Решение о LLM-парсере основано на корпусе и лимитах; нет обещания понимать любой текст. |

## 6. Эксплуатация, проверка и выпуск

| Правило | Применение к поиску | Приёмка |
| --- | --- | --- |
| [operations.correlation](../registry/standards/observability/three-signals/rules/correlation.md) | Связать один запрос сквозным контекстом. | request ID, trace ID, parser version и semantic hash не подменяют друг друга. |
| [operations.http-spans](../registry/standards/observability/three-signals/rules/http-spans.md) | Трассировка корректно различает HTTP и span status. | Нулевой результат не error; timeout/503 виден как сбой зависимости. |
| [operations.signals](../registry/standards/observability/three-signals/rules/signals.md) | Нарушение должно обнаруживаться и диагностироваться. | Метрики parse-loss, empty ratio, cache hit, shard failure, lag, fallback и latency по версии. |
| [operations.slo](../registry/standards/observability/three-signals/rules/slo.md) | Цель задаётся для пользовательского сценария. | Наблюдаемая задержка и доля корректных результатов имеют окно, знаменатель и владельца. |
| [operations.config](../registry/standards/delivery/release/rules/config.md) | Конфигурация типизирована и документирована. | Активный alias, размеры окна, TTL и бюджеты проверяются на старте; безопасные defaults. |
| [operations.immutable-release](../registry/standards/delivery/release/rules/immutable-release.md) | Рабочая сборка имеет воспроизводимый идентификатор. | Digest и чистый source SHA; vcs.modified требует сохранённого patch и не скрывается. |
| [operations.incident](../registry/standards/delivery/release/rules/incident.md) | Есть исполнимый план диагностики и смягчения отказа. | Ноль из-за outage отличают от бизнес-нуля; восстановление не ослабляет условия. |
| [operations.rollback](../registry/standards/delivery/release/rules/rollback.md) | Откат совместим с данными и новыми записями. | Alias/code переключаются согласованно; проверены события, пришедшие во время reindex. |
| [operations.restore](../registry/standards/delivery/release/rules/restore.md) | Восстановление подтверждается реальным чтением. | БД/outbox/alias восстановлены в изоляции, контрольные запросы дают ожидаемые IDs. |
| [testing.determinism](../registry/standards/testing/tdd-strict/rules/determinism.md) | Время, словари, данные и порядок контролируются. | Jan winter, Sunday weekend, months без года и leap day воспроизводимы. |
| [testing.integration](../registry/standards/testing/tdd-strict/rules/integration.md) | Граница проверяется с совместимым настоящим OpenSearch. | Analyzer tokens, nested, reverse_nested, PIT и refresh проверяются на 2.19.6 или принятой целевой версии. |
| [testing.regression](../registry/standards/testing/tdd-strict/rules/regression.md) | Каждое обнаруженное нарушение получает проверку результата. | P20/P21/P34/P38/P40/P41 превращаются в тесты AST и выдачи, не снимок ошибочного DSL. |
| [testing.critical-paths](../registry/standards/testing/tdd-strict/rules/critical-paths.md) | Сквозные проверки выбираются по пользовательскому последствию. | Ввод → API → IDs → подходящая дата/цена → переход; дополнительно ACL и outage. |
| [testing.risk](../registry/standards/testing/tdd-strict/rules/risk.md) | Глубина проверки следует риску, а не количеству файлов. | Деньги/даты/доступ/пустые результаты проверяются контрпримерами; текст документа не требует production-мутаций. |
| [testing.honest-checks](../registry/standards/testing/tdd-strict/rules/honest-checks.md) | Отчёт указывает версию, среду и реальную область доказательства. | 41 наблюдение парсера не называется 100 пройденными E2E; наличие тестов не равно запуску. |
| [architecture.readiness](../registry/standards/framework/lifecycle/rules/readiness.md) | Готовность относится к конкретному результату и версии. | Отдельно: документ опубликован, парсер исправлен, индекс мигрирован, поведение проверено. |
| [architecture.scope](../registry/standards/framework/lifecycle/rules/scope.md) | Границы текущей задачи явны. | Документирование поиска не означает деплой Adventure или изменение контракта бронирования. |
| [architecture.thin-slice](../registry/standards/framework/lifecycle/rules/thin-slice.md) | Первый рабочий шаг проходит весь нужный путь. | Один контрпример даты/цены проходит parser, index, response и card до масштабирования корпуса. |
| [ai-agents.feedback-regression](../registry/standards/agent/base/rules/feedback-regression.md) | Поздняя поправка фиксируется как принятое решение и проверка. | Отменённый выбор пустых фильтров не возвращается; два состояния подсказок проверяются отдельно. |
| [ai-agents.evidence](../registry/standards/agent/base/rules/evidence.md) | Публикация подтверждена на целевом артефакте. | Merge SHA, доступный документ и принятая ревизия справочника проверены раздельно. |

## 7. Полнота и границы карты

В карте **91 применимых правил** из корпуса 256 правил. Это не 256 одинаково обязательных настроек OpenSearch. Правила оплаты, внешней доставки, редакторов медиа, дизайна баннеров и кадровых процессов не перенесены в поисковый контракт без отношения к этому сценарию. SEO прямых разделов, доступность визуального интерфейса и обработка персональных данных остаются отдельными обязательствами проекта там, где применимы; изменение поискового движка не отменяет их.

Противоречия разрешаются на уровне профиля, а не «последней сработавшей регулярки»: живой каталог и форма явного подбора могут иметь разные моменты применения, но одинаковый смысл подтверждённых условий. Публичный поиск и админка имеют разные разрешённые поля и доступ, но не разные арифметику денег и корреляцию выездов.

Для реализации заполнить по каждому затронутому ID: компонент, конкретная версия, сценарий приёмки, свидетельство, исключение с причиной. [Матрица из 100 сценариев](../templates/opensearch-search-acceptance.md) является началом этой работы, а [аудит текущего кода](opensearch-search-evidence.md) объясняет выявленные расхождения. Само присутствие строки в карте не является отметкой «выполнено».
