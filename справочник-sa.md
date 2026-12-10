# Справочник системного аналитика: SQL, метрики, интервью

| Поле | Значение |
|------|----------|
| Статус | draft |
| Автор | Перешивалов Владислав |
| Версия | 1.0 |
| Дата | 2026-08-28 |
| Источник | рабочая книга `Справочник_SA.xlsx` |
| Связанные темы | 1–15 (основной упор — 9, 10, 11, 12, 13, 14, 15) |

Личный справочник по темам программы Aston: PostgreSQL, продуктовые метрики,
статистика и A/B, Python, вопросы с собеседований. Собран из рабочей книги Excel
и перенесён в Markdown, чтобы читаться в репозитории и связываться с конспектами.

> [!note] Что не перенесено
> Лист «БАДы» (личный график приёма препаратов) в репозиторий не включён: это
> персональные медицинские данные, которым не место в портфолио.

## 1. Связь листов с темами

| Лист книги | Что внутри | Близкие темы |
|------------|------------|--------------|
| База | 117 конструкций PostgreSQL: выборка, агрегаты, даты, окна, JOIN, регулярные выражения | 9, 10 |
| Шаблоны | 50 готовых запросов: дубликаты, топ-N, когорты, RFM, воронки, ABC | 10, 11 |
| Типы данных | 10 типов PostgreSQL и зачем они аналитику | 9, 10 |
| Собеседование Data Analyst | 296 вопросов с ответами: SQL, Python, статистика, A/B, метрики, BI | 11, 12, 13, 14, 15 |
| Пайплайн проекта | 13 этапов работы аналитика — от погружения в домен до мониторинга | 1–15 |

## 2. SQL: справочник конструкций

### 2.1. Конструкции PostgreSQL

| Группа | Что делаю | Конструкция (PostgreSQL) | Пример |
|---|---|---|---|
| CTE (WITH) | Временная таблица | WITH имя AS (SELECT ...) SELECT ... FROM имя | WITH avg_p AS (SELECT AVG(price) AS a FROM products) SELECT * FROM products, avg_p WHERE price > a |
| NULL | Заменить NULL | COALESCE(поле, 'замена') | COALESCE(phone, 'Нет номера') |
| NULL | Защита от деления на 0 | NULLIF(значение, 0) | sales / NULLIF(orders, 0) |
| Агрегаты | Количество строк | COUNT(*) | SELECT COUNT(*) FROM products |
| Агрегаты | Уникальные значения | COUNT(DISTINCT поле) | SELECT COUNT(DISTINCT client_id) FROM orders |
| Агрегаты | Сумма | SUM(поле) | SELECT SUM(price) FROM products |
| Агрегаты | Среднее | AVG(поле) | SELECT AVG(price) FROM products |
| Агрегаты | Максимум | MAX(поле) | SELECT MAX(price) FROM products |
| Агрегаты | Минимум | MIN(поле) | SELECT MIN(price) FROM products |
| Агрегаты | Стандартное отклонение | STDDEV(поле) | SELECT STDDEV(amount) FROM orders |
| Агрегаты | Дисперсия | VARIANCE(поле) | SELECT VARIANCE(amount) FROM orders |
| Выборка | Выбираю данные | SELECT ... FROM ... | SELECT name, price FROM products |
| Выборка | Выбираю все поля | SELECT * FROM ... | SELECT * FROM products |
| Выборка | Убираю дубликаты | SELECT DISTINCT ... | SELECT DISTINCT author FROM books |
| Выборка | Даю имя столбцу | ... AS имя | SELECT price * amount AS total_cost |
| Группировка | Группирую строки | GROUP BY поле | GROUP BY city |
| Группировка | Фильтр ПОСЛЕ группировки | HAVING условие | HAVING COUNT(*) > 5 |
| Даты | Сегодня | CURRENT_DATE | WHERE order_date = CURRENT_DATE |
| Даты | Сейчас (дата+время) | CURRENT_TIMESTAMP | WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '7 DAY' |
| Даты | Извлечь год | EXTRACT(YEAR FROM дата) | EXTRACT(YEAR FROM birth_date) |
| Даты | За последние N дней | дата >= CURRENT_DATE - INTERVAL 'N DAY' | WHERE order_date >= CURRENT_DATE - INTERVAL '30 DAY' |
| Даты | Последний день месяца | (date_trunc('month', дата) + INTERVAL '1 MONTH' - INTERVAL '1 DAY')::DATE | DATE_TRUNC('month', '2026-08-15'::DATE) + INTERVAL '1 MONTH' - INTERVAL '1 DAY' |
| Даты (доп) | Извлечь месяц | EXTRACT(MONTH FROM дата) | EXTRACT(MONTH FROM order_date) |
| Даты (доп) | Извлечь день | EXTRACT(DAY FROM дата) | EXTRACT(DAY FROM order_date) |
| Даты (доп) | Разница в днях | EXTRACT(DAY FROM (дата1 - дата2)) | EXTRACT(DAY FROM (CURRENT_TIMESTAMP - order_date)) |
| Даты (доп) | Форматировать дату | TO_CHAR(дата, 'DD.MM.YYYY') | TO_CHAR(order_date, 'DD.MM.YYYY') |
| Даты (доп) | Прибавить дни | дата + INTERVAL 'N DAY' | order_date + INTERVAL '30 DAY' |
| Даты (доп) | Вычесть дни | дата - INTERVAL 'N DAY' | order_date - INTERVAL '7 DAY' |
| Даты (доп) | Извлечь квартал | EXTRACT(QUARTER FROM дата) | EXTRACT(QUARTER FROM order_date) |
| Даты (доп) | Извлечь неделю | EXTRACT(WEEK FROM дата) | EXTRACT(WEEK FROM order_date) |
| Даты (доп) | Преобразовать строку в дату | TO_DATE(строка, формат) | TO_DATE('02.08.2026', 'DD.MM.YYYY') |
| Даты (доп) | Разница в годах/месяцах/днях | EXTRACT(YEAR FROM AGE(дата1, дата2)) | EXTRACT(YEAR FROM AGE(CURRENT_DATE, birth_date)) |
| Даты (доп) | День недели (1=Вс, 7=Сб) | EXTRACT(DOW FROM дата) | EXTRACT(DOW FROM order_date) |
| Даты (доп) | Название дня недели | TO_CHAR(дата, 'Day') | TO_CHAR(order_date, 'Day') |
| Математика | Округлить до N знаков | ROUND(число, N) | ROUND(price * 1.2, 2) |
| Математика | Округлить вверх | CEIL(число) | CEIL(4.2) → 5 |
| Математика | Округлить вниз | FLOOR(число) | FLOOR(4.8) → 4 |
| Математика | Модуль числа | ABS(число) | ABS(-100) |
| Математика | Остаток от деления | MOD(число, делитель) | MOD(10, 3) |
| Объединение | Склеить + убрать дубли | UNION | SELECT city FROM t1 UNION SELECT city FROM t2 |
| Объединение | Склеить + оставить дубли | UNION ALL | SELECT city FROM t1 UNION ALL SELECT city FROM t2 |
| Ограничение | Показать n строк | LIMIT n | LIMIT 10 |
| Ограничение | Пропустить n строк | OFFSET n | OFFSET 5 |
| Оконные | Нумерую строки | ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...) | ROW_NUMBER() OVER (PARTITION BY city ORDER BY salary DESC) |
| Оконные | Присваиваю ранг (с пропусками) | RANK() OVER (ORDER BY ...) | RANK() OVER (ORDER BY salary DESC) |
| Оконные | Ранг без пропусков | DENSE_RANK() OVER (ORDER BY ...) | DENSE_RANK() OVER (ORDER BY salary DESC) |
| Оконные | Процентный ранг (0-1) | PERCENT_RANK() OVER (ORDER BY ...) | PERCENT_RANK() OVER (ORDER BY salary) |
| Оконные | Кумулятивное распределение | CUME_DIST() OVER (ORDER BY ...) | CUME_DIST() OVER (ORDER BY salary) |
| Оконные | Предыдущая строка | LAG(поле, N) OVER (ORDER BY ...) | LAG(sales, 1) OVER (ORDER BY date) |
| Оконные | Следующая строка | LEAD(поле, N) OVER (ORDER BY ...) | LEAD(sales, 1) OVER (ORDER BY date) |
| Оконные | Нарастающий итог | SUM(поле) OVER (ORDER BY ... ROWS UNBOUNDED PRECEDING) | SUM(amount) OVER (ORDER BY date ROWS UNBOUNDED PRECEDING) |
| Оконные | Сумма внутри группы | SUM(поле) OVER (PARTITION BY группа) | SUM(amount) OVER (PARTITION BY category) |
| Оконные | Процент от общего | поле * 100.0 / SUM(поле) OVER () | amount * 100.0 / SUM(amount) OVER () |
| Оконные | Разбить на группы | NTILE(N) OVER (ORDER BY ...) | NTILE(4) OVER (ORDER BY revenue DESC) |
| Оконные | Среднее внутри группы | AVG(поле) OVER (PARTITION BY группа) | AVG(price) OVER (PARTITION BY category) |
| Оконные | Первое значение в группе | FIRST_VALUE(поле) OVER(PARTITION BY ... ORDER BY ...) | FIRST_VALUE(price) OVER(PARTITION BY category ORDER BY date) |
| Оконные | Последнее значение в группе | LAST_VALUE(поле) OVER(PARTITION BY ... ORDER BY ... ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) | LAST_VALUE(price) OVER(PARTITION BY category ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) |
| Подзапрос | Фильтр по среднему | WHERE поле > (SELECT AVG(поле) FROM ...) | WHERE price > (SELECT AVG(price) FROM products) |
| Подзапрос | Проверка вхождения | IN (подзапрос) | WHERE id IN (SELECT client_id FROM orders WHERE sum > 1000) |
| Подзапрос | Проверка существования | EXISTS (подзапрос) | WHERE EXISTS (SELECT 1 FROM orders WHERE orders.client_id = clients.id) |
| Преобразование | Привести к другому типу | CAST(поле AS тип) или поле::тип | CAST(price AS DECIMAL(10,2)) |
| Регистр | В верхний регистр | UPPER(текст) | UPPER(name) |
| Регистр | В нижний регистр | LOWER(текст) | LOWER(name) |
| Регулярные выражения (Альтернация) | Логическое ИЛИ (любой из паттернов) | \| | WHERE email ~ 'gmail\\\|yandex' |
| Регулярные выражения (Группы) | Группировка для кванторов или ИЛИ | () | WHERE text ~ '(кот\\\|собака)+' |
| Регулярные выражения (Квантификаторы) | 0 или более повторений | * | WHERE comment ~ '^[[:space:]]*' |
| Регулярные выражения (Квантификаторы) | 1 или более повторений | + | WHERE text ~ '[0-9]+' |
| Регулярные выражения (Квантификаторы) | 0 или 1 повторение | ? | WHERE code ~ 'colou?r' (найдёт color и colour) |
| Регулярные выражения (Квантификаторы) | Ровно N повторений | {n} | WHERE phone ~ '\\d{11}' (ровно 11 цифр) |
| Регулярные выражения (Квантификаторы) | От M до N повторений | {m,n} | WHERE amount ~ '[0-9]{1,3}' |
| Регулярные выражения (Классы) | Любой символ из указанного списка | [abc] | WHERE name ~ '^[ВМ]аша' (найдёт Ваша или Маша) |
| Регулярные выражения (Классы) | Любой символ, НЕ входящий в список | [^abc] | WHERE name ~ '^[^0-9]' (начинается не с цифры) |
| Регулярные выражения (Классы) | Любая заглавная буква (латиница/кириллица) | [A-Z] или [А-Я] | WHERE name ~ '[А-Я]' |
| Регулярные выражения (Классы) | Любая строчная буква (латиница/кириллица) | [a-z] или [а-я] | WHERE name ~ '[а-я]' |
| Регулярные выражения (Классы) | Любая цифра | [0-9] | WHERE phone ~ '[0-9]' |
| Регулярные выражения (Операторы) | Ищу по шаблону (регистрозависимо) | текст ~ 'шаблон' | WHERE email ~ '^[a-z]' |
| Регулярные выражения (Операторы) | Ищу по шаблону (регистронезависимо) | текст ~* 'шаблон' | WHERE name ~* '^ivan' |
| Регулярные выражения (Операторы) | Исключаю по шаблону (регистрозависимо) | текст !~ 'шаблон' | WHERE phone !~ '\\d{10}' |
| Регулярные выражения (Операторы) | Исключаю по шаблону (регистронезависимо) | текст !~* 'шаблон' | WHERE city !~* '^[a-z]' |
| Регулярные выражения (Спецсимволы) | Соответствует началу строки | ^ | WHERE address ~ '^ул\\.' |
| Регулярные выражения (Спецсимволы) | Соответствует концу строки | $ | WHERE email ~ '\\.ru$' |
| Регулярные выражения (Спецсимволы) | Любой одиночный символ (кроме перевода строки) | . | WHERE name ~ '^И.ан$' (найдёт Иван, Ипан) |
| Регулярные выражения (Функции) | Найти все совпадения (возвращает массив) | REGEXP_MATCHES(текст, паттерн) | SELECT REGEXP_MATCHES('abc123', '[0-9]+') |
| Регулярные выражения (Функции) | Заменить по шаблону (глобально) | REGEXP_REPLACE(текст, паттерн, замена, 'g') | SELECT REGEXP_REPLACE('+7-999-111', '\\D', '', 'g') (оставит только цифры) |
| Регулярные выражения (Функции) | Разбить строку в массив по разделителю | REGEXP_SPLIT_TO_ARRAY(текст, паттерн) | SELECT REGEXP_SPLIT_TO_ARRAY('a,b,c', ',') |
| Регулярные выражения (Функции) | Извлечь подстроку по шаблону | SUBSTRING(текст FROM паттерн) | SELECT SUBSTRING('user@mail.ru' FROM '[a-z]+@') |
| Регулярные выражения (Экранирование) | Экранирование спецсимволов (искать точку, а не любой символ) | \\ (в строке SQL всегда сдвоенный обратный слеш) | WHERE name ~ '\\.' |
| Соединение | Внутреннее (совпадения) | INNER JOIN ... ON ... | INNER JOIN orders ON clients.id = orders.client_id |
| Соединение | Левое (всё слева + совпадения) | LEFT JOIN ... ON ... | LEFT JOIN orders ON clients.id = orders.client_id |
| Соединение | Правое (всё справа + совпадения) | RIGHT JOIN ... ON ... | RIGHT JOIN orders ON clients.id = orders.client_id |
| Соединение | Декартово (каждый с каждым) | CROSS JOIN | SELECT * FROM colors CROSS JOIN sizes |
| Сортировка | По возрастанию | ORDER BY ... ASC | ORDER BY price |
| Сортировка | По убыванию | ORDER BY ... DESC | ORDER BY price DESC |
| Строки | Склеить строки | CONCAT(строка1, строка2) | CONCAT(first_name, ' ', last_name) |
| Строки | Склеить с разделителем | CONCAT_WS(разделитель, строка1, строка2, ...) | CONCAT_WS(' ', first_name, last_name) |
| Строки | Взять часть строки | SUBSTRING(строка, начало, длина) | SUBSTRING(phone, 2, 3) |
| Строки | Убрать пробелы по краям | TRIM(строка) | TRIM(' Москва ') |
| Строки | Обрезать слева | LTRIM(строка) | LTRIM('  Москва') |
| Строки | Обрезать справа | RTRIM(строка) | RTRIM('Москва  ') |
| Строки | Заменить текст | REPLACE(строка, что, на_что) | REPLACE(phone, '-', '') |
| Строки | Длина строки | LENGTH(строка) | LENGTH(name) |
| Строки | Найти позицию подстроки | POSITION(что IN где) | POSITION('@' IN email) |
| Строки | Объединить строки из группы | STRING_AGG(поле, разделитель) | SELECT category, STRING_AGG(name, ', ') FROM products GROUP BY category |
| Условия | Если-то-иначе | CASE WHEN ... THEN ... ELSE ... END | CASE WHEN price > 1000 THEN 'Дорого' ELSE 'Дёшево' END |
| Условия | Упрощённое IF | CASE WHEN условие THEN да ELSE нет END | CASE WHEN price > 1000 THEN 'Дорого' ELSE 'Дёшево' END |
| Условия | Максимум из списка | GREATEST(значение1, значение2, ...) | GREATEST(price1, price2, price3) |
| Условия | Минимум из списка | LEAST(значение1, значение2, ...) | LEAST(price1, price2, price3) |
| Фильтрация | Равно | = | WHERE city = 'Moscow' |
| Фильтрация | Не равно | != или <> | WHERE city != 'Moscow' |
| Фильтрация | Больше/меньше | > < >= <= | WHERE price > 1000 |
| Фильтрация | В диапазоне | BETWEEN ... AND ... | WHERE price BETWEEN 500 AND 1500 |
| Фильтрация | В списке | IN (...) | WHERE city IN ('Moscow', 'Paris') |
| Фильтрация | По шаблону | LIKE | WHERE name LIKE 'Иван%' |
| Фильтрация | Пустое значение | IS NULL | WHERE phone IS NULL |
| Фильтрация | Логическое И | AND | WHERE city = 'Moscow' AND price > 1000 |
| Фильтрация | Логическое ИЛИ | OR | WHERE city = 'Moscow' OR city = 'Paris' |
| Фильтрация | Отрицание | NOT | WHERE NOT city = 'Moscow' |

