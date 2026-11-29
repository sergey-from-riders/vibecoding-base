# Полный реестр полей административного поиска

Снимок `back/internal/modules/admin/catalogsearch/fields.json` из commit **d8b036b7352470c7ea4f149d3783964415688502**. Дата анализа: **29 ноября 2026 года**. Дополнение к [спецификации OpenSearch](opensearch-search-specification.md) и [аудиту](opensearch-search-evidence.md).

Это метаданные схемы, без содержимого туров, персональных данных, токенов или значений записей. Реестр описывает административный профиль. Он **не разрешает публичному API искать по каждому из этих полей** и не доказывает наличие каждого значения в действующем индексе. ACL, профиль, статус и версия проекции проверяются отдельно.

`searchable` — объявленный допуск к поиску; `scopedOnly` — поле для явно указанной области. Отсутствующее свойство показано «не задано», без догадки о runtime-default. `mode` уточняет физический смысл: identifier, text, html, amount, reference, metadata, workflow и другие. Например, поле с API-типом boolean и mode=workflow не следует механически переносить в mapping как логическое значение: оно может представлять отдельное состояние каталога.

## Итоги снимка

Всего **794 уникальных ключей**; `searchable=true` — **625**, `scopedOnly=true` — **695**. В projection-schema отдельно перечислены **472 источника** и **31 префикс схемы**. Эти числа описывают разные множества и не должны совпадать.

| Тип поля | Число описаний |
| --- | --- |
| boolean | 42 |
| date | 74 |
| media | 83 |
| money | 10 |
| number | 63 |
| relation | 72 |
| text | 450 |

## Как использовать при реализации

1. Разрешать label/aliases в устойчивый key с учётом области и доступа. Коллизия alias не разрешается порядком строк файла.
2. Проверять `searchable`, status-only и тип до компиляции. Неподдержанное поле не выбрасывается из запроса как пустое.
3. Выбирать операторы по типу: текстовое сопоставление; точное ID; типизированные сравнения чисел/денег/дат; связь по ID; наличие/отсутствие; явная логическая композиция. Конкретный allowlist берётся из версии компилятора, а не автоматически разрешает все операторы каждому полю.
4. Коррелировать несколько полей одной связанной записи в общем scope. `departure.start_date` и цена конкретного выезда не становятся независимыми доказательствами существования разных детей.
5. Сопоставить physical storageType, логический тип и единицу. `price`, `price_rub` и `price_text` — разные поисковые смыслы; timestamp и текстовое описание даты также различаются.
6. Для каждого доступного key выполнить хотя бы типовой положительный, отрицательный, missing и недоступный по ACL случай в приложении. Проверка только полноты JSON-реестра не заменяет поиск по данным.

Изменение реестра требует обновить dictionary revision, контракт AST/проекции при необходимости и корпус. Ниже сохранены все строки снимка, включая исключённые: исключение также является правилом.

## Префиксы исходной проекции

| Источник схемы | Префикс |
| --- | --- |
| `tours` | Корень |
| `regions` | `region` |
| `tour_types` | `type` |
| `tour_operators` | `operator` |
| `complexity_levels` | `complexity` |
| `places` | `place` |
| `ships` | `ship` |
| `impressions` | `impression` |
| `route_points` | `route_point` |
| `tour_sections` | `collection` |
| `tour_accommodation_options` | `accommodation` |
| `tour_audience_rules` | `audience` |
| `tour_cost_items` | `cost` |
| `tour_days` | `program` |
| `tour_departures` | `departure` |
| `tour_equipment_items` | `equipment` |
| `tour_faq_items` | `faq_item` |
| `tour_locations` | `location` |
| `tour_meal_items` | `meal` |
| `tour_media_assets` | `media` |
| `tour_prices` | `price` |
| `tour_program_events` | `event` |
| `tour_route_maps` | `route_map` |
| `tour_route_nodes` | `route` |
| `tour_transport_segments` | `transfer` |
| `tour_impression_links` | `impression_link` |
| `tour_place_links` | `place_link` |
| `tour_region_links` | `region_link` |
| `tour_route_point_links` | `route_point_link` |
| `tour_section_links` | `section_link` |
| `tour_type_links` | `type_link` |

## Корневые поля — 124

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `id` | Идентификатор; aliases: id; Идентификатор | text / identifier / — | true / true | tours.id |
| `bitrix_id` | Номер в Битрикс; aliases: bitrix_id; Номер в Битрикс | text / identifier / — | true / true | tours.bitrix_id |
| `name` | Название; aliases: название; имя тура; тур | text / text / — | true / false | tours.name |
| `code` | Адрес страницы; aliases: code; Адрес страницы | text / identifier / — | true / true | tours.code |
| `active` | Активен; aliases: active; Активен | boolean / workflow / — | false / false | tours.active; statusOnly=true; Отдельные состояния каталога |
| `sort` | Порядок показа; aliases: sort; Порядок показа | number / number / — | true / false | tours.sort |
| `preview_text` | Краткое описание; aliases: preview_text; Краткое описание | text / html / — | true / false | tours.preview_text |
| `detail_text` | Полное описание; aliases: detail_text; Полное описание | text / html / — | true / false | tours.detail_text |
| `preview_picture` | Фото для анонса; aliases: preview_picture; Фото для анонса | media / url / — | true / true | tours.preview_picture |
| `detail_picture` | Главное фото; aliases: detail_picture; Главное фото | media / url / — | true / true | tours.detail_picture |
| `subtitle` | Подзаголовок; aliases: subtitle; Подзаголовок | text / text / — | true / false | tours.subtitle |
| `tour_short` | Короткое описание; aliases: tour_short; Короткое описание | text / html / — | true / false | tours.tour_short |
| `list_name` | Название в списке; aliases: list_name; Название в списке | text / text / — | true / false | tours.list_name |
| `group_size` | Размер группы; aliases: размер группы; группа; участники | text / text / — | true / false | tours.group_size |
| `children` | Дети; aliases: дети; с детьми; для детей | text / text / — | true / false | tours.children |
| `transport` | Транспорт; aliases: transport; Транспорт | text / text / — | true / false | tours.transport |
| `price` | Цена в исходной валюте; aliases: цена в исходной валюте; исходная цена | money / amount / — | true / false | tours.price |
| `currency` | Валюта; aliases: currency; Валюта | text / enum / — | true / false | tours.currency |
| `price_rub` | Цена; aliases: цена; стоимость; бюджет; цена в рублях; рубли; price_rub | money / amount / RUB | true / false | tours.price_rub |
| `duration` | Продолжительность; aliases: длительность; продолжительность; дни; дней; день | number / number / — | true / false | tours.duration |
| `days` | Описание продолжительности; aliases: описание продолжительности; описание длительности | text / text / — | true / false | tours.days |
| `person_from` | Заезды от; aliases: person_from; Заезды от | text / text / — | true / false | tours.person_from |
| `price_include` | Что входит в стоимость; aliases: price_include; Что входит в стоимость | text / html / — | true / false | tours.price_include |
| `price_exclude` | Что не входит; aliases: price_exclude; Что не входит | text / html / — | true / false | tours.price_exclude |
| `price_notice` | Уточнение к стоимости; aliases: price_notice; Уточнение к стоимости | text / html / — | true / false | tours.price_notice |
| `infolist` | Что нужно иметь; aliases: infolist; Что нужно иметь | text / html / — | true / false | tours.infolist |
| `infolist_preferably` | Что желательно иметь; aliases: infolist_preferably; Что желательно иметь | text / html / — | true / false | tours.infolist_preferably |
| `infolist_included` | Предоставляемое снаряжение; aliases: infolist_included; Предоставляемое снаряжение | text / html / — | true / false | tours.infolist_included |
| `infolist_charge` | Снаряжение за доп. плату; aliases: infolist_charge; Снаряжение за доп. плату | text / html / — | true / false | tours.infolist_charge |
| `infolist_tip` | Подсказка по снаряжению; aliases: infolist_tip; Подсказка по снаряжению | text / text / — | true / false | tours.infolist_tip |
| `how_to_transfer` | Описание трансфера; aliases: how_to_transfer; Описание трансфера | text / html / — | true / false | tours.how_to_transfer |
| `how_to_reach_code` | Схема проезда; aliases: how_to_reach_code; Схема проезда | media / url / — | true / true | tours.how_to_reach_code |
| `what_awaiting` | Что вас ждёт; aliases: what_awaiting; Что вас ждёт | text / html / — | true / false | tours.what_awaiting |
| `video` | Видео; aliases: video; Видео | media / url / — | true / false | tours.video |
| `map_code` | Код карты; aliases: map_code; Код карты | media / url / — | true / true | tours.map_code |
| `feeding` | Питание; aliases: feeding; Питание | text / html / — | true / false | tours.feeding |
| `accommodation_house` | Проживание: дом; aliases: accommodation_house; Проживание: дом | text / text / — | true / false | tours.accommodation_house |
| `accommodation_hotel` | Проживание: отель; aliases: accommodation_hotel; Проживание: отель | text / text / — | true / false | tours.accommodation_hotel |
| `accommodation_ship` | Проживание: судно; aliases: accommodation_ship; Проживание: судно | text / text / — | true / false | tours.accommodation_ship |
| `accommodation_tent` | Проживание: палатка; aliases: accommodation_tent; Проживание: палатка | text / text / — | true / false | tours.accommodation_tent |
| `accommodation_glamping` | Проживание: глэмпинг; aliases: accommodation_glamping; Проживание: глэмпинг | text / text / — | true / false | tours.accommodation_glamping |
| `latitude` | Широта; aliases: latitude; Широта | number / number / — | true / false | tours.latitude |
| `longitude` | Долгота; aliases: longitude; Долгота | number / number / — | true / false | tours.longitude |
| `map_yandex` | Карта Яндекса; aliases: map_yandex; Карта Яндекса | media / url / — | true / true | tours.map_yandex |
| `how_to_transfer_label` | Название трансфера; aliases: how_to_transfer_label; Название трансфера | text / text / — | true / false | tours.how_to_transfer_label |
| `how_to_reach_image` | Изображение схемы проезда; aliases: how_to_reach_image; Изображение схемы проезда | media / url / — | true / true | tours.how_to_reach_image |
| `special_text` | Текст специального предложения; aliases: special_text; Текст специального предложения | text / text / — | true / false | tours.special_text |
| `special_label` | Метка специального предложения; aliases: special_label; Метка специального предложения | text / text / — | true / false | tours.special_label |
| `list_label` | Метка в списке; aliases: list_label; Метка в списке | text / text / — | true / false | tours.list_label |
| `blue_label` | Синяя метка; aliases: blue_label; Синяя метка | text / text / — | true / false | tours.blue_label |
| `orange_label` | Оранжевая метка; aliases: orange_label; Оранжевая метка | text / text / — | true / false | tours.orange_label |
| `is_club` | Клубный; aliases: is_club; Клубный | boolean / boolean / — | true / false | tours.is_club |
| `cashback` | Кэшбэк; aliases: cashback; Кэшбэк | boolean / boolean / — | true / false | tours.cashback |
| `hide_from_list` | Скрыть из списка; aliases: hide_from_list; Скрыть из списка | boolean / boolean / — | true / false | tours.hide_from_list |
| `has_sportmaster` | Участие в акции Спортмастера; aliases: has_sportmaster; Участие в акции Спортмастера | boolean / boolean / — | true / false | tours.has_sportmaster |
| `show_vsya_antarktida` | Вся Антарктида; aliases: show_vsya_antarktida; Вся Антарктида | boolean / boolean / — | true / false | tours.show_vsya_antarktida |
| `show_main_vsya_antarktida` | Главная Антарктида; aliases: show_main_vsya_antarktida; Главная Антарктида | boolean / boolean / — | true / false | tours.show_main_vsya_antarktida |
| `added_ai` | Добавлен ИИ; aliases: added_ai; Добавлен ИИ | boolean / boolean / — | true / false | tours.added_ai |
| `parser_price` | Цена у туроператора; aliases: parser_price; Цена у туроператора | money / amount / — | true / false | tours.parser_price |
| `parser_link` | Ссылка туроператора; aliases: parser_link; Ссылка туроператора | media / url / — | true / true | tours.parser_link |
| `parser_price_updated` | Обновление цены туроператора; aliases: parser_price_updated; Обновление цены туроператора | text / metadata / — | false / false | tours.parser_price_updated; Служебные данные не включаются в поисковый документ |
| `start_date` | Дата открытия; aliases: start_date; Дата открытия | date / date / — | true / false | tours.start_date |
| `action_finish` | Акция до; aliases: action_finish; Акция до | date / date / — | true / false | tours.action_finish |
| `date_finish` | Дата завершения; aliases: date_finish; Дата завершения | date / date / — | true / false | tours.date_finish |
| `advance_booking` | Раннее бронирование; aliases: advance_booking; Раннее бронирование | text / text / — | true / false | tours.advance_booking |
| `operator_id` | Идентификатор туроператора; aliases: operator_id; Идентификатор туроператора | relation / reference / — | true / false | tours.operator_id |
| `complexity_id` | Идентификатор сложности; aliases: complexity_id; Идентификатор сложности | relation / reference / — | true / false | tours.complexity_id |
| `ship_id` | Идентификатор судна; aliases: ship_id; Идентификатор судна | relation / reference / — | true / false | tours.ship_id |
| `dates` | Даты; aliases: dates; Даты | text / structured / — | true / false | tours.dates |
| `gallery` | Фотогалерея; aliases: gallery; Фотогалерея | media / url / — | true / false | tours.gallery |
| `faq` | Вопросы и ответы; aliases: faq; Вопросы и ответы | text / structured / — | true / false | tours.faq |
| `price_addons` | Доплаты; aliases: price_addons; Доплаты | text / structured / — | true / false | tours.price_addons |
| `same_tour_ids` | Похожие туры; aliases: same_tour_ids; Похожие туры | relation / reference / — | true / false | tours.same_tour_ids |
| `same_tour_ai_ids` | Похожие туры, найденные ИИ; aliases: same_tour_ai_ids; Похожие туры, найденные ИИ | relation / reference / — | true / false | tours.same_tour_ai_ids |
| `current_version` | Версия; aliases: current_version; Версия | number / number / — | true / false | tours.current_version |
| `created_at` | Создано; aliases: created_at; Создано | date / date / — | true / false | tours.created_at |
| `updated_at` | Изменено; aliases: updated_at; Изменено | date / date / — | true / false | tours.updated_at |
| `listing_picture` | Фото в списке; aliases: listing_picture; Фото в списке | media / url / — | true / true | tours.listing_picture |
| `show_on_home` | На главной; aliases: show_on_home; На главной | boolean / boolean / — | true / false | tours.show_on_home |
| `deleted_at` | Удален; aliases: deleted_at; Удален | boolean / workflow / — | false / false | tours.deleted_at; statusOnly=true; Отдельные состояния каталога |
| `deleted_by` | Кто удалил; aliases: deleted_by; Кто удалил | boolean / workflow / — | false / false | tours.deleted_by; statusOnly=true; Отдельные состояния каталога |
| `delete_after` | Удалится после; aliases: delete_after; Удалится после | boolean / workflow / — | false / false | tours.delete_after; statusOnly=true; Отдельные состояния каталога |
| `last_content_reviewed_at` | Последняя проверка содержания; aliases: last_content_reviewed_at; Последняя проверка содержания | date / date / — | true / false | tours.last_content_reviewed_at |
| `update_due_at` | Срок обновления; aliases: update_due_at; Срок обновления | date / date / — | true / false | tours.update_due_at |
| `english_tour_id` | Английская версия; aliases: english_tour_id; Английская версия | relation / reference / — | true / false | tours.english_tour_id |
| `needs_english_duplicate` | Дублировать на английский сайт; aliases: needs_english_duplicate; Дублировать на английский сайт | boolean / boolean / — | true / false | tours.needs_english_duplicate |
| `operator_tour_name` | Название у туроператора; aliases: operator_tour_name; Название у туроператора | text / text / — | true / false | tours.operator_tour_name |
| `special` | Специальное предложение; aliases: special; Специальное предложение | boolean / boolean / — | true / false | tours.special |
| `legacy_catalog_rank` | Порядок в прежнем каталоге; aliases: legacy_catalog_rank; Порядок в прежнем каталоге | text / metadata / — | false / false | tours.legacy_catalog_rank; Служебные данные не включаются в поисковый документ |
| `seo_data` | Настройки для поисковых систем; aliases: seo_data; Настройки для поисковых систем | text / structured / — | true / false | tours.seo_data |
| `regions` | Регионы; aliases: регион; регионы; страна; страны; направление; regions; Регион | relation / reference / — | true / false | Производное / без source в записи |
| `types` | Виды отдыха; aliases: вид тура; вид отдыха; активность; types; Вид отдыха | relation / reference / — | true / false | Производное / без source в записи |
| `places` | Места размещения; aliases: место проживания; отель; размещение; places; Места размещения | relation / reference / — | true / false | Производное / без source в записи |
| `sections` | Коллекции; aliases: раздел; коллекция; подборка; sections; Коллекция | relation / reference / — | true / false | Производное / без source в записи |
| `impressions` | Впечатления; aliases: впечатление; impressions; Впечатление | relation / reference / — | true / false | Производное / без source в записи |
| `route_points` | Точки маршрута; aliases: точка маршрута; route_points; Точка маршрута | relation / reference / — | true / false | Производное / без source в записи |
| `operator` | Туроператор; aliases: оператор; туроператор; operator; Туроператор | relation / reference / — | true / false | Производное / без source в записи |
| `complexity` | Сложность; aliases: сложность; уровень сложности; complexity; Сложность | relation / reference / — | true / false | Производное / без source в записи |
| `ship` | Судно; aliases: судно; корабль; ship; Судно | relation / reference / — | true / false | Производное / без source в записи |
| `blog` | Статьи; aliases: статья; blog; Статья | relation / reference / — | true / true | Производное / без source в записи |
| `case` | Кейсы; aliases: кейс; case; Кейс | relation / reference / — | true / true | Производное / без source в записи |
| `review` | Отзывы; aliases: отзыв; review; Отзыв | relation / reference / — | true / true | Производное / без source в записи |
| `season` | Сезоны; aliases: сезон; season; Сезон | relation / reference / — | true / false | Производное / без source в записи |
| `tag` | Метки; aliases: метка; tag; Метка | relation / reference / — | true / false | Производное / без source в записи |
| `grouping` | Группы направлений; aliases: группа направлений; grouping; Группа направлений | relation / reference / — | true / false | Производное / без source в записи |
| `cabin` | Каюты; aliases: каюта; cabin; Каюта | relation / reference / — | true / false | Производное / без source в записи |
| `cruise_company` | Круизные компании; aliases: круизная компания; cruise_company; Круизная компания | relation / reference / — | true / false | Производное / без source в записи |
| `date_finish_text` | Окончание как заполнено; aliases: текст окончания тура | text / text / — | true / не задано | tours.date_finish |
| `price_text` | Цена как заполнена; aliases: текст цены; стоимость как заполнена | text / text / — | true / не задано | tours.price |
| `photos` | Фото; aliases: фото; изображения; фотографии | media / url / — | true / не задано | Производное / без source в записи |
| `active_lock` | Кто редактирует; aliases: Кто редактирует | boolean / — / — | false / не задано | Производное / без source в записи; statusOnly=true; Отдельные состояния каталога |
| `content_stale` | Требует обновления; aliases: Требует обновления | boolean / — / — | false / не задано | Производное / без source в записи; statusOnly=true; Отдельные состояния каталога |
| `status` | Статус; aliases: Статус | boolean / — / — | false / не задано | Производное / без source в записи; statusOnly=true; Отдельные состояния каталога |
| `news` | Новости; aliases: news; Новости | relation / reference / — | true / true | Производное / без source в записи |
| `author` | Автор; aliases: author; Автор | relation / reference / — | true / true | Производное / без source в записи |
| `expert` | Эксперт; aliases: expert; Эксперт | relation / reference / — | true / true | Производное / без source в записи |
| `expert_v2` | Сотрудник; aliases: expert_v2; Сотрудник | relation / reference / — | true / true | Производное / без source в записи |
| `home_banner` | Баннер главной; aliases: home_banner; Баннер главной | relation / reference / — | true / true | Производное / без source в записи |
| `page` | Текстовая страница; aliases: page; Текстовая страница | relation / reference / — | true / true | Производное / без source в записи |
| `corporate_tour` | Корпоративный тур; aliases: corporate_tour; Корпоративный тур | relation / reference / — | true / true | Производное / без source в записи |
| `corporate_region` | Корпоративное направление; aliases: corporate_region; Корпоративное направление | relation / reference / — | true / true | Производное / без source в записи |
| `corporate_client` | Корпоративный клиент; aliases: corporate_client; Корпоративный клиент | relation / reference / — | true / true | Производное / без source в записи |
| `site_setting` | Контакты и соцсети; aliases: site_setting; Контакты и соцсети | relation / reference / — | true / true | Производное / без source в записи |
| `site_config` | Общий блок сайта; aliases: site_config; Общий блок сайта | relation / reference / — | true / true | Производное / без source в записи |

