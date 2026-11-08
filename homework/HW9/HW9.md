Работа с join

Цель:
знать и уметь применять различные виды join'ов;
строить и анализировать план выполенения запроса;
оптимизировать запрос;
уметь собирать и анализировать статистику для таблицы;


Описание/Пошаговая инструкция выполнения домашнего задания:
Необходимо:

Реализовать прямое соединение двух или более таблиц
- выполнено
Реализовать левостороннее (или правостороннее) соединение двух или более таблиц
- выполнено
Реализовать кросс соединение двух или более таблиц
- выполнено
Реализовать полное соединение двух или более таблиц
- выполнено
Реализовать запрос, в котором будут использованы разные типы соединений
- выполнено
Сделать комментарии на каждый запрос
-выполнено
К работе приложить структуру таблиц, для которых выполнялись соединения
- вполнено в начале

Критерии оценки:
Выполнение ДЗ: 10 баллов
минус 2 балла, если недостатки указанные преподавателем не устранены


Реализовать прямое соединение двух или более таблиц
```sh
northwind=# CREATE DATABASE otus_dql;
CREATE DATABASE
    \c otus_dql
        #команда psql, которая задаёт как показывать значения NULL в выводе результатов запросов 
        # pset - «print settings» — команда psql для изменения параметров вывода
        # null - что выводить
        # [NULL] - в каком виде
        \pset null [NULL]
            Null display is "[NULL]".
            #
    CREATE TABLE buses (
    bus_id serial,
    name   varchar
);

CREATE TABLE drivers (
    driver_id   serial,
    first_name  varchar,
    second_name varchar
);

CREATE TABLE routes (
    route_id  serial,
    name      varchar,
    bus_id    int,
    driver_id int
);

INSERT INTO buses
       (bus_id, name)
VALUES (1, 'ПАЗ'),
       (2, 'ЛИАЗ'),
       (3, 'MAN'),
       (4, 'МАЗ'),
       (5, 'НЕФАЗ');    

INSERT INTO drivers
       (driver_id, first_name, second_name)
VALUES (1, 'Иван', 'Иванов'),
       (2, 'Петр', 'Петров'),
       (3, 'Савелий', 'Сидоров'),
       (4, 'Антон', 'Шторкин'),
       (5, 'Олег', 'Зажигаев'),
       (6, 'Аркадий', 'Паровозов');

INSERT INTO routes
       (route_id, name, bus_id, driver_id)
VALUES (1, 'Москва-Болшево', 1, 1),
       (2, 'Москва-Пушкино', 1, 2),
       (3, 'Москва-Ярославль', 2, 3),
       (4, 'Москва-Кострома', 2, 4),
       (5, 'Москва-Волгорад', 3, 5),
       (6, 'Москва-Иваново', null, null);    


 SELECT * FROM buses;
 bus_id | name
--------+-------
      1 | ПАЗ
      2 | ЛИАЗ
      3 | MAN
      4 | МАЗ
      5 | НЕФАЗ
(5 rows)



SELECT * FROM drivers;
 driver_id | first_name | second_name
-----------+------------+-------------
         1 | Иван       | Иванов
         2 | Петр       | Петров
         3 | Савелий    | Сидоров
         4 | Антон      | Шторкин
         5 | Олег       | Зажигаев
         6 | Аркадий    | Паровозов
(6 rows)

 SELECT * FROM routes;
 route_id |       name       | bus_id | driver_id
----------+------------------+--------+-----------
        1 | Москва-Болшево   |      1 |         1
        2 | Москва-Пушкино   |      1 |         2
        3 | Москва-Ярославль |      2 |         3
        4 | Москва-Кострома  |      2 |         4
        5 | Москва-Волгорад  |      3 |         5
        6 | Москва-Иваново   | [NULL] |    [NULL]
(6 rows)

otus_dql=# \d drivers;
                                       Table "public.drivers"
   Column    |       Type        | Collation | Nullable |                  Default
-------------+-------------------+-----------+----------+--------------------------------------------
 driver_id   | integer           |           | not null | nextval('drivers_driver_id_seq'::regclass)
 first_name  | character varying |           |          |
 second_name | character varying |           |          |

otus_dql=# \d routes
                                      Table "public.routes"
  Column   |       Type        | Collation | Nullable |                 Default
-----------+-------------------+-----------+----------+------------------------------------------
 route_id  | integer           |           | not null | nextval('routes_route_id_seq'::regclass)
 name      | character varying |           |          |
 bus_id    | integer           |           |          |
 driver_id | integer           |           |          |

otus_dql=# \d buses
                                   Table "public.buses"
 Column |       Type        | Collation | Nullable |                Default
--------+-------------------+-----------+----------+---------------------------------------
 bus_id | integer           |           | not null | nextval('buses_bus_id_seq'::regclass)
 name   | character varying |           |          |



#INNER JOIN в выводе только строки по которым есть совпадения
 select * from routes r
    INNER JOIN drivers d ON r.driver_id = d.driver_id
    INNER JOIN buses b ON  r.bus_id =  b.bus_id;
 route_id |       name       | bus_id | driver_id | driver_id | first_name | second_name | bus_id | name
----------+------------------+--------+-----------+-----------+------------+-------------+--------+------
        1 | Москва-Болшево   |      1 |         1 |         1 | Иван       | Иванов      |      1 | ПАЗ
        2 | Москва-Пушкино   |      1 |         2 |         2 | Петр       | Петров      |      1 | ПАЗ
        3 | Москва-Ярославль |      2 |         3 |         3 | Савелий    | Сидоров     |      2 | ЛИАЗ
        4 | Москва-Кострома  |      2 |         4 |         4 | Антон      | Шторкин     |      2 | ЛИАЗ
        5 | Москва-Волгорад  |      3 |         5 |         5 | Олег       | Зажигаев    |      3 | MAN
(5 rows)



```
Реализовать левостороннее (или правостороннее) соединение двух или более таблиц

