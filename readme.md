##  Результати оптимізації та порівняння планів виконання 

EXPLAIN ANALYZE неоптимізованого запиту:

```
Result  (cost=111631.28..111631.29 rows=1 width=580) (actual time=1547.361..1557.884 rows=1 loops=1)
  InitPlan 1
    ->  Subquery Scan on t  (cost=82011.29..82011.31 rows=1 width=32) (actual time=1285.072..1285.140 rows=1 loops=1)
          ->  Limit  (cost=82011.29..82011.30 rows=1 width=70) (actual time=1285.059..1285.126 rows=1 loops=1)
                ->  Sort  (cost=82011.29..83259.79 rows=499400 width=70) (actual time=1285.055..1285.121 rows=1 loops=1)
                      Sort Key: (count(o.order_id)) DESC
                      Sort Method: top-N heapsort  Memory: 25kB
                      ->  GroupAggregate  (cost=6082.03..79514.29 rows=499400 width=70) (actual time=106.608..1274.432 rows=49743 loops=1)
"                            Group Key: o.client_id, c.name, c.surname"
                            ->  Merge Join  (cost=6082.03..68277.79 rows=499400 width=34) (actual time=105.174..1153.008 rows=496729 loops=1)
                                  Merge Cond: (c.id = o.client_id)
                                  ->  Gather Merge  (cost=5822.35..11514.04 rows=49940 width=30) (actual time=103.246..121.531 rows=49746 loops=1)
                                        Workers Planned: 1
                                        Workers Launched: 1
                                        ->  Sort  (cost=4822.34..4895.78 rows=29376 width=30) (actual time=65.871..71.036 rows=24873 loops=2)
"                                              Sort Key: c.id, c.name, c.surname"
                                              Sort Method: quicksort  Memory: 3219kB
                                              Worker 0:  Sort Method: quicksort  Memory: 894kB
                                              ->  Parallel Seq Scan on opt_clients c  (cost=0.00..2642.29 rows=29376 width=30) (actual time=0.062..53.598 rows=24873 loops=2)
                                                    Filter: ((status)::text = 'active'::text)
                                                    Rows Removed by Filter: 25127
                                  ->  Index Scan using idx_opt_orders_client_id on opt_orders o  (cost=0.42..49404.42 rows=1000000 width=20) (actual time=0.364..894.423 rows=1000000 loops=1)
  InitPlan 2
    ->  Aggregate  (cost=14788.83..14788.84 rows=1 width=32) (actual time=149.838..149.869 rows=1 loops=1)
          ->  Finalize GroupAggregate  (cost=14771.83..14788.76 rows=5 width=18) (actual time=142.128..148.645 rows=5 loops=1)
                Group Key: p.product_category
                ->  Gather Merge  (cost=14771.83..14788.66 rows=10 width=18) (actual time=139.212..148.628 rows=15 loops=1)
                      Workers Planned: 2
                      Workers Launched: 2
                      ->  Partial GroupAggregate  (cost=13771.81..13787.48 rows=5 width=18) (actual time=93.898..101.017 rows=5 loops=3)
                            Group Key: p.product_category
                            ->  Sort  (cost=13771.81..13777.02 rows=2083 width=10) (actual time=91.817..94.378 rows=66784 loops=3)
                                  Sort Key: p.product_category
                                  Sort Method: quicksort  Memory: 3073kB
                                  Worker 0:  Sort Method: quicksort  Memory: 1537kB
                                  Worker 1:  Sort Method: quicksort  Memory: 1537kB
                                  ->  Hash Join  (cost=48.50..13656.99 rows=2083 width=10) (actual time=0.955..70.201 rows=66784 loops=3)
                                        Hash Cond: (o_1.product_id = p.product_id)
                                        ->  Parallel Seq Scan on opt_orders o_1  (cost=0.00..13603.00 rows=2083 width=4) (actual time=0.159..58.650 rows=66784 loops=3)
                                              Filter: (EXTRACT(year FROM order_date) = '2025'::numeric)
                                              Rows Removed by Filter: 266549
                                        ->  Hash  (cost=36.00..36.00 rows=1000 width=14) (actual time=0.757..0.758 rows=1000 loops=3)
                                              Buckets: 1024  Batches: 1  Memory Usage: 55kB
                                              ->  Seq Scan on opt_products p  (cost=0.00..36.00 rows=1000 width=14) (actual time=0.345..0.638 rows=1000 loops=3)
  InitPlan 3
    ->  Subquery Scan on m  (cost=14831.11..14831.14 rows=1 width=6) (actual time=112.437..122.862 rows=1 loops=1)
          ->  Limit  (cost=14831.11..14831.13 rows=1 width=22) (actual time=112.436..122.859 rows=1 loops=1)
                ->  GroupAggregate  (cost=14831.11..14832.86 rows=100 width=22) (actual time=112.434..122.857 rows=1 loops=1)
"                      Group Key: (count(*)), p_1.product_name"
                      ->  Sort  (cost=14831.11..14831.36 rows=100 width=14) (actual time=112.429..122.852 rows=2 loops=1)
"                            Sort Key: (count(*)) DESC, p_1.product_name"
                            Sort Method: quicksort  Memory: 28kB
                            ->  Merge Join  (cost=14718.12..14827.79 rows=100 width=14) (actual time=102.890..122.788 rows=100 loops=1)
                                  Merge Cond: (o_2.product_id = p_1.product_id)
                                  ->  Finalize GroupAggregate  (cost=14717.84..14759.55 rows=100 width=12) (actual time=102.702..122.553 rows=100 loops=1)
                                        Group Key: o_2.product_id
                                        ->  Gather Merge  (cost=14717.84..14757.55 rows=200 width=12) (actual time=102.592..122.499 rows=300 loops=1)
                                              Workers Planned: 2
                                              Workers Launched: 2
                                              ->  Partial GroupAggregate  (cost=13717.82..13734.44 rows=100 width=12) (actual time=63.532..69.888 rows=100 loops=3)
                                                    Group Key: o_2.product_id
                                                    ->  Sort  (cost=13717.82..13723.03 rows=2083 width=4) (actual time=63.462..65.746 rows=66784 loops=3)
                                                          Sort Key: o_2.product_id
                                                          Sort Method: quicksort  Memory: 3073kB
                                                          Worker 0:  Sort Method: quicksort  Memory: 1537kB
                                                          Worker 1:  Sort Method: quicksort  Memory: 1537kB
                                                          ->  Parallel Seq Scan on opt_orders o_2  (cost=0.00..13603.00 rows=2083 width=4) (actual time=0.018..56.282 rows=66784 loops=3)
                                                                Filter: (EXTRACT(year FROM order_date) = '2025'::numeric)
                                                                Rows Removed by Filter: 266549
                                  ->  Index Scan using opt_products_pkey on opt_products p_1  (cost=0.28..64.49 rows=1000 width=10) (actual time=0.035..0.165 rows=1000 loops=1)

Planning Time: 45.582 ms
Execution Time: 1560.136 ms
```