## accommodation — 18

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `accommodation.id` | Варианты проживания — Идентификатор; aliases: Варианты проживания Идентификатор; accommodation.id | text / identifier / — | true / true | tour_accommodation_options.id |
| `accommodation.tour_id` | Варианты проживания — Тур; aliases: Варианты проживания Тур; accommodation.tour_id | text / metadata / — | false / true | tour_accommodation_options.tour_id; Служебные данные не включаются в поисковый документ |
| `accommodation.location_id` | Варианты проживания — Место маршрута; aliases: Варианты проживания Место маршрута; accommodation.location_id | relation / reference / — | true / true | tour_accommodation_options.location_id |
| `accommodation.kind` | Варианты проживания — Вид; aliases: Варианты проживания Вид; accommodation.kind | text / enum / — | true / true | tour_accommodation_options.kind |
| `accommodation.name` | Варианты проживания — Название; aliases: Варианты проживания Название; accommodation.name | text / text / — | true / true | tour_accommodation_options.name |
| `accommodation.room_type` | Варианты проживания — Тип номера; aliases: Варианты проживания Тип номера; accommodation.room_type | text / text / — | true / true | tour_accommodation_options.room_type |
| `accommodation.occupancy` | Варианты проживания — Количество мест; aliases: Варианты проживания Количество мест; accommodation.occupancy | number / number / — | true / true | tour_accommodation_options.occupancy |
| `accommodation.nights` | Варианты проживания — Количество ночей; aliases: Варианты проживания Количество ночей; accommodation.nights | number / number / — | true / true | tour_accommodation_options.nights |
| `accommodation.included` | Варианты проживания — Включено в стоимость; aliases: Варианты проживания Включено в стоимость; accommodation.included | boolean / boolean / — | true / true | tour_accommodation_options.included |
| `accommodation.supplement` | Варианты проживания — Доплата за проживание; aliases: Варианты проживания Доплата за проживание; accommodation.supplement | money / amount / — | true / true | tour_accommodation_options.supplement |
| `accommodation.currency` | Варианты проживания — Валюта; aliases: Варианты проживания Валюта; accommodation.currency | text / enum / — | true / true | tour_accommodation_options.currency |
| `accommodation.description` | Варианты проживания — Описание; aliases: Варианты проживания Описание; accommodation.description | text / text / — | true / true | tour_accommodation_options.description |
| `accommodation.sort` | Варианты проживания — Порядок показа; aliases: Варианты проживания Порядок показа; accommodation.sort | number / number / — | true / true | tour_accommodation_options.sort |
| `accommodation.source_owner` | Варианты проживания — Источник данных; aliases: Варианты проживания Источник данных; accommodation.source_owner | text / metadata / — | false / true | tour_accommodation_options.source_owner; Служебные данные не включаются в поисковый документ |
| `accommodation.source_key` | Варианты проживания — Ключ источника; aliases: Варианты проживания Ключ источника; accommodation.source_key | text / metadata / — | false / true | tour_accommodation_options.source_key; Служебные данные не включаются в поисковый документ |
| `accommodation.source_sync_at` | Варианты проживания — Время обновления из источника; aliases: Варианты проживания Время обновления из источника; accommodation.source_sync_at | text / metadata / — | false / true | tour_accommodation_options.source_sync_at; Служебные данные не включаются в поисковый документ |
| `accommodation.created_at` | Варианты проживания — Создано; aliases: Варианты проживания Создано; accommodation.created_at | date / date / — | true / true | tour_accommodation_options.created_at |
| `accommodation.updated_at` | Варианты проживания — Изменено; aliases: Варианты проживания Изменено; accommodation.updated_at | date / date / — | true / true | tour_accommodation_options.updated_at |

## audience — 12

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `audience.tour_id` | Возраст и состав группы — Тур; aliases: Возраст и состав группы Тур; audience.tour_id | text / metadata / — | false / true | tour_audience_rules.tour_id; Служебные данные не включаются в поисковый документ |
| `audience.min_age` | Возраст и состав группы — Минимальный возраст; aliases: Возраст и состав группы Минимальный возраст; audience.min_age | number / number / — | true / true | tour_audience_rules.min_age |
| `audience.max_age` | Возраст и состав группы — Максимальный возраст; aliases: Возраст и состав группы Максимальный возраст; audience.max_age | number / number / — | true / true | tour_audience_rules.max_age |
| `audience.min_group_size` | Возраст и состав группы — Минимальный размер группы; aliases: Возраст и состав группы Минимальный размер группы; audience.min_group_size | number / number / — | true / true | tour_audience_rules.min_group_size |
| `audience.max_group_size` | Возраст и состав группы — Максимальный размер группы; aliases: Возраст и состав группы Максимальный размер группы; audience.max_group_size | number / number / — | true / true | tour_audience_rules.max_group_size |
| `audience.child_policy` | Возраст и состав группы — Условия для детей; aliases: Возраст и состав группы Условия для детей; audience.child_policy | text / text / — | true / true | tour_audience_rules.child_policy |
| `audience.notes` | Возраст и состав группы — Примечания; aliases: Возраст и состав группы Примечания; audience.notes | text / text / — | true / true | tour_audience_rules.notes |
| `audience.source_owner` | Возраст и состав группы — Источник данных; aliases: Возраст и состав группы Источник данных; audience.source_owner | text / metadata / — | false / true | tour_audience_rules.source_owner; Служебные данные не включаются в поисковый документ |
| `audience.source_key` | Возраст и состав группы — Ключ источника; aliases: Возраст и состав группы Ключ источника; audience.source_key | text / metadata / — | false / true | tour_audience_rules.source_key; Служебные данные не включаются в поисковый документ |
| `audience.source_sync_at` | Возраст и состав группы — Время обновления из источника; aliases: Возраст и состав группы Время обновления из источника; audience.source_sync_at | text / metadata / — | false / true | tour_audience_rules.source_sync_at; Служебные данные не включаются в поисковый документ |
| `audience.created_at` | Возраст и состав группы — Создано; aliases: Возраст и состав группы Создано; audience.created_at | date / date / — | true / true | tour_audience_rules.created_at |
| `audience.updated_at` | Возраст и состав группы — Изменено; aliases: Возраст и состав группы Изменено; audience.updated_at | date / date / — | true / true | tour_audience_rules.updated_at |

## blog — 52

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `blog.activeFrom` | Статьи — Дата публикации; aliases: Статьи Дата публикации; blog.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `blog.code` | Статьи — Адрес страницы; aliases: Статьи Адрес страницы; blog.code | text / identifier / — | true / true | Производное / без source в записи |
| `blog.createdAt` | Статьи — Создано; aliases: Статьи Создано; blog.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `blog.detailImage.alt` | Статьи — Главное фото / Описание изображения; aliases: Статьи Главное фото / Описание изображения; blog.detailImage.alt | text / text / — | true / true | Производное / без source в записи |
| `blog.detailImage.height` | Статьи — Главное фото / Высота изображения; aliases: Статьи Главное фото / Высота изображения; blog.detailImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `blog.detailImage.src` | Статьи — Главное фото / Изображение; aliases: Статьи Главное фото / Изображение; blog.detailImage.src | media / url / — | true / true | Производное / без source в записи |
| `blog.detailImage.width` | Статьи — Главное фото / Ширина изображения; aliases: Статьи Главное фото / Ширина изображения; blog.detailImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `blog.detailText` | Статьи — Полное описание; aliases: Статьи Полное описание; blog.detailText | text / html / — | true / true | Производное / без source в записи |
| `blog.href` | Статьи — Ссылка; aliases: Статьи Ссылка; blog.href | media / url / — | true / true | Производное / без source в записи |
| `blog.id` | Статьи — Идентификатор; aliases: Статьи Идентификатор; blog.id | text / identifier / — | true / true | Производное / без source в записи |
| `blog.kind` | Статьи — Вид; aliases: Статьи Вид; blog.kind | text / metadata / — | false / true | Производное / без source в записи |
| `blog.name` | Статьи — Название; aliases: Статьи Название; blog.name | text / text / — | true / true | Производное / без source в записи |
| `blog.previewImage.alt` | Статьи — Фото для списка / Описание изображения; aliases: Статьи Фото для списка / Описание изображения; blog.previewImage.alt | text / text / — | true / true | Производное / без source в записи |
| `blog.previewImage.height` | Статьи — Фото для списка / Высота изображения; aliases: Статьи Фото для списка / Высота изображения; blog.previewImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `blog.previewImage.src` | Статьи — Фото для списка / Изображение; aliases: Статьи Фото для списка / Изображение; blog.previewImage.src | media / url / — | true / true | Производное / без source в записи |
| `blog.previewImage.width` | Статьи — Фото для списка / Ширина изображения; aliases: Статьи Фото для списка / Ширина изображения; blog.previewImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `blog.previewText` | Статьи — Краткое описание; aliases: Статьи Краткое описание; blog.previewText | text / html / — | true / true | Производное / без source в записи |
| `blog.properties.author` | Статьи — Свойства / Автор; aliases: Статьи Свойства / Автор; blog.properties.author | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.avatar.alt` | Статьи — Свойства / Фото / Описание изображения; aliases: Статьи Свойства / Фото / Описание изображения; blog.properties.avatar.alt | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.avatar.height` | Статьи — Свойства / Фото / Высота изображения; aliases: Статьи Свойства / Фото / Высота изображения; blog.properties.avatar.height | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.avatar.src` | Статьи — Свойства / Фото / Изображение; aliases: Статьи Свойства / Фото / Изображение; blog.properties.avatar.src | media / url / — | true / true | Производное / без source в записи |
| `blog.properties.avatar.width` | Статьи — Свойства / Фото / Ширина изображения; aliases: Статьи Свойства / Фото / Ширина изображения; blog.properties.avatar.width | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.date_edited` | Статьи — Свойства / Дата проверки редактором; aliases: Статьи Свойства / Дата проверки редактором; blog.properties.date_edited | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.gallery.alt` | Статьи — Свойства / Фотогалерея / Описание изображения; aliases: Статьи Свойства / Фотогалерея / Описание изображения; blog.properties.gallery.alt | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.gallery.height` | Статьи — Свойства / Фотогалерея / Высота изображения; aliases: Статьи Свойства / Фотогалерея / Высота изображения; blog.properties.gallery.height | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.gallery.src` | Статьи — Свойства / Фотогалерея / Изображение; aliases: Статьи Свойства / Фотогалерея / Изображение; blog.properties.gallery.src | media / url / — | true / true | Производное / без source в записи |
| `blog.properties.gallery.width` | Статьи — Свойства / Фотогалерея / Ширина изображения; aliases: Статьи Свойства / Фотогалерея / Ширина изображения; blog.properties.gallery.width | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.img_banner.alt` | Статьи — Свойства / Баннер / Описание изображения; aliases: Статьи Свойства / Баннер / Описание изображения; blog.properties.img_banner.alt | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.img_banner.height` | Статьи — Свойства / Баннер / Высота изображения; aliases: Статьи Свойства / Баннер / Высота изображения; blog.properties.img_banner.height | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.img_banner.src` | Статьи — Свойства / Баннер / Изображение; aliases: Статьи Свойства / Баннер / Изображение; blog.properties.img_banner.src | media / url / — | true / true | Производное / без source в записи |
| `blog.properties.img_banner.width` | Статьи — Свойства / Баннер / Ширина изображения; aliases: Статьи Свойства / Баннер / Ширина изображения; blog.properties.img_banner.width | text / metadata / — | false / true | Производное / без source в записи |
| `blog.properties.is_case` | Статьи — Свойства / Это кейс; aliases: Статьи Свойства / Это кейс; blog.properties.is_case | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.regions` | Статьи — Свойства / Регион; aliases: Статьи Свойства / Регион; blog.properties.regions | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.regions_article` | Статьи — Свойства / Регионы статьи; aliases: Статьи Свойства / Регионы статьи; blog.properties.regions_article | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.regions_item_tour` | Статьи — Свойства / Регион туров; aliases: Статьи Свойства / Регион туров; blog.properties.regions_item_tour | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.regions_item_tours` | Статьи — Свойства / Регионы туров; aliases: Статьи Свойства / Регионы туров; blog.properties.regions_item_tours | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.same_articles` | Статьи — Свойства / Связанные статьи; aliases: Статьи Свойства / Связанные статьи; blog.properties.same_articles | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.subtitle` | Статьи — Свойства / Подзаголовок; aliases: Статьи Свойства / Подзаголовок; blog.properties.subtitle | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.tags` | Статьи — Свойства / Метки; aliases: Статьи Свойства / Метки; blog.properties.tags | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.text_banner` | Статьи — Свойства / Текст баннера; aliases: Статьи Свойства / Текст баннера; blog.properties.text_banner | text / text / — | true / true | Производное / без source в записи |
| `blog.properties.toures_card` | Статьи — Свойства / Связанные туры; aliases: Статьи Свойства / Связанные туры; blog.properties.toures_card | relation / reference / — | true / true | Производное / без source в записи |
| `blog.properties.types` | Статьи — Свойства / Вид тура; aliases: Статьи Свойства / Вид тура; blog.properties.types | relation / reference / — | true / true | Производное / без source в записи |
| `blog.rating` | Статьи — Рейтинг; aliases: Статьи Рейтинг; blog.rating | number / number / — | true / true | Производное / без source в записи |
| `blog.readingMinutes` | Статьи — Время чтения; aliases: Статьи Время чтения; blog.readingMinutes | number / number / — | true / true | Производное / без source в записи |
| `blog.seo.description` | Статьи — Поисковое продвижение / Описание; aliases: Статьи Поисковое продвижение / Описание; blog.seo.description | text / text / — | true / true | Производное / без source в записи |
| `blog.seo.h1` | Статьи — Поисковое продвижение / Заголовок страницы; aliases: Статьи Поисковое продвижение / Заголовок страницы; blog.seo.h1 | text / text / — | true / true | Производное / без source в записи |
| `blog.seo.title` | Статьи — Поисковое продвижение / Заголовок; aliases: Статьи Поисковое продвижение / Заголовок; blog.seo.title | text / text / — | true / true | Производное / без source в записи |
| `blog.sort` | Статьи — Порядок показа; aliases: Статьи Порядок показа; blog.sort | number / number / — | true / true | Производное / без source в записи |
| `blog.updatedAt` | Статьи — Изменено; aliases: Статьи Изменено; blog.updatedAt | text / metadata / — | false / true | Производное / без source в записи |
| `blog.viewCount` | Статьи — Количество просмотров; aliases: Статьи Количество просмотров; blog.viewCount | number / number / — | true / true | Производное / без source в записи |
| `blog.voteCount` | Статьи — Количество оценок; aliases: Статьи Количество оценок; blog.voteCount | number / number / — | true / true | Производное / без source в записи |
| `blog.voteSum` | Статьи — Сумма оценок; aliases: Статьи Сумма оценок; blog.voteSum | number / number / — | true / true | Производное / без source в записи |