### 2.2. Порядок выполнения запроса

| Этап | Что делает PostgreSQL | Пример |
|---|---|---|
| 1. FROM | Откуда взять данные | FROM products |
| 2. JOIN ... ON | Соединить таблицы | JOIN orders ON products.id = orders.product_id |
| 3. WHERE | Отфильтровать строки | WHERE price > 1000 |
| 4. GROUP BY | Сгруппировать | GROUP BY category |
| 5. HAVING | Отфильтровать группы | HAVING COUNT(*) > 5 |
| 6. SELECT | Выбрать данные для вывода | SELECT category, COUNT(*) |
| 7. ORDER BY | Отсортировать результат | ORDER BY COUNT(*) DESC |
| 8. LIMIT | Ограничить вывод | LIMIT 10 |

## 3. SQL: готовые шаблоны

| Категория | Задача | Готовый шаблон (PostgreSQL) |
|---|---|---|
| Базовые | Найти дубликаты | SELECT email, COUNT(*) AS cnt FROM clients GROUP BY email HAVING COUNT(*) > 1 |
| Базовые | Найти дубликаты с учётом регистра | SELECT LOWER(email) AS email_lower, COUNT(*) AS cnt FROM clients GROUP BY LOWER(email) HAVING COUNT(*) > 1 |
| Базовые | Удаление дубликатов (оставить 1) | WITH dup AS (SELECT *, ROW_NUMBER() OVER(PARTITION BY duplicate_column ORDER BY id) AS rn FROM your_table) DELETE FROM your_table WHERE id IN (SELECT id FROM dup WHERE rn > 1) |
| Базовые | Заполнить пропуски NULL | SELECT name, COALESCE(price, (SELECT AVG(price) FROM products)) AS final_price FROM products |
| Базовые | Клиенты без заказов | SELECT c.name FROM clients c LEFT JOIN orders o ON c.id = o.client_id WHERE o.id IS NULL |
| Базовые | Разница между двумя таблицами | SELECT id FROM table1 WHERE id NOT IN (SELECT id FROM table2) UNION SELECT id FROM table2 WHERE id NOT IN (SELECT id FROM table1) |
| Ранжирование | Топ-N в категории | SELECT * FROM (SELECT name, category, price, ROW_NUMBER() OVER(PARTITION BY category ORDER BY price DESC) AS rn FROM products) AS t WHERE rn <= 3 |
| Ранжирование | Топ-3 клиента в каждом регионе | SELECT * FROM (SELECT region, client, revenue, ROW_NUMBER() OVER(PARTITION BY region ORDER BY revenue DESC) AS rn FROM client_sales) AS t WHERE rn <= 3 |
| Ранжирование | Рейтинг товаров внутри категории | SELECT name, category, price, RANK() OVER(PARTITION BY category ORDER BY price DESC) AS rank_in_cat FROM products |
| Ранжирование | Найти N-й элемент (без LIMIT) | SELECT * FROM (SELECT name, price, ROW_NUMBER() OVER(ORDER BY price DESC) AS rn FROM products) t WHERE rn = 5 |
| Ранжирование | Топ-N по нескольким группам | SELECT * FROM (SELECT region, category, revenue, ROW_NUMBER() OVER(PARTITION BY region, category ORDER BY revenue DESC) AS rn FROM sales) t WHERE rn <= 3 |
| Ранжирование | Сравнение с максимумом по группе | SELECT name, category, price, MAX(price) OVER(PARTITION BY category) AS max_in_cat FROM products |
| Ранжирование | Сравнение со средним по группе | SELECT name, category, price, AVG(price) OVER(PARTITION BY category) AS avg_in_cat, price - AVG(price) OVER(PARTITION BY category) AS diff_from_avg FROM products |
| Временные ряды | Сравнение с прошлым месяцем (MoM) | SELECT month, sales, LAG(sales, 1) OVER(ORDER BY month) AS prev, sales - LAG(sales, 1) OVER(ORDER BY month) AS diff FROM report |
| Временные ряды | Разница между периодами (MoM %) | SELECT month, sales, LAG(sales, 1) OVER(ORDER BY month) AS prev_month, (sales - LAG(sales, 1) OVER(ORDER BY month)) * 100.0 / LAG(sales, 1) OVER(ORDER BY month) AS growth_pct FROM monthly_sales |
| Временные ряды | Сравнение с прошлым годом (YoY) | SELECT TO_CHAR(order_date, 'YYYY-MM') AS month, SUM(amount) AS revenue, LAG(SUM(amount), 12) OVER(ORDER BY TO_CHAR(order_date, 'YYYY-MM')) AS prev_year FROM orders GROUP BY TO_CHAR(order_date, 'YYYY-MM') |
| Временные ряды | Скользящее среднее за 3 месяца | SELECT month, sales, AVG(sales) OVER(ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS rolling_avg FROM report |
| Временные ряды | Средний интервал между заказами клиента | WITH gaps AS (SELECT client_id, order_date, LAG(order_date) OVER(PARTITION BY client_id ORDER BY order_date) AS prev_date FROM orders) SELECT client_id, AVG((order_date - prev_date)::INT) AS avg_days_between FROM gaps WHERE prev_date IS NOT NULL GROUP BY client_id |
| Временные ряды | Year-to-Date (YTD) | SELECT date, sales, SUM(sales) OVER(ORDER BY date ROWS UNBOUNDED PRECEDING) AS ytd FROM monthly_sales WHERE EXTRACT(YEAR FROM date) = EXTRACT(YEAR FROM CURRENT_DATE) |
| Временные ряды | Month-to-Date (MTD) | SELECT date, sales, SUM(sales) OVER(PARTITION BY TO_CHAR(date, 'YYYY-MM') ORDER BY date ROWS UNBOUNDED PRECEDING) AS mtd FROM daily_sales |
| Оконные | Нарастающий итог | SELECT date, amount, SUM(amount) OVER(ORDER BY date ROWS UNBOUNDED PRECEDING) AS cumulative FROM orders |
| Оконные | Нарастающий итог по категориям | SELECT category, date, amount, SUM(amount) OVER(PARTITION BY category ORDER BY date ROWS UNBOUNDED PRECEDING) AS cum_by_cat FROM orders |
| Оконные | Процент от общей суммы | SELECT city, SUM(amount) * 100.0 / (SELECT SUM(amount) FROM orders) AS pct FROM orders GROUP BY city |
| Оконные | Доля товара в категории (%) | SELECT name, category, amount, amount * 100.0 / SUM(amount) OVER(PARTITION BY category) AS share_pct FROM products |
| Оконные | Доля каждого товара в общей выручке | SELECT name, revenue, revenue * 100.0 / SUM(revenue) OVER() AS pct_of_total FROM products |
| Клиентский анализ | RFM-анализ клиентов | SELECT client_id, (CURRENT_DATE - MAX(order_date))::INT AS recency, COUNT(*) AS frequency, SUM(amount) AS monetary FROM orders GROUP BY client_id |
| Клиентский анализ | Клиенты без покупок N дней (churn) | SELECT client_id, MAX(order_date) AS last_order, (CURRENT_DATE - MAX(order_date))::INT AS days_since FROM orders GROUP BY client_id HAVING (CURRENT_DATE - MAX(order_date))::INT > 90 |
| Клиентский анализ | Когортный анализ (первый заказ) | SELECT client_id, MIN(order_date) AS first_order, TO_CHAR(MIN(order_date), 'YYYY-MM') AS cohort FROM orders GROUP BY client_id |
| Клиентский анализ | Когортный анализ (Retention %) | WITH first_orders AS (SELECT client_id, MIN(order_date) AS first_order FROM orders GROUP BY client_id) SELECT TO_CHAR(fr.first_order, 'YYYY-MM') AS cohort, COUNT(DISTINCT fr.client_id) AS total_users, COUNT(DISTINCT o.client_id) AS retained_users, COUNT(DISTINCT o.client_id) * 100.0 / COUNT(DISTINCT fr.client_id) AS retention_rate FROM first_orders fr LEFT JOIN orders o ON fr.client_id = o.client_id AND o.order_date >= fr.first_order AND o.order_date < (fr.first_order + INTERVAL '1 MONTH') GROUP BY cohort ORDER BY cohort |
| Клиентский анализ | Клиенты с заказами в каждом месяце | SELECT client_id FROM orders GROUP BY client_id HAVING COUNT(DISTINCT TO_CHAR(order_date, 'YYYY-MM')) = (SELECT COUNT(DISTINCT TO_CHAR(order_date, 'YYYY-MM')) FROM orders) |
| Клиентский анализ | Клиенты с падением активности | WITH user_activity AS (SELECT user_id, TO_CHAR(activity_date, 'YYYY-MM') AS month, COUNT(*) AS activities FROM user_logs GROUP BY user_id, TO_CHAR(activity_date, 'YYYY-MM')) SELECT user_id, month, activities, LAG(activities, 1) OVER (PARTITION BY user_id ORDER BY month) AS prev_month FROM user_activity WHERE activities < LAG(activities, 1) OVER (PARTITION BY user_id ORDER BY month) * 0.5 |
| Клиентский анализ | Клиенты, покупавшие в 2 категориях | SELECT client_id FROM orders WHERE category IN ('A', 'B') GROUP BY client_id HAVING COUNT(DISTINCT category) = 2 |
| Клиентский анализ | Первая и последняя запись в группе | SELECT client_id, MIN(order_date) AS first_order, MAX(order_date) AS last_order FROM orders GROUP BY client_id |
| Клиентский анализ | Дней между первым и последним заказом | SELECT client_id, (MAX(order_date) - MIN(order_date))::INT AS lifecycle_days FROM orders GROUP BY client_id |
| Клиентский анализ | Вычисление возраста | SELECT name, birth_date, EXTRACT(YEAR FROM AGE(CURRENT_DATE, birth_date)) AS age FROM clients |
| Клиентский анализ | DAU (Daily Active Users) | SELECT event_date::DATE AS day, COUNT(DISTINCT user_id) AS DAU FROM events GROUP BY event_date::DATE |
| Клиентский анализ | MAU (Monthly Active Users) | SELECT TO_CHAR(event_date, 'YYYY-MM') AS month, COUNT(DISTINCT user_id) AS MAU FROM events GROUP BY TO_CHAR(event_date, 'YYYY-MM') |
| Клиентский анализ | CLV (Customer Lifetime Value) | SELECT client_id, SUM(amount) AS total_spent, COUNT(*) AS order_count, AVG(amount) AS avg_order, (CURRENT_DATE - MIN(order_date))::INT AS days_since_first FROM orders GROUP BY client_id |
| Клиентский анализ | Спящие пользователи | SELECT client_id, MAX(order_date) AS last_order, (CURRENT_DATE - MAX(order_date))::INT AS inactive_days FROM orders GROUP BY client_id HAVING (CURRENT_DATE - MAX(order_date))::INT BETWEEN 30 AND 90 |
| Статистика | Расчет медианы | WITH median AS (SELECT amount, ROW_NUMBER() OVER(ORDER BY amount) AS row_num, COUNT(*) OVER() AS total_count FROM orders) SELECT AVG(amount) AS median FROM median WHERE row_num IN (FLOOR((total_count + 1) / 2.0), CEIL((total_count + 1) / 2.0)) |
| Статистика | Перцентиль (например, 90-й) | WITH ranked AS (SELECT amount, NTILE(100) OVER(ORDER BY amount) AS percentile FROM orders) SELECT AVG(amount) AS p90 FROM ranked WHERE percentile = 90 |
| Статистика | Среднее без выбросов (trimmed mean) | SELECT AVG(amount) FROM (SELECT amount, NTILE(10) OVER(ORDER BY amount) AS decile FROM orders) t WHERE decile BETWEEN 2 AND 9 |
| Статистика | Поиск аномалий (Z-оценка) | WITH stats AS (SELECT AVG(amount) AS mean, STDDEV(amount) AS stddev FROM orders) SELECT order_id, amount, (amount - mean) / stddev AS z_score FROM orders CROSS JOIN stats HAVING z_score > 3 OR z_score < -3 |
| Продвинутые | ABC-анализ (накопительная доля) | SELECT product, revenue, SUM(revenue) OVER(ORDER BY revenue DESC) / SUM(revenue) OVER() AS cumulative_pct FROM (SELECT product, SUM(amount) AS revenue FROM orders GROUP BY product) AS t |
| Продвинутые | Воронка продаж | WITH steps AS (SELECT 'Просмотр' AS step, COUNT(DISTINCT user_id) AS users FROM views UNION ALL SELECT 'Корзина', COUNT(DISTINCT user_id) FROM carts UNION ALL SELECT 'Покупка', COUNT(DISTINCT user_id) FROM purchases) SELECT step, users, users * 100.0 / FIRST_VALUE(users) OVER (ORDER BY CASE step WHEN 'Просмотр' THEN 1 WHEN 'Корзина' THEN 2 WHEN 'Покупка' THEN 3 END) AS conversion_rate FROM steps ORDER BY CASE step WHEN 'Просмотр' THEN 1 WHEN 'Корзина' THEN 2 WHEN 'Покупка' THEN 3 END |
| Продвинутые | Простая конверсия (%) | SELECT (SELECT COUNT(DISTINCT user_id) FROM purchases) * 100.0 / (SELECT COUNT(DISTINCT user_id) FROM visits) AS conversion_rate |
| Продвинутые | Сравнение план/факт | SELECT p.month, p.plan_amount, f.fact_amount, (f.fact_amount - p.plan_amount) * 100.0 / p.plan_amount AS variance_pct FROM plan p JOIN fact f ON p.month = f.month |
| Продвинутые | Self JOIN — пары в одном отделе | SELECT e1.name AS emp1, e2.name AS emp2, e1.department FROM employees e1 JOIN employees e2 ON e1.department = e2.department AND e1.id < e2.id |
| Продвинутые | Найти ""дыры"" в последовательности | SELECT id+1 AS missing_id FROM orders WHERE id+1 NOT IN (SELECT id FROM orders) ORDER BY missing_id |
| Продвинутые | Пропущенные даты в ряду | WITH RECURSIVE dates AS (SELECT MIN(date) AS dt FROM orders UNION ALL SELECT dt + INTERVAL '1 DAY' FROM dates WHERE dt < (SELECT MAX(date) FROM orders)) SELECT dates.dt FROM dates LEFT JOIN orders ON dates.dt = orders.date WHERE orders.id IS NULL |

## 4. Типы данных PostgreSQL

| Категория | Тип данных | Что хранит | Пример | Зачем аналитику |
|---|---|---|---|---|
| Числа | INT | Целые числа (без дробей) | 42, -100, 0 | ID клиентов, количество товаров, возраст |
| Числа | DECIMAL(M,N) | Дробные числа с фиксированной точностью | 999.99 (M=5, N=2) | Цены, суммы, налоги (точнее чем REAL и DOUBLE PRECISION) |
| Числа | REAL или DOUBLE PRECISION | Дробные числа (приблизительно) | 3.14159 | Научные расчёты, где не критична точность |
| Текст | VARCHAR(N) | Текст до N символов | 'Иван', 'Москва' | Имена, названия, адреса (экономит место) |
| Текст | TEXT | Длинный текст (практически неограниченный) | 'Описание товара...' | Комментарии, статьи, отзывы |
| Даты | DATE | Только дата (без времени) | '2026-08-02' | Даты рождения, праздники |
| Даты | TIMESTAMP WITHOUT TIME ZONE | Дата + время (без часового пояса) | '2026-08-02 14:30:00' | Время заказа, создания записи |
| Даты | TIMESTAMPTZ | Дата + время с часовым поясом | '2026-08-02 14:30:00+03' | Время последнего обновления (авто) |
| Логика | BOOLEAN | True/False | TRUE, FALSE | Статусы: активен/неактивен, оплачено/нет |
| Спец. | NULL | Отсутствие значения | NULL | Важно: NULL ≠ 0 и NULL ≠ '' (пустая строка) |

## 5. Пайплайн проекта аналитика

| № | Этап | Главный вопрос | Ожидаемый результат | Junior → Middle |
|---|---|---|---|---|
| 0 | Погружение в домен | Как работает продукт, откуда приходят деньги, кто стейкхолдеры? | Понимание бизнес-модели и карта стейкхолдеров; цель — «бизнесовая», а не «техническая» | Прочитал документацию и спросил → сам составил карту денег и стейкхолдеров |
| 1 | Постановка задачи | Какую бизнес-проблему решаем и на какую метрику хотим повлиять? | SMART-цель, North Star Metric, guardrail-метрики | SMART-цель → цель, переведённая в деньги / ROI |
| 2 | Сбор и качество данных | Можем ли мы доверять данным (NULL, дубли, выбросы, сломанное логирование)? | SQL-выгрузка + чистый датасет (обработка NULL/дублей, фильтрация тестов) | Базовый запрос → полноценный отчёт по качеству данных |
| 3 | Lineage и автоматизация | Откуда берутся данные (API, CSV) и как обновлять? Если в прод, как часто перезапускать? | DAG-схема зависимостей или скрипт по расписанию (cron/Airflow) | Описание схемы → работающий шедулер в README |
| 4 | Feature Engineering | Какие новые признаки (Age, Avg Check, LTV, RFM) нужно вычислить для проверки гипотез? | Датасет с новыми вычисляемыми колонками (Feature Store) | Базовый набор метрик → формальный словарь признаков |
| 5 | EDA (Разведочный анализ) | Что происходит в данных (распределения, среднее vs медиана, сезонность, сегменты)? | Графики (гистограммы/боксплоты), первые инсайты, гипотезы | Базовые графики → глубокое сегментирование и поиск аномалий |
| 6 | Глубокий анализ | Почему это произошло (где отвал в воронке, какие когорты лучше, A/B-тест, p-value)? | Подтверждённые гипотезы, когортный анализ, RFM-сегментация | Поиск корреляций → полноценные статтесты (p-value, ДИ) |
| 7 | Валидация результата | Можно ли доверять результату: A/B сошёлся, модель прошла кросс-валидацию, цифры бьются с источником? | Сверка цифр с источником и другими витринами, заполненный чек-лист валидации | Разовая сверка цифр → системный чек-лист валидации результата |
| 8 | Bias и этика | Не вводят ли нас данные в заблуждение (дисбаланс, Look-ahead bias)? | Чек-лист смещений в данных, предупреждение «Ограничения» в выводах | Список смещений → проверка на Time-shift и тест на переобучение |
| 9 | Storytelling (BI) | Как донести до бизнеса, чтобы они приняли решение (какой график, эквивалент в деньгах)? | Дашборд (Tableau/PBI) + презентация на 3-5 слайдов с рекомендациями | Красивый дашборд → выстроенная нарративная структура в слайдах |
| 10 | Перевод в деньги | Сколько это стоит внедрить и какую выгоду (ROI) это принесёт? | Конкретная сумма сэкономленных/заработанных денег в выводах | Абстрактные рекомендации → точный ROI и срок окупаемости |
| 11 | Документация | Как другие воспроизведут проект (README, requirements.txt, комментарии)? | Готовый к публикации GitHub-репозиторий | README → requirements.txt + готовый запуск в 1 команду |
| 12 | Архитектура | Как выглядит система проекта с высоты птичьего полета (Слой данных → Слой визуализации)? | Блок-схема (диаграмма) в README, показывающая путь данных | Простая схема → схема с обоснованием выбора инструментов |
| 13 | Мониторинг после внедрения (опционально) | Что происходит с результатом после внедрения: устойчив ли эффект, нет ли дрейфа и аномалий? | Настроенный мониторинг: data drift (ML), устойчивость эффекта через 2-4 недели (A/B), алерты на аномалии (дашборды) | Проект закончился презентацией → живой продукт с мониторингом и алертами |

## 6. Вопросы на собеседовании (Data Analyst)

Ниже — банк вопросов с ответами, сгруппированный по темам. Дополняет
[Тему 15](<knowledge/Тема 15. Вопросы на собеседовании системного аналитика.md>):
здесь сильнее аналитический уклон (SQL, Python, статистика, A/B, метрики).


### Основы SQL

**Что такое SQL и для чего он используется?** _(Лёгкий)_

SQL (Structured Query Language) — стандартный язык для работы с реляционными базами данных. Используется для создания БД (CREATE), вставки данных (INSERT), чтения (SELECT), обновления (UPDATE), удаления (DELETE) и управления доступом (GRANT, REVOKE). Для аналитика SQL — главный инструмент получения данных.

**Что такое база данных и чем она отличается от СУБД?** _(Лёгкий)_

База данных — организованная структура для хранения данных (таблицы, индексы). СУБД (Система Управления Базами Данных) — ПО для работы с БД (PostgreSQL, MySQL, Oracle). База — это данные, СУБД — это инструмент управления.

**Что такое PostgreSQL?** _(Лёгкий)_

Объектно-реляционная СУБД с открытым исходным кодом. Поддерживает ACID-транзакции, сложные индексы, представления, расширяемость, JSONB, массивы, PostGIS. Одна из самых продвинутых СУБД для аналитики и продакшена.

**Какие основные типы данных в PostgreSQL?** _(Лёгкий)_

Числовые (INT, DECIMAL, REAL, DOUBLE PRECISION), строковые (VARCHAR, CHAR, TEXT), даты (DATE, TIMESTAMP, TIMESTAMPTZ), логические (BOOLEAN), а также массивы, JSONB, геоданные (PostGIS), UUID.

**Что такое SERIAL или BIGSERIAL в PostgreSQL?** _(Лёгкий)_

Это специальные псевдотипы для создания автоинкрементируемых столбцов. В современных версиях PostgreSQL (10+) рекомендуется использовать стандартный синтаксис GENERATED ALWAYS AS IDENTITY, так как он лучше соответствует стандарту SQL и безопаснее при восстановлении БД.

**В чём разница между CHAR и VARCHAR?** _(Лёгкий)_

CHAR(n) — фиксированная длина, дополняется пробелами. VARCHAR(n) — переменная длина, хранит только фактическую длину плюс 1-2 байта служебной информации. CHAR быстрее для коротких фиксированных значений, VARCHAR экономит место.

**В чём разница между VARCHAR и TEXT в PostgreSQL?** _(Лёгкий)_

VARCHAR(n) хранит до n символов и ограничен по длине. TEXT хранит неограниченную длину (до 1 ГБ). Внутренне в PostgreSQL TEXT и VARCHAR без ограничения — одно и то же, но VARCHAR(n) добавляет проверку длины на уровне БД.

**Что такое NULL в SQL?** _(Лёгкий)_

NULL означает отсутствие значения, «неизвестно». Это не ноль (0) и не пустая строка (''). Любое арифметическое действие или сравнение с NULL возвращает NULL. Для проверки используется конструкция IS NULL или IS NOT NULL.

**Что такое первичный ключ (PRIMARY KEY)?** _(Лёгкий)_

Уникальный идентификатор записи в таблице. Не допускает дубликатов и NULL, может состоять из одного или нескольких столбцов. Обеспечивает уникальность каждой строки.

**Что такое внешний ключ (FOREIGN KEY)?** _(Лёгкий)_

Столбец, ссылающийся на первичный ключ другой таблицы. Обеспечивает ссылочную целостность — связывает записи из разных таблиц и предотвращает нарушение связей (например, не даст удалить клиента, у которого есть заказы).

**Что такое схема (schema) в PostgreSQL?** _(Лёгкий)_

Логическое пространство имён внутри одной базы данных, содержащее таблицы, функции, представления. Позволяет группировать объекты и управлять правами доступа. По умолчанию в PostgreSQL используется схема public.


### SELECT

**Для чего нужен оператор SELECT?** _(Лёгкий)_

Выборка данных из таблиц. Определяет, какие столбцы или вычисляемые выражения будут выведены. Может использоваться без FROM для возврата констант. Это основной оператор чтения данных.

**Для чего используется DISTINCT?** _(Лёгкий)_

Убирает дубликаты из результирующего набора. SELECT DISTINCT city вернёт только уникальные названия городов.

**Для чего используется AS (псевдоним)?** _(Лёгкий)_

Даёт столбцу или временной таблице временное имя. Пример: SELECT price * amount AS total_cost. Упрощает чтение запроса и обязательно используется при сортировке по вычисляемым полям.

**В чём разница между SELECT * и перечислением столбцов?** _(Лёгкий)_

SELECT * возвращает все столбцы — удобно для разведки данных, но плохо для продакшена: это медленнее, ломает логику при изменении схемы и тянет лишние данные. Лучше явно перечислять нужные столбцы.


### WHERE

**Для чего нужен оператор WHERE?** _(Лёгкий)_

Фильтрует строки по заданному условию. Выполняется до группировки.

**Какие операторы сравнения есть в SQL?** _(Лёгкий)_

= (равно), != или <> (не равно), >, <, >=, <=.

**Для чего используется BETWEEN?** _(Лёгкий)_

Проверяет вхождение в диапазон, включая границы. Эквивалентно >= AND <=. Пример: WHERE price BETWEEN 100 AND 200.

**Для чего используется IN?** _(Лёгкий)_

Проверяет, находится ли значение в перечисленном списке. Пример: WHERE city IN ('Moscow', 'Paris').

**Для чего используется LIKE и ILIKE?** _(Лёгкий)_

LIKE ищет по шаблону с учётом регистра (% — любое количество символов, _ — ровно один). ILIKE (специфично для PostgreSQL) делает то же самое, но без учёта регистра.

**Для чего используется IS NULL?** _(Лёгкий)_

Проверяет, является ли значение NULL. Важно: NULL нельзя сравнивать через = (результат будет NULL, а не TRUE).

**Какие логические операторы есть в SQL?** _(Лёгкий)_

AND (оба условия истинны), OR (хотя бы одно истинно), NOT (инвертирует условие).

**В чём разница между WHERE и HAVING?** _(Средний)_

WHERE фильтрует строки до группировки (над сырыми данными), HAVING — после группировки (над агрегированными значениями). WHERE нельзя использовать с агрегатными функциями (AVG, SUM), а HAVING — можно.


### ORDER BY и LIMIT

**Как работает ORDER BY в PostgreSQL?** _(Лёгкий)_

Сортирует результат по одному или нескольким столбцам. По умолчанию сортирует по возрастанию (ASC), можно указать по убыванию (DESC). В PostgreSQL NULL-значения по умолчанию считаются больше любых значений (попадают в конец при ASC).

**Как работает LIMIT и OFFSET?** _(Лёгкий)_

LIMIT n ограничивает количество возвращаемых строк. OFFSET m пропускает первые m строк перед выводом результата. Используются для пагинации: LIMIT 10 OFFSET 20 — пропустить 20, показать следующие 10.


### GROUP BY

**Для чего используется GROUP BY?** _(Лёгкий)_

Группирует строки с одинаковыми значениями и позволяет применять агрегатные функции к каждой группе. Жесткое правило: все неагрегированные столбцы, перечисленные в SELECT, должны быть указаны в GROUP BY.

**Какие агрегатные функции вы знаете в PostgreSQL?** _(Лёгкий)_

COUNT, SUM, AVG, MAX, MIN. Также часто используются STDDEV (стандартное отклонение), VARIANCE (дисперсия) и STRING_AGG (объединение строк). Все агрегаты, кроме COUNT(*), игнорируют значения NULL.

**В чём разница между COUNT(*), COUNT(column) и COUNT(DISTINCT column)?** _(Лёгкий)_

COUNT(*) — считает все строки в группе, включая NULL. COUNT(column) — считает только те строки, где column не NULL. COUNT(DISTINCT column) — считает количество уникальных не-NULL значений.

**Что такое ROLLUP и CUBE в PostgreSQL?** _(Лёгкий)_

Это расширения GROUP BY. ROLLUP создаёт подытоги по иерархии группировки (например, год -> месяц -> день). CUBE создаёт подытоги по всем возможным комбинациям столбцов. Удобны для построения сводных отчётов.


### JOIN

**Какие типы JOIN вы знаете?** _(Лёгкий)_

INNER JOIN (только совпадения), LEFT JOIN (всё слева плюс совпадения), RIGHT JOIN (всё справа плюс совпадения), FULL OUTER JOIN (всё из обеих таблиц), CROSS JOIN (декартово произведение). Также есть SELF JOIN (присоединение таблицы к самой себе).

**В чём разница между INNER JOIN и LEFT JOIN?** _(Лёгкий)_

INNER JOIN — возвращает только те строки, которые есть в обеих таблицах по условию связи. LEFT JOIN — возвращает все строки из левой таблицы, даже если в правой нет совпадений (поля правой таблицы тогда заполняются NULL).

**Чем LEFT JOIN отличается от RIGHT JOIN?** _(Лёгкий)_

Они зеркальны. Можно всегда заменить RIGHT JOIN на LEFT JOIN, просто поменяв таблицы местами. На практике аналитики почти всегда используют LEFT JOIN для удобства чтения.

**Что такое CROSS JOIN?** _(Лёгкий)_

Возвращает декартово произведение — каждую строку первой таблицы соединяет с каждой строкой второй. Если в таблицах m и n строк, результат будет m умножить на n строк. Часто является случайной ошибкой.

**Что такое SELF JOIN и когда он применяется?** _(Лёгкий)_

Это соединение таблицы с самой собой с использованием разных псевдонимов (алиасов). Применяется для сравнения строк внутри одной таблицы (например, чтобы найти сотрудников и их руководителей в одной таблице employees).

**Что произойдёт, если в JOIN не указать условие ON?** _(Лёгкий)_

PostgreSQL воспримет это как CROSS JOIN (декартово произведение), что приведёт к колоссальному количеству строк и подвисанию базы. Это распространенная ошибка новичков.

**Что такое LATERAL JOIN в PostgreSQL? Приведите пример.** _(Средний)_

LATERAL позволяет подзапросу справа ссылаться на столбцы таблицы слева, выполняясь для каждой её строки (как «for each» в цикле). Классический кейс — топ-N записей по каждой группе без оконных функций. Пример: SELECT c.name, t.amount FROM clients c CROSS JOIN LATERAL (SELECT amount FROM orders o WHERE o.client_id = c.id ORDER BY amount DESC LIMIT 3) t.


### Подзапросы

**Чем отличается подзапрос от JOIN в PostgreSQL?** _(Средний)_

JOIN объединяет таблицы горизонтально и часто быстрее на больших объёмах данных. Подзапрос может возвращать одно значение (скаляр) или список для фильтрации, но иногда выполняется для каждой строки (коррелированный подзапрос), что может быть медленнее.

**Что такое коррелированный подзапрос (Correlated Subquery)?** _(Средний)_

Это подзапрос, который ссылается на столбцы внешнего запроса. Он выполняется для каждой строки внешнего запроса. Пример: SELECT * FROM employees e WHERE salary > (SELECT AVG(salary) FROM employees WHERE dept_id = e.dept_id).

**В чём разница между IN и EXISTS в PostgreSQL?** _(Средний)_

IN проверяет, входит ли значение в результирующий набор (возвращает TRUE/FALSE). EXISTS проверяет, возвращает ли подзапрос хотя бы одну строку. EXISTS часто работает быстрее, так как останавливается при первом же совпадении и не дублирует строки, как IN.


### CTE и VIEW

**Как работает рекурсивный CTE (WITH RECURSIVE)? Когда вы его применяли?** _(Средний)_

Состоит из базового запроса (anchor) и рекурсивной части, соединённых через UNION ALL

**Для чего нужен оператор WITH (CTE) в PostgreSQL?** _(Средний)_

Common Table Expression (CTE) создаёт временный именованный результирующий набор, который существует только в рамках одного запроса. Его можно использовать несколько раз в основном запросе. Главное преимущество — читаемость сложных запросов и возможность рекурсии.

**Что такое VIEW (Представление) и чем отличается от таблицы?** _(Средний)_

VIEW — это сохранённый SQL-запрос, который ведёт себя как виртуальная таблица. Данные физически не хранятся. При каждом обращении к VIEW запрос пересчитывается заново. Используется для упрощения сложных запросов и безопасности.

**Что такое материализованное представление (Materialized View)?** _(Средний)_

Это VIEW, который физически хранит результат запроса на диске. Он не пересчитывается при каждом обращении, а обновляется вручную по команде REFRESH MATERIALIZED VIEW. Это значительно быстрее для чтения, но данные могут устаревать.


### Объединения

**В чём разница между UNION, INTERSECT и EXCEPT в PostgreSQL?** _(Средний)_

Это операции над множествами, которые комбинируют результаты двух запросов «по вертикали» (число и типы столбцов должны совпадать). UNION объединяет результаты и удаляет дубли (UNION ALL — оставляет дубли и работает быстрее). INTERSECT возвращает только строки, которые есть в обоих запросах. EXCEPT возвращает строки из первого запроса, которых нет во втором.

**Разница между UNION и UNION ALL в PostgreSQL?** _(Средний)_

UNION объединяет результаты двух запросов и удаляет дублирующиеся строки. UNION ALL просто склеивает результаты, не проверяя дубликаты. UNION ALL работает значительно быстрее и используется, когда дубликаты допустимы.


### Условия

**Что такое CASE WHEN в PostgreSQL?** _(Средний)_

Условное выражение, аналог if/else в языках программирования. Пример: CASE WHEN age < 18 THEN 'minor' ELSE 'adult' END.


### Оконные функции

**Чем оконные функции (OVER) отличаются от GROUP BY?** _(Средний)_

GROUP BY схлопывает (агрегирует) строки, превращая несколько записей в одну. Оконные функции сохраняют все строки и просто добавляют к ним вычисленное значение (сумму, среднее, ранг) на основе соседних строк.

**В чём разница между ROW_NUMBER(), RANK() и DENSE_RANK()?** _(Средний)_

ROW_NUMBER() — всегда уникальный номер (1, 2, 3, 4). RANK() — даёт одинаковые номера при равенстве, но пропускает следующий номер (1, 1, 3, 4). DENSE_RANK() — даёт одинаковые номера при равенстве, но не пропускает (1, 1, 2, 3).

**Зачем нужны LAG() и LEAD()? Приведите пример.** _(Средний)_

LAG(поле, N) берёт значение из строки на N строк назад. LEAD(поле, N) — на N строк вперёд. Используются для сравнения показателей с прошлым периодом. Пример: SELECT month, sales - LAG(sales, 1) OVER(ORDER BY month) AS difference.

**Что такое PARTITION BY в оконных функциях?** _(Средний)_

Разбивает данные на логические группы (партиции), внутри которых применяется оконная функция. Аналог GROUP BY для оконных функций, но без схлопывания строк.

**Как посчитать нарастающий итог через оконную функцию?** _(Средний)_

Используется SUM(поле) OVER (ORDER BY date ROWS UNBOUNDED PRECEDING). Это суммирует все строки от начала окна (партиции) до текущей строки.

**Как посчитать процент от общей суммы?** _(Средний)_

поле * 100.0 / SUM(поле) OVER (). Например: amount * 100.0 / SUM(amount) OVER () AS pct_of_total.

**Что такое NTILE и как используется?** _(Средний)_

NTILE(N) разбивает данные на N равных групп. Пример: NTILE(4) OVER (ORDER BY revenue DESC) — разбивает на квартили.


### Работа с NULL

**Как работает функция COALESCE() в PostgreSQL?** _(Средний)_

Принимает список аргументов и возвращает первое значение, которое не является NULL. Пример: COALESCE(phone, 'Нет телефона'). Очень полезно для подмены NULL в отчётах.

**Как защититься от деления на ноль в PostgreSQL?** _(Средний)_

С помощью функции NULLIF(делитель, 0). Если делитель равен 0, она возвращает NULL, и выражение число / NULL не падает с ошибкой, а возвращает NULL.

**Как агрегации в PostgreSQL работают с NULL?** _(Средний)_

COUNT(*) — считает все строки, включая NULL. Все остальные агрегации (SUM, AVG, COUNT(колонка), MAX, MIN) игнорируют строки с NULL в указанной колонке (то есть не участвуют в числителе при вычислении среднего).


### Строки

**Как в PostgreSQL разбить строку на части по разделителю без регулярных выражений?** _(Лёгкий)_

Используется функция SPLIT_PART(строка, разделитель, номер_части). Например, SPLIT_PART('user@mail.ru', '@', 1) вернёт user, а SPLIT_PART('user@mail.ru', '@', 2) вернёт mail.ru. Очень удобно для парсинга логов и составных полей.

**Что делает функция STRING_AGG в PostgreSQL?** _(Средний)_

Объединяет значения столбца из нескольких строк группы в одну строку с указанным разделителем. Аналог GROUP_CONCAT в MySQL. Пример: SELECT category, STRING_AGG(product_name, ', ') FROM products GROUP BY category.


### Математика и преобразования

**Как привести строку к числу или наоборот в PostgreSQL?** _(Лёгкий)_

Используется оператор приведения типов CAST(поле AS тип) или сокращённая запись через двойное двоеточие: поле::тип. Пример: '123'::INT или price::VARCHAR.


### Регулярные выражения

**Как в PostgreSQL искать по регулярному выражению?** _(Средний)_

Используется оператор ~ (регистрозависимый) и ~* (регистронезависимый). Пример: WHERE email ~* '^[a-z]+@outlook.com$'. Для замены используется REGEXP_REPLACE(text, pattern, replacement, 'g').


### Даты и время

**Какие функции для работы с датами в PostgreSQL вы знаете?** _(Лёгкий)_

CURRENT_DATE, CURRENT_TIMESTAMP, EXTRACT, AGE, TO_CHAR, TO_DATE, date_trunc, интервалы (INTERVAL). Например: EXTRACT(YEAR FROM date), date + INTERVAL '1 day', AGE(date1, date2).

**Как в PostgreSQL получить текущую дату и время?** _(Лёгкий)_

CURRENT_DATE — возвращает только дату. CURRENT_TIMESTAMP или NOW() — возвращает текущую дату и время с часовым поясом.

**Как извлечь год или месяц из даты в PostgreSQL?** _(Лёгкий)_

Используется функция EXTRACT: EXTRACT(YEAR FROM date) и EXTRACT(MONTH FROM date). Также можно использовать DATE_PART('year', date).

**Как посчитать разницу между двумя датами в днях?** _(Лёгкий)_

(date1 - date2) в PostgreSQL автоматически даёт разницу в днях как целое число. Можно также использовать EXTRACT(DAY FROM date1 - date2).

**Что делает функция date_trunc в PostgreSQL?** _(Средний)_

Обрезает временную метку до указанной точности. Например, DATE_TRUNC('month', '2026-08-15') вернёт 2026-08-01 00:00:00. Очень удобно для группировки данных по неделям или месяцам.


### Типы JSON

**В чём разница между JSON и JSONB в PostgreSQL?** _(Средний)_

JSON хранит данные как текстовую строку и парсит их при каждом обращении. JSONB хранит данные в бинарном формате (поддерживает индексацию через GIN), работает значительно быстрее при запросах к вложенным полям, но медленнее на вставку. В аналитике всегда предпочитают JSONB.


### Команды

**Что делает команда COPY в PostgreSQL?** _(Средний)_

Используется для массового импорта и экспорта данных в и из таблицы из текстового файла или стандартного ввода и вывода. Очень быстрый и эффективный способ загрузки больших объёмов данных (CSV).


### Обновления

**Что такое UPSERT (или ON CONFLICT) в PostgreSQL?** _(Средний)_

Это возможность вставить запись, а в случае конфликта (например, дубликата по UNIQUE ключу) — обновить существующую. Синтаксис: INSERT ... ON CONFLICT (id) DO UPDATE SET .... В PostgreSQL 15+ также доступна стандартная команда MERGE.


### Оптимизация

**Что такое индексы и какие они бывают в PostgreSQL?** _(Средний)_

Вспомогательные структуры для ускорения поиска. Основные типы: B-tree (по умолчанию, для большинства случаев), Hash (для точных равенств), GIN (для полнотекстового поиска и JSONB), GiST (для геоданных и диапазонов).

**Что делает команда EXPLAIN в PostgreSQL?** _(Средний)_

Показывает план выполнения запроса, выбранный оптимизатором: какие индексы используются, как соединяются таблицы, какое количество строк ожидает получить СУБД. Ключевой инструмент для поиска узких мест в производительности.

**Что такое полное сканирование таблицы (Seq Scan)?** _(Средний)_

Seq Scan — это последовательное чтение всех строк таблицы. Происходит, когда таблица маленькая или когда для запроса нет подходящего индекса. Для больших таблиц без индекса это очень медленно.

**В чём минусы индексов?** _(Средний)_

Индексы замедляют операции вставки (INSERT), обновления (UPDATE) и удаления (DELETE), так как база должна обновлять и сами индексы одновременно. Кроме того, они занимают дополнительное место на диске.

**Что такое VACUUM и AUTOVACUUM в PostgreSQL?** _(Средний)_

Команда VACUUM очищает «мертвые» кортежи (строки, помеченные для удаления) и освобождает место для повторного использования. AUTOVACUUM — автоматический фоновый процесс, который делает это без участия администратора.

**Что такое партиционирование (Partitioning) таблиц?** _(Средний)_

Физическое разделение большой таблицы на более мелкие части (партиции) по ключу (например, по диапазонам дат). Это значительно улучшает производительность запросов, так как СУБД может сканировать только нужную партицию, а не всю таблицу.

**В чём разница между EXPLAIN и EXPLAIN ANALYZE в PostgreSQL?** _(Средний)_

EXPLAIN — оценочный план без выполнения. EXPLAIN ANALYZE выполняет запрос и показывает реальные времена, чтобы выявить расхождения с оценкой оптимизатора.


### Архитектура

**Что такое нормализация базы данных?** _(Средний)_

Процесс организации данных для устранения избыточности и дублирования. Основные формы: 1НФ (атомарность значений), 2НФ (убираем частичные зависимости от составного ключа), 3НФ (убираем транзитивные зависимости).

**Что такое денормализация и зачем она нужна аналитику?** _(Средний)_

Намеренное добавление избыточности в таблицы (хранение вычисляемых значений) для ускорения чтения и выполнения аналитических запросов. Уменьшает количество JOIN-ов, работает быстро, но занимает больше места и усложняет обновление данных.

**Разница между DELETE, TRUNCATE и DROP?** _(Средний)_

DELETE — удаляет строки по условию (можно откатить, если транзакция не завершена). TRUNCATE — быстро удаляет все строки в таблице (нельзя откатить в большинстве СУБД). DROP — удаляет саму таблицу (и структуру) целиком.

**Что такое транзакции и принципы ACID?** _(Средний)_

Транзакция — последовательность операций, которая выполняется как единое целое. ACID: Атомарность (всё или ничего), Согласованность (целостность данных), Изоляция (параллельные транзакции не мешают друг другу), Долговечность (сохранность данных при сбоях).

**Какие уровни изоляции транзакций вы знаете?** _(Средний)_

Read Uncommitted, Read Committed, Repeatable Read, Serializable. В PostgreSQL по умолчанию используется уровень Read Committed.


### Основы Python

**Что делают zip(), enumerate(), *args и **kwargs в Python?** _(Лёгкий)_

zip() попарно объединяет элементы нескольких итерируемых объектов (например, двух списков). enumerate() добавляет счётчик к итерируемому объекту (удобно для циклов с индексом). *args собирает позиционные аргументы в кортеж, **kwargs — именованные аргументы в словарь. Это база для написания гибких функций и аккуратных циклов.

**Зачем в Python используется конструкция with и как вы храните учётные данные к БД в скриптах?** _(Лёгкий)_

Конструкция with создаёт контекстный менеджер (например, with open(...) as f:). Она гарантирует, что ресурсы (файлы, соединения с БД) будут автоматически закрыты после выполнения блока, даже если возникнет ошибка. Учётные данные (пароли) никогда не храню в коде — использую переменные окружения (.env файлы) и библиотеку python-dotenv, либо секреты в CI/CD (GitHub Secrets, GitLab CI/CD variables) для продакшена.

**Какие основные структуры данных в Python?** _(Лёгкий)_

list (список, изменяемый), tuple (кортеж, неизменяемый), dict (словарь, пары ключ-значение), set (множество, уникальные неупорядоченные значения).

**В чём разница между list и tuple?** _(Лёгкий)_

list изменяемый (можно добавлять и удалять элементы), tuple неизменяемый. Кортежи (tuple) занимают меньше памяти и могут быть использованы в качестве ключей словаря.

**Что такое словарь (dict)?** _(Лёгкий)_

Коллекция пар ключ-значение. В Python 3.7+ упорядочен по порядку вставки. Обеспечивает быстрый доступ к значению по ключу (в среднем O(1)).

**Что такое list comprehension?** _(Лёгкий)_

Синтаксический сахар для создания нового списка в одну строку. Пример: [x**2 for x in range(10)]. Работает быстрее и читается лучше, чем обычный цикл for.

**Что такое lambda-функция?** _(Лёгкий)_

Анонимная функция, определяемая в одну строку: lambda x: x*2. Часто используется с функциями высшего порядка, такими как map, filter, или в качестве ключа для сортировки sorted().

**В чём разница между присваиванием =, методом copy() и deepcopy()?** _(Лёгкий)_

= создаёт новую ссылку на тот же объект. copy() — поверхностная копия (вложенные объекты остаются общими). deepcopy() — полная рекурсивная копия всех вложенных объектов.

**Что такое итератор и генератор в Python?** _(Лёгкий)_

Итератор — объект, который поддерживает протокол итерации (методы iter() и next()). Генератор — функция, которая использует yield для возврата значений по одному, не храня всю последовательность в памяти.

**Что такое PEP 8?** _(Лёгкий)_

Стандарт (руководство) по оформлению кода Python. Включает правила: отступы 4 пробела, snake_case для переменных и функций, CamelCase для классов, ограничение длины строки 79 символами (современные стили разрешают 88-100).

**Что такое виртуальное окружение (venv, conda)?** _(Лёгкий)_

Изолированное пространство для зависимостей конкретного проекта. Позволяет иметь разные версии одних и тех же библиотек для разных проектов и избегать конфликтов.

**Как вы обрабатываете ошибки в Python (try/except)? Зачем это в скриптах аналитика?** _(Лёгкий)_

Конструкция try-except ловит исключения без остановки программы: в try — «опасный» код (запрос к БД, чтение файла, парсинг), в except — ловлю конкретные исключения (KeyError, ValueError, ConnectionError), в finally — освобождаю ресурсы (закрытие соединений и файлов), в else — код, который выполняется только при успехе. Дополнительно использую logging вместо print, чтобы ошибки не терялись. Критично для ETL-скриптов и задач по расписанию: одна «битая» запись не должна валить весь пайплайн.

**Что такое pip и conda?** _(Лёгкий)_

pip — менеджер пакетов для Python, работающий с PyPI. conda — менеджер пакетов и окружений из дистрибутива Anaconda, который работает не только с Python, но и с бинарными зависимостями (C, C++).


### Pandas

**Что такое pandas и зачем он нужен аналитику?** _(Средний)_

Библиотека для работы с табличными данными (аналог Excel и SQL в Python). Основные структуры: Series (одномерный массив) и DataFrame (двумерная таблица). Используется для очистки, трансформации и анализа данных.

**В чём разница между .loc и .iloc в pandas?** _(Средний)_

.loc — доступ к данным по меткам (названиям строк и столбцов). .iloc — доступ по целочисленным индексам (физическим позициям).

**Как обработать пропуски (NaN) в pandas?** _(Средний)_

dropna() — удалить строки и столбцы с пропусками. fillna() — заполнить пропуски конкретным значением (например, средним, медианой или константой). isna() — возвращает маску True и False для проверки наличия NaN.

**Что такое groupby в pandas?** _(Средний)_

Группирует данные по указанному столбцу или столбцам и позволяет применять агрегатные функции. Пример: df.groupby('city')['sales'].sum(). Полный аналог SQL GROUP BY.

**Как объединить два DataFrame в pandas?** _(Средний)_

pd.concat() — вертикальное или горизонтальное склеивание без связей по ключу. merge() — аналог SQL JOIN (соединение по столбцам). join() — соединение по индексам.

**Что такое apply в pandas?** _(Средний)_

Метод, который применяет переданную функцию к каждому элементу, строке или столбцу DataFrame. Очень гибкий, но работает медленнее векторизованных операций (например, df['col'] * 2).

**Как работать с датами в pandas?** _(Средний)_

pd.to_datetime() — приведение строк к типу datetime. Специальный .dt-аксессор позволяет обращаться к компонентам даты: df['date'].dt.year, df['date'].dt.month. resample() — агрегация по временным периодам.

**Что такое pivot_table в pandas?** _(Средний)_

Создаёт сводную таблицу, аналогичную Excel. Принимает аргументы: index (строки), columns (столбцы), values (данные), aggfunc (функция агрегации).

**Как удалить дубликаты в pandas?** _(Средний)_

Используется метод df.drop_duplicates(). Можно указать subset (конкретные колонки, по которым проверять дубли) и keep='first' или 'last', чтобы оставить первую или последнюю запись.


### NumPy

**Что такое NumPy?** _(Средний)_

Библиотека для численных вычислений. Основа — ndarray (n-мерный массив). Работает значительно быстрее списков Python за счёт непрерывного хранения данных в памяти и векторизации операций на C-уровне.

**В чём разница между списком Python и массивом NumPy?** _(Средний)_

NumPy-массив однороден (все элементы одного типа), хранится в непрерывной памяти и поддерживает векторизованные операции. Это делает его намного быстрее и экономичнее по памяти, чем списки Python.


### Моделирование данных

**В чём разница между схемами «Звезда» (Star) и «Снежинка» (Snowflake)?** _(Средний)_

Обе — измерения для DWH (OLAP). В «Звезде» таблица фактов окружена денормализованными таблицами измерений напрямую: меньше JOIN-ов, быстрее запросы, проще для BI, но есть избыточность. В «Снежинке» измерения нормализованы (разбиты на подтаблицы): экономит место и убирает дублирование, но требует больше JOIN-ов. На практике чаще выбирают «Звезду» за производительность и простоту.


### Визуализация

**Какие библиотеки визуализации вы используете?** _(Средний)_

matplotlib (базовый уровень, полный контроль), seaborn (надстройка над matplotlib для статистической визуализации с красивым стилем по умолчанию), plotly (интерактивная визуализация), altair, bokeh.

**Когда использовать seaborn, а когда matplotlib?** _(Средний)_

matplotlib — используется, когда нужна тонкая кастомизация (подписи, фигуры). seaborn — используется для быстрого построения статистических графиков (heatmap, pairplot, distplot, scatterplot) с красивым оформлением из коробки.


### Описательная статистика

**Что такое среднее, медиана и мода?** _(Лёгкий)_

Среднее (mean) — сумма всех значений, делённая на их количество. Медиана — значение, стоящее ровно в середине упорядоченного числового ряда. Мода — наиболее часто встречающееся значение в выборке.

**Когда медиана лучше среднего?** _(Лёгкий)_

Когда в данных есть выбросы (аномальные значения) или распределение сильно скошено. Медиана устойчива к выбросам, а среднее сильно от них зависит (пример: медианная зарплата лучше средней в стране с супер-богатыми людьми).

**Что такое дисперсия и стандартное отклонение?** _(Лёгкий)_

Дисперсия — средний квадрат отклонений значений от среднего арифметического. Стандартное отклонение — это корень квадратный из дисперсии, оно измеряется в тех же единицах, что и исходные данные (показывает средний разброс).

**Что такое квартили и IQR (межквартильный размах)?** _(Лёгкий)_

Квартили делят упорядоченную выборку на 4 равные части: Q1 (25%), Q2 (медиана, 50%), Q3 (75%). IQR (Interquartile Range) = Q3 − Q1. IQR — стандартный способ определения выбросов.

**Что такое выброс (outlier) и как его найти?** _(Лёгкий)_

Значение, которое резко выделяется из общего ряда. Часто определяется с помощью правила 1.5 × IQR: значения за пределами [Q1 - 1.5IQR, Q3 + 1.5IQR] считаются выбросами.

**Что такое коэффициент вариации?** _(Лёгкий)_

CV = Стандартное отклонение / Среднее. Позволяет сравнивать степень изменчивости (вариативность) величин, измеренных в разных единицах.


### Распределения

**Что такое нормальное распределение?** _(Средний)_

Колоколообразное симметричное распределение, полностью задаётся двумя параметрами: средним (μ) и стандартным отклонением (σ). Правило трёх сигм: около 68% данных в диапазоне ±1σ, около 95% в ±2σ, около 99.7% в ±3σ.

**Что такое центральная предельная теорема (ЦПТ)?** _(Средний)_

При достаточно большом размере выборки (обычно n > 30) распределение выборочных средних стремится к нормальному распределению, независимо от того, как распределена исходная генеральная совокупность. Это основа для многих статистических тестов.

**Какие ещё распределения вы знаете?** _(Средний)_

Равномерное, биномиальное, Пуассона (для редких событий), экспоненциальное, хи-квадрат, Стьюдента (t-распределение), F-распределение.

**Что такое skewness (асимметрия) и kurtosis (эксцесс)?** _(Средний)_

Skewness — мера скошенности распределения (нормальное = 0). Kurtosis — мера «тяжести хвостов» (нормальное = 3, или 0 в стандартизированной excess-форме).


### Корреляция

**Что такое корреляция?** _(Средний)_

Мера силы и направления линейной связи между двумя переменными. Коэффициент корреляции Пирсона варьируется от −1 (полная обратная связь) до 1 (полная прямая). 0 означает отсутствие линейной связи.

**В чём разница между корреляцией Пирсона и Спирмена?** _(Средний)_

Пирсон — измеряет линейную связь, требует нормальности данных, чувствителен к выбросам. Спирмен — ранговая корреляция, измеряет монотонную связь (не обязательно линейную), устойчив к выбросам и не требует нормальности.

**Означает ли корреляция причинно-следственную связь?** _(Средний)_

Нет. «Correlation does not imply causation». Связь может быть случайной или вызвана скрытой третьей переменной (confounder).


### Регрессия

**Что такое линейная регрессия?** _(Средний)_

Статистическая модель, которая предсказывает целевую переменную (y) как линейную комбинацию признаков (x): y = β₀ + β₁x₁ + ... + ε. Коэффициенты обычно оцениваются методом наименьших квадратов (МНК).

**Что такое коэффициент детерминации (R²)?** _(Средний)_

Показывает долю дисперсии зависимой переменной, которую объясняет модель. Принимает значения от 0 до 1. Чем ближе к 1, тем лучше модель подходит данным.

**Что такое p-value коэффициента регрессии?** _(Средний)_

Вероятность получить такое (или более экстремальное) значение коэффициента при условии, что на самом деле он равен нулю (нулевая гипотеза). Малый p-value (обычно < 0.05) свидетельствует о статистической значимости коэффициента.


### Проверка гипотез

**Что такое статистическая гипотеза?** _(Средний)_

Предположение о параметрах или распределении генеральной совокупности. Нулевая гипотеза (H₀) — «эффекта нет» (например, разница равна нулю). Альтернативная (H₁) — «эффект есть».

**Что такое p-value?** _(Средний)_

Вероятность (при условии, что H₀ верна) получить результаты, которые как минимум так же сильно противоречат H₀, как и наблюдаемые. Малый p-value дает основания отвергнуть H₀. Это не вероятность того, что H₀ верна.

**Что такое уровень значимости (α)?** _(Средний)_

Заранее задаваемый порог (обычно 0.05 или 5%). Если p-value < α, мы отвергаем H₀. Это вероятность совершить ошибку I рода (ложноположительный результат).

**Что такое ошибка I и II рода?** _(Средний)_

Ошибка I рода (α) — отвергли верную H₀ (false positive). Ошибка II рода (β) — не отвергли ложную H₀ (false negative). Мощность статистического теста равна 1 − β.

**Что такое мощность теста (Power)?** _(Средний)_

Вероятность правильно отвергнуть ложную нулевую гипотезу (то есть обнаружить эффект, когда он действительно есть). Мощность зависит от размера эффекта, размера выборки и уровня значимости. Обычно стремятся к 80%.

**Что такое доверительный интервал?** _(Средний)_

Диапазон значений, который с заданной вероятностью (чаще 95%) содержит истинное значение параметра популяции. Важно: доверительный интервал относится к процедуре оценивания, а не к самому параметру.


### Статистические тесты

**Когда использовать t-тест, а когда z-тест?** _(Средний)_

z-тест используется, когда дисперсия генеральной совокупности известна или выборка большая. t-тест используется, когда дисперсия неизвестна (используется выборочная оценка). При больших выборках t-распределение стремится к нормальному (z).

**Что такое тест Манна-Уитни (Mann-Whitney U)?** _(Средний)_

Непараметрический аналог t-теста для двух независимых выборок. Не требует нормальности распределения, работает с рангами значений, а не с самими значениями.

**Что такое тест хи-квадрат (Chi-square)?** _(Средний)_

Используется для проверки связи между двумя категориальными (номинальными) переменными. Сравнивает наблюдаемые частоты в таблицах сопряжённости с ожидаемыми.


### Байесовский подход

**Что такое теорема Байеса?** _(Средний)_

Формула: P(A|B) = P(B|A)·P(A) / P(B). Теорема Байеса позволяет обновлять вероятность гипотезы при получении новых данных, где P(A) — априорная вероятность (наше начальное убеждение), P(B|A) — правдоподобие (насколько данные согласуются с гипотезой), P(B) — нормализующая константа, а P(A|B) — апостериорная вероятность (обновлённое убеждение). В аналитике это используется в Bayesian A/B тестах, Naive Bayes классификаторах, рекомендательных системах и при обновлении прогнозов на основе новых данных.

**В чём разница между частотным и байесовским подходами в статистике?** _(Средний)_

Частотный: вероятность — это предел относительной частоты при бесконечном числе испытаний


### Основы A/B

**Что такое A/B-тест?** _(Средний)_

Метод сравнения двух версий продукта (контрольная группа A и тестовая группа B) для определения, какая из них лучше влияет на целевую метрику. Пользователи распределяются по группам случайным образом (рандомизация).

**Какие этапы проведения A/B-теста?** _(Средний)_

1) Формулировка гипотезы. 2) Выбор первичной и вторичных метрик. 3) Расчёт необходимого размера выборки. 4) Рандомизация и запуск теста. 5) Сбор данных. 6) Статистический анализ результатов. 7) Принятие бизнес-решения.