EXPLAIN ANALYZE оптимізованого запиту:

```
Result  (cost=29320.91..29320.92 rows=1 width=580) (actual time=540.781..559.548 rows=1 loops=1)
  CTE orders_2025
    ->  Finalize GroupAggregate  (cost=4641.66..4667.00 rows=100 width=12) (actual time=68.576..87.509 rows=100 loops=1)
          Group Key: opt_orders.product_id
          ->  Gather Merge  (cost=4641.66..4665.00 rows=200 width=12) (actual time=68.564..87.429 rows=300 loops=1)
                Workers Planned: 2
                Workers Launched: 2
                ->  Sort  (cost=3641.64..3641.89 rows=100 width=12) (actual time=23.665..23.671 rows=100 loops=3)
                      Sort Key: opt_orders.product_id
                      Sort Method: quicksort  Memory: 28kB
                      Worker 0:  Sort Method: quicksort  Memory: 28kB
                      Worker 1:  Sort Method: quicksort  Memory: 28kB
                      ->  Partial HashAggregate  (cost=3637.32..3638.32 rows=100 width=12) (actual time=23.599..23.612 rows=100 loops=3)
                            Group Key: opt_orders.product_id
                            Batches: 1  Memory Usage: 24kB
                            Worker 0:  Batches: 1  Memory Usage: 24kB
                            Worker 1:  Batches: 1  Memory Usage: 24kB
                            ->  Parallel Index Only Scan using idx_opt_orders_date_product on opt_orders  (cost=0.42..3207.84 rows=85895 width=4) (actual time=0.096..9.805 rows=66784 loops=3)
                                  Index Cond: ((order_date >= '2025-01-01'::date) AND (order_date < '2026-01-01'::date))
                                  Heap Fetches: 0
  InitPlan 2
    ->  Nested Loop  (cost=24562.74..24564.76 rows=1 width=32) (actual time=470.851..470.861 rows=1 loops=1)
          ->  Limit  (cost=24562.32..24562.32 rows=1 width=24) (actual time=470.772..470.780 rows=1 loops=1)
                ->  Sort  (cost=24562.32..24798.35 rows=94411 width=24) (actual time=470.770..470.777 rows=1 loops=1)
                      Sort Key: (count(o.client_id)) DESC
                      Sort Method: top-N heapsort  Memory: 25kB
                      ->  HashAggregate  (cost=23146.15..24090.26 rows=94411 width=24) (actual time=450.590..463.529 rows=49743 loops=1)
                            Group Key: o.client_id
                            Batches: 1  Memory Usage: 7185kB
                            ->  Hash Join  (cost=1776.04..20649.15 rows=499400 width=16) (actual time=12.728..321.246 rows=496729 loops=1)
                                  Hash Cond: (o.client_id = c_1.id)
                                  ->  Index Only Scan using idx_opt_orders_client_id on opt_orders o  (cost=0.42..16248.42 rows=1000000 width=16) (actual time=0.021..117.109 rows=1000000 loops=1)
                                        Heap Fetches: 0
                                  ->  Hash  (cost=1151.37..1151.37 rows=49940 width=16) (actual time=12.545..12.548 rows=49746 loops=1)
                                        Buckets: 65536  Batches: 1  Memory Usage: 2844kB
                                        ->  Index Only Scan using idx_opt_clients_status_id on opt_clients c_1  (cost=0.42..1151.37 rows=49940 width=16) (actual time=0.036..5.780 rows=49746 loops=1)
                                              Index Cond: (status = 'active'::text)
                                              Heap Fetches: 0
          ->  Index Scan using opt_clients_pkey on opt_clients c  (cost=0.42..2.44 rows=1 width=30) (actual time=0.061..0.061 rows=1 loops=1)
                Index Cond: (id = o.client_id)
  InitPlan 3
    ->  Aggregate  (cost=44.63..44.64 rows=1 width=32) (actual time=69.370..69.373 rows=1 loops=1)
          ->  HashAggregate  (cost=44.50..44.56 rows=5 width=42) (actual time=69.355..69.360 rows=5 loops=1)
                Group Key: p.product_category
                Batches: 1  Memory Usage: 24kB
                ->  Hash Join  (cost=3.25..44.00 rows=100 width=18) (actual time=69.150..69.290 rows=100 loops=1)
                      Hash Cond: (p.product_id = o_1.product_id)
                      ->  Seq Scan on opt_products p  (cost=0.00..36.00 rows=1000 width=14) (actual time=0.048..0.227 rows=1000 loops=1)
                      ->  Hash  (cost=2.00..2.00 rows=100 width=12) (actual time=68.874..68.875 rows=100 loops=1)
                            Buckets: 1024  Batches: 1  Memory Usage: 13kB
                            ->  CTE Scan on orders_2025 o_1  (cost=0.00..2.00 rows=100 width=12) (actual time=68.584..68.810 rows=100 loops=1)
  InitPlan 4
    ->  Subquery Scan on top_product  (cost=44.50..44.51 rows=1 width=6) (actual time=0.546..0.551 rows=1 loops=1)
          ->  Limit  (cost=44.50..44.50 rows=1 width=14) (actual time=0.542..0.546 rows=1 loops=1)
                ->  Sort  (cost=44.50..44.75 rows=100 width=14) (actual time=0.539..0.542 rows=1 loops=1)
                      Sort Key: a.total DESC
                      Sort Method: top-N heapsort  Memory: 25kB
                      ->  Hash Join  (cost=3.25..44.00 rows=100 width=14) (actual time=0.318..0.480 rows=100 loops=1)
                            Hash Cond: (p_1.product_id = a.product_id)
                            ->  Seq Scan on opt_products p_1  (cost=0.00..36.00 rows=1000 width=10) (actual time=0.040..0.210 rows=1000 loops=1)
                            ->  Hash  (cost=2.00..2.00 rows=100 width=12) (actual time=0.070..0.071 rows=100 loops=1)
                                  Buckets: 1024  Batches: 1  Memory Usage: 13kB
                                  ->  CTE Scan on orders_2025 a  (cost=0.00..2.00 rows=100 width=12) (actual time=0.003..0.030 rows=100 loops=1)

Planning Time: 0.666 ms
Execution Time: 562.271 ms
```