```sh
# Выводим данные к левой таблице, нет водителя для route_id 6, Аркадий Паровозов не вывоится, все маршруты, у которых есть водитель
otus_dql=# select * from routes r
   LEFT JOIN drivers d ON r.driver_id = d.driver_id
otus_dql-# ;
 route_id |       name       | bus_id | driver_id | driver_id | first_name | second_name
----------+------------------+--------+-----------+-----------+------------+-------------
        1 | Москва-Болшево   |      1 |         1 |         1 | Иван       | Иванов
        2 | Москва-Пушкино   |      1 |         2 |         2 | Петр       | Петров
        3 | Москва-Ярославль |      2 |         3 |         3 | Савелий    | Сидоров
        4 | Москва-Кострома  |      2 |         4 |         4 | Антон      | Шторкин
        5 | Москва-Волгорад  |      3 |         5 |         5 | Олег       | Зажигаев
        6 | Москва-Иваново   | [NULL] |    [NULL] |    [NULL] | [NULL]     | [NULL]
(6 rows)
#или 
#Выводим данные к правой таблице, нет водителя для route_id 6
otus_dql=# select * from drivers d
   RIGHT JOIN routes r ON r.driver_id = d.driver_id;
 driver_id | first_name | second_name | route_id |       name       | bus_id | driver_id
-----------+------------+-------------+----------+------------------+--------+-----------
         1 | Иван       | Иванов      |        1 | Москва-Болшево   |      1 |         1
         2 | Петр       | Петров      |        2 | Москва-Пушкино   |      1 |         2
         3 | Савелий    | Сидоров     |        3 | Москва-Ярославль |      2 |         3
         4 | Антон      | Шторкин     |        4 | Москва-Кострома  |      2 |         4
         5 | Олег       | Зажигаев    |        5 | Москва-Волгорад  |      3 |         5
    [NULL] | [NULL]     | [NULL]      |        6 | Москва-Иваново   | [NULL] |    [NULL]
(6 rows)

# Маршрут Москва-Иваново не выводится потому что он в левой таблице и  bus_id | driver_id = NULL
otus_dql=# select * from routes r
   RIGHT JOIN drivers d ON r.driver_id = d.driver_id;
 route_id |       name       | bus_id | driver_id | driver_id | first_name | second_name
----------+------------------+--------+-----------+-----------+------------+-------------
        1 | Москва-Болшево   |      1 |         1 |         1 | Иван       | Иванов
        2 | Москва-Пушкино   |      1 |         2 |         2 | Петр       | Петров
        3 | Москва-Ярославль |      2 |         3 |         3 | Савелий    | Сидоров
        4 | Москва-Кострома  |      2 |         4 |         4 | Антон      | Шторкин
        5 | Москва-Волгорад  |      3 |         5 |         5 | Олег       | Зажигаев
   [NULL] | [NULL]           | [NULL] |    [NULL] |         6 | Аркадий    | Паровозов
(6 rows)

```
Реализовать кросс соединение двух или более таблиц
```sh
# выводим пересечение декартово произведение
otus_dql=# select * from routes
CROSS JOIN drivers;
 route_id |       name       | bus_id | driver_id | driver_id | first_name | second_name
----------+------------------+--------+-----------+-----------+------------+-------------
        1 | Москва-Болшево   |      1 |         1 |         1 | Иван       | Иванов
        1 | Москва-Болшево   |      1 |         1 |         2 | Петр       | Петров
        1 | Москва-Болшево   |      1 |         1 |         3 | Савелий    | Сидоров
        1 | Москва-Болшево   |      1 |         1 |         4 | Антон      | Шторкин
        1 | Москва-Болшево   |      1 |         1 |         5 | Олег       | Зажигаев
        1 | Москва-Болшево   |      1 |         1 |         6 | Аркадий    | Паровозов
        2 | Москва-Пушкино   |      1 |         2 |         1 | Иван       | Иванов
        2 | Москва-Пушкино   |      1 |         2 |         2 | Петр       | Петров
        2 | Москва-Пушкино   |      1 |         2 |         3 | Савелий    | Сидоров
        2 | Москва-Пушкино   |      1 |         2 |         4 | Антон      | Шторкин
        2 | Москва-Пушкино   |      1 |         2 |         5 | Олег       | Зажигаев
        2 | Москва-Пушкино   |      1 |         2 |         6 | Аркадий    | Паровозов
        3 | Москва-Ярославль |      2 |         3 |         1 | Иван       | Иванов
        3 | Москва-Ярославль |      2 |         3 |         2 | Петр       | Петров
        3 | Москва-Ярославль |      2 |         3 |         3 | Савелий    | Сидоров
        3 | Москва-Ярославль |      2 |         3 |         4 | Антон      | Шторкин
        3 | Москва-Ярославль |      2 |         3 |         5 | Олег       | Зажигаев
        3 | Москва-Ярославль |      2 |         3 |         6 | Аркадий    | Паровозов
        4 | Москва-Кострома  |      2 |         4 |         1 | Иван       | Иванов
        4 | Москва-Кострома  |      2 |         4 |         2 | Петр       | Петров
        4 | Москва-Кострома  |      2 |         4 |         3 | Савелий    | Сидоров
        4 | Москва-Кострома  |      2 |         4 |         4 | Антон      | Шторкин
        4 | Москва-Кострома  |      2 |         4 |         5 | Олег       | Зажигаев
        4 | Москва-Кострома  |      2 |         4 |         6 | Аркадий    | Паровозов
        5 | Москва-Волгорад  |      3 |         5 |         1 | Иван       | Иванов
        5 | Москва-Волгорад  |      3 |         5 |         2 | Петр       | Петров
        5 | Москва-Волгорад  |      3 |         5 |         3 | Савелий    | Сидоров
        5 | Москва-Волгорад  |      3 |         5 |         4 | Антон      | Шторкин
        5 | Москва-Волгорад  |      3 |         5 |         5 | Олег       | Зажигаев
        5 | Москва-Волгорад  |      3 |         5 |         6 | Аркадий    | Паровозов
        6 | Москва-Иваново   | [NULL] |    [NULL] |         1 | Иван       | Иванов
        6 | Москва-Иваново   | [NULL] |    [NULL] |         2 | Петр       | Петров
        6 | Москва-Иваново   | [NULL] |    [NULL] |         3 | Савелий    | Сидоров
        6 | Москва-Иваново   | [NULL] |    [NULL] |         4 | Антон      | Шторкин
        6 | Москва-Иваново   | [NULL] |    [NULL] |         5 | Олег       | Зажигаев
        6 | Москва-Иваново   | [NULL] |    [NULL] |         6 | Аркадий    | Паровозов
(36 rows)

```
Реализовать полное соединение двух или более таблиц
```sh
# В выводе 7 строк. В таблице routes нет driver_id = 6, поэтому слева NULL
# В таблице routes к route_id =6 не привязаны номер автобуса и номер водителя, поэтому получаем NULL для bus_id | driver_id | driver_id | first_name | second_name
select * from routes r
FULL JOIN drivers d ON r.driver_id = d.driver_id;
 route_id |       name       | bus_id | driver_id | driver_id | first_name | second_name
----------+------------------+--------+-----------+-----------+------------+-------------
        1 | Москва-Болшево   |      1 |         1 |         1 | Иван       | Иванов
        2 | Москва-Пушкино   |      1 |         2 |         2 | Петр       | Петров
        3 | Москва-Ярославль |      2 |         3 |         3 | Савелий    | Сидоров
        4 | Москва-Кострома  |      2 |         4 |         4 | Антон      | Шторкин
        5 | Москва-Волгорад  |      3 |         5 |         5 | Олег       | Зажигаев
        6 | Москва-Иваново   | [NULL] |    [NULL] |    [NULL] | [NULL]     | [NULL]
   [NULL] | [NULL]           | [NULL] |    [NULL] |         6 | Аркадий    | Паровозов
(7 rows)

otus_dql=# select * from drivers;
 driver_id | first_name | second_name
-----------+------------+-------------
         1 | Иван       | Иванов
         2 | Петр       | Петров
         3 | Савелий    | Сидоров
         4 | Антон      | Шторкин
         5 | Олег       | Зажигаев
         6 | Аркадий    | Паровозов
(6 rows)

otus_dql=# select * from routes;
 route_id |       name       | bus_id | driver_id
----------+------------------+--------+-----------
        1 | Москва-Болшево   |      1 |         1
        2 | Москва-Пушкино   |      1 |         2
        3 | Москва-Ярославль |      2 |         3
        4 | Москва-Кострома  |      2 |         4
        5 | Москва-Волгорад  |      3 |         5
        6 | Москва-Иваново   | [NULL] |    [NULL]
(6 rows)



```

