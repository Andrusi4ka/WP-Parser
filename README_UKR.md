# WP-Parser

<img src="./assets/logo.png" style="width:150px; height:150px;">

## Опис плагіна

`WP-Parser` — це WordPress-плагін для парсингу зовнішніх сторінок за CSS-селекторами з подальшим виводом результату через shortcode.

Плагін дозволяє:

- створювати окремі версії парсингу;
- задавати URL сторінки-джерела для кожної версії окремо;
- вручну створювати токени через `Token builder`;
- автоматично знаходити кандидати в токени через `Auto parse page`;
- будувати фінальний HTML через шаблон із плейсхолдерами `{{token_name}}`;
- кешувати результат парсингу;
- автоматично оновлювати кеш через `WP-Cron`;
- виводити результат на сайті через shortcode `[parser_block id="ID"]`.

## Місця для скриншотів

### Скріншот 1. Список усіх парсингів

![screen](./assets/Screenshot%202026-03-19%20115109.png)

### Скріншот 2. Форма створення/редагування парсингу

![screen](./assets/Screenshot%202026-03-19%2011510455.png)

### Скріншот 3. Token builder

![screen](./assets/Screenshot%202026-03-19%201151057.png)

### Скріншот 4. Auto parse page і Found tokens

![screen](./assets/Screenshot%202026-03-19%20115104557552.png)

### Скріншот 5. Сторінка налаштувань

![screen](./assets/Screenshot%202026-03-19%20115620.png)

## Загальна логіка роботи

1. Користувач створює запис парсингу в адмінці.
2. Для запису задається:
   - назва;
   - URL сторінки-джерела;
   - активність запису;
   - інтервал автопарсингу;
   - токени;
   - HTML-шаблон;
   - за потреби collection-конфігурація.
3. Під час збереження запису:
   - дані нормалізуються;
   - проходять валідацію;
   - запис створюється або оновлюється в БД;
   - відразу перераховується кешований результат парсингу.
4. На фронтенді shortcode бере тільки активний запис і повертає вже кешований результат.
5. У фоні `WP-Cron` періодично перевіряє, чи настав час оновити кеш конкретної версії.

## Структура плагіна

### Точка входу

Файл:

- `wp-parser-plugin.php`

Він:

- задає версію плагіна;
- визначає константи шляху й URL;
- підключає основні модулі;
- реєструє `activation hook`;
- реєструє `deactivation hook`;
- підключає текстовий домен перекладів.

### Основні модулі

- `includes/admin-menu.php`  
  Адмін-меню, обробка форм, AJAX-ендпоінти, підключення CSS/JS.

- `includes/versions.php`  
  Створення й оновлення структури БД.

- `includes/shortcode.php`  
  Реєстрація shortcode `[parser_block]`.

- `includes/parser.php`  
  Точка підключення parser-модулів.

- `includes/parser/dom.php`  
  HTTP-завантаження HTML, DOM/XPath, CSS selector to XPath, витягування значень, робота з посиланнями.

- `includes/parser/render.php`  
  Нормалізація токенів, рендер токенів, collection-рендер, побудова фінального HTML.

- `includes/parser/discovery.php`  
  Автоматичний пошук кандидатів у токени на сторінці-джерелі.

- `includes/parser/cache.php`  
  Автопарсинг, `WP-Cron`, кешування результату, перевірка строку оновлення кешу.

- `includes/i18n.php`  
  Мультимовність і словники перекладів.

- `uninstall.php`  
  Повне очищення даних плагіна при видаленні.

## Адмін-інтерфейс

### Пункти меню

У меню плагіна зараз є:

- `All parsings`
- `Settings`

Підпункт `Info` видалений з меню і більше не використовується як активна сторінка.

### Сторінка `All parsings`

Сторінка дозволяє:

- переглядати список збережених записів;
- створювати новий запис;
- редагувати запис;
- вмикати/вимикати запис;
- видаляти запис;
- копіювати shortcode.

### Сторінка створення / редагування парсингу

Основні поля форми:

- `enabled`
- `title`
- `source_url`
- `autoparse_interval`
- `parser_mode`
- `tokens`
- `collection_config`
- `html_block`

#### Token builder

У `Token builder` користувач задає:

- `Token name`
- `CSS selector`
- `Description`
- `Save mode`
- `Attribute name`

Підтримувані режими токена:

- `html`
- `text`
- `attribute`
- `link_list`

#### Auto parse page

Автоматичний режим дає змогу:

- виконати сканування сторінки;
- побачити `Found tokens`;
- шукати по знайдених результатах;
- додавати знайдені токени в локальний список;
- редагувати знайдені токени перед збереженням.

### Сторінка `Settings`

Зараз сторінка налаштувань містить:

- вибір мови адмінки `parser_language`;
- інформаційний блок по використанню;
- нижній блок з версією плагіна;
- логотип `Relevant` із зовнішнім посиланням.

## База даних