#### 1. Зменшення Planning Time 
У неоптимізованому запиті час планування складав аж **45.5 ms**. Це відбувалося через складну вкладеність підзапитів у блоці `SELECT`, через які використовувався додатковий час для організації виконання.
В оптимізованому варіанті завдяки лінійній структурі CTE планувальник впорався за **0.6 ms**. 
#### 2. Перехід від Seq Scan до Index Only Scan 
**Неоптимізований:** В неоптимізованому запиті через використання функції `EXTRACT(year FROM order_date)` база даних була змушена робити повне сканування таблиці замовлень: `Parallel Seq Scan on opt_orders o_1 (Rows Removed by Filter: 266549)` 
**Оптимізований:** Після переходу на діапазон дат `WHERE order_date >= '2025-01-01' AND order_date < '2026-01-01'`, планувальник використав створений складений індекс: `Parallel Index Only Scan using idx_opt_orders_date_product on opt_orders` кардинально зменшивши час виконання.
#### 3. Перевикористання проміжних даних
Щоб не сканувати велику таблицю `opt_orders` для підрахунку середнього по категоріях та пошуку топ-продукту, оптимізований запит робить це один раз у CTE `orders_2025`.
#### 4. Оптимізація Planner Settings 
Налаштуванням `SET random_page_cost = 1.0;` планувальник орієнтується, що випадкове читання з індексів є дешевим, тому замість повільних `Merge Join` з попереднім сортуванням великих масивів використовується ефективні `Hash Join` в оперативній пам'яті.