```sh
# LEFT все маршруты, водитель если есть
# INNER только маршруты с автобусом
# CROSS все водители как кандидаты
otus_dql=# SELECT
    r.route_id,
    r.name        AS route_name,
    b.name        AS bus_name,
    d.first_name  AS assigned_driver,
    x.driver_id   AS candidate_id,
    CASE
        WHEN r.driver_id = x.driver_id THEN 'назначен'
        ELSE 'кандидат'
    END AS candidate_status
FROM routes r
LEFT  JOIN drivers d ON d.driver_id = r.driver_id   
INNER JOIN buses   b ON b.bus_id    = r.bus_id       
CROSS JOIN drivers x                                 
ORDER BY r.route_id, x.driver_id;
 route_id |    route_name    | bus_name | assigned_driver | candidate_id | candidate_status
----------+------------------+----------+-----------------+--------------+------------------
        1 | Москва-Болшево   | ПАЗ      | Иван            |            1 | назначен
        1 | Москва-Болшево   | ПАЗ      | Иван            |            2 | кандидат
        1 | Москва-Болшево   | ПАЗ      | Иван            |            3 | кандидат
        1 | Москва-Болшево   | ПАЗ      | Иван            |            4 | кандидат
        1 | Москва-Болшево   | ПАЗ      | Иван            |            5 | кандидат
        1 | Москва-Болшево   | ПАЗ      | Иван            |            6 | кандидат
        2 | Москва-Пушкино   | ПАЗ      | Петр            |            1 | кандидат
        2 | Москва-Пушкино   | ПАЗ      | Петр            |            2 | назначен
        2 | Москва-Пушкино   | ПАЗ      | Петр            |            3 | кандидат
        2 | Москва-Пушкино   | ПАЗ      | Петр            |            4 | кандидат
        2 | Москва-Пушкино   | ПАЗ      | Петр            |            5 | кандидат
        2 | Москва-Пушкино   | ПАЗ      | Петр            |            6 | кандидат
        3 | Москва-Ярославль | ЛИАЗ     | Савелий         |            1 | кандидат
        3 | Москва-Ярославль | ЛИАЗ     | Савелий         |            2 | кандидат
        3 | Москва-Ярославль | ЛИАЗ     | Савелий         |            3 | назначен
        3 | Москва-Ярославль | ЛИАЗ     | Савелий         |            4 | кандидат
        3 | Москва-Ярославль | ЛИАЗ     | Савелий         |            5 | кандидат
        3 | Москва-Ярославль | ЛИАЗ     | Савелий         |            6 | кандидат
        4 | Москва-Кострома  | ЛИАЗ     | Антон           |            1 | кандидат
        4 | Москва-Кострома  | ЛИАЗ     | Антон           |            2 | кандидат
        4 | Москва-Кострома  | ЛИАЗ     | Антон           |            3 | кандидат
        4 | Москва-Кострома  | ЛИАЗ     | Антон           |            4 | назначен
        4 | Москва-Кострома  | ЛИАЗ     | Антон           |            5 | кандидат
        4 | Москва-Кострома  | ЛИАЗ     | Антон           |            6 | кандидат
        5 | Москва-Волгорад  | MAN      | Олег            |            1 | кандидат
        5 | Москва-Волгорад  | MAN      | Олег            |            2 | кандидат
        5 | Москва-Волгорад  | MAN      | Олег            |            3 | кандидат
        5 | Москва-Волгорад  | MAN      | Олег            |            4 | кандидат
        5 | Москва-Волгорад  | MAN      | Олег            |            5 | назначен
        5 | Москва-Волгорад  | MAN      | Олег            |            6 | кандидат
(30 rows)




```
План запроса