### Чи створюються нові таблиці

Так. Плагін створює одну службову таблицю:

- `{prefix}parser_versions`

Приклад:

- `wp_parser_versions`

Створення таблиці відбувається через `dbDelta()` у `parser_plugin_install()`.

### Схема таблиці `{prefix}parser_versions`

- `id` — `INT`, primary key, auto increment
- `title` — `VARCHAR(255)`, назва версії парсингу
- `source_url` — `TEXT`, URL сторінки-джерела
- `enabled` — `TINYINT(1)`, чи активний запис
- `autoparse_interval` — `INT`, інтервал автопарсингу в хвилинах
- `parser_mode` — `VARCHAR(20)`, режим парсингу
- `tokens` — `LONGTEXT`, JSON зі списком токенів
- `collection_config` — `LONGTEXT`, JSON з collection-конфігурацією
- `html_block` — `LONGTEXT`, HTML-шаблон або селекторний блок
- `cached_output` — `LONGTEXT`, кешований результат рендеру
- `last_parsed_at` — `DATETIME`, коли кеш оновлювався востаннє
- `created` — `DATETIME`, дата створення запису

### Які поля реально задіяні в роботі

#### Для звичайного single-режиму

- `title`
- `source_url`
- `enabled`
- `autoparse_interval`
- `parser_mode`
- `tokens`
- `html_block`
- `cached_output`
- `last_parsed_at`

#### Для collection-режиму

- `title`
- `source_url`
- `enabled`
- `autoparse_interval`
- `parser_mode`
- `collection_config`
- `cached_output`
- `last_parsed_at`

#### Службові поля

- `id`
- `created`

## WordPress options

Плагін використовує такі опції:

- `parser_language` — мова адмінки
- `parser_plugin_db_version` — версія схеми БД
- `parser_source_url` — legacy/fallback-опція для старих записів

### Для чого потрібен `parser_source_url`

Це застарілий глобальний URL-джерело. Зараз основний `source_url` зберігається в таблиці окремо для кожної версії. Опція залишена як fallback для старих сценаріїв і для міграції.

## Логіка збереження і CRUD

### Створення / оновлення запису

Ключові функції:

- `parser_plugin_build_version_data()`
- `parser_plugin_validate_version_data()`
- `parser_plugin_save_version_record()`

Що відбувається:

1. Вхідні дані чистяться і нормалізуються.
2. `parser_mode` приводиться до `single` або `collection`.
3. `autoparse_interval` перевіряється через whitelist дозволених значень.
4. `tokens` нормалізуються в єдиний JSON-формат.
5. `collection_config` нормалізується окремо.
6. Після `insert` або `update` одразу викликається `parser_refresh_version_cache()`.

### Увімкнення / вимкнення запису

Ключова функція:

- `parser_plugin_update_enabled_status()`

Вона змінює поле:

- `enabled`

### Видалення запису

Ключова функція:

- `parser_plugin_delete_version_record()`

Вона видаляє один запис із таблиці `{prefix}parser_versions`.

## Парсинг і рендер

### Основні функції

- `parser_fetch_source_html()`
- `parser_create_dom_document()`
- `parser_find_nodes_by_selector()`
- `parser_extract_token_value()`
- `parser_extract_token_value_from_source()`
- `parser_extract_token_value_from_node()`
- `parser_render_tokens()`
- `parser_render_collection()`
- `parser_generate_version_output()`

### Як працює single-режим

1. Плагін завантажує HTML сторінки-джерела.
2. Для кожного токена шукає значення через CSS-селектор.
3. Значення збираються залежно від `output_mode`.
4. Значення підставляються в `html_block` через `{{token_name}}`.
5. Готовий HTML зберігається в `cached_output`.

### Як працює collection-режим

1. Використовується `item_selector` для пошуку повторюваних елементів.
2. Для кожного елемента рендеряться поля з `collection_config.fields`.
3. Будується `item_template`.
4. Усі елементи можуть бути обгорнуті в `wrapper_template`.

### Підтримувані режими витягування

- `html` — внутрішній HTML елемента
- `text` — текст елемента
- `attribute` — значення атрибута `src`, `href`, `alt`, `title`, `data-*`
- `link_list` — готовий HTML-список посилань

### Підтримувані CSS-селектори

Підтримка реалізована через власний конвертер CSS → XPath.

Працюють:

- `.class`
- `#id`
- `tag`
- `tag.class`
- `[attr]`
- `[attr=value]`
- descendant selectors
- direct child selector `>`
- `:first-child`
- `:last-child`
- `:nth-child(n)`

Не підтримуються:

- селектори через кому `,`
- sibling selectors `+`
- sibling selectors `~`

## Автоматичне виявлення токенів

Ключові функції:

- `parser_discover_auto_tokens()`
- `parser_build_node_selector()`
- `parser_describe_auto_node()`

Автосканування намагається знайти:

