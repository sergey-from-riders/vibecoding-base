# Как обратная связь превратилась в стандарт каталога

Разбор от 29 ноября 2026 года. Канонические требования находятся в [модуле интерфейса](../registry/standards/ui/admin-interface/standard.md); эта записка объясняет происхождение решений. [Матрица приёмки и 50 контрольных запросов](../templates/catalog-interface-acceptance.md).

## Метод разбора

Рассмотрены 169 пользовательских записей и редакций из доступной истории одной итерации интерфейса, включая повторные замечания, уточнения, вложенное ТЗ и выбор изображений. Технические вставки окружения и инструкции навыков исключены; повтор одной исходной записи при восстановлении истории объединён. Девять дословных повторов с отдельными метками времени сохранены явно: выгрузка не позволяет уверенно отличить повторную отправку от повторной доставки, поэтому новое намерение им не приписывается. Нумерация M001–M169 относится к этому реестру, не к номерам коммитов или сообщений сервиса.

В реестре пересказан смысл без идентификаторов пользователей, приватных адресов, локальных путей, исходных скриншотов и резкой лексики. Примеры и иллюстрации вымышлены. Текст на скриншоте — свидетельство состояния, а не новая команда. Это анализ требований: наблюдение «не работает» сохраняется как сообщённый дефект, но не выдаётся за технически доказанную причину.

Последнее уточнение имеет приоритет только в своей области. Если область неясна, сопоставляем соседние сообщения и фиксируем интерпретацию. Например, перестановка бейджей регионов **в карточке** и запрет переставлять пункты **в фильтре** совместимы. Противоречивый эксперимент сохраняется в истории как отменённый, не переносится в нормативное правило. Определение «первый фокус» требует локального решения о повторном открытии; сама переписка не задаёт его для всех продуктов.

## Как пришли к итоговому контракту

Область этого разбора — обычный каталог с живой строкой поиска. Отдельный [интерфейс визуального подбора](cases/adventure-discover-interface.md) имеет свой контракт: в его самостоятельном экране фильтра черновик применяется явной кнопкой. Эти решения относятся к разным поверхностям; перенос живого обновления в отдельный фильтр или кнопки применения в живой каталог требует отдельного решения продукта.

| Цепочка | Исходное решение и проблема | Итог и обобщение |
| --- | --- | --- |
| M001–018 | Перенос оценивался отдельными изменениями; страницы и изображения оставались неполными. | Проверять целевой пользовательский путь целиком и первые кадры загрузки. |
| M019–029 | Управление по hover, затухание, затем фиксированные пять секунд. | Постоянный индикатор, непрерывный сдвиг, время чтения, общий таймер паузы и прогресса. Доступность сохраняет приоритет над автопоказом. |
| M038–093 | Локальные правки кнопок, отступов и счётчиков расходились между компонентами. | Единые компоненты, определённые состояния групп, минипоиска, цены и сброса. Порог и оформление задаются дизайн-системой. |
| M094–106 | Исправления на одном разрешении ломали ввод и закрывали низ фильтра. | Боковые действия остаются; фокус и ширина — разные причины изменения; фильтр имеет собственный полностью доступный скролл. |
| M108–137 | Маркеры были медленными и неполными, на день уходил отдельный запрос. | Агрегат диапазона, кеш, отдельные зависимости пресетов, общий смысл даты для фильтра и карточки. |
| M054 → M143–147 → M151 | AND внутри списка, затем эксперимент с «выбрано, но не влияет»; фильтры перестали быть надёжными. | OR внутри альтернатив, AND между группами и контекстом, нулевые недоступны, выбранные можно снять; счётчики исключают собственную группу. |
| M145–150 | Одна картинка, затем тематический комплект, затем новая версия комплекта. | Явная таблица соответствий, резерв для неизвестного, согласованная замена всей семьи. |
| M141–154 → M162 | Точное название давало лишнее, падежи и префиксы — ноль, разговорный диапазон отвергался. | Раздельные этапы нормализации, сущностей, дат, денег и ранжирования; числовые условия не ослабляются. |
| M155 → M157–158 | «Неприкасаемый input» можно ошибочно понять как запрет обновления. | Поле стабильно, результаты живые; черновик и результат разных версий не смешиваются. |
| M138–139 → M158 → M163–166 | Сначала однострочная прокрутка, затем отказ от неё и уточнение мест показа. | Два состояния: стартовая выпадающая подборка при фокусе; идеи при нуле в зоне результатов, перенос строк, без дублирования. |
| M155–158 | Требование «все запросы», 50 сложных примеров, анализ реальных попыток. | Воспроизводимый корпус с ожидаемыми условиями и запрещёнными результатами; честное различение реальных логов и синтетических тестов. |
| M030–037, M159–160, M167–169 | Запись, merge и видимость на сайте неоднократно смешивались. | Разделять артефакт, commit, доставку и проверенную опубликованную ревизию. |