```sh
otus_dql=# EXPLAIN ANALYZE
SELECT * FROM routes r
INNER JOIN drivers d ON r.driver_id = d.driver_id
INNER JOIN buses b ON r.bus_id = b.bus_id;
                                                            QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------
 Merge Join  (cost=596.54..1060.29 rows=30493 width=148) (actual time=0.050..0.053 rows=5.00 loops=1)
   Merge Cond: (b.bus_id = r.bus_id)
   Buffers: shared hit=3
   ->  Sort  (cost=88.17..91.35 rows=1270 width=36) (actual time=0.021..0.022 rows=4.00 loops=1)
         Sort Key: b.bus_id
         Sort Method: quicksort  Memory: 25kB
         Buffers: shared hit=1
         ->  Seq Scan on buses b  (cost=0.00..22.70 rows=1270 width=36) (actual time=0.014..0.015 rows=5.00 loops=1)
               Buffers: shared hit=1
   ->  Sort  (cost=508.37..520.37 rows=4802 width=112) (actual time=0.025..0.026 rows=5.00 loops=1)
         Sort Key: r.bus_id
         Sort Method: quicksort  Memory: 25kB
         Buffers: shared hit=2
         ->  Merge Join  (cost=138.46..214.74 rows=4802 width=112) (actual time=0.017..0.021 rows=5.00 loops=1)
               Merge Cond: (d.driver_id = r.driver_id)
               Buffers: shared hit=2
               ->  Sort  (cost=59.86..61.98 rows=850 width=68) (actual time=0.007..0.008 rows=6.00 loops=1)
                     Sort Key: d.driver_id
                     Sort Method: quicksort  Memory: 25kB
                     Buffers: shared hit=1
                     ->  Seq Scan on drivers d  (cost=0.00..18.50 rows=850 width=68) (actual time=0.003..0.004 rows=6.00 loops=1)
                           Buffers: shared hit=1
               ->  Sort  (cost=78.60..81.43 rows=1130 width=44) (actual time=0.006..0.006 rows=6.00 loops=1)
                     Sort Key: r.driver_id
                     Sort Method: quicksort  Memory: 25kB
                     Buffers: shared hit=1
                     ->  Seq Scan on routes r  (cost=0.00..21.30 rows=1130 width=44) (actual time=0.003..0.004 rows=6.00 loops=1)
                           Buffers: shared hit=1
 Planning Time: 0.342 ms
 Execution Time: 0.080 ms
(30 rows)


```

