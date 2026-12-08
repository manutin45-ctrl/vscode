Проект: "Опыт применения функции timeSeriesMadToGrid для выявления аномалий в банковских транзакциях"
Цель: Построить учебную систему мониторинга выявления аномалий на основе тестового датасета в БД.
Инструменты: Система мониторинга и визуализации - Grafana. CУБД - ClickHouse

1. Из-за отсутствия реального датасета банковских транзакций, был написан Python скрипт для генерации данных (файл test_dataset.py).
Основные критерии к данным:
    1.  Количество строк в данных: 10 млн
    2.  Количество уникальных банкоматов в сети: 2500
    3.  Все банкоматы располагаются в городе Санкт-Петербург
    4.  Дата среза данных ноября 2026 года
    5.  Доступные номиналы для реалистичных сумм снятия : кратные 100 руб. 
Также учитываем что банкомат имеет уникальный ID, который принадлежит одному банку и имеет одну уникальнаю пару географических координат (latitude, longitude)

Все параметры можно изменять прям в скрипте. Генерация данных создала файл примерно ~ 1 Гб

2.  Данные были прогружены в ClickHouse в таблицу со следующим скриптом создания:
create table transactions.atm_data
(
DateTime DateTime,
Id_bankomat FixedString(9),
name_bank LowCardinality(String),
Latitude Float64,
Longitude Float64,
id_transaction FixedString(14),
amount UInt64
)
ENGINE = MergeTree()
PRIMARY KEY  (DateTime, name_bank)
ORDER BY  (DateTime, name_bank, Id_bankomat)
[create_table.png]
Примерный вид данных: 
!!!!!!!!!!!!!!!!!!!!!!Вставить png!!!!!!!!!!

PRIMARY KEY и ORDER BY выбраны с учетом предполагаемых запросов, выполняемых их Grafana в ClickHouse

3.  Построение dashboard Аномалий в Grafana 
Общий вид разработанного дащоборда представлена на рисунке [общий вид.png]

Теперь разберем каждую панель:
    1.  Панель отображения с наибольшими средними отклонениями по снятию наличных в банкомате [avg_mad.png]
    Выполняется следующий запрос к БД:
    SELECT
    concat(Id_bankomat,' ',
    name_bank),
    arrayAvg(
        x -> assumeNotNull(x),
        arrayFilter(
            x -> x IS NOT NULL,
            timeSeriesMadToGrid(
                toUnixTimestamp($__fromTime),
                toUnixTimestamp($__toTime),
                3600,
                86400
            )(DateTime, toFloat64(amount))
        )
    ) AS avg_mad
    FROM transactions.atm_data
    GROUP BY Id_bankomat, name_bank
    ORDER BY avg_mad DESC
    LIMIT 10
    SETTINGS enable_time_series_aggregate_functions = 1;

    2. Панель отображения с наибольшими максимальным отклонениями по снятию наличных в банкомате [max_mad.png]
    Выполняется следующий запрос к БД:
    SELECT
    concat(Id_bankomat,' ',
    name_bank),
    arrayMax(
        x -> assumeNotNull(x),
        arrayFilter(
            x -> x IS NOT NULL,
            timeSeriesMadToGrid(
                toUnixTimestamp($__fromTime),
                toUnixTimestamp($__toTime),
                3600,
                86400
            )(DateTime, toFloat64(amount))
        )
    ) AS avg_mad
    FROM transactions.atm_data
    GROUP BY Id_bankomat, name_bank
    ORDER BY avg_mad DESC
    LIMIT 10
    SETTINGS enable_time_series_aggregate_functions = 1;

    3. Ряд панелей, которые рассчитывают среднее отклонение в банке (Например "Сбербанк") [mad_for_bank.png]. Выполняются следующие запросы:
    SELECT
    arrayAvg(
        x -> assumeNotNull(x),
        arrayFilter(
            x -> x IS NOT NULL,
            timeSeriesMadToGrid(
                toUnixTimestamp($__fromTime),
                toUnixTimestamp($__toTime),
                3600,
                86400
            )(DateTime, toFloat64(amount))
        )
    ) AS avg_mad
    FROM transactions.atm_data
    where name_bank='Сбербанк'
    SETTINGS enable_time_series_aggregate_functions = 1;

    4. Панель с картой и нанесеенными на нее слоями:
        1. Расположение всех банкоматов в Санкт-Петербурге 
        2. Расположение банкоматов с максимальными средними аномалиями
        3. Расположение банкоматов с максимальными аномалиями по снятию наличных
    [map.png]

    Все панели перезагружаются и перерассчитываются в зависимости от выбранного периода времени пользователем прямо в Grafana

    docker-compose.yaml в репозитории
    dashboard.json - для импорта этого дашборда в графану

    Вывводы:
    1.  Новая функция timeSeriesMadToGrid работает на 10 млн записей очень быстро
    2.  Проверить  правильность расчетов этой функции довольно затруднительно на тестовых данных, как вариант вводить принудительное искажение данных, либо увеличивать волатильность снятия наличных.
    3. Предлагается использовать данную функция для поиска аномалий в режиме near real-time.

    P.S. Извините за банкоматы в море, заметил в последний момент