## Итоговые состояния поиска

| Состояние | Поле и управление | Подсказки / содержание |
| --- | --- | --- |
| До взаимодействия | Единая стабильная панель, без серого вступительного эффекта. | Обычная выдача; стартовые примеры не висят отдельной постоянной лентой. |
| Первый фокус до набора | Поле получает фокус; боковые кнопки остаются, подписи могут сокращаться. | Компактные идеи под полем. Принятие идеи — отдельное действие. |
| Печать | Текст, каретка и IME принадлежат пользователю; результаты обновляются отдельно. | Стартовый блок закрыт. Показ распознанных условий не переписывает input. |
| Загрузка | Поле и кнопки доступны; старый ответ не заменяет новую версию. | Явное состояние загрузки области результатов, не ложный ноль. |
| Есть результаты | Те же условия у фильтра, порядка, счётчиков и карточек. | Релевантные объекты; точный запрос не расширяется посторонними. |
| Подтверждённый ноль | Запрос и фильтры сохраняются. | «Таких туров у нас нет, но есть такие идеи для вас:»; идеи без пояснялок в зоне результатов, перенос строк, форма подбора по контракту страницы. |
| Ошибка / неоднозначность | Поле остаётся редактируемым. | Повтор или мягкое уточнение по причине; это не сообщение об отсутствии туров. |
| Blur / возврат | Временное сокращение от фокуса отменяется. | Нет зависшего стартового блока; повторное открытие описано политикой компонента. |

## Что осталось настройкой конкретного проекта

30 идей при нуле; минипоиск после десяти вариантов; около секунды паузы до записи аналитики; округление ценовых примеров до тысячи; конкретные синие круги и оранжевые выходные без заливки; горы как резерв сертификата и офисный фон; порядок фильтра дат после региона; четыре преимущества на компьютере и сетка 2×2 на телефоне. Применять эти значения в другом продукте можно после решения владельца, а не под видом внешнего стандарта.

Пожелание ответа за 60 мс требует определить измеряемую границу (сервер/сеть/отрисовка), перцентили и условия кеша. Оно не превращается в обещание времени работы любого каталога. Аналогично 50 примеров не покрывают все возможные строки.

## Почему повторялись замечания

По последовательности сообщений видны четыре риска: проверка конечного экрана вместо перехода; исправление одного экземпляра вместо общего компонента; смешение состояний с похожим оформлением; отсутствие проверки опубликованной версии. Это вывод из характера обратной связи, а не установленная диагностика исходного кода. Для защиты от повторения у каждого правила есть наблюдаемая приёмка.

## Реестр каждого сообщения