## cabin — 18

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `cabin.activeFrom` | Каюты — Дата публикации; aliases: Каюты Дата публикации; cabin.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `cabin.code` | Каюты — Адрес страницы; aliases: Каюты Адрес страницы; cabin.code | text / identifier / — | true / true | Производное / без source в записи |
| `cabin.createdAt` | Каюты — Создано; aliases: Каюты Создано; cabin.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `cabin.detailImage.alt` | Каюты — Главное фото / Описание изображения; aliases: Каюты Главное фото / Описание изображения; cabin.detailImage.alt | text / text / — | true / true | Производное / без source в записи |
| `cabin.detailImage.height` | Каюты — Главное фото / Высота изображения; aliases: Каюты Главное фото / Высота изображения; cabin.detailImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `cabin.detailImage.src` | Каюты — Главное фото / Изображение; aliases: Каюты Главное фото / Изображение; cabin.detailImage.src | media / url / — | true / true | Производное / без source в записи |
| `cabin.detailImage.width` | Каюты — Главное фото / Ширина изображения; aliases: Каюты Главное фото / Ширина изображения; cabin.detailImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `cabin.detailText` | Каюты — Полное описание; aliases: Каюты Полное описание; cabin.detailText | text / html / — | true / true | Производное / без source в записи |
| `cabin.href` | Каюты — Ссылка; aliases: Каюты Ссылка; cabin.href | media / url / — | true / true | Производное / без source в записи |
| `cabin.id` | Каюты — Идентификатор; aliases: Каюты Идентификатор; cabin.id | text / identifier / — | true / true | Производное / без source в записи |
| `cabin.kind` | Каюты — Вид; aliases: Каюты Вид; cabin.kind | text / metadata / — | false / true | Производное / без source в записи |
| `cabin.name` | Каюты — Название; aliases: Каюты Название; cabin.name | text / text / — | true / true | Производное / без source в записи |
| `cabin.previewImage.alt` | Каюты — Фото для списка / Описание изображения; aliases: Каюты Фото для списка / Описание изображения; cabin.previewImage.alt | text / text / — | true / true | Производное / без source в записи |
| `cabin.previewImage.height` | Каюты — Фото для списка / Высота изображения; aliases: Каюты Фото для списка / Высота изображения; cabin.previewImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `cabin.previewImage.src` | Каюты — Фото для списка / Изображение; aliases: Каюты Фото для списка / Изображение; cabin.previewImage.src | media / url / — | true / true | Производное / без source в записи |
| `cabin.previewImage.width` | Каюты — Фото для списка / Ширина изображения; aliases: Каюты Фото для списка / Ширина изображения; cabin.previewImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `cabin.previewText` | Каюты — Краткое описание; aliases: Каюты Краткое описание; cabin.previewText | text / html / — | true / true | Производное / без source в записи |
| `cabin.updatedAt` | Каюты — Изменено; aliases: Каюты Изменено; cabin.updatedAt | text / metadata / — | false / true | Производное / без source в записи |

## cancelled_departure — 12

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `cancelled_departure.id` | Отменённый заезд — Заезды — Идентификатор; aliases: отменённый заезд Заезды — Идентификатор; cancelled_departure.id | text / identifier / — | true / true | tour_departures.id |
| `cancelled_departure.tour_id` | Отменённый заезд — Заезды — Тур; aliases: отменённый заезд Заезды — Тур; cancelled_departure.tour_id | text / metadata / — | false / true | tour_departures.tour_id; Служебные данные не включаются в поисковый документ |
| `cancelled_departure.starts_on` | Отменённый заезд — Заезды — Начало заезда; aliases: отменённый заезд Заезды — Начало заезда; cancelled_departure.starts_on | date / date / — | true / true | tour_departures.starts_on |
| `cancelled_departure.ends_on` | Отменённый заезд — Заезды — Окончание заезда; aliases: отменённый заезд Заезды — Окончание заезда; cancelled_departure.ends_on | date / date / — | true / true | tour_departures.ends_on |
| `cancelled_departure.status` | Отменённый заезд — Заезды — Состояние; aliases: отменённый заезд Заезды — Состояние; cancelled_departure.status | text / enum / — | true / true | tour_departures.status |
| `cancelled_departure.note` | Отменённый заезд — Заезды — Примечание; aliases: отменённый заезд Заезды — Примечание; cancelled_departure.note | text / text / — | true / true | tour_departures.note |
| `cancelled_departure.sort` | Отменённый заезд — Заезды — Порядок показа; aliases: отменённый заезд Заезды — Порядок показа; cancelled_departure.sort | number / number / — | true / true | tour_departures.sort |
| `cancelled_departure.source_owner` | Отменённый заезд — Заезды — Источник данных; aliases: отменённый заезд Заезды — Источник данных; cancelled_departure.source_owner | text / metadata / — | false / true | tour_departures.source_owner; Служебные данные не включаются в поисковый документ |
| `cancelled_departure.source_key` | Отменённый заезд — Заезды — Ключ источника; aliases: отменённый заезд Заезды — Ключ источника; cancelled_departure.source_key | text / metadata / — | false / true | tour_departures.source_key; Служебные данные не включаются в поисковый документ |
| `cancelled_departure.source_sync_at` | Отменённый заезд — Заезды — Время обновления из источника; aliases: отменённый заезд Заезды — Время обновления из источника; cancelled_departure.source_sync_at | text / metadata / — | false / true | tour_departures.source_sync_at; Служебные данные не включаются в поисковый документ |
| `cancelled_departure.created_at` | Отменённый заезд — Заезды — Создано; aliases: отменённый заезд Заезды — Создано; cancelled_departure.created_at | date / date / — | true / true | tour_departures.created_at |
| `cancelled_departure.updated_at` | Отменённый заезд — Заезды — Изменено; aliases: отменённый заезд Заезды — Изменено; cancelled_departure.updated_at | date / date / — | true / true | tour_departures.updated_at |

## cancelled_price — 15

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `cancelled_price.id` | Отменённый заезд — Тарифы — Идентификатор; aliases: отменённый заезд Тарифы — Идентификатор; cancelled_price.id | text / identifier / — | true / true | tour_prices.id |
| `cancelled_price.tour_id` | Отменённый заезд — Тарифы — Тур; aliases: отменённый заезд Тарифы — Тур; cancelled_price.tour_id | text / metadata / — | false / true | tour_prices.tour_id; Служебные данные не включаются в поисковый документ |
| `cancelled_price.departure_id` | Отменённый заезд — Тарифы — Заезд; aliases: отменённый заезд Тарифы — Заезд; cancelled_price.departure_id | relation / reference / — | true / true | tour_prices.departure_id |
| `cancelled_price.audience_code` | Отменённый заезд — Тарифы — Категория туристов; aliases: отменённый заезд Тарифы — Категория туристов; cancelled_price.audience_code | text / enum / — | true / true | tour_prices.audience_code |
| `cancelled_price.label` | Отменённый заезд — Тарифы — Подпись; aliases: отменённый заезд Тарифы — Подпись; cancelled_price.label | text / text / — | true / true | tour_prices.label |
| `cancelled_price.amount` | Отменённый заезд — Тарифы — Стоимость; aliases: отменённый заезд Тарифы — Стоимость; cancelled_price.amount | money / amount / — | true / true | tour_prices.amount |
| `cancelled_price.currency` | Отменённый заезд — Тарифы — Валюта; aliases: отменённый заезд Тарифы — Валюта; cancelled_price.currency | text / enum / — | true / true | tour_prices.currency |
| `cancelled_price.unit` | Отменённый заезд — Тарифы — Единица расчёта; aliases: отменённый заезд Тарифы — Единица расчёта; cancelled_price.unit | text / text / — | true / true | tour_prices.unit |
| `cancelled_price.note` | Отменённый заезд — Тарифы — Примечание; aliases: отменённый заезд Тарифы — Примечание; cancelled_price.note | text / text / — | true / true | tour_prices.note |
| `cancelled_price.sort` | Отменённый заезд — Тарифы — Порядок показа; aliases: отменённый заезд Тарифы — Порядок показа; cancelled_price.sort | number / number / — | true / true | tour_prices.sort |
| `cancelled_price.source_owner` | Отменённый заезд — Тарифы — Источник данных; aliases: отменённый заезд Тарифы — Источник данных; cancelled_price.source_owner | text / metadata / — | false / true | tour_prices.source_owner; Служебные данные не включаются в поисковый документ |
| `cancelled_price.source_key` | Отменённый заезд — Тарифы — Ключ источника; aliases: отменённый заезд Тарифы — Ключ источника; cancelled_price.source_key | text / metadata / — | false / true | tour_prices.source_key; Служебные данные не включаются в поисковый документ |
| `cancelled_price.source_sync_at` | Отменённый заезд — Тарифы — Время обновления из источника; aliases: отменённый заезд Тарифы — Время обновления из источника; cancelled_price.source_sync_at | text / metadata / — | false / true | tour_prices.source_sync_at; Служебные данные не включаются в поисковый документ |
| `cancelled_price.created_at` | Отменённый заезд — Тарифы — Создано; aliases: отменённый заезд Тарифы — Создано; cancelled_price.created_at | date / date / — | true / true | tour_prices.created_at |
| `cancelled_price.updated_at` | Отменённый заезд — Тарифы — Изменено; aliases: отменённый заезд Тарифы — Изменено; cancelled_price.updated_at | date / date / — | true / true | tour_prices.updated_at |

## case — 48

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `case.activeFrom` | Кейсы — Дата публикации; aliases: Кейсы Дата публикации; case.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `case.code` | Кейсы — Адрес страницы; aliases: Кейсы Адрес страницы; case.code | text / identifier / — | true / true | Производное / без source в записи |
| `case.createdAt` | Кейсы — Создано; aliases: Кейсы Создано; case.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `case.detailImage.alt` | Кейсы — Главное фото / Описание изображения; aliases: Кейсы Главное фото / Описание изображения; case.detailImage.alt | text / text / — | true / true | Производное / без source в записи |
| `case.detailImage.height` | Кейсы — Главное фото / Высота изображения; aliases: Кейсы Главное фото / Высота изображения; case.detailImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `case.detailImage.src` | Кейсы — Главное фото / Изображение; aliases: Кейсы Главное фото / Изображение; case.detailImage.src | media / url / — | true / true | Производное / без source в записи |
| `case.detailImage.width` | Кейсы — Главное фото / Ширина изображения; aliases: Кейсы Главное фото / Ширина изображения; case.detailImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `case.detailText` | Кейсы — Полное описание; aliases: Кейсы Полное описание; case.detailText | text / html / — | true / true | Производное / без source в записи |
| `case.href` | Кейсы — Ссылка; aliases: Кейсы Ссылка; case.href | media / url / — | true / true | Производное / без source в записи |
| `case.id` | Кейсы — Идентификатор; aliases: Кейсы Идентификатор; case.id | text / identifier / — | true / true | Производное / без source в записи |
| `case.kind` | Кейсы — Вид; aliases: Кейсы Вид; case.kind | text / metadata / — | false / true | Производное / без source в записи |
| `case.name` | Кейсы — Название; aliases: Кейсы Название; case.name | text / text / — | true / true | Производное / без source в записи |
| `case.previewImage.alt` | Кейсы — Фото для списка / Описание изображения; aliases: Кейсы Фото для списка / Описание изображения; case.previewImage.alt | text / text / — | true / true | Производное / без source в записи |
| `case.previewImage.height` | Кейсы — Фото для списка / Высота изображения; aliases: Кейсы Фото для списка / Высота изображения; case.previewImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `case.previewImage.src` | Кейсы — Фото для списка / Изображение; aliases: Кейсы Фото для списка / Изображение; case.previewImage.src | media / url / — | true / true | Производное / без source в записи |
| `case.previewImage.width` | Кейсы — Фото для списка / Ширина изображения; aliases: Кейсы Фото для списка / Ширина изображения; case.previewImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `case.previewText` | Кейсы — Краткое описание; aliases: Кейсы Краткое описание; case.previewText | text / html / — | true / true | Производное / без source в записи |
| `case.properties.author` | Кейсы — Свойства / Автор; aliases: Кейсы Свойства / Автор; case.properties.author | text / text / — | true / true | Производное / без source в записи |
| `case.properties.avatar.alt` | Кейсы — Свойства / Фото / Описание изображения; aliases: Кейсы Свойства / Фото / Описание изображения; case.properties.avatar.alt | text / text / — | true / true | Производное / без source в записи |
| `case.properties.avatar.height` | Кейсы — Свойства / Фото / Высота изображения; aliases: Кейсы Свойства / Фото / Высота изображения; case.properties.avatar.height | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.avatar.src` | Кейсы — Свойства / Фото / Изображение; aliases: Кейсы Свойства / Фото / Изображение; case.properties.avatar.src | media / url / — | true / true | Производное / без source в записи |
| `case.properties.avatar.width` | Кейсы — Свойства / Фото / Ширина изображения; aliases: Кейсы Свойства / Фото / Ширина изображения; case.properties.avatar.width | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.date_edited` | Кейсы — Свойства / Дата проверки редактором; aliases: Кейсы Свойства / Дата проверки редактором; case.properties.date_edited | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.gallery.alt` | Кейсы — Свойства / Фотогалерея / Описание изображения; aliases: Кейсы Свойства / Фотогалерея / Описание изображения; case.properties.gallery.alt | text / text / — | true / true | Производное / без source в записи |
| `case.properties.gallery.height` | Кейсы — Свойства / Фотогалерея / Высота изображения; aliases: Кейсы Свойства / Фотогалерея / Высота изображения; case.properties.gallery.height | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.gallery.src` | Кейсы — Свойства / Фотогалерея / Изображение; aliases: Кейсы Свойства / Фотогалерея / Изображение; case.properties.gallery.src | media / url / — | true / true | Производное / без source в записи |
| `case.properties.gallery.width` | Кейсы — Свойства / Фотогалерея / Ширина изображения; aliases: Кейсы Свойства / Фотогалерея / Ширина изображения; case.properties.gallery.width | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.img_banner.alt` | Кейсы — Свойства / Баннер / Описание изображения; aliases: Кейсы Свойства / Баннер / Описание изображения; case.properties.img_banner.alt | text / text / — | true / true | Производное / без source в записи |
| `case.properties.img_banner.height` | Кейсы — Свойства / Баннер / Высота изображения; aliases: Кейсы Свойства / Баннер / Высота изображения; case.properties.img_banner.height | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.img_banner.src` | Кейсы — Свойства / Баннер / Изображение; aliases: Кейсы Свойства / Баннер / Изображение; case.properties.img_banner.src | media / url / — | true / true | Производное / без source в записи |
| `case.properties.img_banner.width` | Кейсы — Свойства / Баннер / Ширина изображения; aliases: Кейсы Свойства / Баннер / Ширина изображения; case.properties.img_banner.width | text / metadata / — | false / true | Производное / без source в записи |
| `case.properties.is_case` | Кейсы — Свойства / Это кейс; aliases: Кейсы Свойства / Это кейс; case.properties.is_case | text / text / — | true / true | Производное / без source в записи |
| `case.properties.regions` | Кейсы — Свойства / Регион; aliases: Кейсы Свойства / Регион; case.properties.regions | relation / reference / — | true / true | Производное / без source в записи |
| `case.properties.regions_article` | Кейсы — Свойства / Регионы статьи; aliases: Кейсы Свойства / Регионы статьи; case.properties.regions_article | relation / reference / — | true / true | Производное / без source в записи |
| `case.properties.same_articles` | Кейсы — Свойства / Связанные статьи; aliases: Кейсы Свойства / Связанные статьи; case.properties.same_articles | relation / reference / — | true / true | Производное / без source в записи |
| `case.properties.text_banner` | Кейсы — Свойства / Текст баннера; aliases: Кейсы Свойства / Текст баннера; case.properties.text_banner | text / text / — | true / true | Производное / без source в записи |
| `case.properties.toures_card` | Кейсы — Свойства / Связанные туры; aliases: Кейсы Свойства / Связанные туры; case.properties.toures_card | relation / reference / — | true / true | Производное / без source в записи |
| `case.properties.types` | Кейсы — Свойства / Вид тура; aliases: Кейсы Свойства / Вид тура; case.properties.types | relation / reference / — | true / true | Производное / без source в записи |
| `case.rating` | Кейсы — Рейтинг; aliases: Кейсы Рейтинг; case.rating | number / number / — | true / true | Производное / без source в записи |
| `case.readingMinutes` | Кейсы — Время чтения; aliases: Кейсы Время чтения; case.readingMinutes | number / number / — | true / true | Производное / без source в записи |
| `case.seo.description` | Кейсы — Поисковое продвижение / Описание; aliases: Кейсы Поисковое продвижение / Описание; case.seo.description | text / text / — | true / true | Производное / без source в записи |
| `case.seo.h1` | Кейсы — Поисковое продвижение / Заголовок страницы; aliases: Кейсы Поисковое продвижение / Заголовок страницы; case.seo.h1 | text / text / — | true / true | Производное / без source в записи |
| `case.seo.title` | Кейсы — Поисковое продвижение / Заголовок; aliases: Кейсы Поисковое продвижение / Заголовок; case.seo.title | text / text / — | true / true | Производное / без source в записи |
| `case.sort` | Кейсы — Порядок показа; aliases: Кейсы Порядок показа; case.sort | number / number / — | true / true | Производное / без source в записи |
| `case.updatedAt` | Кейсы — Изменено; aliases: Кейсы Изменено; case.updatedAt | text / metadata / — | false / true | Производное / без source в записи |
| `case.viewCount` | Кейсы — Количество просмотров; aliases: Кейсы Количество просмотров; case.viewCount | number / number / — | true / true | Производное / без source в записи |
| `case.voteCount` | Кейсы — Количество оценок; aliases: Кейсы Количество оценок; case.voteCount | number / number / — | true / true | Производное / без source в записи |
| `case.voteSum` | Кейсы — Сумма оценок; aliases: Кейсы Сумма оценок; case.voteSum | number / number / — | true / true | Производное / без source в записи |