**Что такое минимально детектируемый эффект (MDE)?** _(Средний)_

Минимальное изменение метрики, которое тест способен статистически значимо обнаружить с заданной мощностью. Чем меньше MDE, тем больше размер выборки требуется для теста.

**Как рассчитать необходимый размер выборки для A/B-теста?** _(Средний)_

Он зависит от уровня значимости (α), мощности (1−β), дисперсии метрики и MDE. Для бинарных метрик (конверсия) и непрерывных (средний чек) используются разные формулы. Практически аналитики используют онлайн-калькуляторы (например, Evan Miller или Statsig).

**Что такое рандомизация и зачем она нужна?** _(Средний)_

Случайное распределение пользователей по группам теста. Это необходимо для того, чтобы группы были сопоставимы по всем характеристикам (пол, возраст, история покупок) и единственным различием было тестируемое изменение.

**Что такое AA-тест?** _(Средний)_

Тест, в котором обе группы получают контрольный вариант продукта. Используется для проверки корректности механизма сплитования и отсутствия систематических различий между группами (проверка на ложноположительные срабатывания).


### Метрики A/B

**Что такое guardrail (ограничивающие) метрики?** _(Средний)_

Критически важные метрики, которые не должны ухудшаться в результате эксперимента. Например, время загрузки страницы, показатель оттока (churn), количество жалоб в поддержку. Если guardrail упал, тест останавливается.