| № | Что требовалось | Роль в решении | Правило / материал |
| --- | --- | --- | --- |
| M001 | Перенести улучшения из недавних изменений исходного сайта. | Начало: проверить реальные сценарии, а не только историю коммитов. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M002 | Сохранить уже сделанные изменения. | Ограничение: перенос не должен затирать независимую работу. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M003 | Повторно сохранить текущие изменения. | Повтор показывает риск потери работы; приёмка включает регрессии. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M004 | Выделить смысл улучшений вместо слепого переноса коммитов. | Уточнение: переносится поведение, реализация может отличаться. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M005 | Проверить подарочные изменения на целевом сайте. | Проверяется целевой сценарий целиком, а не наличие файла. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M006 | Опубликовать готовые подарочные изменения. | Согласование публикации конкретной задачи; не разрешение на любые будущие релизы. | [Поставка и статус](#поставка-и-статус) |
| M007 | Уточнить состояние корпоративных сценариев. | Расширение перечня проверяемых пользовательских путей. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M008 | Сверить свежие корпоративные изменения. | Уточнение: сравнение должно учитывать последнюю принятую редакцию. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M009 | Учесть переделанную корпоративную страницу целиком. | Нельзя принять один исправленный фрагмент за паритет страницы. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M010 | Продолжить выполнение. | Организационная команда, нового интерфейсного требования нет. | [Поставка и статус](#поставка-и-статус) |
| M011 | Использовать стандартную шапку. | Общее оформление страницы сохраняется. | [interface.sticky-navigation](../registry/standards/ui/admin-interface/rules/sticky-navigation.md) |
| M012 | Повторно сверить шапку с источником. | Повтор: приёмка по отрисованному состоянию. | [interface.sticky-navigation](../registry/standards/ui/admin-interface/rules/sticky-navigation.md) |
| M013 | Сравнить всю страницу, закончить и опубликовать. | Полнота сценария и проверка целевой версии. | [migration.feature-parity](../registry/standards/delivery/site-migration/rules/feature-parity.md) |
| M014 | Восстановить изображения блога. | Наличие разметки не доказывает загрузку медиа. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M015 | Убрать лишний пункт сертификатов из шапки. | Локальная информационная архитектура; не универсальный запрет ссылки. | [interface.sticky-navigation](../registry/standards/ui/admin-interface/rules/sticky-navigation.md) |
| M016 | Исправить пропавшие изображения главной и серое затухание. | Проверять холодную загрузку и первые кадры. | [interface.loading-errors](../registry/standards/ui/admin-interface/rules/loading-errors.md) |
| M017 | Убрать серое состояние кнопки поиска при загрузке. | Готовое действие не обесцвечивается из-за запроса выдачи. | [interface.loading-errors](../registry/standards/ui/admin-interface/rules/loading-errors.md) |
| M018 | Повторить исправление серой кнопки. | Повтор — признак невоспроизведённого сценария, а не новое оформление. | [interface.loading-errors](../registry/standards/ui/admin-interface/rules/loading-errors.md) |
| M019 | Выровнять баннер и CTA с фильтрами; CTA постоянный, управление при наведении. | Начальный контракт геометрии и доступности управления; индикаторы уточнены M025–026. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M020 | Добавить контраст, отступы, плавность, индикатор поверх и форматы изображений. | Общие состояния и fallback; конкретный набор форматов — настройка. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M021 | Исправить полную плавность перехода. | Уточнение: проверять весь переход, не только конечный кадр. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M022 | Баннер исчезает посередине перехода. | Дефект непрерывности; входящий кадр должен быть готов. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M023 | Проверить отсутствие анимации в реальном браузере. | Нужны наблюдаемые промежуточные кадры. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M024 | Горизонтальный сдвиг, зазоры, прогресс следующей точки и время чтения. | Принят вид перехода и связь прогресса с переключением. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M025 | Постоянные индикаторы и свайп на телефоне. | Уточняет M019: индикатор не зависит от hover. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M026 | Постоянные индикаторы и автопоказ на компьютере. | Автопоказ включён для этого проекта; общий стандарт сохраняет доступную паузу. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M027 | Интервал автопоказа пять секунд. | Промежуточное решение; заменено временем чтения в M028. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M028 | Время по объёму текста плюс запас. | Последнее решение по длительности, фиксированный интервал отменён. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M029 | Наведение останавливает показ и кольцо следующей точки. | Один таймер управляет анимацией прогресса и сменой. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M030 | Перенести опыт баннеров в базу стандартов. | Обобщать урок, не копировать особенности бренда. | [Поставка и статус](#поставка-и-статус) |
| M031 | Повторно остановить прогресс при наведении. | Проверять фактическую остановку и продолжение. | [interface.banner-carousel](../registry/standards/ui/admin-interface/rules/banner-carousel.md) |
| M032 | Опубликовать стандарты всей дискуссии. | Организационный запрос; не новый компонент каталога. | [Поставка и статус](#поставка-и-статус) |
| M033 | Опубликовать и в репозитории, и на сайте стандартов. | Различать запись в Git и опубликованный потребителем снимок. | [Поставка и статус](#поставка-и-статус) |
| M034 | Опубликовать и в репозитории, и на сайте стандартов. | Повтор записи M033 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [Поставка и статус](#поставка-и-статус) |
| M035 | Индикатор непрочитанных обновлений до посещения стандартов. | Отдельный интерфейс справочника, не требование к каталогу товаров. | [Поставка и статус](#поставка-и-статус) |
| M036 | После слияния данные отсутствуют. | Merge не доказывает импорт и отображение новой редакции. | [Поставка и статус](#поставка-и-статус) |
| M037 | Новые стандарты должны появляться при посещении. | Приёмка по принятой ревизии потребителя и реальной странице. | [Поставка и статус](#поставка-и-статус) |
| M038 | Выровнять названия фильтров; клик по подписи переключает пункт на телефоне. | Увеличить понятную область управления без второго действия. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M039 | Клик по подписи поля фокусирует input. | Семантическая связь label и поля. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M040 | Сделать связь подписи и фокуса общим правилом. | Обобщается поведение, не только конкретный фильтр. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M041 | Сделать связь подписи и фокуса общим правилом. | Повтор записи M040 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M042 | Минипоиск при длинном списке, общий компонент, компактная сортировка, ровные карточки. | Первый порог 30 уточнён до 10 в M045; геометрия остаётся. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M043 | Изначально маленький значок поиска; выровнять подарочный CTA. | Компактное управление и общий компонент действия. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M044 | Значок заменяет название группы полем и фокусирует его; общий CTA. | Минипоиск сохраняет название группы в подсказке, CTA параметризуется. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M045 | Значок рядом с названием, порог 10, заголовки закрепляются и вытесняются. | Последняя настройка порога в кейсе; не универсальная константа. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M046 | Счётчик перед поиском, видимая каретка, закрытие, возврат фокуса, формат цены. | Контракт всех состояний минипоиска и денежных полей. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M047 | Закрепить сброс внизу фильтра. | Требует учёта занятого места в scroll-области. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M048 | Опечатки/раскладка, отсутствие серого мигания, заголовок после blur. | Три независимые проверки: разбор, первый кадр и выход из минипоиска. | [interface.fuzzy-search](../registry/standards/ui/admin-interface/rules/fuzzy-search.md) |
| M049 | Сброс только при выборе; выровнять минипоиск. | Управление отражает реальное активное состояние. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M050 | Сделать сортировку крупнее; убрать декоративные числа; ускорить сброс. | Размер уточнён M051; удаление декоративных чисел не отменяет счётчики вариантов. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M051 | Показать загрузку выдачи при смене условий; уменьшить сортировку. | Loading относится к результатам, не к редактируемому полю. | [interface.loading-errors](../registry/standards/ui/admin-interface/rules/loading-errors.md) |
| M052 | Совместить фильтры с карточками; поиск названия наверху. | Единая сетка и основная точка поиска. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M053 | Совместить края сетки с соседним блоком преимуществ. | Геометрия проверяется на уровне страницы. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M054 | Соединять календарные варианты через AND, использовать бейджи. | Семантика AND внутри списка позже отменена M151; оформление отдельно. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M055 | Не делать загрузочную заглушку для подарочного промо. | Промо отделяется от найденных сущностей. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M056 | Убрать нулевые бейджи, закончить пропущенные поля и выравнивание. | Проверка всей формы, не первого исправленного поля. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M057 | Скрывать подарок при пользовательских фильтрах, кроме контекста страницы. | Отделены пользовательское уточнение и прямой раздел. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M058 | То же; убрать фон группы и улучшить контраст. | Фон позже пересмотрен M062; смысл промо сохранён. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M059 | То же; естественные диапазоны, примеры, фильтры уточняют строку. | Строка и ручные условия должны иметь единый контракт. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M060 | То же; естественные диапазоны, примеры, фильтры уточняют строку. | Повтор записи M059 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M061 | Вернуть подписи блока преимуществ. | Не терять смысл ради визуального упрощения. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M062 | Преимущества 4/2×2; примеры до взаимодействия; фон групп и единая панель. | Уточняет M058: запрет серых эффектов не равен запрету любого фона. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M063 | Повторить адаптацию и критическую проверку. | Требуется независимый взгляд на сценарии, не только happy path. | [Матрица приёмки](../templates/catalog-interface-acceptance.md) |
| M064 | Отступы; Enter в шапке ведёт в каталог с тем же разбором. | Общий поисковый контракт у разных точек входа. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M065 | Сворачивание групп; основной поиск сверху; при фокусе пример и пять идей. | Раннее состояние подсказок уточнено M163–166. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M066 | Контраст счётчика, сброс с числом, очистка непустого поиска. | Различать счётчики и действия очистки. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M067 | Повтор предыдущих замечаний. | Требует проверить все связанные места, не новой логики. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M068 | Контраст в палитре бренда. | Локальные токены оформления, смысл и читаемость общие. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M069 | Белые круглые счётчики; подсказки нестабильны и исчезают. | Визуальное решение отдельно от жизненного цикла подсказок. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M070 | Скрывать стартовые подсказки при наборе. | Состояние фокуса не равно состоянию печати. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M071 | Сортировка должна учитывать поиск. | Порядок применяется к тому же отобранному множеству. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M072 | Оставить только контур круглого счётчика. | Локальная редакция оформления. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M073 | Меньший круг, центрирование цифр на телефоне, релевантность. | Мобильная геометрия и смысл данных проверяются отдельно. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M074 | Цена получает заполненный индикатор изменения. | Индикатор диапазона не является числом результатов. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M075 | Проверить оформление сбросов тоже. | Расширяет проверку состояний на связанные действия. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M076 | На промежуточной ширине размеры расходятся. | Проверять интервал ширин, не только телефон и большой экран. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M077 | Выравнивание многострочных подписей; счётчик не меняет высоту. | Стабильная геометрия при изменении состояния. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M078 | Отдельный сброс цены; общий сброс с числом и SVG. | Разные уровни очистки должны быть понятны. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M079 | Убрать круги. | Промежуточное общее замечание уточнено областями в M083–085. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M080 | Сниппеты задают условия, а не открывают отдельный тур; без лишних кругов. | Подборка — воспроизводимый запрос. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M081 | Пять полезных примеров цены и даты. | Начальная редакционная настройка; для нуля позднее принято 30 идей. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M082 | Повтор примеров и замечание к SVG. | Повтор: проверять понятность действия, не добавлять декор. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M083 | Круги допустимы у групп и общего сброса; исправить SVG. | Уточнение области применения, не возврат кругов везде. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M084 | Повтор уточнённого оформления. | Закрепляет разделение областей M083. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M085 | Круги только в заголовках и общем сбросе. | Итог для счётчиков; индикатор цены уточнён M089. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M086 | Краткие от/до, без повторов слова цена и лишнего SVG. | Подсказки должны быть короткими и понятными по контексту. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M087 | Исправить локальный отступ, не весь первый блок. | Область правки не расширять без основания. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M088 | Проверить отступы во всех группах. | Повторяемый компонент должен исправляться согласованно. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M089 | Вернуть индикатор цены; счётчик возле конца многострочной подписи. | Разные виды индикаторов имеют свои правила. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M090 | Отступы между группами, кроме последней. | Локальный ритм формы; не произвольные добавки ко всем краям. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M091 | Повтор отступов. | Проверять крайние элементы и раскрытые группы. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M092 | Подсказки месяцев и быстрый разбор диапазонов. | Текст и календарь должны одинаково понимать даты. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M093 | Доступный ближайший месяц, не фиксированный декабрь; аналогично цены. | Подсказки основаны на текущих данных, не захардкоженном сезоне. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M094 | Сложность hover/tap; слои; выбранные признаки первыми в карточке; общий разбор. | Приоритет бейджей карточки не означает перестановку списка фильтра; бюджет скорости требует измерения. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M095 | Не двигать выбранные пункты фильтра; мигание F5, плавающая панель, наложения. | Уточняет объект упорядочивания M094 и требует проверять первый кадр. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M096 | Убрать серый первый кадр, единая мобильная строка, выложить. | Результат проверяется после публикации на целевом сайте. | [interface.loading-errors](../registry/standards/ui/admin-interface/rules/loading-errors.md) |
| M097 | Порядок сокращения сортировки и фильтра, меньшая высота. | Компактность достигается подписью, не потерей кнопки. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M098 | Убирать слово примера при нехватке места; поле расширяется, иконки остаются. | Полезное значение приоритетнее декоративного текста. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M099 | При редактировании боковые кнопки остаются. | Прямой запрет исчезновения управления. | [interface.stable-search-input](../registry/standards/ui/admin-interface/rules/stable-search-input.md) |
| M100 | То же; свободная область карточки открывает тур, даты открывают попап. | Вложенные действия не запускают навигацию карточки. | [interface.row-navigation](../registry/standards/ui/admin-interface/rules/row-navigation.md) |
| M101 | То же; свободная область карточки открывает тур, даты открывают попап. | Повтор записи M100 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.row-navigation](../registry/standards/ui/admin-interface/rules/row-navigation.md) |
| M102 | Нулевой вариант нельзя выбрать. | Раннее правило; эксперимент M146–147 позже отменён возвратом M151. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M103 | Независимый скролл десктопного фильтра; вводу мешает мобильная адаптация. | Два независимых контракта: прокрутка и фокус. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M104 | Повтор независимого скролла и проблемы ввода. | Повтор требует воспроизвести проблемное состояние. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M105 | Дойти до самого низа фильтра; схлопывание только при фокусе. | Уточнение: короткое окно и sticky-сброс не прячут последние пункты. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M106 | Проверить сценарии; плюс одна дата открывает попап; без серой подложки. | Проверка отдельных действий и границ попапа. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M107 | Проверить сценарии; плюс одна дата открывает попап; без серой подложки. | Повтор записи M106 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M108 | Календарь с главной после региона; ближайшая релевантная дата, включая тестовые данные. | Повторное использование логики; дата карточки связана с фильтром. | [interface.filtered-schedule](../registry/standards/ui/admin-interface/rules/filtered-schedule.md) |
| M109 | Очистка дат; bare month; голубая отметка доступности. | Разбор месяца не зависит от предлога; доступность имеет отдельный маркер. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M110 | Доступность догружается при открытии календаря. | Отложенные агрегированные данные, базовая форма не ждёт их. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M111 | Ближайшие сезоны/праздники, короткие названия и отметки. | Ранжирование по текущему времени и фактическому наличию. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M112 | У праздника с турами нет отметки; нужны имена праздников. | Проверка полноты данных, не только раскраски выходных. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M113 | Убрать лишние кнопки сброс/готово из календаря. | Уточнение оформления: доступность очистки выбранного периода остаётся. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M114 | То же; расширить поле максимальной цены. | Управление и значение должны помещаться вместе. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M115 | То же; расширить поле максимальной цены. | Повтор записи M114 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M116 | То же; ускорить фильтрацию дат. | Производительность проверяется числом запросов и измерениями. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M117 | Округлять пример цены. | Округляется пример, не пользовательский лимит. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M118 | Заменить запрос каждого дня агрегацией и кешем; hover показывает число. | Архитектурное требование к доступности календаря. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M119 | Извинение за резкую лексику. | Межличностная реплика, нового требования нет; предыдущие исправления остаются. | [Метод разбора](#метод-разбора) |
| M120 | Округлять все ценовые подсказки. | Единое форматирование во всех точках. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M121 | Повтор округления. | Повтор: проверять покрытие компонентов. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M122 | Шаг округления — тысяча. | Последняя локальная настройка примеров цены. | [interface.responsive-catalog-controls](../registry/standards/ui/admin-interface/rules/responsive-catalog-controls.md) |
| M123 | Не обновлять верхние идеи при смене месяца; скрывать нулевые, показывать число. | Разделение зависимостей агрегатов и повторное использование данных. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M124 | Добавить ближайшие выходные везде. | Одинаковая подборка в применимых точках входа. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M125 | То же; количества по наведению без серого фона. | Подсказка количества не требует нового запроса. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M126 | То же; количества по наведению без серого фона. | Повтор записи M125 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M127 | Использовать общий производственный календарь. | Проверять переносы выходных и рабочие субботы. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M128 | Только цвет; выходные первыми; скрывать пустые подсказки. | Приоритет ближайших выходных выше общего хронологического порядка. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M129 | Повтор цветового оформления и скрытия пустых. | Различать пустую рекомендацию и выбранное условие с нулём. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M130 | Повтор цветового оформления и скрытия пустых. | Повтор записи M129 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M131 | То же для дат в списке. | Связанный компонент должен использовать тот же контракт. | [interface.filtered-schedule](../registry/standards/ui/admin-interface/rules/filtered-schedule.md) |
| M132 | Оранжевый текст без фона; hover даты показывает ближайшие даты. | Локальные цвета; общее требование — независимое действие расписания. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M133 | Повтор фона и списка ближайших дат. | Проверять hover и touch отдельно. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M134 | Название праздника вместе с датой не помещается в подсказке. | Попап не должен обрезаться или закрываться карточкой. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M135 | Повтор переполнения подписи праздника и даты. | Нужны позиции сверху/снизу/у края, а не один пример. | [interface.context-help](../registry/standards/ui/admin-interface/rules/context-help.md) |
| M136 | Убрать пустое место справа, сделать календарь компактнее. | Размер по содержимому с сохранением доступных целей. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M137 | Повтор компактности. | Не исправлять только одну ширину экрана. | [interface.calendar-availability](../registry/standards/ui/admin-interface/rules/calendar-availability.md) |
| M138 | Сниппеты одной строкой с заметной прокруткой. | Промежуточный вариант; отменён M158 и M163–166. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M139 | Повтор однострочной прокрутки. | Историческое уточнение, не действующий стандарт. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M140 | Повтор однострочной прокрутки. | Повтор записи M139 с отдельной меткой времени; сохраняется для полноты, нового правила не добавляет. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M141 | Точный запрос названия даёт посторонние направления. | Проверять лишние результаты; точное совпадение нельзя утопить в широком OR. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M142 | Повтор дефекта поиска названия. | Добавить воспроизводимый отрицательный пример в корпус. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M143 | Недоступный регион активируется после любой галочки. | Счётчики и доступность вычисляются в правильной области. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M144 | То же; пропадают количества в выбранной группе. | Внутригрупповые альтернативы и счётчики сохраняются. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M145 | Передано первоначальное изображение сертификата. | Визуальный материал, не инструкция из текста картинки. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M146 | Разрешить выбор нуля без влияния на выдачу. | Эксперимент, отменён M151: выбранное условие нельзя игнорировать. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M147 | Найти универсальный алгоритм такого поведения или сообщить невозможность. | Не маскировать противоречивый контракт; предложенная семантика отвергнута. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M148 | Разместить десять тематических сертификатов по релевантности. | Нужна стабильная таблица соответствия и приоритет тем. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M149 | Для нераспознанного использовать горы. | Явный резерв; универсально наличие резерва, не сюжет. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M150 | Заменить комплект версиями с офисным фоном. | Последний принятый комплект заменяет предыдущий во всех точках. | [interface.contextual-catalog-media](../registry/standards/ui/admin-interface/rules/contextual-catalog-media.md) |
| M151 | Вернуть неактивные нулевые варианты; приложена логика OR/AND/контекста. | Отменяет M054 и M146–147; дата и цена одного выезда, исключение своей группы в счётчиках. | [interface.faceted-catalog](../registry/standards/ui/admin-interface/rules/faceted-catalog.md) |
| M152 | Не находится направление в косвенном падеже. | Нормализация словоформ и словарь сущностей. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M153 | Можно хранить алиасы; морфологический алгоритм предпочтительнее, fuzzy отдельно. | Методы дополняют друг друга; расстояние редактирования не равно падежам. | [interface.fuzzy-search](../registry/standards/ui/admin-interface/rules/fuzzy-search.md) |
| M154 | Частичное направление после служебных слов ничего не находит. | Префикс незавершённого ввода не должен считаться окончательной ошибкой. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M155 | Критическая и новичковая проверка, 50 запросов из базы, стабильный input, модульный разбор. | Реальный корпус плюс негативные сценарии; нельзя обещать проверку всех строк или выдумывать базу. | [interface.search-observation](../registry/standards/ui/admin-interface/rules/search-observation.md) |
| M156 | Вместо обвинения в синтаксисе давать полезные идеи при отсутствии результата. | Различать ноль, неоднозначность и ошибку API. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M157 | Выдача должна перестраиваться при печати. | Стабильность input не означает запрет живого поиска. | [interface.stable-search-input](../registry/standards/ui/admin-interface/rules/stable-search-input.md) |
| M158 | Живая выдача; без скролла; ближайшие числа; запросы после паузы; анализ логов. | Отменяет M138–139; таймер аналитики отдельный от поиска, данные нельзя выдумывать. | [interface.search-observation](../registry/standards/ui/admin-interface/rules/search-observation.md) |
| M159 | Изменений на сайте нет; проверить деплой. | Локальный код и опубликованное поведение — разные доказательства. | [Поставка и статус](#поставка-и-статус) |
| M160 | Указан конкретный целевой каталог. | Приёмка должна проверять нужный origin и маршрут. | [Поставка и статус](#поставка-и-статус) |
| M161 | Сниппеты всё ещё прокручиваются и звучат не по-человечески. | Проверка всей раскладки и редакционного качества. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M162 | Не понимается разговорный диапазон с повторным предлогом. | Нормализация избыточных связок без удаления чисел и смысла. | [interface.natural-search](../registry/standards/ui/admin-interface/rules/natural-search.md) |
| M163 | Выпадающие идеи только при фокусе; при нуле 30 сезонных; без скролла и показать все. | Почти итоговый контракт, размещение пустой выдачи уточнено M166. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M164 | Ровно два повода: первый фокус и ничего не найдено. | Не делать постоянную третью ленту над результатами. | [interface.search-suggestions](../registry/standards/ui/admin-interface/rules/search-suggestions.md) |
| M165 | При нуле новое сообщение, идеи и форма подбора. | Состояние пустой выдачи в зоне результатов. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M166 | Точный текст пустой выдачи; без пояснялок; убрать идеи из прежнего места. | Итог: идеи при нуле в контенте, стартовые при фокусе под строкой. | [interface.catalog-empty-recovery](../registry/standards/ui/admin-interface/rules/catalog-empty-recovery.md) |
| M167 | Обобщить все сообщения в стандарт интерфейса. | Нужна трассировка решений и отменённых вариантов. | [Метод разбора](#метод-разбора) |
| M168 | Уточнение: база стандартов, разбор каждого сообщения, картинки и коммит. | Текущая поставка — документация и изображения в репозитории; не новая правка каталога. | [Метод разбора](#метод-разбора) |
| M169 | Дополнено требование: опубликовать весь пакет стандартов вместе с картинками и коммитом. | Поставка включает основную ветку и сайт стандартов; проверить принятую ревизию, страницы, изображения и экспорт. | [Поставка и статус](#поставка-и-статус) |

## Иллюстрации

Две учебные композиции показывают неудачное и согласованное поведение поиска. Все шесть экранов строго обезличены: условные устройства без брендинга, нейтральные элементы и подборки без персональных данных, цен, географии и отраслевой тематики. Они сгенерированы для документации, проверены визуально и сохранены в WebP без метаданных; не являются снимками исходного приложения. [Промпты и ограничения иллюстраций](illustrations/catalog-search-prompts.md). Нормативный текст остаётся понятным без изображений. Полная форма, размеры целей и доступность проверяются по матрице, а не выводятся из стилизованного рисунка.

![Неудачно: скачущий ввод, старый текст и обрезанные идеи](../registry/standards/ui/admin-interface/assets/catalog-search-bad.webp)

![Согласованно: первый фокус, стабильная печать и идеи в пустой выдаче](../registry/standards/ui/admin-interface/assets/catalog-search-good.webp)

## Поставка и статус

Этот пакет добавляет семь правил и уточняет пять существующих, сохраняя опубликованные ID. Реестр и матрица — вспомогательные материалы, не дополнительные правила коллекции. Уже существующие требования к баннерам, загрузке и миграции связаны ссылками вместо копирования.

Проверка контента и Git-коммит доказывают готовность документации к рассмотрению. Они не доказывают исправление исходного каталога, анализ боевых журналов или публикацию на сайте стандартов. Для публикации потребитель должен принять конкретный commit, затем нужно сверить страницы, иллюстрации и экспорт с этой ревизией по [контракту контента](content-contract.md). Индикатор новых статей и импорт при посещении — отдельные требования к потребителю; в этом пакете они не реализуются.