## collection — 23

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `collection.id` | Коллекции — Идентификатор; aliases: Коллекции Идентификатор; collection.id | text / identifier / — | true / true | tour_sections.id |
| `collection.bitrix_id` | Коллекции — Номер в Битрикс; aliases: Коллекции Номер в Битрикс; collection.bitrix_id | text / identifier / — | true / true | tour_sections.bitrix_id |
| `collection.name` | Коллекции — Название; aliases: Коллекции Название; collection.name | text / text / — | true / true | tour_sections.name |
| `collection.sort` | Коллекции — Порядок показа; aliases: Коллекции Порядок показа; collection.sort | number / number / — | true / true | tour_sections.sort |
| `collection.parent_id` | Коллекции — Родительская коллекция; aliases: Коллекции Родительская коллекция; collection.parent_id | relation / reference / — | true / true | tour_sections.parent_id |
| `collection.created_at` | Коллекции — Создано; aliases: Коллекции Создано; collection.created_at | date / date / — | true / true | tour_sections.created_at |
| `collection.updated_at` | Коллекции — Изменено; aliases: Коллекции Изменено; collection.updated_at | date / date / — | true / true | tour_sections.updated_at |
| `collection.code` | Коллекции — Адрес страницы; aliases: Коллекции Адрес страницы; collection.code | text / identifier / — | true / true | tour_sections.code |
| `collection.active` | Коллекции — Активен; aliases: Коллекции Активен; collection.active | boolean / boolean / — | true / true | tour_sections.active |
| `collection.description` | Коллекции — Описание; aliases: Коллекции Описание; collection.description | text / text / — | true / true | tour_sections.description |
| `collection.picture` | Коллекции — Изображение; aliases: Коллекции Изображение; collection.picture | media / url / — | true / true | tour_sections.picture |
| `collection.seo_data` | Коллекции — Настройки для поисковых систем; aliases: Коллекции Настройки для поисковых систем; collection.seo_data | text / structured / — | true / true | tour_sections.seo_data |
| `collection.canonicalPath` | Коллекции — Основной адрес страницы; aliases: Коллекции Основной адрес страницы; collection.canonicalPath | text / metadata / — | false / true | Производное / без source в записи |
| `collection.catalogPage.heading` | Коллекции — Оформление каталога / Заголовок страницы; aliases: Коллекции Оформление каталога / Заголовок страницы; collection.catalogPage.heading | text / text / — | true / true | Производное / без source в записи |
| `collection.catalogPage.parentRegion.href` | Коллекции — Оформление каталога / Родительский регион / Ссылка; aliases: Коллекции Оформление каталога / Родительский регион / Ссылка; collection.catalogPage.parentRegion.href | media / url / — | true / true | Производное / без source в записи |
| `collection.catalogPage.parentRegion.id` | Коллекции — Оформление каталога / Родительский регион / Идентификатор; aliases: Коллекции Оформление каталога / Родительский регион / Идентификатор; collection.catalogPage.parentRegion.id | text / identifier / — | true / true | Производное / без source в записи |
| `collection.catalogPage.parentRegion.name` | Коллекции — Оформление каталога / Родительский регион / Название; aliases: Коллекции Оформление каталога / Родительский регион / Название; collection.catalogPage.parentRegion.name | text / text / — | true / true | Производное / без source в записи |
| `collection.catalogPage.titleTemplate` | Коллекции — Оформление каталога / Шаблон заголовка; aliases: Коллекции Оформление каталога / Шаблон заголовка; collection.catalogPage.titleTemplate | text / text / — | true / true | Производное / без source в записи |
| `collection.detail_picture` | Коллекции — Главное фото; aliases: Коллекции Главное фото; collection.detail_picture | media / url / — | true / true | Производное / без source в записи |
| `collection.detail_text` | Коллекции — Полное описание; aliases: Коллекции Полное описание; collection.detail_text | text / html / — | true / true | Производное / без source в записи |
| `collection.href` | Коллекции — Ссылка; aliases: Коллекции Ссылка; collection.href | media / url / — | true / true | Производное / без source в записи |
| `collection.preview_picture` | Коллекции — Фото для списка; aliases: Коллекции Фото для списка; collection.preview_picture | media / url / — | true / true | Производное / без source в записи |
| `collection.preview_text` | Коллекции — Краткое описание; aliases: Коллекции Краткое описание; collection.preview_text | text / html / — | true / true | Производное / без source в записи |

## complexity — 13

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `complexity.id` | Сложность — Идентификатор; aliases: Сложность Идентификатор; complexity.id | text / identifier / — | true / true | complexity_levels.id |
| `complexity.bitrix_id` | Сложность — Номер в Битрикс; aliases: Сложность Номер в Битрикс; complexity.bitrix_id | text / identifier / — | true / true | complexity_levels.bitrix_id |
| `complexity.name` | Сложность — Название; aliases: Сложность Название; complexity.name | text / text / — | true / true | complexity_levels.name |
| `complexity.code` | Сложность — Адрес страницы; aliases: Сложность Адрес страницы; complexity.code | text / identifier / — | true / true | complexity_levels.code |
| `complexity.active` | Сложность — Активен; aliases: Сложность Активен; complexity.active | boolean / boolean / — | true / true | complexity_levels.active |
| `complexity.sort` | Сложность — Порядок показа; aliases: Сложность Порядок показа; complexity.sort | number / number / — | true / true | complexity_levels.sort |
| `complexity.created_at` | Сложность — Создано; aliases: Сложность Создано; complexity.created_at | date / date / — | true / true | complexity_levels.created_at |
| `complexity.updated_at` | Сложность — Изменено; aliases: Сложность Изменено; complexity.updated_at | date / date / — | true / true | complexity_levels.updated_at |
| `complexity.detail_picture` | Уровни сложности — Главное фото; aliases: Уровни сложности Главное фото; complexity.detail_picture | media / url / — | true / true | Производное / без source в записи |
| `complexity.detail_text` | Уровни сложности — Полное описание; aliases: Уровни сложности Полное описание; complexity.detail_text | text / html / — | true / true | Производное / без source в записи |
| `complexity.href` | Уровни сложности — Ссылка; aliases: Уровни сложности Ссылка; complexity.href | media / url / — | true / true | Производное / без source в записи |
| `complexity.preview_picture` | Уровни сложности — Фото для списка; aliases: Уровни сложности Фото для списка; complexity.preview_picture | media / url / — | true / true | Производное / без source в записи |
| `complexity.preview_text` | Уровни сложности — Краткое описание; aliases: Уровни сложности Краткое описание; complexity.preview_text | text / html / — | true / true | Производное / без source в записи |

## cost — 14

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `cost.id` | Что входит, не входит и доплаты — Идентификатор; aliases: Что входит, не входит и доплаты Идентификатор; cost.id | text / identifier / — | true / true | tour_cost_items.id |
| `cost.tour_id` | Что входит, не входит и доплаты — Тур; aliases: Что входит, не входит и доплаты Тур; cost.tour_id | text / metadata / — | false / true | tour_cost_items.tour_id; Служебные данные не включаются в поисковый документ |
| `cost.kind` | Что входит, не входит и доплаты — Вид; aliases: Что входит, не входит и доплаты Вид; cost.kind | text / enum / — | true / true | tour_cost_items.kind |
| `cost.label` | Что входит, не входит и доплаты — Подпись; aliases: Что входит, не входит и доплаты Подпись; cost.label | text / text / — | true / true | tour_cost_items.label |
| `cost.description` | Что входит, не входит и доплаты — Описание; aliases: Что входит, не входит и доплаты Описание; cost.description | text / text / — | true / true | tour_cost_items.description |
| `cost.amount` | Что входит, не входит и доплаты — Стоимость; aliases: Что входит, не входит и доплаты Стоимость; cost.amount | money / amount / — | true / true | tour_cost_items.amount |
| `cost.currency` | Что входит, не входит и доплаты — Валюта; aliases: Что входит, не входит и доплаты Валюта; cost.currency | text / enum / — | true / true | tour_cost_items.currency |
| `cost.unit` | Что входит, не входит и доплаты — Единица расчёта; aliases: Что входит, не входит и доплаты Единица расчёта; cost.unit | text / text / — | true / true | tour_cost_items.unit |
| `cost.sort` | Что входит, не входит и доплаты — Порядок показа; aliases: Что входит, не входит и доплаты Порядок показа; cost.sort | number / number / — | true / true | tour_cost_items.sort |
| `cost.source_owner` | Что входит, не входит и доплаты — Источник данных; aliases: Что входит, не входит и доплаты Источник данных; cost.source_owner | text / metadata / — | false / true | tour_cost_items.source_owner; Служебные данные не включаются в поисковый документ |
| `cost.source_key` | Что входит, не входит и доплаты — Ключ источника; aliases: Что входит, не входит и доплаты Ключ источника; cost.source_key | text / metadata / — | false / true | tour_cost_items.source_key; Служебные данные не включаются в поисковый документ |
| `cost.source_sync_at` | Что входит, не входит и доплаты — Время обновления из источника; aliases: Что входит, не входит и доплаты Время обновления из источника; cost.source_sync_at | text / metadata / — | false / true | tour_cost_items.source_sync_at; Служебные данные не включаются в поисковый документ |
| `cost.created_at` | Что входит, не входит и доплаты — Создано; aliases: Что входит, не входит и доплаты Создано; cost.created_at | date / date / — | true / true | tour_cost_items.created_at |
| `cost.updated_at` | Что входит, не входит и доплаты — Изменено; aliases: Что входит, не входит и доплаты Изменено; cost.updated_at | date / date / — | true / true | tour_cost_items.updated_at |

## cruise_company — 10

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `cruise_company.activeFrom` | Круизные компании — Дата публикации; aliases: Круизные компании Дата публикации; cruise_company.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `cruise_company.code` | Круизные компании — Адрес страницы; aliases: Круизные компании Адрес страницы; cruise_company.code | text / identifier / — | true / true | Производное / без source в записи |
| `cruise_company.createdAt` | Круизные компании — Создано; aliases: Круизные компании Создано; cruise_company.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `cruise_company.detailText` | Круизные компании — Полное описание; aliases: Круизные компании Полное описание; cruise_company.detailText | text / html / — | true / true | Производное / без source в записи |
| `cruise_company.href` | Круизные компании — Ссылка; aliases: Круизные компании Ссылка; cruise_company.href | media / url / — | true / true | Производное / без source в записи |
| `cruise_company.id` | Круизные компании — Идентификатор; aliases: Круизные компании Идентификатор; cruise_company.id | text / identifier / — | true / true | Производное / без source в записи |
| `cruise_company.kind` | Круизные компании — Вид; aliases: Круизные компании Вид; cruise_company.kind | text / metadata / — | false / true | Производное / без source в записи |
| `cruise_company.name` | Круизные компании — Название; aliases: Круизные компании Название; cruise_company.name | text / text / — | true / true | Производное / без source в записи |
| `cruise_company.previewText` | Круизные компании — Краткое описание; aliases: Круизные компании Краткое описание; cruise_company.previewText | text / html / — | true / true | Производное / без source в записи |
| `cruise_company.updatedAt` | Круизные компании — Изменено; aliases: Круизные компании Изменено; cruise_company.updatedAt | text / metadata / — | false / true | Производное / без source в записи |

## dates — 3

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `dates.date` | Тур — Даты / Дата; aliases: Тур Даты / Дата; dates.date | date / date / — | true / true | Производное / без source в записи |
| `dates.price_override` | Тур — Даты / Цена заезда; aliases: Тур Даты / Цена заезда; dates.price_override | money / amount / — | true / true | Производное / без source в записи |
| `dates.till` | Тур — Даты / Окончание заезда; aliases: Тур Даты / Окончание заезда; dates.till | date / date / — | true / true | Производное / без source в записи |

## departure — 12

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `departure.id` | Заезды — Идентификатор; aliases: Заезды Идентификатор; departure.id | text / identifier / — | true / true | tour_departures.id |
| `departure.tour_id` | Заезды — Тур; aliases: Заезды Тур; departure.tour_id | text / metadata / — | false / true | tour_departures.tour_id; Служебные данные не включаются в поисковый документ |
| `departure.starts_on` | Заезды — Начало заезда; aliases: дата; заезд; начало; дата заезда; начало заезда | date / date / — | true / true | tour_departures.starts_on |
| `departure.ends_on` | Заезды — Окончание заезда; aliases: конец заезда; окончание заезда; дата возвращения | date / date / — | true / true | tour_departures.ends_on |
| `departure.status` | Заезды — Состояние; aliases: Заезды Состояние; departure.status | text / enum / — | true / true | tour_departures.status |
| `departure.note` | Заезды — Примечание; aliases: Заезды Примечание; departure.note | text / text / — | true / true | tour_departures.note |
| `departure.sort` | Заезды — Порядок показа; aliases: Заезды Порядок показа; departure.sort | number / number / — | true / true | tour_departures.sort |
| `departure.source_owner` | Заезды — Источник данных; aliases: Заезды Источник данных; departure.source_owner | text / metadata / — | false / true | tour_departures.source_owner; Служебные данные не включаются в поисковый документ |
| `departure.source_key` | Заезды — Ключ источника; aliases: Заезды Ключ источника; departure.source_key | text / metadata / — | false / true | tour_departures.source_key; Служебные данные не включаются в поисковый документ |
| `departure.source_sync_at` | Заезды — Время обновления из источника; aliases: Заезды Время обновления из источника; departure.source_sync_at | text / metadata / — | false / true | tour_departures.source_sync_at; Служебные данные не включаются в поисковый документ |
| `departure.created_at` | Заезды — Создано; aliases: Заезды Создано; departure.created_at | date / date / — | true / true | tour_departures.created_at |
| `departure.updated_at` | Заезды — Изменено; aliases: Заезды Изменено; departure.updated_at | date / date / — | true / true | tour_departures.updated_at |

## equipment — 15

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `equipment.id` | Снаряжение — Идентификатор; aliases: Снаряжение Идентификатор; equipment.id | text / identifier / — | true / true | tour_equipment_items.id |
| `equipment.tour_id` | Снаряжение — Тур; aliases: Снаряжение Тур; equipment.tour_id | text / metadata / — | false / true | tour_equipment_items.tour_id; Служебные данные не включаются в поисковый документ |
| `equipment.kind` | Снаряжение — Вид; aliases: Снаряжение Вид; equipment.kind | text / enum / — | true / true | tour_equipment_items.kind |
| `equipment.name` | Снаряжение — Название; aliases: Снаряжение Название; equipment.name | text / text / — | true / true | tour_equipment_items.name |
| `equipment.description` | Снаряжение — Описание; aliases: Снаряжение Описание; equipment.description | text / text / — | true / true | tour_equipment_items.description |
| `equipment.quantity` | Снаряжение — Количество; aliases: Снаряжение Количество; equipment.quantity | number / number / — | true / true | tour_equipment_items.quantity |
| `equipment.unit` | Снаряжение — Единица расчёта; aliases: Снаряжение Единица расчёта; equipment.unit | text / text / — | true / true | tour_equipment_items.unit |
| `equipment.fee_amount` | Снаряжение — Стоимость аренды; aliases: Снаряжение Стоимость аренды; equipment.fee_amount | money / amount / — | true / true | tour_equipment_items.fee_amount |
| `equipment.fee_currency` | Снаряжение — Валюта аренды; aliases: Снаряжение Валюта аренды; equipment.fee_currency | text / enum / — | true / true | tour_equipment_items.fee_currency |
| `equipment.sort` | Снаряжение — Порядок показа; aliases: Снаряжение Порядок показа; equipment.sort | number / number / — | true / true | tour_equipment_items.sort |
| `equipment.source_owner` | Снаряжение — Источник данных; aliases: Снаряжение Источник данных; equipment.source_owner | text / metadata / — | false / true | tour_equipment_items.source_owner; Служебные данные не включаются в поисковый документ |
| `equipment.source_key` | Снаряжение — Ключ источника; aliases: Снаряжение Ключ источника; equipment.source_key | text / metadata / — | false / true | tour_equipment_items.source_key; Служебные данные не включаются в поисковый документ |
| `equipment.source_sync_at` | Снаряжение — Время обновления из источника; aliases: Снаряжение Время обновления из источника; equipment.source_sync_at | text / metadata / — | false / true | tour_equipment_items.source_sync_at; Служебные данные не включаются в поисковый документ |
| `equipment.created_at` | Снаряжение — Создано; aliases: Снаряжение Создано; equipment.created_at | date / date / — | true / true | tour_equipment_items.created_at |
| `equipment.updated_at` | Снаряжение — Изменено; aliases: Снаряжение Изменено; equipment.updated_at | date / date / — | true / true | tour_equipment_items.updated_at |

## event — 16

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `event.id` | События программы — Идентификатор; aliases: События программы Идентификатор; event.id | text / identifier / — | true / true | tour_program_events.id |
| `event.tour_id` | События программы — Тур; aliases: События программы Тур; event.tour_id | text / metadata / — | false / true | tour_program_events.tour_id; Служебные данные не включаются в поисковый документ |
| `event.day_id` | События программы — День программы; aliases: События программы День программы; event.day_id | relation / reference / — | true / true | tour_program_events.day_id |
| `event.sequence` | События программы — Порядок в программе; aliases: События программы Порядок в программе; event.sequence | number / number / — | true / true | tour_program_events.sequence |
| `event.time_kind` | События программы — Точность времени; aliases: События программы Точность времени; event.time_kind | text / enum / — | true / true | tour_program_events.time_kind |
| `event.starts_at` | События программы — Начало события; aliases: События программы Начало события; event.starts_at | text / time / time | true / true | tour_program_events.starts_at |
| `event.ends_at` | События программы — Окончание события; aliases: События программы Окончание события; event.ends_at | text / time / time | true / true | tour_program_events.ends_at |
| `event.time_text` | События программы — Описание времени; aliases: События программы Описание времени; event.time_text | text / text / — | true / true | tour_program_events.time_text |
| `event.location_id` | События программы — Место маршрута; aliases: События программы Место маршрута; event.location_id | relation / reference / — | true / true | tour_program_events.location_id |
| `event.title` | События программы — Заголовок; aliases: События программы Заголовок; event.title | text / text / — | true / true | tour_program_events.title |
| `event.description` | События программы — Описание; aliases: События программы Описание; event.description | text / text / — | true / true | tour_program_events.description |
| `event.source_owner` | События программы — Источник данных; aliases: События программы Источник данных; event.source_owner | text / metadata / — | false / true | tour_program_events.source_owner; Служебные данные не включаются в поисковый документ |
| `event.source_key` | События программы — Ключ источника; aliases: События программы Ключ источника; event.source_key | text / metadata / — | false / true | tour_program_events.source_key; Служебные данные не включаются в поисковый документ |
| `event.source_sync_at` | События программы — Время обновления из источника; aliases: События программы Время обновления из источника; event.source_sync_at | text / metadata / — | false / true | tour_program_events.source_sync_at; Служебные данные не включаются в поисковый документ |
| `event.created_at` | События программы — Создано; aliases: События программы Создано; event.created_at | date / date / — | true / true | tour_program_events.created_at |
| `event.updated_at` | События программы — Изменено; aliases: События программы Изменено; event.updated_at | date / date / — | true / true | tour_program_events.updated_at |