**Что такое первичные (primary) и вторичные (secondary) метрики?** _(Средний)_

Primary — главная метрика, на которую направлена гипотеза (например, CR - конверсия в покупку). Secondary — дополнительные метрики, которые помогают понять эффект глубже (например, время на сайте, количество просмотренных товаров).


### Проблемы A/B

**Что такое SRM (Sample Ratio Mismatch)?** _(Средний)_

Несоответствие между фактическим и ожидаемым распределением трафика по группам (например, должно быть 50/50, а стало 48/52). Является серьезным признаком некорректной работы рандомизации или ошибок в логировании событий.

**Что такое проблема «подглядывания» (peeking problem)?** _(Средний)_

Проблема многократной проверки статистической значимости в процессе сбора данных (ранняя остановка). Это искусственно завышает вероятность ошибки I рода. Решение: фиксировать размер выборки заранее или использовать методы последовательного анализа (Sequential Testing).

**Что такое сетевой эффект (network effect) в A/B-тестах?** _(Средний)_

Ситуация, когда поведение пользователя в одной группе влияет на пользователей в другой группе (характерно для соцсетей, маркетплейсов, платформ). Это нарушает условие SUTVA (Stable Unit Treatment Value Assumption). В таких случаях применяют switchback-тесты.

**Что такое эффект новизны (novelty effect)?** _(Средний)_