- заголовки `h1`, `h2`, `h3`
- `nav`
- списки `ul`, `ol`
- зображення `img[src]`
- посилання `a[href]`
- семантичні блоки `header`, `main`, `footer`, `article`, `section`

Для кожного кандидата генеруються:

- `name`
- `description`
- `selector`
- `output_mode`
- `attribute_name`
- `value`
- `type`

## Shortcode

Використання:

```text
[parser_block id="123"]
```

Ключові функції:

- `parser_render()`
- `parser_get_version_output()`

Логіка:

1. Shortcode приймає `id`.
2. Із БД дістається тільки активний запис `enabled = 1`.
3. Якщо запис знайдено, повертається `cached_output`.
4. Якщо кеш ще не будувався, викликається `parser_refresh_version_cache()`.

## Кешування і автопарсинг

Ключові функції:

- `parser_plugin_autoparse_interval_options()`
- `parser_plugin_normalize_autoparse_interval()`
- `parser_plugin_register_autoparse_schedule()`
- `parser_plugin_schedule_autoparse_event()`
- `parser_plugin_run_autoparse()`
- `parser_refresh_version_cache()`
- `parser_version_cache_is_due()`
- `parser_plugin_clear_autoparse_event()`

### Доступні інтервали

- `Disable`
- `30 minutes`
- `1 hour`
- `3 hours`
- `6 hours`
- `12 hours`
- `24 hours`

### Як працює cron

1. Плагін реєструє власний schedule `parser_every_30_minutes`.
2. Планувальник запускає подію `parser_plugin_autoparse_event`.
3. На кожному запуску беруться всі активні записи.
4. Для кожного запису перевіряється:
   - чи він активний;
   - чи має `source_url`;
   - чи не вимкнений автопарсинг;
   - чи настав час оновлювати кеш.
5. Якщо час настав, викликається `parser_refresh_version_cache()`.

### Важливе обмеження

Оскільки використовується `WP-Cron`, точність запуску залежить від наявності трафіку на сайті.

## AJAX-функції

### Preview токена

Функція:

- `parser_plugin_preview_token()`

Призначення:

- перевірити селектор;
- побачити результат токена до збереження всієї версії;
- підтримати `attribute` і collection-preview.

### Сканування сторінки

Функція:

- `parser_plugin_scan_page()`

Призначення:

- знайти автоматичні кандидати в токени;
- повернути їх у блок `Found tokens`.

## Мультимовність

Ключові функції:

- `parser_plugin_allowed_languages()`
- `parser_plugin_current_language()`
- `parser_plugin_locale_to_language()`
- `parser_plugin_translations()`
- `parser_plugin_translate_text()`
- `parser_plugin_translate_headers()`

Підтримувані мови:

- `en`
- `nb`
- `uk`

## Що створюється, оновлюється і видаляється

### Створюється

- таблиця `{prefix}parser_versions`
- cron schedule `parser_every_30_minutes`
- cron hook `parser_plugin_autoparse_event`

### Оновлюється

- записи в таблиці `{prefix}parser_versions`
- поле `cached_output`
- поле `last_parsed_at`
- опція `parser_plugin_db_version`
- опція `parser_language`

### Видаляється при видаленні плагіна

Файл:

- `uninstall.php`

При повному видаленні плагіна видаляються:

- таблиця `{prefix}parser_versions`
- опція `parser_language`
- опція `parser_plugin_db_version`
- опція `parser_source_url`
- cron hook `parser_plugin_autoparse_event`

### Що не видаляється при звичайній деактивації

При деактивації:

- таблиця не видаляється;
- записи не видаляються;
- опції не видаляються;
- очищається тільки cron hook через `parser_plugin_clear_autoparse_event()`.

## Тести

У проєкті додані базові smoke-тести:

- `tests/bootstrap.php`
- `tests/smoke.php`

Вони покривають:

- створення запису;
- оновлення запису;
- перемикання `enabled`;
- shortcode output;
- оновлення кешу через cron;
- сценарій із вимкненим автопарсингом;
- видалення запису.

## Поточні технічні особливості

- Парсинг працює через `wp_remote_get()` і DOM/XPath.
- `source_url` зберігається на рівні конкретної версії, а не глобально.
- Результат на фронтенді віддається з кешу, а не парситься заново при кожному рендері.
- `README` описує актуальну архітектуру після розбиття `includes/parser.php` на модулі і розбиття старого `assets/editor.js` на окремі JS-файли.

## Швидкий сценарій використання

1. Перейдіть у `All parsings`.
2. Створіть новий запис.
3. Увімкніть його через `Enabled`.
4. Вкажіть `Title` і `Source page URL`.
5. Виберіть інтервал `Auto parse interval`.
6. Створіть токени вручну або через `Auto parse page`.
7. Заповніть `Custom HTML structure`.
8. Збережіть запис.
9. Скопіюйте shortcode зі списку.
10. Вставте shortcode на сторінку або в запис WordPress.