## faq — 2

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `faq.answer` | Тур — Вопросы и ответы / Ответ; aliases: Тур Вопросы и ответы / Ответ; faq.answer | text / html / — | true / true | Производное / без source в записи |
| `faq.question` | Тур — Вопросы и ответы / Вопрос; aliases: Тур Вопросы и ответы / Вопрос; faq.question | text / text / — | true / true | Производное / без source в записи |

## faq_item — 11

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `faq_item.id` | Вопросы и ответы — Идентификатор; aliases: Вопросы и ответы Идентификатор; faq_item.id | text / identifier / — | true / true | tour_faq_items.id |
| `faq_item.tour_id` | Вопросы и ответы — Тур; aliases: Вопросы и ответы Тур; faq_item.tour_id | text / metadata / — | false / true | tour_faq_items.tour_id; Служебные данные не включаются в поисковый документ |
| `faq_item.question` | Вопросы и ответы — Вопрос; aliases: Вопросы и ответы Вопрос; faq_item.question | text / text / — | true / true | tour_faq_items.question |
| `faq_item.answer` | Вопросы и ответы — Ответ; aliases: Вопросы и ответы Ответ; faq_item.answer | text / html / — | true / true | tour_faq_items.answer |
| `faq_item.position` | Вопросы и ответы — Порядок показа; aliases: Вопросы и ответы Порядок показа; faq_item.position | number / number / — | true / true | tour_faq_items.position |
| `faq_item.status` | Вопросы и ответы — Состояние; aliases: Вопросы и ответы Состояние; faq_item.status | text / enum / — | true / true | tour_faq_items.status |
| `faq_item.source_owner` | Вопросы и ответы — Источник данных; aliases: Вопросы и ответы Источник данных; faq_item.source_owner | text / metadata / — | false / true | tour_faq_items.source_owner; Служебные данные не включаются в поисковый документ |
| `faq_item.source_key` | Вопросы и ответы — Ключ источника; aliases: Вопросы и ответы Ключ источника; faq_item.source_key | text / metadata / — | false / true | tour_faq_items.source_key; Служебные данные не включаются в поисковый документ |
| `faq_item.source_sync_at` | Вопросы и ответы — Время обновления из источника; aliases: Вопросы и ответы Время обновления из источника; faq_item.source_sync_at | text / metadata / — | false / true | tour_faq_items.source_sync_at; Служебные данные не включаются в поисковый документ |
| `faq_item.created_at` | Вопросы и ответы — Создано; aliases: Вопросы и ответы Создано; faq_item.created_at | date / date / — | true / true | tour_faq_items.created_at |
| `faq_item.updated_at` | Вопросы и ответы — Изменено; aliases: Вопросы и ответы Изменено; faq_item.updated_at | date / date / — | true / true | tour_faq_items.updated_at |

## gallery — 3

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `gallery.description` | Тур — Фотогалерея / Описание; aliases: Тур Фотогалерея / Описание; gallery.description | text / text / — | true / true | Производное / без source в записи |
| `gallery.file_url` | Тур — Фотогалерея / Адрес файла; aliases: Тур Фотогалерея / Адрес файла; gallery.file_url | media / url / — | true / true | Производное / без source в записи |
| `gallery.sort` | Тур — Фотогалерея / Порядок показа; aliases: Тур Фотогалерея / Порядок показа; gallery.sort | number / number / — | true / true | Производное / без source в записи |

## grouping — 10

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `grouping.activeFrom` | Группы направлений — Дата публикации; aliases: Группы направлений Дата публикации; grouping.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `grouping.code` | Группы направлений — Адрес страницы; aliases: Группы направлений Адрес страницы; grouping.code | text / identifier / — | true / true | Производное / без source в записи |
| `grouping.createdAt` | Группы направлений — Создано; aliases: Группы направлений Создано; grouping.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `grouping.detailText` | Группы направлений — Полное описание; aliases: Группы направлений Полное описание; grouping.detailText | text / html / — | true / true | Производное / без source в записи |
| `grouping.href` | Группы направлений — Ссылка; aliases: Группы направлений Ссылка; grouping.href | media / url / — | true / true | Производное / без source в записи |
| `grouping.id` | Группы направлений — Идентификатор; aliases: Группы направлений Идентификатор; grouping.id | text / identifier / — | true / true | Производное / без source в записи |
| `grouping.kind` | Группы направлений — Вид; aliases: Группы направлений Вид; grouping.kind | text / metadata / — | false / true | Производное / без source в записи |
| `grouping.name` | Группы направлений — Название; aliases: Группы направлений Название; grouping.name | text / text / — | true / true | Производное / без source в записи |
| `grouping.previewText` | Группы направлений — Краткое описание; aliases: Группы направлений Краткое описание; grouping.previewText | text / html / — | true / true | Производное / без source в записи |
| `grouping.updatedAt` | Группы направлений — Изменено; aliases: Группы направлений Изменено; grouping.updatedAt | text / metadata / — | false / true | Производное / без source в записи |

## impression — 13

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `impression.id` | Впечатления — Идентификатор; aliases: Впечатления Идентификатор; impression.id | text / identifier / — | true / true | impressions.id |
| `impression.bitrix_id` | Впечатления — Номер в Битрикс; aliases: Впечатления Номер в Битрикс; impression.bitrix_id | text / identifier / — | true / true | impressions.bitrix_id |
| `impression.name` | Впечатления — Название; aliases: Впечатления Название; impression.name | text / text / — | true / true | impressions.name |
| `impression.code` | Впечатления — Адрес страницы; aliases: Впечатления Адрес страницы; impression.code | text / identifier / — | true / true | impressions.code |
| `impression.active` | Впечатления — Активен; aliases: Впечатления Активен; impression.active | boolean / boolean / — | true / true | impressions.active |
| `impression.sort` | Впечатления — Порядок показа; aliases: Впечатления Порядок показа; impression.sort | number / number / — | true / true | impressions.sort |
| `impression.created_at` | Впечатления — Создано; aliases: Впечатления Создано; impression.created_at | date / date / — | true / true | impressions.created_at |
| `impression.updated_at` | Впечатления — Изменено; aliases: Впечатления Изменено; impression.updated_at | date / date / — | true / true | impressions.updated_at |
| `impression.detail_picture` | Впечатления — Главное фото; aliases: Впечатления Главное фото; impression.detail_picture | media / url / — | true / true | Производное / без source в записи |
| `impression.detail_text` | Впечатления — Полное описание; aliases: Впечатления Полное описание; impression.detail_text | text / html / — | true / true | Производное / без source в записи |
| `impression.href` | Впечатления — Ссылка; aliases: Впечатления Ссылка; impression.href | media / url / — | true / true | Производное / без source в записи |
| `impression.preview_picture` | Впечатления — Фото для списка; aliases: Впечатления Фото для списка; impression.preview_picture | media / url / — | true / true | Производное / без source в записи |
| `impression.preview_text` | Впечатления — Краткое описание; aliases: Впечатления Краткое описание; impression.preview_text | text / html / — | true / true | Производное / без source в записи |

## impression_link — 6

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `impression_link.tour_id` | Привязка: Впечатление — Тур; aliases: Привязка: Впечатление Тур; impression_link.tour_id | text / metadata / — | false / true | tour_impression_links.tour_id; Служебные данные не включаются в поисковый документ |
| `impression_link.impression_id` | Привязка: Впечатление — Впечатление; aliases: Привязка: Впечатление Впечатление; impression_link.impression_id | relation / reference / — | true / true | tour_impression_links.impression_id |
| `impression_link.sort` | Привязка: Впечатление — Порядок показа; aliases: Привязка: Впечатление Порядок показа; impression_link.sort | number / number / — | true / true | tour_impression_links.sort |
| `impression_link.source_owner` | Привязка: Впечатление — Источник данных; aliases: Привязка: Впечатление Источник данных; impression_link.source_owner | text / metadata / — | false / true | tour_impression_links.source_owner; Служебные данные не включаются в поисковый документ |
| `impression_link.source_key` | Привязка: Впечатление — Ключ источника; aliases: Привязка: Впечатление Ключ источника; impression_link.source_key | text / metadata / — | false / true | tour_impression_links.source_key; Служебные данные не включаются в поисковый документ |
| `impression_link.source_sync_at` | Привязка: Впечатление — Время обновления из источника; aliases: Привязка: Впечатление Время обновления из источника; impression_link.source_sync_at | text / metadata / — | false / true | tour_impression_links.source_sync_at; Служебные данные не включаются в поисковый документ |

## location — 11

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `location.id` | Географические места маршрута — Идентификатор; aliases: Географические места маршрута Идентификатор; location.id | text / identifier / — | true / true | tour_locations.id |
| `location.tour_id` | Географические места маршрута — Тур; aliases: Географические места маршрута Тур; location.tour_id | text / metadata / — | false / true | tour_locations.tour_id; Служебные данные не включаются в поисковый документ |
| `location.name` | Географические места маршрута — Название; aliases: Географические места маршрута Название; location.name | text / text / — | true / true | tour_locations.name |
| `location.address` | Географические места маршрута — Адрес; aliases: Географические места маршрута Адрес; location.address | text / text / — | true / true | tour_locations.address |
| `location.latitude` | Географические места маршрута — Широта; aliases: Географические места маршрута Широта; location.latitude | number / number / — | true / true | tour_locations.latitude |
| `location.longitude` | Географические места маршрута — Долгота; aliases: Географические места маршрута Долгота; location.longitude | number / number / — | true / true | tour_locations.longitude |
| `location.source_owner` | Географические места маршрута — Источник данных; aliases: Географические места маршрута Источник данных; location.source_owner | text / metadata / — | false / true | tour_locations.source_owner; Служебные данные не включаются в поисковый документ |
| `location.source_key` | Географические места маршрута — Ключ источника; aliases: Географические места маршрута Ключ источника; location.source_key | text / metadata / — | false / true | tour_locations.source_key; Служебные данные не включаются в поисковый документ |
| `location.source_sync_at` | Географические места маршрута — Время обновления из источника; aliases: Географические места маршрута Время обновления из источника; location.source_sync_at | text / metadata / — | false / true | tour_locations.source_sync_at; Служебные данные не включаются в поисковый документ |
| `location.created_at` | Географические места маршрута — Создано; aliases: Географические места маршрута Создано; location.created_at | date / date / — | true / true | tour_locations.created_at |
| `location.updated_at` | Географические места маршрута — Изменено; aliases: Географические места маршрута Изменено; location.updated_at | date / date / — | true / true | tour_locations.updated_at |

## meal — 14

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `meal.id` | Питание — Идентификатор; aliases: Питание Идентификатор; meal.id | text / identifier / — | true / true | tour_meal_items.id |
| `meal.tour_id` | Питание — Тур; aliases: Питание Тур; meal.tour_id | text / metadata / — | false / true | tour_meal_items.tour_id; Служебные данные не включаются в поисковый документ |
| `meal.day_id` | Питание — День программы; aliases: Питание День программы; meal.day_id | relation / reference / — | true / true | tour_meal_items.day_id |
| `meal.sequence` | Питание — Порядок в программе; aliases: Питание Порядок в программе; meal.sequence | number / number / — | true / true | tour_meal_items.sequence |
| `meal.meal_type` | Питание — Приём пищи; aliases: Питание Приём пищи; meal.meal_type | text / enum / — | true / true | tour_meal_items.meal_type |
| `meal.description` | Питание — Описание; aliases: Питание Описание; meal.description | text / text / — | true / true | tour_meal_items.description |
| `meal.included` | Питание — Включено в стоимость; aliases: Питание Включено в стоимость; meal.included | boolean / boolean / — | true / true | tour_meal_items.included |
| `meal.amount` | Питание — Стоимость; aliases: Питание Стоимость; meal.amount | money / amount / — | true / true | tour_meal_items.amount |
| `meal.currency` | Питание — Валюта; aliases: Питание Валюта; meal.currency | text / enum / — | true / true | tour_meal_items.currency |
| `meal.source_owner` | Питание — Источник данных; aliases: Питание Источник данных; meal.source_owner | text / metadata / — | false / true | tour_meal_items.source_owner; Служебные данные не включаются в поисковый документ |
| `meal.source_key` | Питание — Ключ источника; aliases: Питание Ключ источника; meal.source_key | text / metadata / — | false / true | tour_meal_items.source_key; Служебные данные не включаются в поисковый документ |
| `meal.source_sync_at` | Питание — Время обновления из источника; aliases: Питание Время обновления из источника; meal.source_sync_at | text / metadata / — | false / true | tour_meal_items.source_sync_at; Служебные данные не включаются в поисковый документ |
| `meal.created_at` | Питание — Создано; aliases: Питание Создано; meal.created_at | date / date / — | true / true | tour_meal_items.created_at |
| `meal.updated_at` | Питание — Изменено; aliases: Питание Изменено; meal.updated_at | date / date / — | true / true | tour_meal_items.updated_at |

## media — 19

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `media.id` | Медиафайлы — Идентификатор; aliases: Медиафайлы Идентификатор; media.id | text / identifier / — | true / true | tour_media_assets.id |
| `media.tour_id` | Медиафайлы — Тур; aliases: Медиафайлы Тур; media.tour_id | text / metadata / — | false / true | tour_media_assets.tour_id; Служебные данные не включаются в поисковый документ |
| `media.source_artifact_id` | Медиафайлы — Исходный файл; aliases: Медиафайлы Исходный файл; media.source_artifact_id | text / metadata / — | false / true | tour_media_assets.source_artifact_id; Служебные данные не включаются в поисковый документ |
| `media.destination` | Медиафайлы — Назначение изображения; aliases: Медиафайлы Назначение изображения; media.destination | text / enum / — | true / true | tour_media_assets.destination |
| `media.day_id` | Медиафайлы — День программы; aliases: Медиафайлы День программы; media.day_id | relation / reference / — | true / true | tour_media_assets.day_id |
| `media.position` | Медиафайлы — Порядок показа; aliases: Медиафайлы Порядок показа; media.position | number / number / — | true / true | tour_media_assets.position |
| `media.alt` | Медиафайлы — Описание изображения; aliases: Медиафайлы Описание изображения; media.alt | text / text / — | true / true | tour_media_assets.alt |
| `media.caption` | Медиафайлы — Подпись; aliases: Медиафайлы Подпись; media.caption | text / text / — | true / true | tour_media_assets.caption |
| `media.status` | Медиафайлы — Состояние; aliases: Медиафайлы Состояние; media.status | text / enum / — | true / true | tour_media_assets.status |
| `media.rights_note` | Медиафайлы — Права на использование; aliases: Медиафайлы Права на использование; media.rights_note | text / text / — | true / true | tour_media_assets.rights_note |
| `media.public_url` | Медиафайлы — Адрес файла; aliases: Медиафайлы Адрес файла; media.public_url | media / url / — | true / true | tour_media_assets.public_url |
| `media.media_type` | Медиафайлы — Тип файла; aliases: Медиафайлы Тип файла; media.media_type | text / enum / — | true / true | tour_media_assets.media_type |
| `media.byte_size` | Медиафайлы — Размер файла; aliases: Медиафайлы Размер файла; media.byte_size | number / number / — | true / true | tour_media_assets.byte_size |
| `media.sha256` | Медиафайлы — Контрольная сумма файла; aliases: Медиафайлы Контрольная сумма файла; media.sha256 | text / metadata / — | false / true | tour_media_assets.sha256; Служебные данные не включаются в поисковый документ |
| `media.source_owner` | Медиафайлы — Источник данных; aliases: Медиафайлы Источник данных; media.source_owner | text / metadata / — | false / true | tour_media_assets.source_owner; Служебные данные не включаются в поисковый документ |
| `media.source_key` | Медиафайлы — Ключ источника; aliases: Медиафайлы Ключ источника; media.source_key | text / metadata / — | false / true | tour_media_assets.source_key; Служебные данные не включаются в поисковый документ |
| `media.source_sync_at` | Медиафайлы — Время обновления из источника; aliases: Медиафайлы Время обновления из источника; media.source_sync_at | text / metadata / — | false / true | tour_media_assets.source_sync_at; Служебные данные не включаются в поисковый документ |
| `media.created_at` | Медиафайлы — Создано; aliases: Медиафайлы Создано; media.created_at | date / date / — | true / true | tour_media_assets.created_at |
| `media.updated_at` | Медиафайлы — Изменено; aliases: Медиафайлы Изменено; media.updated_at | date / date / — | true / true | tour_media_assets.updated_at |

## operator — 15

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `operator.id` | Туроператор — Идентификатор; aliases: Туроператор Идентификатор; operator.id | text / identifier / — | true / true | tour_operators.id |
| `operator.bitrix_id` | Туроператор — Номер в Битрикс; aliases: Туроператор Номер в Битрикс; operator.bitrix_id | text / identifier / — | true / true | tour_operators.bitrix_id |
| `operator.name` | Туроператор — Название; aliases: Туроператор Название; operator.name | text / text / — | true / true | tour_operators.name |
| `operator.code` | Туроператор — Адрес страницы; aliases: Туроператор Адрес страницы; operator.code | text / identifier / — | true / true | tour_operators.code |
| `operator.active` | Туроператор — Активен; aliases: Туроператор Активен; operator.active | boolean / boolean / — | true / true | tour_operators.active |
| `operator.sort` | Туроператор — Порядок показа; aliases: Туроператор Порядок показа; operator.sort | number / number / — | true / true | tour_operators.sort |
| `operator.preview_text` | Туроператор — Краткое описание; aliases: Туроператор Краткое описание; operator.preview_text | text / html / — | true / true | tour_operators.preview_text |
| `operator.detail_text` | Туроператор — Полное описание; aliases: Туроператор Полное описание; operator.detail_text | text / html / — | true / true | tour_operators.detail_text |
| `operator.preview_picture` | Туроператор — Фото для анонса; aliases: Туроператор Фото для анонса; operator.preview_picture | media / url / — | true / true | tour_operators.preview_picture |
| `operator.detail_picture` | Туроператор — Главное фото; aliases: Туроператор Главное фото; operator.detail_picture | media / url / — | true / true | tour_operators.detail_picture |
| `operator.created_at` | Туроператор — Создано; aliases: Туроператор Создано; operator.created_at | date / date / — | true / true | tour_operators.created_at |
| `operator.updated_at` | Туроператор — Изменено; aliases: Туроператор Изменено; operator.updated_at | date / date / — | true / true | tour_operators.updated_at |
| `operator.site_url` | Туроператор — Сайт туроператора; aliases: Туроператор Сайт туроператора; operator.site_url | media / url / — | true / true | tour_operators.site_url |
| `operator.contact_url` | Туроператор — Страница контактов; aliases: Туроператор Страница контактов; operator.contact_url | media / url / — | true / true | tour_operators.contact_url |
| `operator.href` | Туроператоры — Ссылка; aliases: Туроператоры Ссылка; operator.href | media / url / — | true / true | Производное / без source в записи |

