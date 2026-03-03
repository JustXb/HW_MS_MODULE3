# Домашнее задание Yandex Cloud

## Описание
Построение витрины топ-2 товаров по выручке в каждом городе.

## Логика
1. Добавление revenue = qty * price
2. Join orders + users + products
3. Агрегация по city, product
4. Window + row_number для выбора Top-2
5. Запись в parquet в s3

## Результат записи в s3
![alt text](result/image.png)