Краткосрочный всплеск активности или метрики из-за того, что пользователям просто интересно попробовать новую функцию. Со временем этот эффект обычно исчезает. Чтобы избежать ложных выводов, A/B тест должен идти достаточно долго.


### Продвинутое A/B

**Что такое многовариантный тест (A/B/n)?** _(Средний)_

Эксперимент, в котором одновременно тестируется более двух вариантов (например, A, B, C, D). В таком случае требуется статистическая поправка на множественные сравнения (например, поправка Бонферрони) или использование дисперсионного анализа (ANOVA).

**Что такое CUPED (Controlled-experiment Using Pre-Experiment Data)?** _(Средний)_

Метод снижения дисперсии метрики с помощью ковариации (использования предтестовых данных). Позволяет значительно уменьшить необходимый размер выборки и ускорить получение результатов, убирая шум из данных.

**Что такое switchback-тест?** _(Средний)_

Эксперимент, где условие (контроль или тест) переключается случайным образом во времени, а не распределяется между разными группами пользователей. Используется для платформ, где сильны сетевые эффекты (например, результаты поиска на маркетплейсе).


### Метрики

**Что такое метрика?** _(Лёгкий)_

Измеримый числовой показатель, который отражает состояние продукта или бизнеса в определенный момент времени. Примеры: DAU (активные пользователи), конверсия, удержание (retention), средний чек, LTV.