## place — 18

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `place.id` | Места размещения — Идентификатор; aliases: Места размещения Идентификатор; place.id | text / identifier / — | true / true | places.id |
| `place.bitrix_id` | Места размещения — Номер в Битрикс; aliases: Места размещения Номер в Битрикс; place.bitrix_id | text / identifier / — | true / true | places.bitrix_id |
| `place.name` | Места размещения — Название; aliases: Места размещения Название; place.name | text / text / — | true / true | places.name |
| `place.code` | Места размещения — Адрес страницы; aliases: Места размещения Адрес страницы; place.code | text / identifier / — | true / true | places.code |
| `place.active` | Места размещения — Активен; aliases: Места размещения Активен; place.active | boolean / boolean / — | true / true | places.active |
| `place.sort` | Места размещения — Порядок показа; aliases: Места размещения Порядок показа; place.sort | number / number / — | true / true | places.sort |
| `place.preview_text` | Места размещения — Краткое описание; aliases: Места размещения Краткое описание; place.preview_text | text / html / — | true / true | places.preview_text |
| `place.detail_text` | Места размещения — Полное описание; aliases: Места размещения Полное описание; place.detail_text | text / html / — | true / true | places.detail_text |
| `place.preview_picture` | Места размещения — Фото для анонса; aliases: Места размещения Фото для анонса; place.preview_picture | media / url / — | true / true | places.preview_picture |
| `place.detail_picture` | Места размещения — Главное фото; aliases: Места размещения Главное фото; place.detail_picture | media / url / — | true / true | places.detail_picture |
| `place.properties` | Места размещения — Свойства; aliases: Места размещения Свойства; place.properties | text / structured / — | true / true | places.properties |
| `place.gallery` | Места размещения — Фотогалерея; aliases: Места размещения Фотогалерея; place.gallery | media / url / — | true / true | places.gallery |
| `place.created_at` | Места размещения — Создано; aliases: Места размещения Создано; place.created_at | date / date / — | true / true | places.created_at |
| `place.updated_at` | Места размещения — Изменено; aliases: Места размещения Изменено; place.updated_at | date / date / — | true / true | places.updated_at |
| `place.gallery.description` | Места размещения — Фотогалерея / Описание; aliases: Места размещения Фотогалерея / Описание; place.gallery.description | text / text / — | true / true | Производное / без source в записи |
| `place.gallery.file_url` | Места размещения — Фотогалерея / Адрес файла; aliases: Места размещения Фотогалерея / Адрес файла; place.gallery.file_url | media / url / — | true / true | Производное / без source в записи |
| `place.gallery.sort` | Места размещения — Фотогалерея / Порядок показа; aliases: Места размещения Фотогалерея / Порядок показа; place.gallery.sort | number / number / — | true / true | Производное / без source в записи |
| `place.href` | Места размещения — Ссылка; aliases: Места размещения Ссылка; place.href | media / url / — | true / true | Производное / без source в записи |

## place_link — 6

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `place_link.tour_id` | Привязка: Место размещения — Тур; aliases: Привязка: Место размещения Тур; place_link.tour_id | text / metadata / — | false / true | tour_place_links.tour_id; Служебные данные не включаются в поисковый документ |
| `place_link.place_id` | Привязка: Место размещения — Место размещения; aliases: Привязка: Место размещения Место размещения; place_link.place_id | relation / reference / — | true / true | tour_place_links.place_id |
| `place_link.sort` | Привязка: Место размещения — Порядок показа; aliases: Привязка: Место размещения Порядок показа; place_link.sort | number / number / — | true / true | tour_place_links.sort |
| `place_link.source_owner` | Привязка: Место размещения — Источник данных; aliases: Привязка: Место размещения Источник данных; place_link.source_owner | text / metadata / — | false / true | tour_place_links.source_owner; Служебные данные не включаются в поисковый документ |
| `place_link.source_key` | Привязка: Место размещения — Ключ источника; aliases: Привязка: Место размещения Ключ источника; place_link.source_key | text / metadata / — | false / true | tour_place_links.source_key; Служебные данные не включаются в поисковый документ |
| `place_link.source_sync_at` | Привязка: Место размещения — Время обновления из источника; aliases: Привязка: Место размещения Время обновления из источника; place_link.source_sync_at | text / metadata / — | false / true | tour_place_links.source_sync_at; Служебные данные не включаются в поисковый документ |

## price — 15

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `price.id` | Тарифы — Идентификатор; aliases: Тарифы Идентификатор; price.id | text / identifier / — | true / true | tour_prices.id |
| `price.tour_id` | Тарифы — Тур; aliases: Тарифы Тур; price.tour_id | text / metadata / — | false / true | tour_prices.tour_id; Служебные данные не включаются в поисковый документ |
| `price.departure_id` | Тарифы — Заезд; aliases: Тарифы Заезд; price.departure_id | relation / reference / — | true / true | tour_prices.departure_id |
| `price.audience_code` | Тарифы — Категория туристов; aliases: Тарифы Категория туристов; price.audience_code | text / enum / — | true / true | tour_prices.audience_code |
| `price.label` | Тарифы — Подпись; aliases: Тарифы Подпись; price.label | text / text / — | true / true | tour_prices.label |
| `price.amount` | Тарифы — Стоимость; aliases: Тарифы Стоимость; price.amount | money / amount / — | true / true | tour_prices.amount |
| `price.currency` | Тарифы — Валюта; aliases: Тарифы Валюта; price.currency | text / enum / — | true / true | tour_prices.currency |
| `price.unit` | Тарифы — Единица расчёта; aliases: Тарифы Единица расчёта; price.unit | text / text / — | true / true | tour_prices.unit |
| `price.note` | Тарифы — Примечание; aliases: Тарифы Примечание; price.note | text / text / — | true / true | tour_prices.note |
| `price.sort` | Тарифы — Порядок показа; aliases: Тарифы Порядок показа; price.sort | number / number / — | true / true | tour_prices.sort |
| `price.source_owner` | Тарифы — Источник данных; aliases: Тарифы Источник данных; price.source_owner | text / metadata / — | false / true | tour_prices.source_owner; Служебные данные не включаются в поисковый документ |
| `price.source_key` | Тарифы — Ключ источника; aliases: Тарифы Ключ источника; price.source_key | text / metadata / — | false / true | tour_prices.source_key; Служебные данные не включаются в поисковый документ |
| `price.source_sync_at` | Тарифы — Время обновления из источника; aliases: Тарифы Время обновления из источника; price.source_sync_at | text / metadata / — | false / true | tour_prices.source_sync_at; Служебные данные не включаются в поисковый документ |
| `price.created_at` | Тарифы — Создано; aliases: Тарифы Создано; price.created_at | date / date / — | true / true | tour_prices.created_at |
| `price.updated_at` | Тарифы — Изменено; aliases: Тарифы Изменено; price.updated_at | date / date / — | true / true | tour_prices.updated_at |

## price_addons — 2

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `price_addons.content` | Тур — Доплаты / Содержание; aliases: Тур Доплаты / Содержание; price_addons.content | text / text / — | true / true | Производное / без source в записи |
| `price_addons.sort` | Тур — Доплаты / Порядок показа; aliases: Тур Доплаты / Порядок показа; price_addons.sort | number / number / — | true / true | Производное / без source в записи |

## program — 19

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `program.id` | Программа по дням — Идентификатор; aliases: Программа по дням Идентификатор; program.id | text / identifier / — | true / true | tour_days.id |
| `program.bitrix_id` | Программа по дням — Номер в Битрикс; aliases: Программа по дням Номер в Битрикс; program.bitrix_id | text / identifier / — | true / true | tour_days.bitrix_id |
| `program.tour_id` | Программа по дням — Тур; aliases: Программа по дням Тур; program.tour_id | text / metadata / — | false / true | tour_days.tour_id; Служебные данные не включаются в поисковый документ |
| `program.name` | Программа по дням — Название; aliases: Программа по дням Название; program.name | text / text / — | true / true | tour_days.name |
| `program.day_name` | Программа по дням — Название дня; aliases: Программа по дням Название дня; program.day_name | text / text / — | true / true | tour_days.day_name |
| `program.detail_text` | Программа по дням — Полное описание; aliases: Программа по дням Полное описание; program.detail_text | text / html / — | true / true | tour_days.detail_text |
| `program.sort` | Программа по дням — Порядок показа; aliases: Программа по дням Порядок показа; program.sort | number / number / — | true / true | tour_days.sort |
| `program.gallery` | Программа по дням — Фотогалерея; aliases: Программа по дням Фотогалерея; program.gallery | media / url / — | true / true | tour_days.gallery |
| `program.features` | Программа по дням — Особенности дня; aliases: Программа по дням Особенности дня; program.features | text / structured / — | true / true | tour_days.features |
| `program.created_at` | Программа по дням — Создано; aliases: Программа по дням Создано; program.created_at | date / date / — | true / true | tour_days.created_at |
| `program.updated_at` | Программа по дням — Изменено; aliases: Программа по дням Изменено; program.updated_at | date / date / — | true / true | tour_days.updated_at |
| `program.source_owner` | Программа по дням — Источник данных; aliases: Программа по дням Источник данных; program.source_owner | text / metadata / — | false / true | tour_days.source_owner; Служебные данные не включаются в поисковый документ |
| `program.source_key` | Программа по дням — Ключ источника; aliases: Программа по дням Ключ источника; program.source_key | text / metadata / — | false / true | tour_days.source_key; Служебные данные не включаются в поисковый документ |
| `program.source_sync_at` | Программа по дням — Время обновления из источника; aliases: Программа по дням Время обновления из источника; program.source_sync_at | text / metadata / — | false / true | tour_days.source_sync_at; Служебные данные не включаются в поисковый документ |
| `program.gallery.description` | Программа по дням — Фотогалерея / Описание; aliases: Программа по дням Фотогалерея / Описание; program.gallery.description | text / text / — | true / true | Производное / без source в записи |
| `program.gallery.file_url` | Программа по дням — Фотогалерея / Адрес файла; aliases: Программа по дням Фотогалерея / Адрес файла; program.gallery.file_url | media / url / — | true / true | Производное / без source в записи |
| `program.gallery.sort` | Программа по дням — Фотогалерея / Порядок показа; aliases: Программа по дням Фотогалерея / Порядок показа; program.gallery.sort | number / number / — | true / true | Производное / без source в записи |
| `program.features.id` | Программа по дням — Особенности дня / Идентификатор; aliases: Программа по дням Особенности дня / Идентификатор; program.features.id | text / identifier / — | true / true | Производное / без source в записи |
| `program.features.name` | Программа по дням — Особенности дня / Название; aliases: Программа по дням Особенности дня / Название; program.features.name | text / text / — | true / true | Производное / без source в записи |

## region — 36

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `region.id` | Регионы и страны — Идентификатор; aliases: Регионы и страны Идентификатор; region.id | text / identifier / — | true / true | regions.id |
| `region.bitrix_id` | Регионы и страны — Номер в Битрикс; aliases: Регионы и страны Номер в Битрикс; region.bitrix_id | text / identifier / — | true / true | regions.bitrix_id |
| `region.name` | Регионы и страны — Название; aliases: Регионы и страны Название; region.name | text / text / — | true / true | regions.name |
| `region.code` | Регионы и страны — Адрес страницы; aliases: Регионы и страны Адрес страницы; region.code | text / identifier / — | true / true | regions.code |
| `region.active` | Регионы и страны — Активен; aliases: Регионы и страны Активен; region.active | boolean / boolean / — | true / true | regions.active |
| `region.sort` | Регионы и страны — Порядок показа; aliases: Регионы и страны Порядок показа; region.sort | number / number / — | true / true | regions.sort |
| `region.preview_text` | Регионы и страны — Краткое описание; aliases: Регионы и страны Краткое описание; region.preview_text | text / html / — | true / true | regions.preview_text |
| `region.detail_text` | Регионы и страны — Полное описание; aliases: Регионы и страны Полное описание; region.detail_text | text / html / — | true / true | regions.detail_text |
| `region.preview_picture` | Регионы и страны — Фото для анонса; aliases: Регионы и страны Фото для анонса; region.preview_picture | media / url / — | true / true | regions.preview_picture |
| `region.detail_picture` | Регионы и страны — Главное фото; aliases: Регионы и страны Главное фото; region.detail_picture | media / url / — | true / true | regions.detail_picture |
| `region.case_accusative` | Регионы и страны — Название в винительном падеже; aliases: Регионы и страны Название в винительном падеже; region.case_accusative | text / text / — | true / true | regions.case_accusative |
| `region.case_genitive` | Регионы и страны — Название в родительном падеже; aliases: Регионы и страны Название в родительном падеже; region.case_genitive | text / text / — | true / true | regions.case_genitive |
| `region.corporate_title` | Регионы и страны — Заголовок корпоративной страницы; aliases: Регионы и страны Заголовок корпоративной страницы; region.corporate_title | text / text / — | true / true | regions.corporate_title |
| `region.corporate_h1` | Регионы и страны — Главный заголовок корпоративной страницы; aliases: Регионы и страны Главный заголовок корпоративной страницы; region.corporate_h1 | text / text / — | true / true | regions.corporate_h1 |
| `region.corporate_description` | Регионы и страны — Описание корпоративной страницы; aliases: Регионы и страны Описание корпоративной страницы; region.corporate_description | text / html / — | true / true | regions.corporate_description |
| `region.text_above_list` | Регионы и страны — Текст над списком туров; aliases: Регионы и страны Текст над списком туров; region.text_above_list | text / html / — | true / true | regions.text_above_list |
| `region.icon_url` | Регионы и страны — Иконка; aliases: Регионы и страны Иконка; region.icon_url | media / url / — | true / true | regions.icon_url |
| `region.is_hit` | Регионы и страны — Популярное направление; aliases: Регионы и страны Популярное направление; region.is_hit | boolean / boolean / — | true / true | regions.is_hit |
| `region.is_not_menu` | Регионы и страны — Скрыть из меню; aliases: Регионы и страны Скрыть из меню; region.is_not_menu | boolean / boolean / — | true / true | regions.is_not_menu |
| `region.hide_description` | Регионы и страны — Скрыть описание; aliases: Регионы и страны Скрыть описание; region.hide_description | boolean / boolean / — | true / true | regions.hide_description |
| `region.hide_article_list` | Регионы и страны — Скрыть статьи; aliases: Регионы и страны Скрыть статьи; region.hide_article_list | boolean / boolean / — | true / true | regions.hide_article_list |
| `region.no_follow` | Регионы и страны — Не передавать вес по ссылкам; aliases: Регионы и страны Не передавать вес по ссылкам; region.no_follow | boolean / boolean / — | true / true | regions.no_follow |
| `region.faq` | Регионы и страны — Вопросы и ответы; aliases: Регионы и страны Вопросы и ответы; region.faq | text / structured / — | true / true | regions.faq |
| `region.recommended_tour_ids` | Регионы и страны — Рекомендуемые туры; aliases: Регионы и страны Рекомендуемые туры; region.recommended_tour_ids | relation / reference / — | true / true | regions.recommended_tour_ids |
| `region.liked_tour_ids` | Регионы и страны — Похожие туры; aliases: Регионы и страны Похожие туры; region.liked_tour_ids | relation / reference / — | true / true | regions.liked_tour_ids |
| `region.links_bottom` | Регионы и страны — Ссылки под списком; aliases: Регионы и страны Ссылки под списком; region.links_bottom | media / url / — | true / true | regions.links_bottom |
| `region.seo_data` | Регионы и страны — Настройки для поисковых систем; aliases: Регионы и страны Настройки для поисковых систем; region.seo_data | text / structured / — | true / true | regions.seo_data |
| `region.created_at` | Регионы и страны — Создано; aliases: Регионы и страны Создано; region.created_at | date / date / — | true / true | regions.created_at |
| `region.updated_at` | Регионы и страны — Изменено; aliases: Регионы и страны Изменено; region.updated_at | date / date / — | true / true | regions.updated_at |
| `region.is_country` | Регионы и страны — Это страна; aliases: Регионы и страны Это страна; region.is_country | boolean / boolean / — | true / true | regions.is_country |
| `region.catalogPage.bottomLinks.href` | Регионы и страны — Оформление каталога / Ссылки под списком / Ссылка; aliases: Регионы и страны Оформление каталога / Ссылки под списком / Ссылка; region.catalogPage.bottomLinks.href | media / url / — | true / true | Производное / без source в записи |
| `region.catalogPage.bottomLinks.name` | Регионы и страны — Оформление каталога / Ссылки под списком / Название; aliases: Регионы и страны Оформление каталога / Ссылки под списком / Название; region.catalogPage.bottomLinks.name | text / text / — | true / true | Производное / без source в записи |
| `region.catalogPage.topLinks.href` | Регионы и страны — Оформление каталога / Ссылки над списком / Ссылка; aliases: Регионы и страны Оформление каталога / Ссылки над списком / Ссылка; region.catalogPage.topLinks.href | media / url / — | true / true | Производное / без source в записи |
| `region.catalogPage.topLinks.name` | Регионы и страны — Оформление каталога / Ссылки над списком / Название; aliases: Регионы и страны Оформление каталога / Ссылки над списком / Название; region.catalogPage.topLinks.name | text / text / — | true / true | Производное / без source в записи |
| `region.directoryVisible` | Регионы и страны — Показывать в каталоге направлений; aliases: Регионы и страны Показывать в каталоге направлений; region.directoryVisible | boolean / boolean / — | true / true | Производное / без source в записи |
| `region.href` | Регионы и страны — Ссылка; aliases: Регионы и страны Ссылка; region.href | media / url / — | true / true | Производное / без source в записи |

