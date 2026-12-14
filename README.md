# 71_chat — восстановление старого ICQ-чата

## 🇷🇺 Русский

### О проекте

Этот репозиторий содержит файлы старого проекта ICQ-чата `71_chat`, созданного ориентировочно в 2008 году.

Проект предназначен для сохранения, изучения и возможного восстановления старой системы чата на основе jImBot.

Материалы представлены в исходном виде, без намеренного изменения оригинального содержимого.

### Содержимое репозитория

В репозитории находятся:

- оригинальный архив проекта;
- оригинальные текстовые файлы с SQL-запросами и данными;
- отдельные SQL-файлы, скопированные или подготовленные на основе исходных текстовых файлов;
- данные викторины;
- данные магазина подарков;
- пользовательские статусы;
- справочник городов для погодного модуля;
- дополнительные игровые и служебные данные.

### Структура проекта

Основные каталоги: `ads/`, `html/`, `lib/`, `scripts/`, `services/`, `sqlзапросы/`, `text/`. В корне также находятся конфигурация jImBot и HTTP-сервера, список ICQ-серверов, архивные/служебные данные и файлы состояния. Подробная карта файлов и результаты анализа ведутся в [рабочем паспорте проекта](PROJECT_CONTEXT.md).

Примечание: локальная папка приложения пользователя дополнительно содержит `log/` и `pass/`; на момент последней сверки этих каталогов в GitHub-репозитории нет. В GitHub `state` и `state.bak` — именно файлы, не каталоги.
### SQL-файлы и порядок импорта

Для первоначального восстановления базы данных рекомендуется следующий порядок:

| № | Файл | Назначение |
|---|---|---|
| 1 | `sql запросы` | Создание основных таблиц: пользователи, комнаты, журналы, реклама и другие |
| 2 | `2` | Дополнительные таблицы, расширение `users`, игровые функции, RPG, подарки, SMS и викторина |
| 3 | `weather.sql` | Создание и заполнение справочника городов и погодных кодов |
| 4 | `balls_sms` | Дополнительные записи для таблицы `ball_sms` |
| 5 | `victorina` | Вопросы и ответы для викторины |
| 6 | `ларек(gift).txt` | Данные магазина подарков для таблицы `gift` |
| 7 | `статусы.txt` | Пользовательские статусы для таблицы `xstatus` |

**Важно:** порядок приведён для восстановления исходной базы. Перед повторным импортом необходимо учитывать, что некоторые записи уже могут присутствовать в предыдущих SQL-файлах. Не следует автоматически удалять или изменять повторяющиеся записи.

### Историческая информация

В заголовках исходных SQL-дампов указано:

- phpMyAdmin 2.6.1;
- MySQL 5.0.18;
- PHP 5.1.6;
- база данных `testdb`;
- дата создания дампов — 16 сентября 2008 года.

Это исторические сведения об окружении, в котором создавались или экспортировались дампы.

### Кодировки

В исходных материалах могут встречаться ANSI / Windows-1251, CP1251 и UTF-8.

Оригинальные файлы следует сохранять без изменений. Перед конвертацией кодировок необходимо проверить содержимое и совместимость со скриптами проекта.

### Важные замечания

- Не удалять оригинальные файлы.
- Не изменять исходные SQL-дампы без сохранения резервной копии.
- Не запускать повторно SQL-файлы, содержащие `CREATE TABLE` и `ALTER TABLE`, без проверки существующих таблиц и столбцов.
- Проверять совместимость старых SQL-запросов с используемой версией MySQL или MariaDB.
- Проект является архивным и предназначен для исторического изучения и восстановления.

---

## 🇬🇧 English

### About the project

This repository contains files from the legacy ICQ chat project `71_chat`, originally created around 2008.

The project is preserved for archival purposes, research, and possible restoration of the old chat system based on jImBot.

The repository includes original materials as well as separate SQL files copied or prepared from the original text files.

### Repository contents

The repository includes:

- the original project archive;
- original text files containing SQL queries and data;
- separate SQL files copied or prepared from those original text files;
- trivia quiz questions and answers;
- gift shop data;
- user status messages;
- a city and weather-code directory;
- additional game and service data.

### Database import order

For initial database restoration, use the following order:

| No. | File | Description |
|---|---|---|
| 1 | `sql запросы` | Creates the main tables: users, rooms, logs, advertisements, and others |
| 2 | `2` | Creates additional tables, extends `users`, and adds RPG, game, gift, SMS, and trivia functionality |
| 3 | `weather.sql` | Creates and populates the city and weather-code directory |
| 4 | `balls_sms` | Additional records for the `ball_sms` table |
| 5 | `victorina` | Trivia quiz questions and answers |
| 6 | `ларек(gift).txt` | Gift shop data for the `gift` table |
| 7 | `статусы.txt` | User status messages for the `xstatus` table |

**Important:** This order is intended for restoring the original database. Some records may already exist in earlier SQL files. Duplicate or overlapping records should not be automatically removed or modified without checking the original application logic.

### Historical environment

The original SQL dump headers contain the following information:

- phpMyAdmin 2.6.1;
- MySQL 5.0.18;
- PHP 5.1.6;
- Database: `testdb`;
- Dump date: September 16, 2008.

These are historical details describing the environment in which the database dumps were created or exported.

### Character encoding

The original files may use ANSI / Windows-1251, CP1251, or UTF-8 encodings.

Original files should be preserved unchanged. Always check the encoding and application compatibility before converting files.

### Important notes

- Keep all original files unchanged.
- Create backups before modifying SQL dumps.
- Do not rerun `CREATE TABLE` or `ALTER TABLE` statements without checking existing tables and columns.
- Check compatibility with the selected MySQL or MariaDB version.
- This is an archived legacy project intended for preservation, research, and restoration.

---

**Preserve the original files. Preserve the history of the project.**  
**Сохраняем оригиналы и историю проекта.**