**Что такое DAU, WAU, MAU?** _(Лёгкий)_

DAU (Daily Active Users), WAU (Weekly), MAU (Monthly) — количество уникальных пользователей, совершивших хотя бы одно активное действие за день, неделю или месяц соответственно.

**Что такое Retention (Удержание)?** _(Лёгкий)_

Доля пользователей, которые вернулись в продукт через определённый промежуток времени после своей первой активности (Day-1 retention, Day-7, Day-30). Ключевая метрика качества продукта.

**Что такое Churn Rate (Отток)?** _(Лёгкий)_

Доля пользователей, которые перестали пользоваться продуктом за определённый период. За один и тот же период: Churn rate + Retention rate = 100% (с учётом новых и активных).

**Что такое конверсия?** _(Лёгкий)_

Доля пользователей, совершивших целевое действие, от общего числа посетителей. Например: Конверсия в покупку = Количество покупок / Количество визитов.

**Что такое ARPU и ARPPU?** _(Лёгкий)_

ARPU (Average Revenue Per User) = доход / все пользователи. ARPPU (Average Revenue Per Paying User) = доход / платящие пользователи. ARPPU всегда ≥ ARPU.

**Что такое LTV (Lifetime Value)?** _(Лёгкий)_

Пожизненная ценность клиента — суммарный чистый доход, который приносит один пользователь за всё время взаимодействия с продуктом. Простая формула: LTV = ARPU × средняя продолжительность жизни клиента.

**Что такое CAC (Customer Acquisition Cost)?** _(Лёгкий)_

Стоимость привлечения одного платящего клиента. CAC = расходы на маркетинг и продажи / количество новых платящих пользователей за период.

**Как связаны LTV и CAC?** _(Лёгкий)_

Здоровая юнит-экономика подразумевает, что LTV > CAC. Обычно компаниям нужно, чтобы LTV / CAC ≥ 3. Если LTV < CAC, бизнес тратит больше на привлечение, чем зарабатывает на клиенте.

**Что такое NPS (Net Promoter Score)?** _(Лёгкий)_

Метрика лояльности клиентов. Задается вопрос: «Насколько вероятно, что вы порекомендуете нас друзьям?» от 0 до 10. Рассчитывается как % промоутеров (9-10) − % критиков (0-6).

**Что такое GMV (Gross Merchandise Value)?** _(Лёгкий)_

Общий объём всех проданных товаров или услуг через платформу за определённый период. Это не выручка, выручка — это комиссия, которую платформа берёт от GMV.

**Что такое Take Rate?** _(Лёгкий)_

Доля платформы от GMV, которую она оставляет себе в виде комиссии. Take rate = Выручка / GMV.


### Когорты

**Что такое когортный анализ?** _(Средний)_

Метод анализа, при котором пользователи группируются по общему признаку (например, по дате первой регистрации или первой покупки) и за ними наблюдают в динамике. Это позволяет отслеживать Retention и LTV по новым когортам и оценивать качество продукта.

**Как построить когортную таблицу?** _(Средний)_

Строки — это когорты (например, неделя регистрации пользователя), столбцы — последовательные периоды после регистрации (неделя 0, неделя 1, неделя 2), ячейки содержат целевую метрику (например, процент удержания или средний доход).


### Воронки

**Что такое воронка конверсии (Funnel)?** _(Средний)_

Последовательность шагов, которые пользователь проходит на пути к целевому действию. На каждом этапе часть пользователей отваливается (drop-off). Пример: Главная → Карточка товара → Корзина → Оплата.

**Как найти проблемное место (узкое место) в воронке?** _(Средний)_