## region_link — 6

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `region_link.tour_id` | Привязка: Регион — Тур; aliases: Привязка: Регион Тур; region_link.tour_id | text / metadata / — | false / true | tour_region_links.tour_id; Служебные данные не включаются в поисковый документ |
| `region_link.region_id` | Привязка: Регион — Регион; aliases: Привязка: Регион Регион; region_link.region_id | relation / reference / — | true / true | tour_region_links.region_id |
| `region_link.sort` | Привязка: Регион — Порядок показа; aliases: Привязка: Регион Порядок показа; region_link.sort | number / number / — | true / true | tour_region_links.sort |
| `region_link.source_owner` | Привязка: Регион — Источник данных; aliases: Привязка: Регион Источник данных; region_link.source_owner | text / metadata / — | false / true | tour_region_links.source_owner; Служебные данные не включаются в поисковый документ |
| `region_link.source_key` | Привязка: Регион — Ключ источника; aliases: Привязка: Регион Ключ источника; region_link.source_key | text / metadata / — | false / true | tour_region_links.source_key; Служебные данные не включаются в поисковый документ |
| `region_link.source_sync_at` | Привязка: Регион — Время обновления из источника; aliases: Привязка: Регион Время обновления из источника; region_link.source_sync_at | text / metadata / — | false / true | tour_region_links.source_sync_at; Служебные данные не включаются в поисковый документ |

## review — 25

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `review.activeFrom` | Отзывы — Дата публикации; aliases: Отзывы Дата публикации; review.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `review.code` | Отзывы — Адрес страницы; aliases: Отзывы Адрес страницы; review.code | text / identifier / — | true / true | Производное / без source в записи |
| `review.createdAt` | Отзывы — Создано; aliases: Отзывы Создано; review.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `review.detailText` | Отзывы — Полное описание; aliases: Отзывы Полное описание; review.detailText | text / html / — | true / true | Производное / без source в записи |
| `review.href` | Отзывы — Ссылка; aliases: Отзывы Ссылка; review.href | media / url / — | true / true | Производное / без source в записи |
| `review.id` | Отзывы — Идентификатор; aliases: Отзывы Идентификатор; review.id | text / identifier / — | true / true | Производное / без source в записи |
| `review.kind` | Отзывы — Вид; aliases: Отзывы Вид; review.kind | text / metadata / — | false / true | Производное / без source в записи |
| `review.name` | Отзывы — Название; aliases: Отзывы Название; review.name | text / text / — | true / true | Производное / без source в записи |
| `review.previewImage.alt` | Отзывы — Фото для списка / Описание изображения; aliases: Отзывы Фото для списка / Описание изображения; review.previewImage.alt | text / text / — | true / true | Производное / без source в записи |
| `review.previewImage.height` | Отзывы — Фото для списка / Высота изображения; aliases: Отзывы Фото для списка / Высота изображения; review.previewImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `review.previewImage.src` | Отзывы — Фото для списка / Изображение; aliases: Отзывы Фото для списка / Изображение; review.previewImage.src | media / url / — | true / true | Производное / без source в записи |
| `review.previewImage.width` | Отзывы — Фото для списка / Ширина изображения; aliases: Отзывы Фото для списка / Ширина изображения; review.previewImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `review.previewText` | Отзывы — Краткое описание; aliases: Отзывы Краткое описание; review.previewText | text / html / — | true / true | Производное / без source в записи |
| `review.previewTextType` | Отзывы — Формат краткого описания; aliases: Отзывы Формат краткого описания; review.previewTextType | text / metadata / — | false / true | Производное / без source в записи |
| `review.properties.date` | Отзывы — Свойства / Дата; aliases: Отзывы Свойства / Дата; review.properties.date | date / date / — | true / true | Производное / без source в записи |
| `review.properties.file.alt` | Отзывы — Свойства / Файлы / Описание изображения; aliases: Отзывы Свойства / Файлы / Описание изображения; review.properties.file.alt | text / text / — | true / true | Производное / без source в записи |
| `review.properties.file.height` | Отзывы — Свойства / Файлы / Высота изображения; aliases: Отзывы Свойства / Файлы / Высота изображения; review.properties.file.height | text / metadata / — | false / true | Производное / без source в записи |
| `review.properties.file.src` | Отзывы — Свойства / Файлы / Изображение; aliases: Отзывы Свойства / Файлы / Изображение; review.properties.file.src | media / url / — | true / true | Производное / без source в записи |
| `review.properties.file.width` | Отзывы — Свойства / Файлы / Ширина изображения; aliases: Отзывы Свойства / Файлы / Ширина изображения; review.properties.file.width | text / metadata / — | false / true | Производное / без source в записи |
| `review.properties.review_lang` | Отзывы — Свойства / Язык отзыва; aliases: Отзывы Свойства / Язык отзыва; review.properties.review_lang | text / text / — | true / true | Производное / без source в записи |
| `review.properties.source_review` | Отзывы — Свойства / Источник отзыва; aliases: Отзывы Свойства / Источник отзыва; review.properties.source_review | text / metadata / — | false / true | Производное / без source в записи |
| `review.properties.tour` | Отзывы — Свойства / Тур; aliases: Отзывы Свойства / Тур; review.properties.tour | relation / reference / — | true / true | Производное / без source в записи |
| `review.properties.vsya_antarktida` | Отзывы — Свойства / Показывать на сайте Антарктики; aliases: Отзывы Свойства / Показывать на сайте Антарктики; review.properties.vsya_antarktida | text / text / — | true / true | Производное / без source в записи |
| `review.sort` | Отзывы — Порядок показа; aliases: Отзывы Порядок показа; review.sort | number / number / — | true / true | Производное / без source в записи |
| `review.updatedAt` | Отзывы — Изменено; aliases: Отзывы Изменено; review.updatedAt | text / metadata / — | false / true | Производное / без source в записи |

## route — 12

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `route.id` | Порядок точек маршрута — Идентификатор; aliases: Порядок точек маршрута Идентификатор; route.id | text / identifier / — | true / true | tour_route_nodes.id |
| `route.tour_id` | Порядок точек маршрута — Тур; aliases: Порядок точек маршрута Тур; route.tour_id | text / metadata / — | false / true | tour_route_nodes.tour_id; Служебные данные не включаются в поисковый документ |
| `route.sequence` | Порядок точек маршрута — Порядок в программе; aliases: Порядок точек маршрута Порядок в программе; route.sequence | number / number / — | true / true | tour_route_nodes.sequence |
| `route.location_id` | Порядок точек маршрута — Место маршрута; aliases: Порядок точек маршрута Место маршрута; route.location_id | relation / reference / — | true / true | tour_route_nodes.location_id |
| `route.program_event_id` | Порядок точек маршрута — Событие программы; aliases: Порядок точек маршрута Событие программы; route.program_event_id | relation / reference / — | true / true | tour_route_nodes.program_event_id |
| `route.title` | Порядок точек маршрута — Заголовок; aliases: Порядок точек маршрута Заголовок; route.title | text / text / — | true / true | tour_route_nodes.title |
| `route.description` | Порядок точек маршрута — Описание; aliases: Порядок точек маршрута Описание; route.description | text / text / — | true / true | tour_route_nodes.description |
| `route.source_owner` | Порядок точек маршрута — Источник данных; aliases: Порядок точек маршрута Источник данных; route.source_owner | text / metadata / — | false / true | tour_route_nodes.source_owner; Служебные данные не включаются в поисковый документ |
| `route.source_key` | Порядок точек маршрута — Ключ источника; aliases: Порядок точек маршрута Ключ источника; route.source_key | text / metadata / — | false / true | tour_route_nodes.source_key; Служебные данные не включаются в поисковый документ |
| `route.source_sync_at` | Порядок точек маршрута — Время обновления из источника; aliases: Порядок точек маршрута Время обновления из источника; route.source_sync_at | text / metadata / — | false / true | tour_route_nodes.source_sync_at; Служебные данные не включаются в поисковый документ |
| `route.created_at` | Порядок точек маршрута — Создано; aliases: Порядок точек маршрута Создано; route.created_at | date / date / — | true / true | tour_route_nodes.created_at |
| `route.updated_at` | Порядок точек маршрута — Изменено; aliases: Порядок точек маршрута Изменено; route.updated_at | date / date / — | true / true | tour_route_nodes.updated_at |

## route_map — 13

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `route_map.id` | Карты маршрута — Идентификатор; aliases: Карты маршрута Идентификатор; route_map.id | text / identifier / — | true / true | tour_route_maps.id |
| `route_map.tour_id` | Карты маршрута — Тур; aliases: Карты маршрута Тур; route_map.tour_id | text / metadata / — | false / true | tour_route_maps.tour_id; Служебные данные не включаются в поисковый документ |
| `route_map.provider` | Карты маршрута — Сервис карты; aliases: Карты маршрута Сервис карты; route_map.provider | text / enum / — | true / true | tour_route_maps.provider |
| `route_map.safe_embed_url` | Карты маршрута — Адрес карты; aliases: Карты маршрута Адрес карты; route_map.safe_embed_url | media / url / — | true / true | tour_route_maps.safe_embed_url |
| `route_map.external_route_id` | Карты маршрута — Номер маршрута во внешнем сервисе; aliases: Карты маршрута Номер маршрута во внешнем сервисе; route_map.external_route_id | relation / reference / — | true / true | tour_route_maps.external_route_id |
| `route_map.status` | Карты маршрута — Состояние; aliases: Карты маршрута Состояние; route_map.status | text / enum / — | true / true | tour_route_maps.status |
| `route_map.verified_at` | Карты маршрута — Когда проверена карта; aliases: Карты маршрута Когда проверена карта; route_map.verified_at | text / metadata / — | false / true | tour_route_maps.verified_at; Служебные данные не включаются в поисковый документ |
| `route_map.verified_by` | Карты маршрута — Кто проверил карту; aliases: Карты маршрута Кто проверил карту; route_map.verified_by | text / metadata / — | false / true | tour_route_maps.verified_by; Служебные данные не включаются в поисковый документ |
| `route_map.source_owner` | Карты маршрута — Источник данных; aliases: Карты маршрута Источник данных; route_map.source_owner | text / metadata / — | false / true | tour_route_maps.source_owner; Служебные данные не включаются в поисковый документ |
| `route_map.source_key` | Карты маршрута — Ключ источника; aliases: Карты маршрута Ключ источника; route_map.source_key | text / metadata / — | false / true | tour_route_maps.source_key; Служебные данные не включаются в поисковый документ |
| `route_map.source_sync_at` | Карты маршрута — Время обновления из источника; aliases: Карты маршрута Время обновления из источника; route_map.source_sync_at | text / metadata / — | false / true | tour_route_maps.source_sync_at; Служебные данные не включаются в поисковый документ |
| `route_map.created_at` | Карты маршрута — Создано; aliases: Карты маршрута Создано; route_map.created_at | date / date / — | true / true | tour_route_maps.created_at |
| `route_map.updated_at` | Карты маршрута — Изменено; aliases: Карты маршрута Изменено; route_map.updated_at | date / date / — | true / true | tour_route_maps.updated_at |

## route_point — 13

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `route_point.id` | Точки маршрута — Идентификатор; aliases: Точки маршрута Идентификатор; route_point.id | text / identifier / — | true / true | route_points.id |
| `route_point.bitrix_id` | Точки маршрута — Номер в Битрикс; aliases: Точки маршрута Номер в Битрикс; route_point.bitrix_id | text / identifier / — | true / true | route_points.bitrix_id |
| `route_point.name` | Точки маршрута — Название; aliases: Точки маршрута Название; route_point.name | text / text / — | true / true | route_points.name |
| `route_point.code` | Точки маршрута — Адрес страницы; aliases: Точки маршрута Адрес страницы; route_point.code | text / identifier / — | true / true | route_points.code |
| `route_point.active` | Точки маршрута — Активен; aliases: Точки маршрута Активен; route_point.active | boolean / boolean / — | true / true | route_points.active |
| `route_point.sort` | Точки маршрута — Порядок показа; aliases: Точки маршрута Порядок показа; route_point.sort | number / number / — | true / true | route_points.sort |
| `route_point.created_at` | Точки маршрута — Создано; aliases: Точки маршрута Создано; route_point.created_at | date / date / — | true / true | route_points.created_at |
| `route_point.updated_at` | Точки маршрута — Изменено; aliases: Точки маршрута Изменено; route_point.updated_at | date / date / — | true / true | route_points.updated_at |
| `route_point.detail_picture` | Точки маршрута — Главное фото; aliases: Точки маршрута Главное фото; route_point.detail_picture | media / url / — | true / true | Производное / без source в записи |
| `route_point.detail_text` | Точки маршрута — Полное описание; aliases: Точки маршрута Полное описание; route_point.detail_text | text / html / — | true / true | Производное / без source в записи |
| `route_point.href` | Точки маршрута — Ссылка; aliases: Точки маршрута Ссылка; route_point.href | media / url / — | true / true | Производное / без source в записи |
| `route_point.preview_picture` | Точки маршрута — Фото для списка; aliases: Точки маршрута Фото для списка; route_point.preview_picture | media / url / — | true / true | Производное / без source в записи |
| `route_point.preview_text` | Точки маршрута — Краткое описание; aliases: Точки маршрута Краткое описание; route_point.preview_text | text / html / — | true / true | Производное / без source в записи |

## route_point_link — 6

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `route_point_link.tour_id` | Привязка: Точка маршрута — Тур; aliases: Привязка: Точка маршрута Тур; route_point_link.tour_id | text / metadata / — | false / true | tour_route_point_links.tour_id; Служебные данные не включаются в поисковый документ |
| `route_point_link.route_point_id` | Привязка: Точка маршрута — Точка маршрута; aliases: Привязка: Точка маршрута Точка маршрута; route_point_link.route_point_id | relation / reference / — | true / true | tour_route_point_links.route_point_id |
| `route_point_link.sort` | Привязка: Точка маршрута — Порядок показа; aliases: Привязка: Точка маршрута Порядок показа; route_point_link.sort | number / number / — | true / true | tour_route_point_links.sort |
| `route_point_link.source_owner` | Привязка: Точка маршрута — Источник данных; aliases: Привязка: Точка маршрута Источник данных; route_point_link.source_owner | text / metadata / — | false / true | tour_route_point_links.source_owner; Служебные данные не включаются в поисковый документ |
| `route_point_link.source_key` | Привязка: Точка маршрута — Ключ источника; aliases: Привязка: Точка маршрута Ключ источника; route_point_link.source_key | text / metadata / — | false / true | tour_route_point_links.source_key; Служебные данные не включаются в поисковый документ |
| `route_point_link.source_sync_at` | Привязка: Точка маршрута — Время обновления из источника; aliases: Привязка: Точка маршрута Время обновления из источника; route_point_link.source_sync_at | text / metadata / — | false / true | tour_route_point_links.source_sync_at; Служебные данные не включаются в поисковый документ |

## season — 25

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `season.activeFrom` | Сезоны — Дата публикации; aliases: Сезоны Дата публикации; season.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `season.code` | Сезоны — Адрес страницы; aliases: Сезоны Адрес страницы; season.code | text / identifier / — | true / true | Производное / без source в записи |
| `season.createdAt` | Сезоны — Создано; aliases: Сезоны Создано; season.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `season.detailImage.alt` | Сезоны — Главное фото / Описание изображения; aliases: Сезоны Главное фото / Описание изображения; season.detailImage.alt | text / text / — | true / true | Производное / без source в записи |
| `season.detailImage.height` | Сезоны — Главное фото / Высота изображения; aliases: Сезоны Главное фото / Высота изображения; season.detailImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `season.detailImage.src` | Сезоны — Главное фото / Изображение; aliases: Сезоны Главное фото / Изображение; season.detailImage.src | media / url / — | true / true | Производное / без source в записи |
| `season.detailImage.width` | Сезоны — Главное фото / Ширина изображения; aliases: Сезоны Главное фото / Ширина изображения; season.detailImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `season.detailText` | Сезоны — Полное описание; aliases: Сезоны Полное описание; season.detailText | text / html / — | true / true | Производное / без source в записи |
| `season.href` | Сезоны — Ссылка; aliases: Сезоны Ссылка; season.href | media / url / — | true / true | Производное / без source в записи |
| `season.id` | Сезоны — Идентификатор; aliases: Сезоны Идентификатор; season.id | text / identifier / — | true / true | Производное / без source в записи |
| `season.kind` | Сезоны — Вид; aliases: Сезоны Вид; season.kind | text / metadata / — | false / true | Производное / без source в записи |
| `season.name` | Сезоны — Название; aliases: Сезоны Название; season.name | text / text / — | true / true | Производное / без source в записи |
| `season.previewImage.alt` | Сезоны — Фото для списка / Описание изображения; aliases: Сезоны Фото для списка / Описание изображения; season.previewImage.alt | text / text / — | true / true | Производное / без source в записи |
| `season.previewImage.height` | Сезоны — Фото для списка / Высота изображения; aliases: Сезоны Фото для списка / Высота изображения; season.previewImage.height | text / metadata / — | false / true | Производное / без source в записи |
| `season.previewImage.src` | Сезоны — Фото для списка / Изображение; aliases: Сезоны Фото для списка / Изображение; season.previewImage.src | media / url / — | true / true | Производное / без source в записи |
| `season.previewImage.width` | Сезоны — Фото для списка / Ширина изображения; aliases: Сезоны Фото для списка / Ширина изображения; season.previewImage.width | text / metadata / — | false / true | Производное / без source в записи |
| `season.previewText` | Сезоны — Краткое описание; aliases: Сезоны Краткое описание; season.previewText | text / html / — | true / true | Производное / без source в записи |
| `season.properties.aliases` | Сезоны — Свойства / Другие названия; aliases: Сезоны Свойства / Другие названия; season.properties.aliases | text / text / — | true / true | Производное / без source в записи |
| `season.properties.gallery.alt` | Сезоны — Свойства / Фотогалерея / Описание изображения; aliases: Сезоны Свойства / Фотогалерея / Описание изображения; season.properties.gallery.alt | text / text / — | true / true | Производное / без source в записи |
| `season.properties.gallery.height` | Сезоны — Свойства / Фотогалерея / Высота изображения; aliases: Сезоны Свойства / Фотогалерея / Высота изображения; season.properties.gallery.height | text / metadata / — | false / true | Производное / без source в записи |
| `season.properties.gallery.src` | Сезоны — Свойства / Фотогалерея / Изображение; aliases: Сезоны Свойства / Фотогалерея / Изображение; season.properties.gallery.src | media / url / — | true / true | Производное / без source в записи |
| `season.properties.gallery.width` | Сезоны — Свойства / Фотогалерея / Ширина изображения; aliases: Сезоны Свойства / Фотогалерея / Ширина изображения; season.properties.gallery.width | text / metadata / — | false / true | Производное / без source в записи |
| `season.properties.months` | Сезоны — Свойства / Месяцы; aliases: Сезоны Свойства / Месяцы; season.properties.months | number / number / — | true / true | Производное / без source в записи |
| `season.properties.season_prepositional` | Сезоны — Свойства / Название в предложном падеже; aliases: Сезоны Свойства / Название в предложном падеже; season.properties.season_prepositional | text / text / — | true / true | Производное / без source в записи |
| `season.updatedAt` | Сезоны — Изменено; aliases: Сезоны Изменено; season.updatedAt | text / metadata / — | false / true | Производное / без source в записи |

