# Публичный сайт с обработкой данных в РФ

Профиль для приемки публичного сайта: содержание, навигация, поиск, формы, SEO, эксплуатация и применимые требования к персональным данным. Фиксирует маршрут выбора правил; не подтверждает готовность конкретного сайта или юридическое соответствие оператора.

## Базовый состав

| Область | Модуль | Условие |
| --- | --- | --- |
| Границы, контракты, готовность | [framework/lifecycle](../standards/framework/lifecycle/standard.md) | Для всего проекта |
| SEO и публичные страницы | [seo/site-audit](../standards/seo/site-audit/standard.md) | Для индексируемой публичной части; отдельные правила имеют свои условия |
| Навигация, мобильные действия, формы, медиа и контакты | [ui/admin-interface](../standards/ui/admin-interface/standard.md) | Выбрать подходящие ID; редакторские черновики не обязательны каждому сайту |
| Персональные данные РФ | [legal/russia-web](../standards/legal/russia-web/standard.md) | После определения юрисдикции, оператора, целей и потоков данных |
| Безопасность | [security/no-secrets](../standards/security/no-secrets/standard.md) | По угрозам и фактическим функциям сайта |
| Выпуск и восстановление | [delivery/release](../standards/delivery/release/standard.md) | По выбранной модели эксплуатации |
| Наблюдаемость | [observability/three-signals](../standards/observability/three-signals/standard.md) | Для поддерживаемого приложения и критических интеграций |

Выберите языковые и платформенные правила по [карте базовых соглашений](../../docs/language-baselines.md). Для статического информационного сайта не требуются база данных, очередь, платежи и сложная система ролей только из-за наличия этого профиля.

## Минимальные результаты приемки

1. Матрица типов страниц: реальные URL, ожидаемый статус и индексирование, применимые правила и свидетельства. Основа — [шаблон приемки сайта](../../templates/site-acceptance.md).
2. Рабочие родительские ссылки меню, доступное раскрытие, определенная модель поиска и проверка основных форм на сервере.
3. Для обработки данных — [матрица форм и интеграций](../../templates/ru-data-processing-matrix.md), фактическая политика, отдельные согласия там, где они нужны, и проверка сетевых запросов до/после выбора.
4. Проверенные прямые URL, метаданные, favicon, robots, canonical, sitemap и мобильное содержание на production после релиза.
5. Зафиксированная ревизия приложения, точный commit корпуса, результаты проверок, исключения, владелец отката и порядок устранения блокирующих дефектов.

Для каруселей выберите [interface.banner-carousel](../standards/ui/admin-interface/rules/banner-carousel.md), для просмотра фотографий — [interface.image-viewer](../standards/ui/admin-interface/rules/image-viewer.md). Проверьте одно действие баннера, свайп без перехода, изоляцию групп и полный текст подписи внутри просмотрщика. Отсутствие баннеров или галереи фиксируется как `not-applicable`, а не требует их добавления.

Для страниц с общей шапкой выберите [interface.sticky-navigation](../standards/ui/admin-interface/rules/sticky-navigation.md), для собственного логотипа — [interface.svg-logo](../standards/ui/admin-interface/rules/svg-logo.md), для мобильных приоритетов — [interface.mobile-actions](../standards/ui/admin-interface/rules/mobile-actions.md). Проверьте фокус, якоря, небольшую высоту окна, реальные размеры целей и работу клавиатуры.

Для опубликованных контактов используйте [interface.telephone-links](../standards/ui/admin-interface/rules/telephone-links.md). Для магазина с добавлением в корзину — [interface.cart-confirmation](../standards/ui/admin-interface/rules/cart-confirmation.md): подтвержденная позиция, два дальнейших действия и безопасная обработка отказов и повторов. Если корзины или телефонных контактов нет, соответствующие проверки — `not-applicable` с причиной; добавлять их ради профиля не требуется.

При замене существующего сайта добавьте [пошаговый перенос](../standards/delivery/site-migration/rules/playbook.md) и [карточку переноса](../../templates/site-migration.md). Сверка данных, адресов и сценариев выполняется по зафиксированному исходному снимку.

## Границы

Юридическая применимость определяется конкретным оператором. Баннер cookies и число checkbox не заменяют эту работу. SEO-профиль не гарантирует индексирование или позиции. Предложения поиска и fuzzy matching включаются только после определения данных, прав и качества выдачи.

Для интернет-магазина дополнительно нужны платежный, заказный и потребительский контракты. Этот профиль не заявляет полное покрытие законодательства о продаже товаров, кассах, маркировке, лицензировании или отраслевых обязанностях.

Для визуального подбора подключите отдельный [профиль web и Mini App](discovery-app.md). Его правила не требуют общей шапки и popup поверх уже полноэкранной галереи. Применимость фиксируется по типу экрана.

## Каталог с поиском и фильтрами

Если есть такой каталог, включите [faceted-catalog](../standards/ui/admin-interface/rules/faceted-catalog.md), [stable-search-input](../standards/ui/admin-interface/rules/stable-search-input.md), [responsive-catalog-controls](../standards/ui/admin-interface/rules/responsive-catalog-controls.md) и [catalog-empty-recovery](../standards/ui/admin-interface/rules/catalog-empty-recovery.md). Для расписания примените [filtered-schedule](../standards/ui/admin-interface/rules/filtered-schedule.md) и [calendar-availability](../standards/ui/admin-interface/rules/calendar-availability.md). Для естественного ввода, аналитики и промо выберите соответствующие правила по наличию функций; не добавляйте сбор данных ради профиля.

[Матрица приёмки](../../templates/catalog-interface-acceptance.md) проверяет состояния, переходы, запросы, доступность и опубликованную ревизию. [История решений](../../docs/catalog-interface-lessons.md) объясняет, какие ранние варианты отменены. При отсутствии каталога эти требования — not-applicable с причиной.