Необходимо рассчитать конверсию на каждом шаге. Тот шаг, где процент отвала (drop-off rate) максимальный, и является самым проблемным (узким местом), которое требует оптимизации.


### Сегментация

**Что такое сегментация пользователей?** _(Средний)_

Деление всей аудитории на группы по определённым признакам: география, поведение, демография, частота покупок. Позволяет выявлять инсайты и настраивать персонализированные коммуникации.

**Что такое RFM-анализ?** _(Средний)_

Метод сегментации клиентской базы по трём параметрам: Recency (давность последней покупки), Frequency (частота покупок), Monetary (сумма затрат). Помогает выделять ценных и спящих клиентов для маркетинговых кампаний.

**Что такое ABC-анализ?** _(Средний)_

Метод классификации ассортимента и клиентов по степени важности, основанный на правиле Парето (80/20). A — топ-20% товаров дают 80% дохода, B — следующие 30% дают 15%, C — остальные 50% дают 5%.


### Продуктовые

**Что такое North Star Metric (NSM)?** _(Средний)_

Главная ключевая метрика продукта, которая наилучшим образом отражает ценность, которую продукт приносит пользователям. Примеры: для Spotify — общее время прослушивания, для Airbnb — количество забронированных ночей.

**Что такое Activation (Активация)?** _(Средний)_

Момент, когда пользователь впервые достигает ключевой ценности продукта (Aha-момент). Например, для соцсетей — добавить первых 10 друзей, для интернет-магазина — совершить первую покупку.

**Что такое Time-to-Value (TTV)?** _(Средний)_

Время от первого касания пользователя с продуктом до момента получения им первой ценности (Activation). Чем меньше TTV, тем лучше онбординг в продукт.

**Что такое Stickiness (Липкость)?** _(Средний)_

Метрика, показывающая, насколько часто пользователи возвращаются в продукт. Формула: DAU / MAU. Если показатель 50%, значит, пользователь в среднем активен 15 дней из 30 в месяц.


### Принципы визуализации

**Какие принципы хорошей визуализации данных?** _(Лёгкий)_

Простота, ясность (легко читается без пояснений), отсутствие визуального шума (chartjunk), правильный выбор типа графика, подписи осей и столбцов, наличие понятного заголовка.

**Когда использовать столбцовую диаграмму (bar chart), а когда линейный график (line chart)?** _(Лёгкий)_

Bar chart — для сравнения категориальных значений (например, продажи по регионам). Line chart — для отображения трендов во времени (например, продажи по месяцам).

**Почему круговые диаграммы (pie chart) часто называют плохим выбором?** _(Лёгкий)_

Человеческий глаз плохо сравнивает площади и углы сегментов. Для точного сравнения долей столбцовая диаграмма всегда лучше. Круговые диаграммы оправданы, только если сегментов не больше 3 и нужно показать доминирование одной категории.

**Что такое chartjunk?** _(Лёгкий)_

Излишние визуальные элементы на графике, которые не несут полезной информации и отвлекают внимание. К ним относятся 3D-эффекты, тени, избыточные сетки, градиенты и яркие фоновые картинки.


### BI-системы

**Tableau и Power BI — в чём их ключевое отличие для аналитика?** _(Лёгкий)_

Power BI плотно интегрирован в экосистему Microsoft и хорошо работает с Excel, T-SQL и Azure. Tableau более гибок в визуализации, поддерживает множество источников и сложные LOD-выражения. Выбор зависит от экосистемы компании, но оба инструмента покрывают 95% потребностей аналитика.

**Какие BI-инструменты вы знаете?** _(Лёгкий)_

Tableau, Power BI, Qlik, Looker (Google Cloud), Superset (Apache), Metabase, DataLens (Яндекс).

**Что такое дашборд?** _(Лёгкий)_

Интерактивная панель, на которой размещён набор визуализаций, фильтров и ключевых метрик. Предназначена для мониторинга состояния бизнеса или продукта в режиме реального времени.

**Что такое drill-down?** _(Средний)_

Возможность «проваливаться» от общих агрегированных данных к более детальным. Например, переходить от общего показателя по году к данным по кварталам, месяцам и дням, исследуя причину изменений.

**Что такое OLAP и OLTP?** _(Средний)_

OLTP (Online Transaction Processing) — транзакционные системы, заточенные на частые вставки и обновления (интернет-магазины). OLAP (Online Analytical Processing) — аналитические системы, заточенные на сложные чтения, группировки и агрегации больших объемов (хранилища данных).

**Что такое ETL и ELT, в чём разница?** _(Средний)_

ETL (Extract-Transform-Load): Сначала извлекаем данные, трансформируем (очищаем, маппим), затем загружаем в хранилище. ELT (Extract-Load-Transform): Сначала загружаем сырые данные в хранилище (например, Snowflake), затем трансформируем их прямо внутри него. ELT — современный подход для облачных DWH.

**Что такое Data Warehouse (DWH) и Data Lake?** _(Средний)_

DWH (Хранилище данных): Структурированное, очищенное и оптимизированное для отчетов место с четкой схемой. Data Lake (Озеро данных): Хранилище сырых неструктурированных данных любого формата (тексты, картинки, логи, JSON) без предварительной обработки.


### Excel

**Что такое ВПР (VLOOKUP) и как она работает?** _(Лёгкий)_

ВПР (вертикальный просмотр) ищет значение в первом столбце таблицы и возвращает значение из указанного столбца той же строки. Синтаксис: =ВПР(что_ищем

**Какие ограничения есть у ВПР (VLOOKUP)?** _(Средний)_

1) Ищет только слева направо. 2) Номер столбца зашит числом — вставка/удаление столбца ломает формулу. 3) По умолчанию приблизительный поиск. 4) Возвращает только первое найденное значение. Поэтому в современном Excel предпочитают XLOOKUP или ИНДЕКС+ПОИСКПОЗ.

**ВПР, XLOOKUP и ИНДЕКС+ПОИСКПОЗ — когда что использовать?** _(Средний)_

ВПР — простейший случай, работает во всех версиях Excel. XLOOKUP (Excel 2021/365) — ищет в любую сторону, точный поиск по умолчанию. ИНДЕКС+ПОИСКПОЗ — когда Excel старый, а искать нужно влево или по нескольким условиям.

**Какие функции Excel вы чаще всего используете в работе?** _(Лёгкий)_

SUM, AVERAGE, COUNT, COUNTIF, SUMIF, VLOOKUP, XLOOKUP, INDEX, MATCH, IF, CONCATENATE, TEXT, DATE.

**В чём разница между VLOOKUP и XLOOKUP?** _(Лёгкий)_

XLOOKUP — современная функция, ищет в любом направлении, не требует номера столбца, поддерживает поиск с конца и возвращает массив.

**Что такое сводная таблица (pivot table)?** _(Лёгкий)_

Инструмент для быстрой интерактивной агрегации данных. Аналог GROUP BY в SQL.

**Что такое условное форматирование?** _(Лёгкий)_

Автоматическое изменение внешнего вида ячейки в зависимости от её значения или условий.

**Что такое комбинация INDEX и MATCH?** _(Средний)_

Более гибкая альтернатива VLOOKUP. MATCH находит позицию, INDEX возвращает значение по позиции. Позволяет искать влево.

**Что такое динамические массивы (Array formulas) в новых версиях Excel?** _(Средний)_

Новые функции (FILTER, SORT, UNIQUE, SEQUENCE), которые работают с массивами и автоматически разливают результат в соседние ячейки.

**Что такое Power Query?** _(Средний)_

Инструмент для импорта, трансформации и очистки данных, позволяющий строить повторяемые ETL-пайплайны внутри Excel.

**Что такое макросы и VBA?** _(Средний)_

Макросы — записанные последовательности действий. VBA — язык программирования для автоматизации рутинных задач в Excel.


### Бизнес-кейсы

**Как вы проверяете, что поставленная бизнес-задача корректна и достижима?** _(Средний)_

Использую критерии SMART: Specific, Measurable, Achievable, Relevant, Time-bound.

**Как бы вы измерили успех запуска новой функции?** _(Средний)_

1) Определить бизнес-цель. 2) Выбрать первичную метрику. 3) Назначить guardrail-метрики. 4) Запустить A/B-тест. 5) Оценить статистическую и практическую значимость.

**Если ключевая метрика выросла на 10%, ваши действия?** _(Средний)_

Проверить качество данных, учесть сезонность, посмотреть сегменты, оценить устойчивость тренда.

**Метрика упала. Как вы будете искать причину?** _(Средний)_

Проверить целостность данных, определить временной срез, сделать сегментацию, проверить изменения (релизы), сформулировать гипотезы.

**Как оценить размер рынка (market sizing)?** _(Средний)_

Методом Ферми — разбить задачу на множители и оценить каждый приблизительно.

**Как приоритизировать гипотезы для запуска A/B-теста?** _(Средний)_

Использовать фреймворки ICE или RICE (Impact, Confidence, Ease / Reach).

**Пользователи массово бросают регистрацию на последнем шаге. Что будете делать?** _(Средний)_

Построить воронку, найти шаг отвала, провести UX-исследование, запустить A/B-тест на упрощение формы.


### Soft Skills

**Расскажите о своём самом интересном аналитическом проекте.** _(Лёгкий)_

Использовать методику STAR: Situation, Task, Action, Result.

**Как вы объясняете сложные статистические результаты не-техническим заказчикам?** _(Лёгкий)_

Упрощать термины, использовать визуализации и бизнес-аналогии, переводить в деньги и пользователей.

**Что вы делаете, если данных недостаточно для ответа на вопрос бизнеса?** _(Лёгкий)_

Честно называю ограничения, предлагаю прокси-метрики или сбор дополнительных данных.

**Как вы проверяете качество данных перед началом анализа?** _(Лёгкий)_

Проверка на дубликаты и NULL, логические противоречия, сверка агрегатов с источниками.

**Что вы делаете при противоречивых результатах от коллег или разных источников?** _(Лёгкий)_

Выясняю причину расхождения (разные определения, периоды, сегменты) и вырабатываю единую методологию.


### Инструменты

**Какие IDE и редакторы вы используете для работы с Python и SQL?** _(Лёгкий)_

Для SQL — DBeaver, DataGrip, pgAdmin. Для Python — VS Code или PyCharm, Jupyter Notebook для EDA.


### Общие вопросы

**Чем отличается продуктовый аналитик от дата-сайентиста (Data Scientist)?** _(Лёгкий)_

Продуктовый аналитик фокусируется на метриках, A/B-тестах и инсайтах для бизнеса. Data Scientist — на ML-моделях и прогнозах.

**Какие инструменты входят в стандартный стек современного аналитика?** _(Лёгкий)_

SQL, Python, BI-системы (Tableau, Power BI), Excel, Git, Jupyter, иногда ETL-инструменты (Airflow, dbt).

**Что такое Data-Driven подход?** _(Лёгкий)_

Принятие решений на основе объективных данных и экспериментов, а не интуиции.

**Что такое Data Quality и почему это важно?** _(Лёгкий)_

Качество данных определяется полнотой, точностью, актуальностью, непротиворечивостью. Плохие данные → плохие решения.

**Что такое Data Governance и Data Lineage?** _(Лёгкий)_

Governance — политики управления данными. Lineage — отслеживание происхождения и трансформаций данных.

**В чём разница между данными (Data) и информацией (Information)?** _(Средний)_

Данные — сырые факты. Информация — данные, обработанные и помещенные в контекст для принятия решений.


### Современный стек

**Что такое Git и как вы версионируете SQL-код?** _(Средний)_

Git — система контроля версий. SQL-код хранится в репозитории, используются ветки и коммиты.

**Что такое dbt и какие виды тестов в нём существуют?** _(Средний)_

dbt — инструмент трансформации данных. Поддерживает тесты: unique, not_null, accepted_values, relationships.

**Что такое Data Observability и как вы мониторите качество данных?** _(Средний)_

Это способность понимать состояние данных в реальном времени (freshness, объем, распределение). Алерты при аномалиях.

**Что такое Data Catalog (Словарь данных)?** _(Средний)_

Централизованный реестр метаданных с информацией о происхождении, владельцах, схеме и частоте обновления.

**Что такое Metric Layer (Слой метрик)?** _(Средний)_

Централизованное описание бизнес-метрик, обеспечивающее единые расчёты во всех BI-инструментах.

**Что такое Data Contracts (Контракты данных)?** _(Средний)_

Соглашение между производителями и потребителями данных, описывающее схему и гарантии качества.

**Что такое Polars и чем он отличается от Pandas?** _(Средний)_

Polars — библиотека на Rust, быстрее Pandas на больших данных, поддерживает ленивые вычисления и многопоточность.

**Что такое Data Mesh?** _(Средний)_

Архитектурный подход, при котором данные управляются как децентрализованные продукты в предметных доменах.


### Искусственный интеллект

**Как вы используете ИИ и LLM в повседневной работе Data Analyst?** _(Средний)_

Для генерации SQL/Python кода, регулярных выражений, документации, объяснения ошибок, создания шаблонов визуализаций.

**Что такое Text-to-SQL и какие у него ограничения?** _(Средний)_

Генерация SQL из текстового описания. Ограничения: галлюцинации, незнание схемы БД, проблемы со сложными оконными функциями.

**Как вы проверяете достоверность SQL-кода, сгенерированного нейросетью?** _(Средний)_

Проверяю логику, прогоняю на небольшом подмножестве данных (LIMIT 100) и сверяю результат.

**Как использовать ИИ для очистки данных или работы с неструктурированными текстами?** _(Средний)_

Для парсинга, классификации, извлечения тональности, подсказок правил CASE WHEN и генерации регулярных выражений.

**Какие риски конфиденциальности и безопасности нужно учитывать при использовании ChatGPT?** _(Средний)_

Не загружать чувствительные данные в публичные модели, использовать Enterprise-версии, анонимизировать PII, проверять выводы.

**Что такое RAG и как он связан с аналитикой?** _(Средний)_

RAG (Retrieval-Augmented Generation) — архитектура, где LLM ищет релевантные данные в векторной базе и использует их как контекст для ответа, снижая галлюцинации.