## section_link — 6

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `section_link.tour_id` | Привязка: Коллекция — Тур; aliases: Привязка: Коллекция Тур; section_link.tour_id | text / metadata / — | false / true | tour_section_links.tour_id; Служебные данные не включаются в поисковый документ |
| `section_link.section_id` | Привязка: Коллекция — Коллекция; aliases: Привязка: Коллекция Коллекция; section_link.section_id | relation / reference / — | true / true | tour_section_links.section_id |
| `section_link.sort` | Привязка: Коллекция — Порядок показа; aliases: Привязка: Коллекция Порядок показа; section_link.sort | number / number / — | true / true | tour_section_links.sort |
| `section_link.source_owner` | Привязка: Коллекция — Источник данных; aliases: Привязка: Коллекция Источник данных; section_link.source_owner | text / metadata / — | false / true | tour_section_links.source_owner; Служебные данные не включаются в поисковый документ |
| `section_link.source_key` | Привязка: Коллекция — Ключ источника; aliases: Привязка: Коллекция Ключ источника; section_link.source_key | text / metadata / — | false / true | tour_section_links.source_key; Служебные данные не включаются в поисковый документ |
| `section_link.source_sync_at` | Привязка: Коллекция — Время обновления из источника; aliases: Привязка: Коллекция Время обновления из источника; section_link.source_sync_at | text / metadata / — | false / true | tour_section_links.source_sync_at; Служебные данные не включаются в поисковый документ |

## seo_data — 4

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `seo_data.description` | Тур — Настройки для поисковых систем / Описание; aliases: Тур Настройки для поисковых систем / Описание; seo_data.description | text / text / — | true / true | Производное / без source в записи |
| `seo_data.heading` | Тур — Настройки для поисковых систем / Заголовок страницы; aliases: Тур Настройки для поисковых систем / Заголовок страницы; seo_data.heading | text / text / — | true / true | Производное / без source в записи |
| `seo_data.keywords` | Тур — Настройки для поисковых систем / Ключевые слова; aliases: Тур Настройки для поисковых систем / Ключевые слова; seo_data.keywords | text / text / — | true / true | Производное / без source в записи |
| `seo_data.title` | Тур — Настройки для поисковых систем / Заголовок; aliases: Тур Настройки для поисковых систем / Заголовок; seo_data.title | text / text / — | true / true | Производное / без source в записи |

## ship — 21

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `ship.id` | Суда — Идентификатор; aliases: Суда Идентификатор; ship.id | text / identifier / — | true / true | ships.id |
| `ship.bitrix_id` | Суда — Номер в Битрикс; aliases: Суда Номер в Битрикс; ship.bitrix_id | text / identifier / — | true / true | ships.bitrix_id |
| `ship.name` | Суда — Название; aliases: Суда Название; ship.name | text / text / — | true / true | ships.name |
| `ship.code` | Суда — Адрес страницы; aliases: Суда Адрес страницы; ship.code | text / identifier / — | true / true | ships.code |
| `ship.active` | Суда — Активен; aliases: Суда Активен; ship.active | boolean / boolean / — | true / true | ships.active |
| `ship.sort` | Суда — Порядок показа; aliases: Суда Порядок показа; ship.sort | number / number / — | true / true | ships.sort |
| `ship.preview_text` | Суда — Краткое описание; aliases: Суда Краткое описание; ship.preview_text | text / html / — | true / true | ships.preview_text |
| `ship.detail_text` | Суда — Полное описание; aliases: Суда Полное описание; ship.detail_text | text / html / — | true / true | ships.detail_text |
| `ship.preview_picture` | Суда — Фото для анонса; aliases: Суда Фото для анонса; ship.preview_picture | media / url / — | true / true | ships.preview_picture |
| `ship.detail_picture` | Суда — Главное фото; aliases: Суда Главное фото; ship.detail_picture | media / url / — | true / true | ships.detail_picture |
| `ship.vsya_antarctida_show` | Суда — Показывать на сайте Антарктики; aliases: Суда Показывать на сайте Антарктики; ship.vsya_antarctida_show | boolean / boolean / — | true / true | ships.vsya_antarctida_show |
| `ship.properties` | Суда — Свойства; aliases: Суда Свойства; ship.properties | text / structured / — | true / true | ships.properties |
| `ship.gallery` | Суда — Фотогалерея; aliases: Суда Фотогалерея; ship.gallery | media / url / — | true / true | ships.gallery |
| `ship.deck_plans` | Суда — Планы палуб; aliases: Суда Планы палуб; ship.deck_plans | media / url / — | true / true | ships.deck_plans |
| `ship.company_ids` | Суда — Круизные компании; aliases: Суда Круизные компании; ship.company_ids | relation / reference / — | true / true | ships.company_ids |
| `ship.created_at` | Суда — Создано; aliases: Суда Создано; ship.created_at | date / date / — | true / true | ships.created_at |
| `ship.updated_at` | Суда — Изменено; aliases: Суда Изменено; ship.updated_at | date / date / — | true / true | ships.updated_at |
| `ship.gallery.description` | Суда — Фотогалерея / Описание; aliases: Суда Фотогалерея / Описание; ship.gallery.description | text / text / — | true / true | Производное / без source в записи |
| `ship.gallery.file_url` | Суда — Фотогалерея / Адрес файла; aliases: Суда Фотогалерея / Адрес файла; ship.gallery.file_url | media / url / — | true / true | Производное / без source в записи |
| `ship.gallery.sort` | Суда — Фотогалерея / Порядок показа; aliases: Суда Фотогалерея / Порядок показа; ship.gallery.sort | number / number / — | true / true | Производное / без source в записи |
| `ship.href` | Суда — Ссылка; aliases: Суда Ссылка; ship.href | media / url / — | true / true | Производное / без source в записи |

## tag — 10

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `tag.activeFrom` | Метки — Дата публикации; aliases: Метки Дата публикации; tag.activeFrom | date / date / — | true / true | Производное / без source в записи |
| `tag.code` | Метки — Адрес страницы; aliases: Метки Адрес страницы; tag.code | text / identifier / — | true / true | Производное / без source в записи |
| `tag.createdAt` | Метки — Создано; aliases: Метки Создано; tag.createdAt | text / metadata / — | false / true | Производное / без source в записи |
| `tag.detailText` | Метки — Полное описание; aliases: Метки Полное описание; tag.detailText | text / html / — | true / true | Производное / без source в записи |
| `tag.href` | Метки — Ссылка; aliases: Метки Ссылка; tag.href | media / url / — | true / true | Производное / без source в записи |
| `tag.id` | Метки — Идентификатор; aliases: Метки Идентификатор; tag.id | text / identifier / — | true / true | Производное / без source в записи |
| `tag.kind` | Метки — Вид; aliases: Метки Вид; tag.kind | text / metadata / — | false / true | Производное / без source в записи |
| `tag.name` | Метки — Название; aliases: Метки Название; tag.name | text / text / — | true / true | Производное / без source в записи |
| `tag.previewText` | Метки — Краткое описание; aliases: Метки Краткое описание; tag.previewText | text / html / — | true / true | Производное / без source в записи |
| `tag.updatedAt` | Метки — Изменено; aliases: Метки Изменено; tag.updatedAt | text / metadata / — | false / true | Производное / без source в записи |

## transfer — 17

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `transfer.id` | Переезды — Идентификатор; aliases: Переезды Идентификатор; transfer.id | text / identifier / — | true / true | tour_transport_segments.id |
| `transfer.tour_id` | Переезды — Тур; aliases: Переезды Тур; transfer.tour_id | text / metadata / — | false / true | tour_transport_segments.tour_id; Служебные данные не включаются в поисковый документ |
| `transfer.day_id` | Переезды — День программы; aliases: Переезды День программы; transfer.day_id | relation / reference / — | true / true | tour_transport_segments.day_id |
| `transfer.sequence` | Переезды — Порядок в программе; aliases: Переезды Порядок в программе; transfer.sequence | number / number / — | true / true | tour_transport_segments.sequence |
| `transfer.mode` | Переезды — Вид транспорта; aliases: Переезды Вид транспорта; transfer.mode | text / enum / — | true / true | tour_transport_segments.mode |
| `transfer.from_location_id` | Переезды — Откуда; aliases: Переезды Откуда; transfer.from_location_id | relation / reference / — | true / true | tour_transport_segments.from_location_id |
| `transfer.to_location_id` | Переезды — Куда; aliases: Переезды Куда; transfer.to_location_id | relation / reference / — | true / true | tour_transport_segments.to_location_id |
| `transfer.departs_at` | Переезды — Отправление; aliases: Переезды Отправление; transfer.departs_at | text / time / time | true / true | tour_transport_segments.departs_at |
| `transfer.arrives_at` | Переезды — Прибытие; aliases: Переезды Прибытие; transfer.arrives_at | text / time / time | true / true | tour_transport_segments.arrives_at |
| `transfer.time_text` | Переезды — Описание времени; aliases: Переезды Описание времени; transfer.time_text | text / text / — | true / true | tour_transport_segments.time_text |
| `transfer.description` | Переезды — Описание; aliases: Переезды Описание; transfer.description | text / text / — | true / true | tour_transport_segments.description |
| `transfer.included` | Переезды — Включено в стоимость; aliases: Переезды Включено в стоимость; transfer.included | boolean / boolean / — | true / true | tour_transport_segments.included |
| `transfer.source_owner` | Переезды — Источник данных; aliases: Переезды Источник данных; transfer.source_owner | text / metadata / — | false / true | tour_transport_segments.source_owner; Служебные данные не включаются в поисковый документ |
| `transfer.source_key` | Переезды — Ключ источника; aliases: Переезды Ключ источника; transfer.source_key | text / metadata / — | false / true | tour_transport_segments.source_key; Служебные данные не включаются в поисковый документ |
| `transfer.source_sync_at` | Переезды — Время обновления из источника; aliases: Переезды Время обновления из источника; transfer.source_sync_at | text / metadata / — | false / true | tour_transport_segments.source_sync_at; Служебные данные не включаются в поисковый документ |
| `transfer.created_at` | Переезды — Создано; aliases: Переезды Создано; transfer.created_at | date / date / — | true / true | tour_transport_segments.created_at |
| `transfer.updated_at` | Переезды — Изменено; aliases: Переезды Изменено; transfer.updated_at | date / date / — | true / true | tour_transport_segments.updated_at |

## type — 25

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `type.id` | Виды отдыха — Идентификатор; aliases: Виды отдыха Идентификатор; type.id | text / identifier / — | true / true | tour_types.id |
| `type.bitrix_id` | Виды отдыха — Номер в Битрикс; aliases: Виды отдыха Номер в Битрикс; type.bitrix_id | text / identifier / — | true / true | tour_types.bitrix_id |
| `type.name` | Виды отдыха — Название; aliases: Виды отдыха Название; type.name | text / text / — | true / true | tour_types.name |
| `type.code` | Виды отдыха — Адрес страницы; aliases: Виды отдыха Адрес страницы; type.code | text / identifier / — | true / true | tour_types.code |
| `type.active` | Виды отдыха — Активен; aliases: Виды отдыха Активен; type.active | boolean / boolean / — | true / true | tour_types.active |
| `type.sort` | Виды отдыха — Порядок показа; aliases: Виды отдыха Порядок показа; type.sort | number / number / — | true / true | tour_types.sort |
| `type.preview_text` | Виды отдыха — Краткое описание; aliases: Виды отдыха Краткое описание; type.preview_text | text / html / — | true / true | tour_types.preview_text |
| `type.detail_text` | Виды отдыха — Полное описание; aliases: Виды отдыха Полное описание; type.detail_text | text / html / — | true / true | tour_types.detail_text |
| `type.preview_picture` | Виды отдыха — Фото для анонса; aliases: Виды отдыха Фото для анонса; type.preview_picture | media / url / — | true / true | tour_types.preview_picture |
| `type.detail_picture` | Виды отдыха — Главное фото; aliases: Виды отдыха Главное фото; type.detail_picture | media / url / — | true / true | tour_types.detail_picture |
| `type.icon_url` | Виды отдыха — Иконка; aliases: Виды отдыха Иконка; type.icon_url | media / url / — | true / true | tour_types.icon_url |
| `type.tour_name` | Виды отдыха — Название для тура; aliases: Виды отдыха Название для тура; type.tour_name | text / text / — | true / true | tour_types.tour_name |
| `type.declension` | Виды отдыха — Склонение названия; aliases: Виды отдыха Склонение названия; type.declension | text / text / — | true / true | tour_types.declension |
| `type.text_above_list` | Виды отдыха — Текст над списком туров; aliases: Виды отдыха Текст над списком туров; type.text_above_list | text / html / — | true / true | tour_types.text_above_list |
| `type.parent_type_id` | Виды отдыха — Родительский вид отдыха; aliases: Виды отдыха Родительский вид отдыха; type.parent_type_id | relation / reference / — | true / true | tour_types.parent_type_id |
| `type.is_hit` | Виды отдыха — Популярное направление; aliases: Виды отдыха Популярное направление; type.is_hit | boolean / boolean / — | true / true | tour_types.is_hit |
| `type.is_not_menu` | Виды отдыха — Скрыть из меню; aliases: Виды отдыха Скрыть из меню; type.is_not_menu | boolean / boolean / — | true / true | tour_types.is_not_menu |
| `type.is_calendar` | Виды отдыха — В календаре; aliases: Виды отдыха В календаре; type.is_calendar | boolean / boolean / — | true / true | tour_types.is_calendar |
| `type.vsya_antarctida_show` | Виды отдыха — Показывать на сайте Антарктики; aliases: Виды отдыха Показывать на сайте Антарктики; type.vsya_antarctida_show | boolean / boolean / — | true / true | tour_types.vsya_antarctida_show |
| `type.links` | Виды отдыха — Связанные справочники; aliases: Виды отдыха Связанные справочники; type.links | media / url / — | true / true | tour_types.links |
| `type.created_at` | Виды отдыха — Создано; aliases: Виды отдыха Создано; type.created_at | date / date / — | true / true | tour_types.created_at |
| `type.updated_at` | Виды отдыха — Изменено; aliases: Виды отдыха Изменено; type.updated_at | date / date / — | true / true | tour_types.updated_at |
| `type.canonicalPath` | Виды отдыха — Основной адрес страницы; aliases: Виды отдыха Основной адрес страницы; type.canonicalPath | text / metadata / — | false / true | Производное / без source в записи |
| `type.directoryVisible` | Виды отдыха — Показывать в каталоге направлений; aliases: Виды отдыха Показывать в каталоге направлений; type.directoryVisible | boolean / boolean / — | true / true | Производное / без source в записи |
| `type.href` | Виды отдыха — Ссылка; aliases: Виды отдыха Ссылка; type.href | media / url / — | true / true | Производное / без source в записи |

## type_link — 6

| Ключ | Название и псевдонимы | Тип / mode / единица | searchable / scopedOnly | Источник / исключение |
| --- | --- | --- | --- | --- |
| `type_link.tour_id` | Привязка: Вид отдыха — Тур; aliases: Привязка: Вид отдыха Тур; type_link.tour_id | text / metadata / — | false / true | tour_type_links.tour_id; Служебные данные не включаются в поисковый документ |
| `type_link.tour_type_id` | Привязка: Вид отдыха — Вид отдыха; aliases: Привязка: Вид отдыха Вид отдыха; type_link.tour_type_id | relation / reference / — | true / true | tour_type_links.tour_type_id |
| `type_link.sort` | Привязка: Вид отдыха — Порядок показа; aliases: Привязка: Вид отдыха Порядок показа; type_link.sort | number / number / — | true / true | tour_type_links.sort |
| `type_link.source_owner` | Привязка: Вид отдыха — Источник данных; aliases: Привязка: Вид отдыха Источник данных; type_link.source_owner | text / metadata / — | false / true | tour_type_links.source_owner; Служебные данные не включаются в поисковый документ |
| `type_link.source_key` | Привязка: Вид отдыха — Ключ источника; aliases: Привязка: Вид отдыха Ключ источника; type_link.source_key | text / metadata / — | false / true | tour_type_links.source_key; Служебные данные не включаются в поисковый документ |
| `type_link.source_sync_at` | Привязка: Вид отдыха — Время обновления из источника; aliases: Привязка: Вид отдыха Время обновления из источника; type_link.source_sync_at | text / metadata / — | false / true | tour_type_links.source_sync_at; Служебные данные не включаются в поисковый документ |