```sh
# на потом
 CREATE DATABASE northwind;
CREATE DATABASE

sudo -u postgres psql -d northwind -f northwind.sql
[sudo: authenticate] Password:
psql: error: northwind.sql: Permission denied
gorskiy-nn@gorskiy-nn-VirtualBox:~$
#У postgres нет прав на файл в каталоге пользователя
    #читаем команду из stdin
        sudo -u postgres psql -d northwind < northwind.sql
#смотрим какие таблицы в базе
\dt
    northwind=# \dt
                   List of tables
 Schema |          Name          | Type  |  Owner
--------+------------------------+-------+----------
 public | categories             | table | postgres
 public | customer_customer_demo | table | postgres
 public | customer_demographics  | table | postgres
 public | customers              | table | postgres
 public | employee_territories   | table | postgres
 public | employees              | table | postgres
 public | order_details          | table | postgres
 public | orders                 | table | postgres
 public | products               | table | postgres
 public | region                 | table | postgres
 public | shippers               | table | postgres
 public | suppliers              | table | postgres
 public | territories            | table | postgres
 public | us_states              | table | postgres
(14 rows)

#смотрим структуру таблицы
    \d orders
northwind=# \d orders
                           Table "public.orders"
      Column      |         Type          | Collation | Nullable | Default
------------------+-----------------------+-----------+----------+---------
 order_id         | smallint              |           | not null |
 customer_id      | character varying(5)  |           |          |
 employee_id      | smallint              |           |          |
 order_date       | date                  |           |          |
 required_date    | date                  |           |          |
 shipped_date     | date                  |           |          |
 ship_via         | smallint              |           |          |
 freight          | real                  |           |          |
 ship_name        | character varying(40) |           |          |
 ship_address     | character varying(60) |           |          |
 ship_city        | character varying(15) |           |          |
 ship_region      | character varying(15) |           |          |
 ship_postal_code | character varying(10) |           |          |
 ship_country     | character varying(15) |           |          |
Indexes:
    "pk_orders" PRIMARY KEY, btree (order_id)
Foreign-key constraints:
    "fk_orders_customers" FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    "fk_orders_employees" FOREIGN KEY (employee_id) REFERENCES employees(employee_id)
    "fk_orders_shippers" FOREIGN KEY (ship_via) REFERENCES shippers(shipper_id)
Referenced by:
    TABLE "order_details" CONSTRAINT "fk_order_details_orders" FOREIGN KEY (order_id) REFERENCES orders(order_id)
  
\d customers
 \d customers
                        Table "public.customers"
    Column     |         Type          | Collation | Nullable | Default
---------------+-----------------------+-----------+----------+---------
 customer_id   | character varying(5)  |           | not null |
 company_name  | character varying(40) |           | not null |
 contact_name  | character varying(30) |           |          |
 contact_title | character varying(30) |           |          |
 address       | character varying(60) |           |          |
 city          | character varying(15) |           |          |
 region        | character varying(15) |           |          |
 postal_code   | character varying(10) |           |          |
 country       | character varying(15) |           |          |
 phone         | character varying(24) |           |          |
 fax           | character varying(24) |           |          |
Indexes:
    "pk_customers" PRIMARY KEY, btree (customer_id)
Referenced by:
    TABLE "customer_customer_demo" CONSTRAINT "fk_customer_customer_demo_customers" FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    TABLE "orders" CONSTRAINT "fk_orders_customers" FOREIGN KEY (customer_id) REFERENCES customers(customer_id)



```