**Как можно использовать векторные базы данных (например, pgvector) в аналитике?** _(Средний)_

Для семантического поиска, кластеризации текстов, реализации RAG внутри PostgreSQL.

**В чём разница между RAG и тонкой настройкой (Fine-tuning) модели?** _(Средний)_

Fine-tuning изменяет веса модели (дорого, долго). RAG не трогает веса, а подгружает контекст на этапе запроса (дешевле и безопаснее).

**Как ИИ может помочь в проведении A/B-тестов?** _(Средний)_

Генерация гипотез, расчёт размера выборки, автоматический поиск аномалий, упрощение интерпретации для бизнеса.

**Может ли ИИ заменить джуниор-аналитика?** _(Средний)_

Нет, ИИ — инструмент повышения производительности, но не заменяет бизнес-контекст, ответственность и коммуникацию.

**Что такое Prompt Engineering и зачем он нужен аналитику?** _(Средний)_

Искусство составления запросов к ИИ для получения качественных ответов. Важно давать контекст, формат вывода и примеры.

**Какие ограничения вы видите в использовании ИИ в аналитике?** _(Средний)_

Галлюцинации, устаревшие знания, проблемы с безопасностью и зависимость от контекста.


### Big Data

**Что такое Big Data и в чём разница между Data Analyst и Data Engineer?** _(Средний)_

Big Data — данные, не умещающиеся в памяти одной машины (Volume, Velocity, Variety). Аналитик работает с агрегатами, инженер строит инфраструктуру.

**Что такое Apache Spark и для каких задач он используется?** _(Средний)_

Распределённый движок для обработки больших данных (ETL, ML). Аналитику полезен через PySpark.


### Облака (Cloud)

**Какие облачные платформы вы знаете и как аналитик использует облачные вычисления?** _(Средний)_

AWS, GCP, Azure. Используются для хранения данных, запуска Jupyter, управляемых БД и дашбордов без покупки железа.


### Оптимизация (Математика)

**Что такое градиентный спуск и для чего он применяется в ML?** _(Средний)_

Алгоритм поиска минимума функции ошибки путём обновления весов в направлении антиградиента. Используется в обучении моделей.


### Эволюционные алгоритмы

**Что такое генетические алгоритмы и когда они применяются?** _(Средний)_

Метод оптимизации, основанный на естественном отборе. Применяется в сложных дискретных задачах.


### ML основы

**Что такое машинное обучение и чем оно отличается от традиционного программирования?** _(Лёгкий)_

ML — обучение модели на данных, а не прописывание правил. Данные + ответы = правила.

**Какие основные типы машинного обучения вы знаете?** _(Лёгкий)_

С учителем (классификация, регрессия), без учителя (кластеризация), с подкреплением.

**В чём разница между классификацией и регрессией?** _(Лёгкий)_

Регрессия предсказывает число, классификация — класс.

**Что такое признаки и целевая переменная (X и y)?** _(Лёгкий)_

Признаки — входные переменные, целевая переменная — то, что предсказываем.

**Какие алгоритмы ML вы знаете?** _(Лёгкий)_

Линейная и логистическая регрессии, деревья, случайный лес, градиентный бустинг, kNN, k-means, нейросети.


### Обучение моделей

**Что такое train/test split?** _(Лёгкий)_

Деление данных на обучающую и тестовую выборки для оценки качества модели на новых данных.

**Что такое кросс-валидация?** _(Средний)_

Метод оценки качества путём разбиения на k фолдов и усреднения результатов.


### Качество моделей

**Что такое переобучение (overfitting) и как с ним бороться?** _(Средний)_

Модель запомнила шум на обучающих данных и плохо обобщается. Борьба: регуляризация, больше данных, проще модель.

**Что такое недообучение и компромисс bias-variance?** _(Средний)_

Недообучение — модель слишком проста. Bias-variance tradeoff — баланс смещения и дисперсии.


### Метрики классификации

**Что такое confusion matrix?** _(Средний)_

Таблица 2×2: TP, TN, FP, FN. Из неё считаются accuracy, precision, recall, F1.

**Что такое accuracy, precision, recall и F1-score?** _(Средний)_

Accuracy — доля верных. Precision — точность. Recall — полнота. F1 — гармоническое среднее.

**Когда accuracy — плохая метрика и что делать с дисбалансом классов?** _(Средний)_

При сильном дисбалансе. Использовать precision/recall/F1/ROC-AUC, веса классов, oversampling/undersampling.

**Что такое ROC-AUC?** _(Средний)_

Площадь под ROC-кривой, показывает способность модели разделять классы. 0.5 — случайно, 1 — идеально.


### Метрики регрессии

**Какие метрики используются для оценки регрессии?** _(Средний)_

MAE, MSE, RMSE, R².


### Алгоритмы и оптимизация

**Чем Random Forest отличается от градиентного бустинга?** _(Средний)_

Random forest — параллельное обучение деревьев, усреднение. Бустинг — последовательное, исправление ошибок.

**Что такое логистическая регрессия и когда её применяют?** _(Средний)_

Алгоритм классификации, предсказывает вероятность через сигмоиду. Интерпретируемый, хороший базлайн.

**Что такое k-means и для чего он используется?** _(Средний)_

Алгоритм кластеризации, делит данные на k кластеров. Используется для сегментации.

**Что такое генетические алгоритмы и когда они применяются?** _(Средний)_

Метод оптимизации, основанный на эволюции. Применяется в сложных дискретных задачах.


### Практика

**Что такое feature engineering и почему это важно?** _(Средний)_

Создание и подготовка признаков для модели. Часто влияет на качество сильнее выбора алгоритма.


### Алгоритмы и сложность

**Что такое Big O notation?** _(Лёгкий)_

Способ описания роста времени выполнения алгоритма от размера входных данных.

**Почему пузырьковая сортировка — O(n²), а бинарный поиск — O(log n)?** _(Средний)_

Пузырёк — два вложенных цикла. Бинарный поиск — деление области пополам.

**Какая сложность у базовых операций в Python?** _(Средний)_

list: индекс O(1), поиск O(n), sort O(n log n), append O(1). dict/set: поиск и вставка O(1) в среднем.


### Live-coding

**Разверни строку задом наперёд без использования [::-1].** _(Средний)_

Цикл или два указателя. Сложность O(n).

**Найди самый частый элемент в списке (без Pandas).** _(Средний)_

Использовать словарь-счётчик. O(n).

**Напиши функцию, проверяющую, является ли слово палиндромом.** _(Средний)_

Два указателя с концов. O(n), память O(1).


### Сортировки

**Реализуй bubble sort.** _(Средний)_

Вложенные циклы, сравнение и обмен. O(n²).

**Объясни на словах принцип quicksort и merge sort.** _(Средний)_

Quicksort — выбираем pivot, делим, рекурсивно сортируем. Merge sort — делим пополам, сливаем отсортированные половины.


### Схема Бернулли

**Монетка подбрасывается 10 раз. Какова вероятность, что орёл выпадет ровно 3 раза?** _(Средний)_

P = C(10,3) * 0.5^10 = 120/1024 ≈ 11.7%.


### Геометрическое распределение

**Кидаем кубик, пока не выпадет 6. Какова вероятность, что понадобится ровно 4 броска?** _(Средний)_

P = (5/6)^3 * (1/6) = 125/1296 ≈ 9.6%.


### Байес в кейсах

**Медицинский тест: у больных положительный с вероятностью 95%, у здоровых — 10% (ложная тревога). Больных в популяции 1%. Какова вероятность, что человек с положительным тестом действительно болен?** _(Средний)_

P(болен|+) = 0.95*0.01 / (0.95*0.01 + 0.10*0.99) ≈ 8.8%.

**Как ошибки I и II рода связаны с этим медицинским кейсом?** _(Средний)_

Ошибка I рода (ложноположительный) = 10%. Ошибка II рода (ложноотрицательный) = 5%. Кейс показывает влияние распространённости.


### Современный стек

**Что такое DuckDB и для каких задач он подходит аналитику?** _(Средний)_

Встраиваемая колоночная СУБД для быстрого анализа больших локальных данных, не умещающихся в память.

**В чём разница между форматами CSV, JSON и Parquet?** _(Средний)_

CSV/JSON — строчные, медленные. Parquet — колоночный, сжатый, позволяет читать только нужные столбцы, в 10–100 раз быстрее.

**Что такое Apache Iceberg и чем он отличается от обычной таблицы в PostgreSQL?** _(Средний)_

Iceberg — формат таблицы для озёр данных, поддерживает ACID и time travel.

**Какие форматы и движки вы бы выбрали для аналитического дашборда на 50 млн строк?** _(Средний)_

Parquet + DuckDB (локально) или Trino (распределённо). BI-инструменты умеют читать Parquet напрямую.


### Продвинутые A/B

**Что такое Uplift-моделирование и как оно помогает в CRM-кампаниях?** _(Сложный)_

Предсказывает прирост вероятности покупки из-за воздействия, позволяет таргетировать только чувствительных клиентов.

**Что такое Synthetic Control и когда он применяется?** _(Сложный)_

Метод построения синтетической контрольной группы из других регионов для оценки эффекта, когда нет контрольной группы.

**Как применять CUPED на практике в A/B-тестах?** _(Сложный)_

Использовать предтестовую ковариату для снижения дисперсии, подобрав исторический период, не зависящий от теста.


### Стриминг

**Что такое Apache Kafka и как её использует аналитик?** _(Средний)_

Распределённая очередь сообщений для потоков событий. Аналитик подписывается на потоки для обработки в реальном времени.

**Что такое Apache Flink и его роль в обработке реального времени?** _(Средний)_

Движок для обработки стримов, считает агрегации и оконные функции на лету.

**Чем метрики в реальном времени отличаются от обычных?** _(Средний)_

Обычные — batch (раз в сутки). Real-time — считаются по событиям за последние минуты, требуют особого хранения.


### ИИ-агенты

**Что такое AI-агенты и как аналитик взаимодействует с ними?** _(Средний)_

Автономные программы, использующие LLM для выполнения задач. Аналитик ставит задачу, проверяет результат, корректирует промпт.

**Что такое AI Governance и почему это важно для аналитика?** _(Средний)_

Система правил использования ИИ: какие данные можно подавать, как проверять ответы, кто отвечает за ошибки.


### Коммуникация

**Как рассказать бизнесу, что метрика упала, и не вызвать панику?** _(Лёгкий)_

Структура: контекст, проблема, диагноз, решение. Переводить в деньги и пользователей.

**Какие типы графиков лучше всего подходят для презентации трендов бизнес-заказчикам?** _(Средний)_

Линейные графики для трендов, столбчатые для сравнения, 100% stacked bar для долей.

**Как вы убеждаете стейкхолдера принять ваши выводы, если его мнение расходится с данными?** _(Сложный)_

Подводить к данным, показывать его сегмент и реальность, предлагать A/B-тест для проверки.


### Практические SQL-задачи

**Как вычислить медиану в PostgreSQL с использованием оконных функций?** _(Средний)_

WITH median AS (SELECT value, ROW_NUMBER() OVER (ORDER BY value) AS rn, COUNT(*) OVER () AS cnt FROM table) SELECT AVG(value) FROM median WHERE rn IN ((cnt+1)/2, (cnt+2)/2).

**Как найти дубликаты в таблице?** _(Лёгкий)_

SELECT column, COUNT(*) FROM table GROUP BY column HAVING COUNT(*) > 1

**Как удалить дубликаты, оставив только одну запись?** _(Средний)_

WITH dup AS (SELECT *, ROW_NUMBER() OVER (PARTITION BY duplicate_column ORDER BY id) AS rn FROM table) DELETE FROM table WHERE id IN (SELECT id FROM dup WHERE rn > 1)

**Как найти клиентов, у которых нет заказов?** _(Лёгкий)_

SELECT c.* FROM clients c LEFT JOIN orders o ON c.id = o.client_id WHERE o.id IS NULL

**Как рассчитать сравнение с прошлым месяцем (MoM) в SQL?** _(Средний)_

SELECT month, revenue, LAG(revenue, 1) OVER (ORDER BY month) AS prev_month, (revenue - prev_month)/prev_month * 100 AS mom_pct FROM monthly_revenue

**Как рассчитать скользящее среднее за N периодов?** _(Средний)_

SELECT date, value, AVG(value) OVER (ORDER BY date ROWS BETWEEN N-1 PRECEDING AND CURRENT ROW) AS moving_avg FROM table

**Как рассчитать накопительный итог с начала года (YTD)?** _(Средний)_

SELECT date, value, SUM(value) OVER (PARTITION BY EXTRACT(YEAR FROM date) ORDER BY date ROWS UNBOUNDED PRECEDING) AS ytd FROM table

**Как выполнить когортный анализ в SQL? (например, рассчитать retention по когортам)** _(Сложный)_

WITH first_orders AS (SELECT user_id, MIN(order_date) AS first_order FROM orders GROUP BY user_id) SELECT DATE_TRUNC('month', first_order) AS cohort, COUNT(DISTINCT u.user_id) AS users, COUNT(DISTINCT o.user_id) AS retained, COUNT(DISTINCT o.user_id)*100.0/COUNT(DISTINCT u.user_id) AS retention_rate FROM first_orders u LEFT JOIN orders o ON u.user_id = o.user_id AND o.order_date BETWEEN u.first_order AND u.first_order + INTERVAL '1 month' GROUP BY cohort

**Как извлечь значение из JSONB поля в PostgreSQL?** _(Средний)_

SELECT data->>'name' FROM table

**Как обновить конкретное поле в JSONB?** _(Средний)_

UPDATE table SET data = jsonb_set(data, '{key}', '"new_value"') WHERE ...

**Как использовать GIN индекс для ускорения поиска по JSONB?** _(Средний)_

CREATE INDEX idx_gin ON table USING GIN (data)

**Как получить случайную выборку из таблицы?** _(Лёгкий)_

SELECT * FROM table ORDER BY random() LIMIT 10

