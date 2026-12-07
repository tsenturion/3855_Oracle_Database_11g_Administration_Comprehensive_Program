# **Практическое задание № 2. Администрирование табличных пространств и управление дисковым пространством Oracle Database**

## **1. Цель**

Получить практические навыки администрирования существующих табличных пространств Oracle Database, научиться управлять размерами физических файлов, изменять параметры автоматического расширения, контролировать пользовательские квоты, управлять доступностью табличных пространств, перемещать пользовательские объекты между табличными пространствами и анализировать последствия административных операций.

Данная практическая работа является продолжением задания № 1 «Создание и первоначальная настройка табличных пространств Oracle Database».

В результате выполнения практического задания необходимо научиться:

- Анализировать текущее состояние табличных пространств.
- Изменять размеры существующих файлов данных посредством `RESIZE`.
- Добавлять дополнительные файлы данных в существующие табличные пространства.
- Включать и отключать автоматическое расширение файлов.
- Изменять шаг автоматического расширения и максимальный размер файлов.
- Экспериментально проверять фактическое увеличение файлов посредством `AUTOEXTEND`.
- Управлять пользовательскими квотами.
- Моделировать исчерпание пользовательской квоты.
- Диагностировать ошибки выделения дополнительного пространства.
- Создавать дополнительные табличные пространства для перераспределения данных.
- Перемещать таблицы между табличными пространствами.
- Перестраивать и перемещать индексы.
- Анализировать изменение физических адресов строк после перемещения таблицы.
- Переводить табличные пространства в режимы `READ ONLY` и `READ WRITE`.
- Переводить табличные пространства в состояния `OFFLINE` и `ONLINE`.
- Управлять размерами временных файлов.
- Анализировать освобождение пространства после удаления записей.
- Исследовать различия между операциями `DELETE`, `TRUNCATE` и `SHRINK SPACE`.
- Проверять сохранность данных после выполнения административных операций.
- Фиксировать результаты изменений для последующего аудита.

## **2. Условия выполнения**

Практическое задание выполняется на доступной базе данных Oracle Database и доступном сервере, на котором установлена СУБД. Допускается использование локальной установки Oracle Database, виртуальной машины, удалённого сервера или другой доступной учебной инфраструктуры.

При отсутствии собственной базы данных или доступного сервера задание можно выполнить на предоставленном учебном стенде, на котором имеется возможность устанавливать Oracle Database, создавать собственные базы данных и выполнять операции администрирования.

В качестве основной среды выполнения рассматривается Oracle Database 11g Release 2, установленная на сервере под управлением Linux. Допускается использование более поздних версий Oracle Database и других операционных систем с соответствующей адаптацией команд.

Для выполнения задания необходимо использовать объекты, созданные в предыдущей практической работе.

### **Исходное состояние инфраструктуры**

| Объект                | Назначение                                          |
| --------------------- | --------------------------------------------------- |
| `TS_APP_DATA`         | Постоянное пространство для пользовательских таблиц |
| `TS_APP_INDEX`        | Постоянное пространство для индексов                |
| `TS_APP_TEMP`         | Временное пространство                              |
| `APP_STORAGE`         | Учебный пользователь                                |
| `CUSTOMERS`           | Таблица клиентов                                    |
| `ORDERS`              | Таблица заказов                                     |
| `PK_CUSTOMERS`        | Индекс первичного ключа клиентов                    |
| `PK_ORDERS`           | Индекс первичного ключа заказов                     |
| `IDX_ORDERS_CUSTOMER` | Индекс идентификаторов клиентов в заказах           |

Исходные параметры файлов и квот:

| Параметр                       | TS_APP_DATA | TS_APP_INDEX | TS_APP_TEMP    |
| ------------------------------ | ----------- | ------------ | -------------- |
| Первоначальный размер файла    | 32 МБ       | 16 МБ        | 16 МБ          |
| Максимальный размер файла      | 128 МБ      | 64 МБ        | 64 МБ          |
| Шаг автоматического расширения | 8 МБ        | 4 МБ         | 4 МБ           |
| AUTOEXTEND                     | ON          | ON           | ON             |
| Квота APP_STORAGE              | 100 МБ      | 48 МБ        | Не применяется |

Исходные контрольные показатели пользовательских данных:

| Показатель                           | Значение    |
| ------------------------------------ | ----------- |
| Количество клиентов                  | 1 000       |
| Количество заказов                   | 10 000      |
| Общая сумма заказов                  | 500 050 000 |
| Количество заказов на одного клиента | 10          |
| Количество пользовательских таблиц   | 2           |
| Количество пользовательских индексов | 3           |

Если предыдущая практическая работа выполнялась с другими именами объектов или параметрами хранения, необходимо использовать фактические значения и соответствующим образом адаптировать приведённые команды.

### **Требования безопасности**

При выполнении задания необходимо соблюдать следующие ограничения:

- Выполнять административные операции только с собственными учебными объектами.
- Не изменять системные пространства `SYSTEM`, `SYSAUX` и действующие UNDO-пространства.
- Не изменять файлы данных других пользователей.
- Не переводить общие табличные пространства в состояния `OFFLINE` или `READ ONLY`.
- Не удалять физические файлы средствами операционной системы.
- Не использовать `AUTOEXTEND ON MAXSIZE UNLIMITED`.
- Не создавать неконтролируемую нагрузку на дисковую подсистему сервера.
- Не удалять данные из основных таблиц `CUSTOMERS` и `ORDERS` для экспериментов с освобождением пространства.
- Не останавливать экземпляр Oracle для выполнения данного задания.
- Не удалять созданную инфраструктуру после завершения работы.

При наличии возможности перед началом административных операций рекомендуется создать резервную копию учебной базы данных средствами RMAN.

Все результаты текущей работы необходимо сохранить для выполнения задания № 3, в котором будет проводиться аудит фактического состояния объектов и подтверждение выполнения административных операций.

## **3. Задание (шаги выполнения)**

### **Шаг 1. Изучение целевой архитектуры хранения**

В рамках данной практической работы необходимо модернизировать инфраструктуру хранения, созданную в предыдущем задании.

Предполагается, что условная информационная система продолжает развиваться. Количество заказов увеличивается, возникает необходимость перераспределения объектов, изменения параметров файлов и более точного управления доступным дисковым пространством.

Необходимо выполнить следующие изменения:

| Объект                 | Планируемое изменение                                                         |
| ---------------------- | ----------------------------------------------------------------------------- |
| `TS_APP_DATA`          | Увеличение существующего файла и добавление второго файла                     |
| `TS_APP_INDEX`         | Увеличение размера файла и изменение параметров AUTOEXTEND                    |
| `TS_APP_TEMP`          | Увеличение размера временного файла                                           |
| `TS_APP_ARCHIVE`       | Создание дополнительного постоянного пространства                             |
| `APP_STORAGE`          | Изменение пользовательских квот                                               |
| `ORDERS`               | Перемещение в новое табличное пространство                                    |
| Индексы таблицы ORDERS | Перестроение после перемещения таблицы                                        |
| `STORAGE_PROBE`        | Создание вспомогательного объекта для экспериментов с выделением пространства |
| `SPACE_RECLAIM_TEST`   | Создание вспомогательного объекта для исследования освобождения пространства  |

Название `TS_APP_ARCHIVE` используется для обозначения отдельной области хранения заказов. В рамках задания перемещение таблицы в это пространство не означает автоматическое архивирование данных или изменение их бизнес-статуса.

Целевая архитектура:

```mermaid
flowchart TD
    DB[Oracle Database]

    DB --> DATA[TS_APP_DATA]
    DB --> IDX[TS_APP_INDEX]
    DB --> TEMP[TS_APP_TEMP]
    DB --> ARC[TS_APP_ARCHIVE]

    DATA --> DF1[app_data01.dbf]
    DATA --> DF2[app_data02.dbf]

    IDX --> DF3[app_index01.dbf]

    TEMP --> TF1[app_temp01.dbf]

    ARC --> DF4[app_archive01.dbf]

    DATA --> T1[CUSTOMERS]
    DATA --> T2[SPACE_RECLAIM_TEST]

    ARC --> T3[ORDERS]
    ARC --> T4[STORAGE_PROBE]

    IDX --> I1[PK_CUSTOMERS]
    IDX --> I2[PK_ORDERS]
    IDX --> I3[IDX_ORDERS_CUSTOMER]
```

После выполнения всех операций основные пользовательские данные должны сохраниться в полном объёме.

### **Шаг 2. Подготовка рабочего окружения**

Подключитесь к серверу, на котором выполнялось предыдущее практическое задание.

Проверьте параметры окружения:

```
whoami
hostname
echo $ORACLE_HOME
echo $ORACLE_SID
```

Проверьте наличие запущенных экземпляров Oracle:

```
ps -ef | grep pmon
```

Проверьте доступное дисковое пространство:

```
df -h
```

Подключитесь к Oracle Database с административными привилегиями:

```
sqlplus / as sysdba
```

Получите информацию о базе данных:

```
SELECT
    name,
    dbid,
    db_unique_name,
    open_mode,
    log_mode
FROM v$database;
```

Получите информацию об экземпляре:

```
SELECT
    instance_name,
    host_name,
    version,
    status
FROM v$instance;
```

Сравните полученные результаты с отчётом по предыдущей практической работе.

Убедитесь, что используется необходимая база данных и соответствующий экземпляр Oracle.

Если используется Oracle Database 12c или более поздняя версия с архитектурой CDB/PDB, дополнительно проверьте текущий контейнер:

```
SHOW CON_NAME;
```

Все операции должны выполняться в той же подключаемой базе данных, в которой были созданы объекты первого задания.

### **Шаг 3. Организация журналирования административных операций**

Для последующего подтверждения фактического выполнения задания необходимо сохранять результаты SQL-команд.

При использовании SQL\*Plus настройте параметры вывода:

```
SET LINESIZE 220
SET PAGESIZE 100
SET ECHO ON
SET TIMING ON
SET SERVEROUTPUT ON
```

Начните запись административного журнала:

```
SPOOL tablespaces_admin.log
```

Зафиксируйте начало работы:

```
SELECT
    USER AS current_user,
    TO_CHAR(
        SYSDATE,
        'YYYY-MM-DD HH24:MI:SS'
    ) AS operation_time
FROM dual;
```

В отдельном подключении под пользователем `APP_STORAGE` рекомендуется организовать собственный журнал:

```
SPOOL tablespaces_user.log
```

В журнале должны присутствовать не только выполненные SQL-команды, но и фактические результаты их выполнения, включая сообщения об ошибках, которые специально моделируются в рамках задания.

Если используется DBeaver, SQL Developer или другой графический клиент, допускается экспорт результатов запросов и сохранение истории выполнения SQL-команд.

Необходимо исключить попадание паролей и других конфиденциальных параметров в отправляемые журналы.

### **Шаг 4. Проверка исходного состояния табличных пространств**

В административном подключении получите сведения о ранее созданных пространствах:

```
SELECT
    tablespace_name,
    contents,
    status,
    block_size,
    extent_management,
    allocation_type,
    segment_space_management,
    bigfile
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_TEMP'
)
ORDER BY tablespace_name;
```

Получите сведения о физических файлах:

```
SELECT
    df.file_id,
    df.tablespace_name,
    df.file_name,
    ROUND(df.bytes / POWER(1024, 2), 2) AS current_mb,
    df.autoextensible,
    ROUND(df.maxbytes / POWER(1024, 2), 2) AS max_mb,
    ROUND(
        df.increment_by * ts.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb
FROM dba_data_files df
JOIN dba_tablespaces ts
    ON df.tablespace_name = ts.tablespace_name
WHERE df.tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX'
)
ORDER BY df.tablespace_name, df.file_id;
```

Получите сведения о временном файле:

```
SELECT
    tf.file_id,
    tf.tablespace_name,
    tf.file_name,
    ROUND(tf.bytes / POWER(1024, 2), 2) AS current_mb,
    tf.autoextensible,
    ROUND(tf.maxbytes / POWER(1024, 2), 2) AS max_mb,
    ROUND(
        tf.increment_by * ts.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb
FROM dba_temp_files tf
JOIN dba_tablespaces ts
    ON tf.tablespace_name = ts.tablespace_name
WHERE tf.tablespace_name = 'TS_APP_TEMP';
```

Получите сведения о квотах пользователя:

```
SELECT
    username,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS used_mb,
    CASE
        WHEN max_bytes = -1 THEN 'UNLIMITED'
        ELSE TO_CHAR(
            ROUND(max_bytes / POWER(1024, 2), 2)
        )
    END AS quota_mb
FROM dba_ts_quotas
WHERE username = 'APP_STORAGE'
ORDER BY tablespace_name;
```

Сохраните полученные результаты отдельно.

Фактические размеры файлов могут отличаться от первоначальных, если Oracle уже выполняла автоматическое расширение.

### **Шаг 5. Проверка исходного состояния пользовательских объектов**

Подключитесь под пользователем `APP_STORAGE`.

Проверьте размещение таблиц:

```
SELECT
    table_name,
    tablespace_name,
    segment_created
FROM user_tables
ORDER BY table_name;
```

Проверьте размещение индексов:

```
SELECT
    index_name,
    table_name,
    tablespace_name,
    uniqueness,
    status
FROM user_indexes
ORDER BY index_name;
```

Получите сведения о сегментах:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 3) AS size_mb,
    blocks,
    extents
FROM user_segments
ORDER BY tablespace_name, segment_name;
```

Проверьте количество клиентов:

```
SELECT COUNT(*) AS customer_count
FROM customers;
```

Проверьте контрольные показатели заказов:

```
SELECT
    COUNT(*) AS order_count,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(amount) AS total_amount,
    MIN(amount) AS min_amount,
    MAX(amount) AS max_amount
FROM orders;
```

Ожидаемые результаты:

| Показатель                    | Значение    |
| ----------------------------- | ----------- |
| Количество клиентов           | 1 000       |
| Количество заказов            | 10 000      |
| Уникальных клиентов в заказах | 1 000       |
| Общая сумма заказов           | 500 050 000 |
| Минимальная сумма заказа      | 10          |
| Максимальная сумма заказа     | 100 000     |

Сохраните физические адреса нескольких записей таблицы `ORDERS`:

```
SELECT
    order_id,
    ROWIDTOCHAR(ROWID) AS row_address,
    DBMS_ROWID.ROWID_OBJECT(ROWID) AS data_object_id,
    DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID) AS relative_file_id,
    DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID) AS block_number
FROM orders
WHERE order_id BETWEEN 1 AND 10
ORDER BY order_id;
```

Дополнительно получите идентификаторы объектов:

```
SELECT
    object_name,
    object_type,
    object_id,
    data_object_id,
    status
FROM user_objects
WHERE object_name IN (
    'CUSTOMERS',
    'ORDERS',
    'PK_CUSTOMERS',
    'PK_ORDERS',
    'IDX_ORDERS_CUSTOMER'
)
ORDER BY object_type, object_name;
```

Полученные сведения понадобятся для сравнения состояния объектов до и после перемещения.

### **Шаг 6. Ручное увеличение размера файла данных**

Перейдите в административное подключение.

Определите фактическое имя первого файла пространства `TS_APP_DATA`:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_DATA'
ORDER BY file_id;
```

Увеличьте размер первоначального файла с 32 МБ до 48 МБ:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_data01.dbf'
RESIZE 48M;
```

Приведённый путь необходимо заменить фактическим именем файла из словаря данных.

Если файл уже имеет размер 48 МБ или более, выберите согласованный размер, превышающий его фактический размер, и зафиксируйте это отклонение от учебного примера.

Повторно выполните запрос:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_DATA';
```

Проверьте размер файла средствами операционной системы, если используется обычная файловая система:

```
ls -lh /u02/oradata/app_storage/app_data01.dbf
```

Заполните таблицу:

| Показатель                     | До операции | После операции |
| ------------------------------ | ----------- | -------------- |
| Размер файла, МБ               |             |                |
| Максимальный размер, МБ        |             |                |
| AUTOEXTEND                     |             |                |
| Количество файлов пространства |             |                |

Необходимо установить, что команда `RESIZE` изменяет размер существующего физического файла, а не создаёт новый файл или новое табличное пространство.

### **Шаг 7. Отключение автоматического расширения файла**

Выполните команду:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_data01.dbf'
AUTOEXTEND OFF;
```

Проверьте результат:

```
SELECT
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible,
    maxbytes,
    increment_by
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_DATA';
```

Ожидаемое значение:

```
AUTOEXTENSIBLE: NO
```

Обратите внимание, что отключение автоматического расширения не уменьшает текущий размер файла и не удаляет содержащиеся в нём данные.

При заполнении файла Oracle не сможет автоматически увеличить его размер, пока соответствующая настройка остаётся выключенной.

Зафиксируйте фактическое состояние файла в журнале.

### **Шаг 8. Повторное включение AUTOEXTEND с изменёнными параметрами**

Включите автоматическое расширение файла, установив новые значения:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_data01.dbf'
AUTOEXTEND ON
NEXT 16M
MAXSIZE 160M;
```

Проверьте результат:

```
SELECT
    df.file_name,
    ROUND(df.bytes / POWER(1024, 2), 2) AS current_mb,
    df.autoextensible,
    ROUND(df.maxbytes / POWER(1024, 2), 2) AS max_mb,
    ROUND(
        df.increment_by * ts.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb
FROM dba_data_files df
JOIN dba_tablespaces ts
    ON df.tablespace_name = ts.tablespace_name
WHERE df.tablespace_name = 'TS_APP_DATA';
```

Ожидаемые настройки:

| Параметр            | Исходное значение | Новое значение |
| ------------------- | ----------------- | -------------- |
| AUTOEXTEND          | ON                | ON             |
| Шаг расширения      | 8 МБ              | 16 МБ          |
| Максимальный размер | 128 МБ            | 160 МБ         |

При повторном включении `AUTOEXTEND` необходимо явно задать шаг увеличения и максимальный размер. Не следует рассчитывать на автоматическое восстановление предыдущих параметров.

Сделайте вывод о различии между ручным увеличением размера файла и изменением параметров его дальнейшего автоматического расширения.

### **Шаг 9. Добавление второго файла данных**

Добавьте дополнительный файл в существующее пространство `TS_APP_DATA`.

```
ALTER TABLESPACE ts_app_data
ADD DATAFILE
    '/u02/oradata/app_storage/app_data02.dbf'
SIZE 16M
AUTOEXTEND ON
NEXT 8M
MAXSIZE 64M;
```

При использовании Oracle Managed Files допускается альтернативная команда:

```
ALTER TABLESPACE ts_app_data
ADD DATAFILE SIZE 16M
AUTOEXTEND ON
NEXT 8M
MAXSIZE 64M;
```

Необходимо выполнить только один вариант.

Проверьте состав табличного пространства:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_DATA'
ORDER BY file_id;
```

Получите суммарные характеристики пространства:

```
SELECT
    tablespace_name,
    COUNT(*) AS file_count,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 2
    ) AS current_mb,
    ROUND(
        SUM(
            CASE
                WHEN autoextensible = 'YES'
                    THEN maxbytes
                ELSE bytes
            END
        ) / POWER(1024, 2), 2
    ) AS maximum_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_DATA'
GROUP BY tablespace_name;
```

При стандартном выполнении ожидаются следующие параметры:

| Файл           | Текущий размер | Максимальный размер | AUTOEXTEND |
| -------------- | -------------- | ------------------- | ---------- |
| app_data01.dbf | 48 МБ          | 160 МБ              | ON         |
| app_data02.dbf | 16 МБ          | 64 МБ               | ON         |
| Итого          | 64 МБ          | 224 МБ              | —          |

Получение двух файлов в одном табличном пространстве подтверждает возможность расширения Smallfile Tablespace без изменения логической структуры пользовательских таблиц.

Проверьте распределение существующих экстентов:

```
SELECT
    file_id,
    segment_name,
    COUNT(*) AS extent_count,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 3
    ) AS allocated_mb
FROM dba_extents
WHERE owner = 'APP_STORAGE'
  AND tablespace_name = 'TS_APP_DATA'
GROUP BY file_id, segment_name
ORDER BY file_id, segment_name;
```

Добавление второго файла не приводит к автоматическому перемещению уже существующих экстентов из первого файла.

Oracle может использовать новый файл при дальнейшем выделении пространства.

### **Шаг 10. Изменение параметров табличного пространства индексов**

Получите фактический путь к файлу пространства `TS_APP_INDEX`:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_INDEX';
```

Увеличьте размер файла до 24 МБ:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_index01.dbf'
RESIZE 24M;
```

Измените параметры автоматического расширения:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_index01.dbf'
AUTOEXTEND ON
NEXT 8M
MAXSIZE 96M;
```

Проверьте результат:

```
SELECT
    df.tablespace_name,
    df.file_name,
    ROUND(df.bytes / POWER(1024, 2), 2) AS size_mb,
    df.autoextensible,
    ROUND(df.maxbytes / POWER(1024, 2), 2) AS max_mb,
    ROUND(
        df.increment_by * ts.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb
FROM dba_data_files df
JOIN dba_tablespaces ts
    ON df.tablespace_name = ts.tablespace_name
WHERE df.tablespace_name = 'TS_APP_INDEX';
```

Изменения выполняются для подготовки пространства к последующему перестроению индексов.

Во время перестроения индекса может потребоваться дополнительное свободное пространство для создания новой структуры до освобождения пространства старого сегмента.

### **Шаг 11. Изменение пользовательских квот**

Увеличьте квоту пользователя для хранения данных:

```
ALTER USER app_storage
QUOTA 160M ON ts_app_data;
```

Увеличьте квоту для индексов:

```
ALTER USER app_storage
QUOTA 80M ON ts_app_index;
```

Проверьте полученные значения:

```
SELECT
    username,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS used_mb,
    ROUND(max_bytes / POWER(1024, 2), 2) AS quota_mb,
    ROUND(
        (max_bytes - bytes)
        / POWER(1024, 2), 2
    ) AS remaining_mb
FROM dba_ts_quotas
WHERE username = 'APP_STORAGE'
ORDER BY tablespace_name;
```

Ожидаемые значения:

| Табличное пространство | Старая квота | Новая квота |
| ---------------------- | ------------ | ----------- |
| TS_APP_DATA            | 100 МБ       | 160 МБ      |
| TS_APP_INDEX           | 48 МБ        | 80 МБ       |

Дополнительно убедитесь, что пользователю не предоставлена системная привилегия `UNLIMITED TABLESPACE`:

```
SELECT
    grantee,
    privilege
FROM dba_sys_privs
WHERE grantee = 'APP_STORAGE'
  AND privilege = 'UNLIMITED TABLESPACE';
```

При выполнении предыдущего задания с минимальными полномочиями запрос должен возвращать пустой результат.

Наличие привилегии `UNLIMITED TABLESPACE` может нарушить ожидаемое поведение эксперимента с ограниченными квотами.

### **Шаг 12. Создание дополнительного табличного пространства для заказов**

Создайте дополнительное постоянное табличное пространство `TS_APP_ARCHIVE`.

В отличие от пространств первого задания, здесь будет использоваться фиксированный размер экстентов — 1 МБ. Это позволит провести контролируемый эксперимент с автоматическим расширением файла и исчерпанием пользовательской квоты.

Предварительно убедитесь, что пространство с таким названием отсутствует:

```
SELECT tablespace_name
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Создайте табличное пространство:

```
CREATE SMALLFILE TABLESPACE ts_app_archive
DATAFILE '/u02/oradata/app_storage/app_archive01.dbf'
SIZE 8M
AUTOEXTEND ON
NEXT 4M
MAXSIZE 64M
LOGGING
EXTENT MANAGEMENT LOCAL UNIFORM SIZE 1M
SEGMENT SPACE MANAGEMENT AUTO;
```

При использовании Oracle Managed Files допускается альтернативный вариант:

```
CREATE SMALLFILE TABLESPACE ts_app_archive
DATAFILE SIZE 8M
AUTOEXTEND ON
NEXT 4M
MAXSIZE 64M
LOGGING
EXTENT MANAGEMENT LOCAL UNIFORM SIZE 1M
SEGMENT SPACE MANAGEMENT AUTO;
```

Назначьте учебному пользователю квоту в новом пространстве:

```
ALTER USER app_storage
QUOTA 48M ON ts_app_archive;
```

Проверьте характеристики пространства:

```
SELECT
    tablespace_name,
    contents,
    status,
    extent_management,
    allocation_type,
    segment_space_management,
    initial_extent,
    next_extent
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Проверьте характеристики созданного файла:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Ожидаемые характеристики:

| Параметр                       | Значение  |
| ------------------------------ | --------- |
| Тип пространства               | PERMANENT |
| Состояние                      | ONLINE    |
| Управление экстентами          | LOCAL     |
| Тип выделения экстентов        | UNIFORM   |
| Размер экстента                | 1 МБ      |
| Управление сегментами          | AUTO      |
| Первоначальный размер файла    | 8 МБ      |
| Шаг автоматического расширения | 4 МБ      |
| Максимальный размер файла      | 64 МБ     |
| Квота пользователя             | 48 МБ     |

На данном этапе перемещать таблицу `ORDERS` не требуется.

Сначала необходимо проверить механизмы выделения и ограничения пространства.

### **Шаг 13. Создание вспомогательной таблицы для исследования выделения пространства**

Подключитесь под пользователем `APP_STORAGE`.

Создайте отдельную таблицу `STORAGE_PROBE`, которая будет использоваться для экспериментов с экстентами.

```
CREATE TABLE storage_probe (
    id NUMBER,
    payload VARCHAR2(1000)
)
SEGMENT CREATION IMMEDIATE
TABLESPACE ts_app_archive;
```

Параметр `SEGMENT CREATION IMMEDIATE` позволяет выделить сегмент непосредственно при создании таблицы, не дожидаясь добавления первой записи.

Добавьте одну контрольную запись:

```
INSERT INTO storage_probe (
    id,
    payload
)
VALUES (
    1,
    'Storage allocation test'
);

COMMIT;
```

Получите информацию о сегменте:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    bytes,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'STORAGE_PROBE';
```

Получите сведения об экстентах:

```
SELECT
    extent_id,
    file_id,
    block_id,
    blocks,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb
FROM user_extents
WHERE segment_name = 'STORAGE_PROBE'
ORDER BY extent_id;
```

Зафиксируйте:

- Первоначальный размер сегмента.
- Количество выделенных экстентов.
- Размер каждого экстента.
- Количество выделенных блоков.
- Количество фактически содержащихся в таблице записей.

Необходимо обратить внимание, что сегмент может занимать значительно больше пространства, чем требуется для хранения одной пользовательской записи.

### **Шаг 14. Экспериментальная проверка AUTOEXTEND**

Цель данного этапа заключается не только в проверке наличия настройки `AUTOEXTEND ON`, но и в подтверждении фактического автоматического увеличения физического файла.

В административном подключении зафиксируйте размер файла до эксперимента:

```
SELECT
    file_name,
    bytes,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

В подключении под пользователем `APP_STORAGE` выполните ручное выделение дополнительного экстента:

```
ALTER TABLE storage_probe
ALLOCATE EXTENT (SIZE 1M);
```

Проверьте результат:

```
SELECT
    segment_name,
    extents,
    blocks,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb
FROM user_segments
WHERE segment_name = 'STORAGE_PROBE';
```

Повторите операцию несколько раз, контролируя размер сегмента.

Для последовательного выделения девяти дополнительных экстентов можно использовать следующий PL/SQL-блок:

```
SET SERVEROUTPUT ON

BEGIN
    FOR i IN 1..9 LOOP

        EXECUTE IMMEDIATE
            'ALTER TABLE storage_probe
             ALLOCATE EXTENT (SIZE 1M)';

        DBMS_OUTPUT.PUT_LINE(
            'Дополнительный экстент выделен: ' || i
        );

    END LOOP;
END;
/
```

При выполнении указанного блока Oracle должна выделить дополнительные экстенты суммарным размером около 9 МБ.

Вместе с предыдущим выделением и первоначальным сегментом общий размер `STORAGE_PROBE` должен превысить первоначальный размер файла данных, составляющий 8 МБ.

Повторно проверьте размер сегмента:

```
SELECT
    segment_name,
    extents,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb
FROM user_segments
WHERE segment_name = 'STORAGE_PROBE';
```

В административном подключении проверьте размер файла:

```
SELECT
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS maximum_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Ожидается, что размер файла увеличится с первоначальных 8 МБ до 12 МБ или более, в зависимости от фактических потребностей Oracle и служебных структур файла.

Общая последовательность эксперимента:

```mermaid
flowchart TD
    A["Файл данных: 8 МБ"] --> B["Создание сегмента STORAGE_PROBE"]
    B --> C["Выделение дополнительных экстентов"]
    C --> D{"Достаточно свободного пространства?"}

    D -->|Да| E["Выделение экстента"]
    D -->|Нет| F{"AUTOEXTEND включён?"}

    F -->|Да| G{"Доступно увеличение файла?"}
    F -->|Нет| H["Ошибка выделения пространства"]

    G -->|Да| I["Увеличение файла данных"]
    G -->|Нет| H

    I --> E
    E --> J["Проверка размера сегмента и файла"]
```

Заполните таблицу:

| Показатель               | До эксперимента | После эксперимента |
| ------------------------ | --------------- | ------------------ |
| Размер файла данных, МБ  |                 |                    |
| Размер сегмента, МБ      |                 |                    |
| Количество экстентов     |                 |                    |
| Количество блоков        |                 |                    |
| Количество записей       |                 |                    |
| Использованная квота, МБ |                 |                    |

Не выполняйте неограниченные циклы выделения экстентов. Для данного эксперимента достаточно ограниченного количества операций, приведённого в задании.

Если автоматическое увеличение не произошло, необходимо проверить фактический размер файла до эксперимента, размер сегмента, количество выделенных экстентов и настройки `AUTOEXTEND`.

### **Шаг 15. Моделирование исчерпания пользовательской квоты**

В данном эксперименте необходимо доказать, что наличие свободного места в табличном пространстве не гарантирует возможность выделения дополнительных экстентов конкретному пользователю.

В административном подключении получите текущее состояние квоты:

```
SELECT
    username,
    tablespace_name,
    bytes,
    max_bytes,
    ROUND(bytes / POWER(1024, 2), 2) AS used_mb,
    ROUND(max_bytes / POWER(1024, 2), 2) AS quota_mb
FROM dba_ts_quotas
WHERE username = 'APP_STORAGE'
  AND tablespace_name = 'TS_APP_ARCHIVE';
```

Проверьте наличие свободного пространства:

```
SELECT
    tablespace_name,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 2
    ) AS free_mb
FROM dba_free_space
WHERE tablespace_name = 'TS_APP_ARCHIVE'
GROUP BY tablespace_name;
```

Дополнительно проверьте возможность дальнейшего увеличения файла:

```
SELECT
    file_name,
    autoextensible,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    ROUND(maxbytes / POWER(1024, 2), 2) AS maximum_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

В стандартном сценарии размер выделенного сегмента составляет около 11 МБ.

Установите квоту пользователя в размере 12 МБ:

```
ALTER USER app_storage
QUOTA 12M ON ts_app_archive;
```

Если фактически выделенный сегмент уже превышает 12 МБ, допускается установить квоту, равную текущему объёму выделенного пространства. Для этого можно использовать точное значение `BYTES`, полученное из `DBA_TS_QUOTAS`, без указания единицы измерения в команде `QUOTA`.

Подключитесь под пользователем `APP_STORAGE` и выполните:

```
ALTER TABLE storage_probe
ALLOCATE EXTENT (SIZE 1M);
```

Проверьте состояние сегмента и при необходимости повторите команду ещё один или два раза.

После исчерпания квоты ожидается ошибка:

```
ORA-01536: space quota exceeded for tablespace ...
```

В зависимости от конкретных условий выделения пространства и установленных ограничений текст сообщения может отличаться.

Сохраните фактическое сообщение об ошибке в журнале.

Необходимо установить, что причиной ошибки является пользовательская квота, а не физическое исчерпание пространства.

Для этого сравните:

- Текущий размер файла данных.
- Максимальный размер файла.
- Настройку автоматического расширения.
- Свободное пространство.
- Использованную квоту пользователя.
- Максимально допустимую квоту пользователя.

### **Шаг 16. Исследование поведения пользователя при нулевой квоте**

В административном подключении установите нулевую квоту:

```
ALTER USER app_storage
QUOTA 0 ON ts_app_archive;
```

Подключитесь под пользователем `APP_STORAGE`.

Проверьте доступность существующей таблицы:

```
SELECT *
FROM storage_probe;
```

Получите количество записей:

```
SELECT COUNT(*) AS row_count
FROM storage_probe;
```

Попробуйте выделить новый экстент:

```
ALTER TABLE storage_probe
ALLOCATE EXTENT (SIZE 1M);
```

Ожидается ошибка выделения пространства, например `ORA-01950` или `ORA-01536`.

Дополнительно проверьте возможность добавления небольшой записи в уже выделенное пространство:

```
INSERT INTO storage_probe (
    id,
    payload
)
VALUES (
    2,
    'Quota test'
);
```

Если операция завершилась успешно, это означает, что Oracle смогла разместить запись внутри уже выделенных блоков без получения дополнительного экстента.

Отмените контрольную транзакцию:

```
ROLLBACK;
```

Если вставка завершилась ошибкой, сохраните её текст и объясните возможную причину.

Проверьте состояние сегмента:

```
SELECT
    segment_name,
    bytes,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'STORAGE_PROBE';
```

Необходимо сделать вывод: установка нулевой квоты не удаляет существующие пользовательские объекты и не освобождает ранее выделенные им экстенты. Она ограничивает дальнейшее выделение пространства. Такое поведение описано в [документации Oracle Database 11g по управлению пользователями и квотами](https://docs.oracle.com/cd/E28271_01/network.1111/e16543/users.htm).

### **Шаг 17. Восстановление квоты и проверка устранения ошибки**

В административном подключении восстановите предусмотренную архитектурой квоту:

```
ALTER USER app_storage
QUOTA 48M ON ts_app_archive;
```

Проверьте новое значение:

```
SELECT
    username,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS used_mb,
    ROUND(max_bytes / POWER(1024, 2), 2) AS quota_mb
FROM dba_ts_quotas
WHERE username = 'APP_STORAGE'
  AND tablespace_name = 'TS_APP_ARCHIVE';
```

В пользовательском подключении повторите ранее неуспешную команду:

```
ALTER TABLE storage_probe
ALLOCATE EXTENT (SIZE 1M);
```

Проверьте увеличение сегмента:

```
SELECT
    segment_name,
    extents,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb
FROM user_segments
WHERE segment_name = 'STORAGE_PROBE';
```

Если операция завершилась успешно, необходимо зафиксировать устранение ошибки путём изменения пользовательской квоты.

Составьте сравнительную таблицу.

| Этап                  | Квота                       | Выделение нового экстента |
| --------------------- | --------------------------- | ------------------------- |
| Исходное состояние    | 48 МБ                       |                           |
| Ограниченная квота    | 12 МБ или фактический лимит |                           |
| Нулевая квота         | 0 МБ                        |                           |
| Восстановленная квота | 48 МБ                       |                           |

Важно сохранить таблицу `STORAGE_PROBE` до выполнения третьего практического задания. Её экстенты будут использоваться для подтверждения фактического выполнения экспериментов.

### **Шаг 18. Подготовка к перемещению таблицы ORDERS**

Необходимо перенести таблицу заказов из пространства `TS_APP_DATA` в пространство `TS_APP_ARCHIVE`.

Перед перемещением убедитесь в наличии достаточного свободного пространства и пользовательской квоты.

В административном подключении определите размер существующего сегмента `ORDERS`:

```
SELECT
    owner,
    segment_name,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    blocks,
    extents
FROM dba_segments
WHERE owner = 'APP_STORAGE'
  AND segment_name = 'ORDERS'
  AND segment_type = 'TABLE';
```

Получите информацию о доступной квоте:

```
SELECT
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS used_mb,
    ROUND(max_bytes / POWER(1024, 2), 2) AS quota_mb,
    ROUND(
        (max_bytes - bytes)
        / POWER(1024, 2), 2
    ) AS remaining_mb
FROM dba_ts_quotas
WHERE username = 'APP_STORAGE'
  AND tablespace_name = 'TS_APP_ARCHIVE';
```

Проверьте свободное пространство:

```
SELECT
    tablespace_name,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 2
    ) AS free_mb
FROM dba_free_space
WHERE tablespace_name = 'TS_APP_ARCHIVE'
GROUP BY tablespace_name;
```

В пользовательском подключении зафиксируйте текущее расположение таблицы:

```
SELECT
    table_name,
    tablespace_name
FROM user_tables
WHERE table_name = 'ORDERS';
```

Получите информацию об индексах таблицы:

```
SELECT
    index_name,
    uniqueness,
    tablespace_name,
    status
FROM user_indexes
WHERE table_name = 'ORDERS'
ORDER BY index_name;
```

Проверьте отсутствие незавершённых пользовательских транзакций в собственном подключении:

```
COMMIT;
```

При наличии других подключений к учебной схеме необходимо убедиться, что они не выполняют операции с таблицей `ORDERS`.

В Oracle Database 11g обычная операция `ALTER TABLE MOVE` может блокировать доступ к изменению таблицы на время перемещения. Поэтому эксперимент необходимо выполнять в согласованный период, когда другие пользователи не работают с данным объектом.

### **Шаг 19. Перемещение таблицы ORDERS**

Под пользователем `APP_STORAGE` выполните:

```
ALTER TABLE orders
MOVE TABLESPACE ts_app_archive;
```

После выполнения операции проверьте размещение таблицы:

```
SELECT
    table_name,
    tablespace_name,
    segment_created
FROM user_tables
WHERE table_name = 'ORDERS';
```

Ожидаемый результат:

```
ORDERS    TS_APP_ARCHIVE
```

Получите сведения о новом сегменте:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'ORDERS'
  AND segment_type = 'TABLE';
```

Проверьте расположение экстентов:

```
SELECT
    extent_id,
    file_id,
    block_id,
    blocks,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb
FROM user_extents
WHERE segment_name = 'ORDERS'
  AND segment_type = 'TABLE'
ORDER BY extent_id;
```

Необходимо убедиться, что экстенты таблицы теперь относятся к новому пространству.

Перемещение таблицы изменяет расположение её сегмента, но не изменяет имя таблицы, структуру столбцов, владельца объекта и логическое назначение содержащихся данных.

### **Шаг 20. Исследование изменения ROWID после перемещения таблицы**

Получите физические адреса тех же записей, которые исследовались на шаге 5:

```
SELECT
    order_id,
    ROWIDTOCHAR(ROWID) AS row_address,
    DBMS_ROWID.ROWID_OBJECT(ROWID) AS data_object_id,
    DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID) AS relative_file_id,
    DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID) AS block_number
FROM orders
WHERE order_id BETWEEN 1 AND 10
ORDER BY order_id;
```

Если оптимизатор пытается использовать недоступный индекс, выполните запрос с указанием полного сканирования таблицы:

```
SELECT /*+ FULL(o) */
    o.order_id,
    ROWIDTOCHAR(o.ROWID) AS row_address,
    DBMS_ROWID.ROWID_OBJECT(o.ROWID) AS data_object_id,
    DBMS_ROWID.ROWID_RELATIVE_FNO(o.ROWID) AS relative_file_id,
    DBMS_ROWID.ROWID_BLOCK_NUMBER(o.ROWID) AS block_number
FROM orders o
WHERE o.order_id BETWEEN 1 AND 10
ORDER BY o.order_id;
```

Повторно получите сведения об объекте:

```
SELECT
    object_name,
    object_type,
    object_id,
    data_object_id,
    status
FROM user_objects
WHERE object_name = 'ORDERS'
  AND object_type = 'TABLE';
```

Сравните полученные результаты с исходными.

| ID заказа | ROWID до перемещения | ROWID после перемещения | Изменился |
| --------- | -------------------- | ----------------------- | --------- |
| 1         |                      |                         |           |
| 2         |                      |                         |           |
| 3         |                      |                         |           |
| 4         |                      |                         |           |
| 5         |                      |                         |           |
| 6         |                      |                         |           |
| 7         |                      |                         |           |
| 8         |                      |                         |           |
| 9         |                      |                         |           |
| 10        |                      |                         |           |

Обратите внимание на различие между `OBJECT_ID` и `DATA_OBJECT_ID`.

`OBJECT_ID` идентифицирует логический объект словаря данных. `DATA_OBJECT_ID` идентифицирует физический объект хранения, связанный с соответствующим сегментом.

При перемещении обычной непартиционированной heap-таблицы Oracle создаёт новый сегмент. В результате физические адреса строк и `DATA_OBJECT_ID` изменяются, тогда как логический идентификатор таблицы сохраняется.

Необходимо объяснить, почему прикладные системы не должны использовать `ROWID` в качестве постоянного бизнес-идентификатора записи.

### **Шаг 21. Проверка состояния индексов после перемещения таблицы**

Получите информацию об индексах:

```
SELECT
    index_name,
    table_name,
    tablespace_name,
    status
FROM user_indexes
ORDER BY table_name, index_name;
```

Для обычного перемещения heap-таблицы в Oracle Database 11g ожидается следующее состояние:

| Индекс              | Ожидаемое состояние |
| ------------------- | ------------------- |
| PK_CUSTOMERS        | VALID               |
| PK_ORDERS           | UNUSABLE            |
| IDX_ORDERS_CUSTOMER | UNUSABLE            |

Индексы таблицы `ORDERS` содержат ссылки на физические адреса строк. После перемещения таблицы эти адреса изменились, поэтому соответствующие индексы требуют перестроения.

Проверьте состояние ограничений:

```
SELECT
    constraint_name,
    constraint_type,
    status,
    validated,
    index_name
FROM user_constraints
WHERE table_name = 'ORDERS'
ORDER BY constraint_name;
```

Необходимо разграничивать состояние ограничения первичного ключа и состояние индекса, который используется для его обеспечения.

Ограничение может оставаться включённым, несмотря на то что обслуживающий его индекс находится в состоянии `UNUSABLE`.

Не удаляйте ограничения и не пытайтесь отключать первичный ключ для устранения данной ситуации.

### **Шаг 22. Перестроение индексов**

Выполните перестроение индекса первичного ключа:

```
ALTER INDEX pk_orders
REBUILD TABLESPACE ts_app_index;
```

Выполните перестроение дополнительного индекса:

```
ALTER INDEX idx_orders_customer
REBUILD TABLESPACE ts_app_index;
```

Получите информацию о состоянии индексов:

```
SELECT
    index_name,
    table_name,
    tablespace_name,
    status
FROM user_indexes
ORDER BY index_name;
```

Ожидаемый результат:

| Индекс              | Табличное пространство | Состояние |
| ------------------- | ---------------------- | --------- |
| PK_CUSTOMERS        | TS_APP_INDEX           | VALID     |
| PK_ORDERS           | TS_APP_INDEX           | VALID     |
| IDX_ORDERS_CUSTOMER | TS_APP_INDEX           | VALID     |

Получите сведения о сегментах индексов:

```
SELECT
    segment_name,
    tablespace_name,
    ROUND(bytes / 1024, 2) AS size_kb,
    blocks,
    extents
FROM user_segments
WHERE segment_type = 'INDEX'
ORDER BY segment_name;
```

Сравните размеры индексов до и после перестроения.

Необходимо учитывать, что размер индекса может измениться вследствие создания новой индексной структуры, отличий в распределении блоков и особенностей повторного выделения экстентов.

### **Шаг 23. Перемещение индекса между табличными пространствами**

В рамках дополнительного контролируемого эксперимента переместите индекс `IDX_ORDERS_CUSTOMER` из пространства `TS_APP_INDEX` в пространство `TS_APP_ARCHIVE`.

Предварительно убедитесь в наличии достаточного пространства и пользовательской квоты.

Выполните:

```
ALTER INDEX idx_orders_customer
REBUILD TABLESPACE ts_app_archive;
```

Проверьте результат:

```
SELECT
    index_name,
    table_name,
    tablespace_name,
    status
FROM user_indexes
WHERE index_name = 'IDX_ORDERS_CUSTOMER';
```

Ожидаемое размещение:

```
IDX_ORDERS_CUSTOMER    TS_APP_ARCHIVE    VALID
```

Зафиксируйте размер и расположение сегмента:

```
SELECT
    segment_name,
    tablespace_name,
    bytes,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'IDX_ORDERS_CUSTOMER';
```

После этого верните индекс в предназначенное для него пространство:

```
ALTER INDEX idx_orders_customer
REBUILD TABLESPACE ts_app_index;
```

Повторно проверьте его расположение и состояние.

Общая последовательность перемещения:

```mermaid
flowchart LR
    A["TS_APP_INDEX"] -->|"REBUILD TABLESPACE TS_APP_ARCHIVE"| B["TS_APP_ARCHIVE"]
    B -->|"REBUILD TABLESPACE TS_APP_INDEX"| C["TS_APP_INDEX"]
```

Сохраните результаты всех трёх состояний в журнале:

1. Исходное расположение индекса.
2. Расположение индекса после перемещения.
3. Окончательное расположение индекса после возврата.

В третьем задании будет проверяться не только итоговое состояние, но и наличие подтверждения промежуточного перемещения.

### **Шаг 24. Проверка сохранности данных после перемещения таблицы и индексов**

Выполните контрольные запросы:

```
SELECT COUNT(*) AS customer_count
FROM customers;
```

```
SELECT
    COUNT(*) AS order_count,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(amount) AS total_amount,
    MIN(amount) AS min_amount,
    MAX(amount) AS max_amount
FROM orders;
```

Проверьте количество заказов на каждого клиента:

```
SELECT
    customer_id,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) <> 10;
```

Последний запрос должен возвращать пустой результат.

Проверьте отсутствие заказов, не связанных с существующими клиентами:

```
SELECT COUNT(*) AS orphan_orders
FROM orders o
LEFT JOIN customers c
    ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

Ожидаемое значение:

```
ORPHAN_ORDERS = 0
```

Проверьте состояние ограничений:

```
SELECT
    constraint_name,
    constraint_type,
    status,
    validated
FROM user_constraints
WHERE table_name IN ('CUSTOMERS', 'ORDERS')
ORDER BY table_name, constraint_name;
```

Сравните результаты с исходным состоянием.

| Показатель                            | До перемещения | После перемещения |
| ------------------------------------- | -------------- | ----------------- |
| Количество клиентов                   | 1 000          |                   |
| Количество заказов                    | 10 000         |                   |
| Общая сумма заказов                   | 500 050 000    |                   |
| Количество заказов без клиента        | 0              |                   |
| Количество индексов в состоянии VALID | 3              |                   |
| Табличное пространство ORDERS         | TS_APP_DATA    | TS_APP_ARCHIVE    |

Административная операция считается успешной только в том случае, если достигнуто требуемое размещение объектов и сохранена целостность пользовательских данных.

### **Шаг 25. Перевод табличного пространства в режим READ ONLY**

На данном этапе необходимо исследовать возможность ограничения операций изменения данных на уровне табличного пространства.

Перед выполнением операции завершите незавершённые транзакции в собственной пользовательской сессии.

В административном подключении выполните:

```
ALTER TABLESPACE ts_app_archive
READ ONLY;
```

Проверьте состояние пространства:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Ожидаемый результат:

```
TS_APP_ARCHIVE    PERMANENT    READ ONLY
```

Получите сведения о состоянии физических файлов:

```
SELECT
    file_id,
    file_name,
    status,
    online_status
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Необходимо обратить внимание, что режим `READ ONLY` не означает отключение файла данных. Табличное пространство остаётся доступным для чтения.

### **Шаг 26. Проверка операций чтения и изменения данных в режиме READ ONLY**

Подключитесь под пользователем `APP_STORAGE`.

Выполните запрос на чтение:

```
SELECT
    order_id,
    customer_id,
    amount,
    order_status
FROM orders
WHERE order_id BETWEEN 1 AND 10
ORDER BY order_id;
```

Получите контрольные показатели:

```
SELECT
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders;
```

Операции чтения должны завершиться успешно.

Попробуйте изменить описание одного из заказов:

```
UPDATE orders
SET description = 'Read only test'
WHERE order_id = 1;
```

Ожидается ошибка, связанная с невозможностью изменения файла данных или табличного пространства, доступного только для чтения.

Например:

```
ORA-00372: file ... cannot be modified at this time
```

Дополнительно может появиться сообщение `ORA-01110`, содержащее информацию о соответствующем файле данных.

Сохраните фактический текст ошибки.

Попробуйте добавить запись во вспомогательную таблицу, расположенную в том же пространстве:

```
INSERT INTO storage_probe (
    id,
    payload
)
VALUES (
    100,
    'Read only test'
);
```

Операция также должна завершиться ошибкой.

Выполните:

```
ROLLBACK;
```

Дополнительно убедитесь, что пользователь может работать с объектами, расположенными в другом табличном пространстве.

Например:

```
INSERT INTO customers (
    customer_id,
    full_name,
    email,
    city
)
VALUES (
    1001,
    'Read Only Test Customer',
    'readonly@example.com',
    'Chelyabinsk'
);
```

Проверьте наличие добавленной записи:

```
SELECT *
FROM customers
WHERE customer_id = 1001;
```

Отмените контрольную транзакцию:

```
ROLLBACK;
```

Заполните таблицу:

| Операция | Объект        | Табличное пространство | Результат |
| -------- | ------------- | ---------------------- | --------- |
| SELECT   | ORDERS        | TS_APP_ARCHIVE         |           |
| UPDATE   | ORDERS        | TS_APP_ARCHIVE         |           |
| INSERT   | STORAGE_PROBE | TS_APP_ARCHIVE         |           |
| INSERT   | CUSTOMERS     | TS_APP_DATA            |           |

Необходимо сделать вывод о том, что режим `READ ONLY` применяется к конкретному табличному пространству, а не ко всей базе данных.

### **Шаг 27. Возврат табличного пространства в режим READ WRITE**

В административном подключении выполните:

```
ALTER TABLESPACE ts_app_archive
READ WRITE;
```

Проверьте состояние пространства:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Ожидаемый результат:

```
TS_APP_ARCHIVE    PERMANENT    ONLINE
```

В представлении `DBA_TABLESPACES` состояние обычного доступного для чтения и записи пространства отображается как `ONLINE`, а не `READ WRITE`.

Подключитесь под пользователем `APP_STORAGE`.

Повторите ранее неуспешную операцию:

```
UPDATE orders
SET description = 'Read write test'
WHERE order_id = 1;
```

Проверьте результат:

```
SELECT
    order_id,
    description
FROM orders
WHERE order_id = 1;
```

Отмените изменения:

```
ROLLBACK;
```

Повторно проверьте содержимое записи.

Сделайте вывод о восстановлении возможности изменения данных после возврата пространства в режим `READ WRITE`.

### **Шаг 28. Перевод табличного пространства в состояние OFFLINE**

На данном этапе необходимо исследовать временное отключение табличного пространства без остановки всей базы данных.

Перед выполнением операции убедитесь, что в пользовательской схеме отсутствуют незавершённые транзакции, использующие пространство `TS_APP_ARCHIVE`.

В административном подключении выполните:

```
ALTER TABLESPACE ts_app_archive
OFFLINE NORMAL;
```

Проверьте состояние:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Ожидаемый результат:

```
TS_APP_ARCHIVE    PERMANENT    OFFLINE
```

Дополнительно проверьте состояние файла:

```
SELECT
    file_id,
    file_name,
    status,
    online_status
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Проверьте состояние всей базы данных:

```
SELECT
    name,
    open_mode,
    log_mode
FROM v$database;
```

База данных должна оставаться открытой в режиме `READ WRITE`.

Для данного эксперимента используется именно `OFFLINE NORMAL`, поскольку такой способ отключения предусматривает выполнение контрольной точки для файлов пространства и обычно не требует последующего Media Recovery при возврате пространства в состояние `ONLINE`.

Использовать `OFFLINE IMMEDIATE` для выполнения основной части задания не требуется.

### **Шаг 29. Проверка доступности объектов при отключённом табличном пространстве**

Подключитесь под пользователем `APP_STORAGE`.

Попробуйте получить данные из таблицы `ORDERS`:

```
SELECT /*+ FULL(o) */
    o.order_id,
    o.description
FROM orders o
WHERE o.order_id BETWEEN 1 AND 10;
```

В данном запросе намеренно используются полное сканирование и неиндексируемый столбец `description`, чтобы обращение выполнялось непосредственно к сегменту таблицы.

Ожидается ошибка доступа к файлу данных, например:

```
ORA-00376: file ... cannot be read at this time
```

Дополнительно может появиться сообщение `ORA-01110`.

Попробуйте получить данные из вспомогательной таблицы:

```
SELECT *
FROM storage_probe;
```

Операция также должна завершиться ошибкой, поскольку таблица расположена в отключённом пространстве.

После этого выполните запрос к таблице клиентов:

```
SELECT COUNT(*) AS customer_count
FROM customers;
```

Ожидаемый результат:

```
1000
```

Получите несколько записей из таблицы клиентов:

```
SELECT
    customer_id,
    full_name,
    city
FROM customers
WHERE customer_id BETWEEN 1 AND 10;
```

Запрос должен завершиться успешно, поскольку таблица `CUSTOMERS` находится в доступном пространстве `TS_APP_DATA`.

Заполните таблицу:

| Объект              | Табличное пространство | Доступность при OFFLINE |
| ------------------- | ---------------------- | ----------------------- |
| CUSTOMERS           | TS_APP_DATA            |                         |
| ORDERS              | TS_APP_ARCHIVE         |                         |
| STORAGE_PROBE       | TS_APP_ARCHIVE         |                         |
| База данных в целом | —                      |                         |

Необходимо объяснить различие между ограничением операций записи посредством `READ ONLY` и отключением доступа к данным посредством `OFFLINE`.

### **Шаг 30. Возврат табличного пространства в состояние ONLINE**

В административном подключении выполните:

```
ALTER TABLESPACE ts_app_archive
ONLINE;
```

Проверьте состояние:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Проверьте наличие файлов, требующих восстановления:

```
SELECT *
FROM v$recover_file;
```

В исправной учебной базе после использования `OFFLINE NORMAL` не должно возникать необходимости в дополнительном восстановлении отключавшихся файлов.

Подключитесь под пользователем `APP_STORAGE`.

Повторите ранее неуспешный запрос:

```
SELECT
    order_id,
    description
FROM orders
WHERE order_id BETWEEN 1 AND 10
ORDER BY order_id;
```

Проверьте общее количество заказов:

```
SELECT
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders;
```

Проверьте доступность вспомогательной таблицы:

```
SELECT *
FROM storage_probe;
```

Сохраните результаты переходов между состояниями.

```mermaid
stateDiagram-v2
    [*] --> ReadWrite

    ReadWrite --> ReadOnly: ALTER TABLESPACE READ ONLY
    ReadOnly --> ReadWrite: ALTER TABLESPACE READ WRITE

    ReadWrite --> Offline: ALTER TABLESPACE OFFLINE NORMAL
    Offline --> ReadWrite: ALTER TABLESPACE ONLINE

    state "ONLINE / READ WRITE" as ReadWrite
    state "READ ONLY" as ReadOnly
    state "OFFLINE" as Offline
```

По завершении данного этапа пространство `TS_APP_ARCHIVE` должно быть доступно для чтения и записи.

### **Шаг 31. Администрирование временного табличного пространства**

В административном подключении получите сведения о временном пространстве:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_TEMP';
```

Получите информацию о временном файле:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS maximum_mb
FROM dba_temp_files
WHERE tablespace_name = 'TS_APP_TEMP';
```

Увеличьте размер временного файла с 16 МБ до 24 МБ:

```
ALTER DATABASE TEMPFILE
    '/u02/oradata/app_storage/app_temp01.dbf'
RESIZE 24M;
```

Измените параметры автоматического расширения:

```
ALTER DATABASE TEMPFILE
    '/u02/oradata/app_storage/app_temp01.dbf'
AUTOEXTEND ON
NEXT 8M
MAXSIZE 80M;
```

Если текущий размер файла уже превышает 24 МБ, необходимо выбрать согласованный размер, превышающий фактическое значение, а также скорректировать максимальный размер при необходимости.

Проверьте результат:

```
SELECT
    tf.tablespace_name,
    tf.file_name,
    ROUND(tf.bytes / POWER(1024, 2), 2) AS current_mb,
    tf.autoextensible,
    ROUND(tf.maxbytes / POWER(1024, 2), 2) AS maximum_mb,
    ROUND(
        tf.increment_by * ts.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb
FROM dba_temp_files tf
JOIN dba_tablespaces ts
    ON tf.tablespace_name = ts.tablespace_name
WHERE tf.tablespace_name = 'TS_APP_TEMP';
```

Ожидаемые результаты:

| Параметр            | До изменения | После изменения |
| ------------------- | ------------ | --------------- |
| Размер файла        | 16 МБ        | 24 МБ           |
| Максимальный размер | 64 МБ        | 80 МБ           |
| Шаг увеличения      | 4 МБ         | 8 МБ            |
| AUTOEXTEND          | ON           | ON              |

Проверьте, что временное пространство по-прежнему назначено учебному пользователю:

```
SELECT
    username,
    default_tablespace,
    temporary_tablespace
FROM dba_users
WHERE username = 'APP_STORAGE';
```

Операция изменения размера временного файла не должна приводить к изменению назначенного пользователю временного табличного пространства.

### **Шаг 32. Создание вспомогательной таблицы для исследования освобождения пространства**

Подключитесь под пользователем `APP_STORAGE`.

Создайте отдельную таблицу:

```
CREATE TABLE space_reclaim_test (
    id NUMBER NOT NULL,
    payload VARCHAR2(1000)
)
SEGMENT CREATION IMMEDIATE
TABLESPACE ts_app_data;
```

Данная таблица намеренно создаётся без индексов, внешних ключей и LOB-столбцов, чтобы упростить исследование поведения её сегмента.

Добавьте 12 000 записей:

```
INSERT INTO space_reclaim_test (
    id,
    payload
)
SELECT
    LEVEL,
    RPAD(
        'Storage test row ' || LEVEL,
        500,
        'X'
    )
FROM dual
CONNECT BY LEVEL <= 12000;

COMMIT;
```

Проверьте количество записей:

```
SELECT
    COUNT(*) AS row_count,
    SUM(LENGTH(payload)) AS total_characters
FROM space_reclaim_test;
```

Ожидаемые результаты:

| Показатель                              | Значение     |
| --------------------------------------- | ------------ |
| Количество записей                      | 12 000       |
| Длина текстового значения каждой записи | 500 символов |
| Суммарное количество символов           | 6 000 000    |

Получите сведения о сегменте:

```
SELECT
    segment_name,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 3) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'SPACE_RECLAIM_TEST';
```

Получите сведения об экстентах:

```
SELECT
    file_id,
    COUNT(*) AS extent_count,
    SUM(blocks) AS total_blocks,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 3
    ) AS allocated_mb
FROM user_extents
WHERE segment_name = 'SPACE_RECLAIM_TEST'
GROUP BY file_id
ORDER BY file_id;
```

Дополнительно определите количество блоков, содержащих пользовательские записи:

```
SELECT COUNT(*) AS occupied_row_blocks
FROM (
    SELECT DISTINCT
        DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID),
        DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID)
    FROM space_reclaim_test
);
```

Сохраните полученные показатели. Они будут использоваться для сравнения операций удаления данных и освобождения пространства.

### **Шаг 33. Исследование операции DELETE**

Удалите 9000 записей из вспомогательной таблицы:

```
DELETE FROM space_reclaim_test
WHERE id <= 9000;

COMMIT;
```

Проверьте оставшееся количество записей:

```
SELECT
    COUNT(*) AS row_count,
    MIN(id) AS min_id,
    MAX(id) AS max_id
FROM space_reclaim_test;
```

Ожидаемый результат:

| Показатель                    | Значение |
| ----------------------------- | -------- |
| Количество оставшихся записей | 3 000    |
| Минимальный ID                | 9 001    |
| Максимальный ID               | 12 000   |

Повторно получите сведения о сегменте:

```
SELECT
    segment_name,
    ROUND(bytes / POWER(1024, 2), 3) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'SPACE_RECLAIM_TEST';
```

В административном подключении проверьте объём свободного пространства:

```
SELECT
    tablespace_name,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 3
    ) AS free_mb
FROM dba_free_space
WHERE tablespace_name = 'TS_APP_DATA'
GROUP BY tablespace_name;
```

Сравните размер сегмента до и после удаления записей.

| Показатель                                     | До DELETE | После DELETE |
| ---------------------------------------------- | --------- | ------------ |
| Количество записей                             | 12 000    | 3 000        |
| Размер сегмента                                |           |              |
| Количество экстентов                           |           |              |
| Количество выделенных блоков                   |           |              |
| Свободное пространство табличного пространства |           |              |

Ожидается, что количество записей существенно уменьшится, однако размер выделенного сегменту пространства останется прежним или не уменьшится пропорционально количеству удалённых данных.

Команда `DELETE` освобождает место для повторного использования внутри сегмента, но в обычном сценарии не возвращает выделенные экстенты непосредственно табличному пространству.

### **Шаг 34. Исследование освобождения пространства посредством SHRINK SPACE**

Перед выполнением операции проверьте, что табличное пространство использует автоматическое управление пространством сегментов:

```
SELECT
    tablespace_name,
    segment_space_management
FROM user_tablespaces
WHERE tablespace_name = 'TS_APP_DATA';
```

Ожидаемый результат:

```
TS_APP_DATA    AUTO
```

Получите текущие характеристики таблицы:

```
SELECT
    table_name,
    tablespace_name,
    row_movement
FROM user_tables
WHERE table_name = 'SPACE_RECLAIM_TEST';
```

Разрешите перемещение строк внутри сегмента:

```
ALTER TABLE space_reclaim_test
ENABLE ROW MOVEMENT;
```

Выполните предварительное уплотнение сегмента:

```
ALTER TABLE space_reclaim_test
SHRINK SPACE COMPACT;
```

Проверьте размер сегмента:

```
SELECT
    segment_name,
    ROUND(bytes / POWER(1024, 2), 3) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'SPACE_RECLAIM_TEST';
```

На этом этапе Oracle выполняет уплотнение строк, однако операция `COMPACT` откладывает изменение верхней границы использованного пространства и освобождение соответствующей части сегмента.

Завершите процедуру:

```
ALTER TABLE space_reclaim_test
SHRINK SPACE;
```

Повторно получите информацию о сегменте:

```
SELECT
    segment_name,
    ROUND(bytes / POWER(1024, 2), 3) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'SPACE_RECLAIM_TEST';
```

Проверьте сохранность оставшихся записей:

```
SELECT
    COUNT(*) AS row_count,
    MIN(id) AS min_id,
    MAX(id) AS max_id,
    SUM(LENGTH(payload)) AS total_characters
FROM space_reclaim_test;
```

Количество записей должно оставаться равным 3000.

После завершения эксперимента отключите перемещение строк:

```
ALTER TABLE space_reclaim_test
DISABLE ROW MOVEMENT;
```

Составьте сравнительную таблицу:

| Показатель                                     | После DELETE | После SHRINK COMPACT | После SHRINK SPACE |
| ---------------------------------------------- | ------------ | -------------------- | ------------------ |
| Количество записей                             | 3 000        | 3 000                | 3 000              |
| Размер сегмента, МБ                            |              |                      |                    |
| Количество блоков                              |              |                      |                    |
| Количество экстентов                           |              |                      |                    |
| Свободное пространство табличного пространства |              |                      |                    |

Операция `SHRINK SPACE` позволяет уплотнить сегмент и освободить часть неиспользуемого пространства при выполнении необходимых условий. Подробнее механизм описан в разделе [Reclaiming Wasted Space — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e17120/schema003.htm).

Если операция недоступна в используемой редакции, конфигурации или для конкретного типа сегмента, необходимо сохранить сообщение Oracle и объяснить ограничение. Не следует изменять системную конфигурацию ради выполнения данного эксперимента.

### **Шаг 35. Исследование операции TRUNCATE**

Убедитесь, что используется именно вспомогательная таблица `SPACE_RECLAIM_TEST`.

Команда `TRUNCATE` не должна выполняться для основных таблиц `CUSTOMERS` и `ORDERS`.

Зафиксируйте текущее количество записей:

```
SELECT COUNT(*) AS row_count
FROM space_reclaim_test;
```

Получите текущий размер сегмента:

```
SELECT
    segment_name,
    bytes,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'SPACE_RECLAIM_TEST';
```

Очистите вспомогательную таблицу:

```
TRUNCATE TABLE space_reclaim_test
DROP STORAGE;
```

Проверьте количество записей:

```
SELECT COUNT(*) AS row_count
FROM space_reclaim_test;
```

Ожидаемый результат:

```
0
```

Проверьте состояние сегмента:

```
SELECT
    segment_name,
    ROUND(bytes / POWER(1024, 2), 3) AS size_mb,
    blocks,
    extents
FROM user_segments
WHERE segment_name = 'SPACE_RECLAIM_TEST';
```

Проверьте существование таблицы:

```
SELECT
    table_name,
    tablespace_name,
    segment_created
FROM user_tables
WHERE table_name = 'SPACE_RECLAIM_TEST';
```

Необходимо убедиться, что таблица не удалена из базы данных. Очищено только её содержимое.

В административном подключении повторно получите сведения о свободном пространстве:

```
SELECT
    tablespace_name,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 3
    ) AS free_mb
FROM dba_free_space
WHERE tablespace_name = 'TS_APP_DATA'
GROUP BY tablespace_name;
```

Обратите внимание, что `TRUNCATE TABLE ... DROP STORAGE` освобождает большую часть выделенного сегменту пространства, сохраняя необходимые минимальные структуры хранения.

Размер физического файла данных при этом автоматически не уменьшается.

### **Шаг 36. Повторное заполнение вспомогательной таблицы**

Добавьте в очищенную таблицу 100 новых записей:

```
INSERT INTO space_reclaim_test (
    id,
    payload
)
SELECT
    LEVEL,
    RPAD(
        'Final storage test ' || LEVEL,
        500,
        'X'
    )
FROM dual
CONNECT BY LEVEL <= 100;

COMMIT;
```

Проверьте контрольные показатели:

```
SELECT
    COUNT(*) AS row_count,
    MIN(id) AS min_id,
    MAX(id) AS max_id,
    SUM(LENGTH(payload)) AS total_characters
FROM space_reclaim_test;
```

Ожидаемые результаты:

| Показатель                    | Значение |
| ----------------------------- | -------- |
| Количество записей            | 100      |
| Минимальный ID                | 1        |
| Максимальный ID               | 100      |
| Суммарное количество символов | 50 000   |

Сравните размер сегмента после повторного заполнения с размером сегмента на этапе, когда таблица содержала 12 000 записей.

Подготовьте итоговую таблицу эксперимента:

| Этап                             | Количество записей | Размер сегмента | Количество экстентов |
| -------------------------------- | ------------------ | --------------- | -------------------- |
| После первоначального заполнения | 12 000             |                 |                      |
| После DELETE                     | 3 000              |                 |                      |
| После SHRINK COMPACT             | 3 000              |                 |                      |
| После SHRINK SPACE               | 3 000              |                 |                      |
| После TRUNCATE                   | 0                  |                 |                      |
| После повторного заполнения      | 100                |                 |                      |

Таблицу `SPACE_RECLAIM_TEST` необходимо сохранить для третьего задания.

### **Шаг 37. Исследование возможности уменьшения физического файла данных**

В административном подключении получите сведения о размещении экстентов внутри файлов пространства `TS_APP_DATA`:

```
SELECT
    df.file_id,
    df.file_name,
    ROUND(df.bytes / POWER(1024, 2), 2) AS file_size_mb,

    COUNT(e.extent_id) AS extent_count,

    ROUND(
        NVL(SUM(e.bytes), 0)
        / POWER(1024, 2), 2
    ) AS extent_size_mb,

    MAX(
        e.block_id + e.blocks - 1
    ) AS last_extent_block

FROM dba_data_files df

LEFT JOIN dba_extents e
    ON df.file_id = e.file_id

WHERE df.tablespace_name = 'TS_APP_DATA'

GROUP BY
    df.file_id,
    df.file_name,
    df.bytes

ORDER BY df.file_id;
```

Определите, до каких блоков доходят выделенные экстенты в каждом физическом файле.

Необходимо различать общий объём свободного пространства и наличие свободного пространства в конце файла.

Например, файл может иметь размер 48 МБ, из которых 20 МБ свободны. Однако если выделенный экстент расположен около конца файла, уменьшить файл до 28 МБ не получится.

```mermaid
flowchart TB
    A["Файл данных: 48 МБ"]

    A --> B["0–10 МБ: занято"]
    B --> C["10–30 МБ: свободно"]
    C --> D["30–45 МБ: занято"]
    D --> E["45–48 МБ: свободно"]
```

При такой условной структуре файла нельзя уменьшить его размер до 28 МБ без предварительного освобождения или перемещения экстентов, находящихся за указанной границей.

Для уменьшения файла используется команда:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_data01.dbf'
RESIZE 40M;
```

При наличии используемых данных за новой границей файла Oracle может возвратить ошибку:

```
ORA-03297: file contains used data beyond requested RESIZE value
```

В обязательной части задания фактически уменьшать файлы не требуется, поскольку для третьего задания необходимо сохранить установленную конфигурацию.

Необходимо только исследовать возможность уменьшения файлов и объяснить, какие ограничения могут препятствовать данной операции.

Расчёт максимального номера блока занятого экстента является диагностическим ориентиром, а не точным гарантированным минимальным размером файла. Oracle также использует внутренние служебные структуры.

### **Шаг 38. Анализ итогового распределения пространства**

В административном подключении получите сведения обо всех созданных постоянных табличных пространствах.

```
WITH files_info AS (
    SELECT
        tablespace_name,
        COUNT(*) AS file_count,
        SUM(bytes) AS total_bytes,

        SUM(
            CASE
                WHEN autoextensible = 'YES'
                    THEN maxbytes
                ELSE bytes
            END
        ) AS maximum_bytes

    FROM dba_data_files

    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX',
        'TS_APP_ARCHIVE'
    )

    GROUP BY tablespace_name
),

free_info AS (
    SELECT
        tablespace_name,
        SUM(bytes) AS free_bytes,
        MAX(bytes) AS largest_free_extent

    FROM dba_free_space

    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX',
        'TS_APP_ARCHIVE'
    )

    GROUP BY tablespace_name
)

SELECT
    f.tablespace_name,
    f.file_count,

    ROUND(
        f.total_bytes / POWER(1024, 2), 2
    ) AS total_mb,

    ROUND(
        NVL(s.free_bytes, 0)
        / POWER(1024, 2), 2
    ) AS free_mb,

    ROUND(
        (f.total_bytes - NVL(s.free_bytes, 0))
        / POWER(1024, 2), 2
    ) AS used_mb,

    ROUND(
        (f.total_bytes - NVL(s.free_bytes, 0))
        / f.total_bytes * 100, 2
    ) AS used_percent,

    ROUND(
        f.maximum_bytes / POWER(1024, 2), 2
    ) AS maximum_mb,

    ROUND(
        (f.maximum_bytes - f.total_bytes)
        / POWER(1024, 2), 2
    ) AS growth_reserve_mb,

    ROUND(
        NVL(s.largest_free_extent, 0)
        / POWER(1024, 2), 2
    ) AS largest_free_extent_mb

FROM files_info f

LEFT JOIN free_info s
    ON f.tablespace_name = s.tablespace_name

ORDER BY f.tablespace_name;
```

Проанализируйте результаты.

| Показатель                     | TS_APP_DATA | TS_APP_INDEX | TS_APP_ARCHIVE |
| ------------------------------ | ----------- | ------------ | -------------- |
| Количество файлов              |             |              |                |
| Текущий размер                 |             |              |                |
| Занятое пространство           |             |              |                |
| Свободное пространство         |             |              |                |
| Процент заполнения             |             |              |                |
| Максимальный размер            |             |              |                |
| Резерв увеличения              |             |              |                |
| Максимальный свободный экстент |             |              |                |

Дополнительно сравните объёмы пользовательских сегментов:

```
SELECT
    owner,
    tablespace_name,
    segment_type,
    COUNT(*) AS segment_count,
    ROUND(
        SUM(bytes) / POWER(1024, 2), 3
    ) AS allocated_mb
FROM dba_segments
WHERE owner = 'APP_STORAGE'
GROUP BY
    owner,
    tablespace_name,
    segment_type
ORDER BY
    tablespace_name,
    segment_type;
```

Определите, как перемещение таблицы `ORDERS` повлияло на распределение занятого пространства.

### **Шаг 39. Анализ итогового распределения экстентов по физическим файлам**

Получите сведения о размещении экстентов учебного пользователя:

```
SELECT
    e.tablespace_name,
    e.file_id,
    df.file_name,
    e.segment_name,
    e.segment_type,

    COUNT(*) AS extent_count,

    SUM(e.blocks) AS block_count,

    ROUND(
        SUM(e.bytes) / POWER(1024, 2), 3
    ) AS allocated_mb

FROM dba_extents e

JOIN dba_data_files df
    ON e.file_id = df.file_id

WHERE e.owner = 'APP_STORAGE'

GROUP BY
    e.tablespace_name,
    e.file_id,
    df.file_name,
    e.segment_name,
    e.segment_type

ORDER BY
    e.tablespace_name,
    e.file_id,
    e.segment_name;
```

Определите:

- В каких файлах расположены экстенты таблицы `CUSTOMERS`.
- В каких файлах расположены экстенты таблицы `ORDERS`.
- Где размещаются вспомогательные сегменты.
- Используется ли второй файл пространства `TS_APP_DATA`.
- Какой объём выделен индексам.
- Сколько экстентов занимает каждый объект.

Отсутствие пользовательских экстентов во втором файле пространства `TS_APP_DATA` не является ошибкой. Добавление файла предоставляет возможность дальнейшего выделения пространства, но не гарантирует немедленного использования файла существующими объектами.

### **Шаг 40. Проверка итоговых пользовательских квот**

Получите сведения о квотах:

```
SELECT
    username,
    tablespace_name,

    ROUND(
        bytes / POWER(1024, 2), 3
    ) AS used_mb,

    ROUND(
        max_bytes / POWER(1024, 2), 3
    ) AS quota_mb,

    ROUND(
        (max_bytes - bytes)
        / POWER(1024, 2), 3
    ) AS remaining_mb,

    ROUND(
        bytes / NULLIF(max_bytes, 0) * 100, 2
    ) AS quota_used_percent

FROM dba_ts_quotas

WHERE username = 'APP_STORAGE'
  AND max_bytes >= 0

ORDER BY tablespace_name;
```

Ожидаемые значения установленных квот:

| Табличное пространство | Квота  |
| ---------------------- | ------ |
| TS_APP_DATA            | 160 МБ |
| TS_APP_INDEX           | 80 МБ  |
| TS_APP_ARCHIVE         | 48 МБ  |

Дополнительно проверьте настройки пользователя:

```
SELECT
    username,
    account_status,
    default_tablespace,
    temporary_tablespace
FROM dba_users
WHERE username = 'APP_STORAGE';
```

Пространством по умолчанию должно оставаться `TS_APP_DATA`, а временным пространством — `TS_APP_TEMP`.

Перемещение отдельной таблицы в другое пространство не должно изменять постоянное табличное пространство пользователя по умолчанию.

### **Шаг 41. Проверка итогового состояния объектов**

Подключитесь под пользователем `APP_STORAGE`.

Получите сведения обо всех таблицах:

```
SELECT
    table_name,
    tablespace_name,
    segment_created,
    row_movement
FROM user_tables
ORDER BY table_name;
```

Ожидаемое распределение:

| Таблица            | Табличное пространство |
| ------------------ | ---------------------- |
| CUSTOMERS          | TS_APP_DATA            |
| ORDERS             | TS_APP_ARCHIVE         |
| SPACE_RECLAIM_TEST | TS_APP_DATA            |
| STORAGE_PROBE      | TS_APP_ARCHIVE         |

Получите сведения об индексах:

```
SELECT
    index_name,
    table_name,
    tablespace_name,
    status
FROM user_indexes
ORDER BY index_name;
```

Все три основных индекса должны располагаться в `TS_APP_INDEX` и иметь статус `VALID`.

Проверьте количество записей во всех созданных таблицах:

```
SELECT
    'CUSTOMERS' AS table_name,
    COUNT(*) AS row_count
FROM customers

UNION ALL

SELECT
    'ORDERS',
    COUNT(*)
FROM orders

UNION ALL

SELECT
    'STORAGE_PROBE',
    COUNT(*)
FROM storage_probe

UNION ALL

SELECT
    'SPACE_RECLAIM_TEST',
    COUNT(*)
FROM space_reclaim_test;
```

Ожидаемые результаты:

| Таблица            | Количество записей |
| ------------------ | ------------------ |
| CUSTOMERS          | 1 000              |
| ORDERS             | 10 000             |
| STORAGE_PROBE      | 1                  |
| SPACE_RECLAIM_TEST | 100                |

Проверьте сохранность общей суммы заказов:

```
SELECT
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders;
```

Ожидаемая сумма заказов по-прежнему должна составлять 500 050 000.

### **Шаг 42. Проверка возможности выполнения новых транзакций**

Необходимо убедиться, что после всех выполненных административных операций сохраняется возможность работы с основными пользовательскими объектами.

Добавьте контрольного клиента:

```
INSERT INTO customers (
    customer_id,
    full_name,
    email,
    city
)
VALUES (
    1001,
    'Final Storage Test',
    'storage_test@example.com',
    'Chelyabinsk'
);
```

Добавьте связанный заказ:

```
INSERT INTO orders (
    order_id,
    customer_id,
    order_date,
    amount,
    order_status,
    description
)
VALUES (
    10001,
    1001,
    SYSDATE,
    1500,
    'NEW',
    'Final tablespace administration test'
);
```

Проверьте результат:

```
SELECT
    c.customer_id,
    c.full_name,
    o.order_id,
    o.amount,
    o.order_status
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
WHERE c.customer_id = 1001;
```

Измените сумму контрольного заказа:

```
UPDATE orders
SET amount = 2000
WHERE order_id = 10001;
```

Проверьте обновлённое значение:

```
SELECT
    order_id,
    amount
FROM orders
WHERE order_id = 10001;
```

Отмените все изменения текущей контрольной транзакции:

```
ROLLBACK;
```

Проверьте отсутствие контрольных записей:

```
SELECT COUNT(*)
FROM customers
WHERE customer_id = 1001;
```

```
SELECT COUNT(*)
FROM orders
WHERE order_id = 10001;
```

Оба запроса должны возвращать ноль.

Повторно проверьте исходные контрольные показатели.

Данный эксперимент подтверждает работоспособность таблиц, находящихся в различных табличных пространствах, а также возможность использования связанных ограничений и индексов после административных операций.

### **Шаг 43. Подготовка итогового состояния для третьего практического задания**

В административном подключении получите итоговую информацию о созданных пространствах:

```
SELECT
    tablespace_name,
    contents,
    status,
    extent_management,
    allocation_type,
    segment_space_management
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_TEMP',
    'TS_APP_ARCHIVE'
)
ORDER BY tablespace_name;
```

Получите итоговый перечень файлов:

```
SELECT
    'DATAFILE' AS file_type,
    tablespace_name,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_mb
FROM dba_data_files
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE'
)

UNION ALL

SELECT
    'TEMPFILE',
    tablespace_name,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2),
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2)
FROM dba_temp_files
WHERE tablespace_name = 'TS_APP_TEMP'

ORDER BY tablespace_name, file_name;
```

Сформируйте итоговую таблицу состояния.

| Компонент                         | Состояние после задания № 1 | Состояние после задания № 2      |
| --------------------------------- | --------------------------- | -------------------------------- |
| Количество постоянных пространств | 2                           | 3                                |
| Количество временных пространств  | 1                           | 1                                |
| Количество файлов данных          | 2                           | 4                                |
| Количество временных файлов       | 1                           | 1                                |
| Размер app_data01.dbf             | 32 МБ                       | 48 МБ                            |
| Размер app_data02.dbf             | Отсутствует                 | 16 МБ                            |
| Размер app_index01.dbf            | 16 МБ                       | 24 МБ                            |
| Размер app_temp01.dbf             | 16 МБ                       | 24 МБ                            |
| Размер app_archive01.dbf          | Отсутствует                 | Фактический результат AUTOEXTEND |
| Квота TS_APP_DATA                 | 100 МБ                      | 160 МБ                           |
| Квота TS_APP_INDEX                | 48 МБ                       | 80 МБ                            |
| Квота TS_APP_ARCHIVE              | Отсутствует                 | 48 МБ                            |
| Количество таблиц                 | 2                           | 4                                |
| Количество индексов               | 3                           | 3                                |
| Размещение ORDERS                 | TS_APP_DATA                 | TS_APP_ARCHIVE                   |
| Количество клиентов               | 1 000                       | 1 000                            |
| Количество заказов                | 10 000                      | 10 000                           |
| Общая сумма заказов               | 500 050 000                 | 500 050 000                      |

Представленные размеры являются ожидаемыми значениями стандартного сценария. Если Oracle автоматически увеличила отдельные файлы или исходные параметры отличались от предложенных, необходимо зафиксировать фактические значения.

### **Шаг 44. Формирование доказательств фактического выполнения операций**

Третье практическое задание будет посвящено проверке того, что административные операции действительно выполнялись, а не только были описаны в отчёте.

Для последующей проверки необходимо сохранить результаты каждого эксперимента.

| Операция                              | Необходимое подтверждение                           |
| ------------------------------------- | --------------------------------------------------- |
| RESIZE                                | Размер файла до и после выполнения                  |
| AUTOEXTEND OFF                        | Результат запроса с `AUTOEXTENSIBLE = NO`           |
| AUTOEXTEND ON                         | Новые параметры автоматического расширения          |
| ADD DATAFILE                          | Перечень файлов до и после добавления               |
| Фактическое автоматическое расширение | Изменение размера файла без выполнения RESIZE       |
| Изменение квоты                       | Исходное и изменённое значение квоты                |
| Исчерпание квоты                      | Фактическое сообщение об ошибке Oracle              |
| Восстановление квоты                  | Успешное выделение экстента                         |
| MOVE TABLESPACE                       | Изменение размещения таблицы и ROWID                |
| REBUILD                               | Состояние индексов до и после перестроения          |
| Перемещение индекса                   | Промежуточное и окончательное размещение            |
| READ ONLY                             | Состояние пространства и ошибка изменения данных    |
| READ WRITE                            | Успешное выполнение ранее недоступной операции      |
| OFFLINE                               | Состояние пространства и ошибка чтения данных       |
| ONLINE                                | Восстановление доступности таблицы                  |
| DELETE                                | Изменение количества строк и характеристик сегмента |
| SHRINK SPACE                          | Изменение характеристик сегмента                    |
| TRUNCATE                              | Отсутствие записей при сохранении таблицы           |
| Проверка целостности                  | Совпадение контрольных показателей                  |

Необходимо учитывать, что итоговое состояние базы данных не всегда позволяет установить все ранее выполненные операции.

Например, если табличное пространство находится в состоянии `ONLINE`, по одному текущему значению `DBA_TABLESPACES.STATUS` нельзя доказать, что оно ранее переводилось в состояние `OFFLINE`.

Поэтому промежуточные результаты должны сохраняться непосредственно во время выполнения экспериментов.

### **Шаг 45. Формирование итогового отчёта**

Подготовьте отчёт о выполненной практической работе.

Отчёт должен содержать:

1. Описание рабочего окружения.
2. Исходное состояние инфраструктуры.
3. Результаты ручного увеличения файлов.
4. Результаты отключения и включения AUTOEXTEND.
5. Результаты добавления второго файла данных.
6. Результаты изменения параметров пространства индексов.
7. Результаты изменения пользовательских квот.
8. Описание созданного пространства `TS_APP_ARCHIVE`.
9. Результаты экспериментального выделения экстентов.
10. Подтверждение фактического автоматического увеличения файла.
11. Результаты моделирования исчерпания квоты.
12. Результаты восстановления квоты.
13. Результаты перемещения таблицы.
14. Сравнение физических адресов строк.
15. Результаты перестроения индексов.
16. Результаты перемещения индекса между пространствами.
17. Результаты экспериментов с READ ONLY и READ WRITE.
18. Результаты экспериментов с OFFLINE и ONLINE.
19. Результаты изменения временного файла.
20. Результаты исследования DELETE, SHRINK SPACE и TRUNCATE.
21. Анализ возможностей уменьшения физических файлов.
22. Итоговое распределение пространства.
23. Итоговое использование пользовательских квот.
24. Результаты проверки сохранности пользовательских данных.
25. Описание возникших ошибок и способов их устранения.
26. Итоговый вывод.

Зафиксируйте дату и время завершения работы:

```
SELECT
    TO_CHAR(
        SYSDATE,
        'YYYY-MM-DD HH24:MI:SS'
    ) AS completion_time
FROM dual;
```

Завершите журналирование административной и пользовательской сессий:

```
SPOOL OFF
```

К отчёту необходимо приложить SQL-скрипты, журналы выполнения и фактические результаты диагностических запросов.

**Все созданные табличные пространства, файлы данных, пользовательские таблицы, индексы и выделенные вспомогательным объектам экстенты необходимо сохранить для третьего практического задания.**

## **4. Подсказки по ключевым частям**

### **4.1. Различие между RESIZE, AUTOEXTEND и ADD DATAFILE**

Oracle предоставляет несколько различных механизмов расширения пространства хранения.

| Операция         | Назначение                         | Результат                                                         |
| ---------------- | ---------------------------------- | ----------------------------------------------------------------- |
| RESIZE           | Ручное изменение размера файла     | Изменяется существующий файл                                      |
| AUTOEXTEND       | Автоматическое увеличение файла    | Oracle увеличивает файл при необходимости                         |
| ADD DATAFILE     | Добавление дополнительного файла   | Увеличивается количество файлов пространства                      |
| ALTER USER QUOTA | Изменение ограничения пользователя | Изменяется допустимый объём выделяемого пользователю пространства |

Например, имеется табличное пространство с одним файлом размером 32 МБ.

Команда:

```
ALTER DATABASE DATAFILE
    '/u02/oradata/app_storage/app_data01.dbf'
RESIZE 48M;
```

увеличивает существующий файл до 48 МБ.

Команда:

```
ALTER TABLESPACE ts_app_data
ADD DATAFILE
    '/u02/oradata/app_storage/app_data02.dbf'
SIZE 16M;
```

добавляет новый файл размером 16 МБ.

В результате обеих операций суммарный размер пространства составит 64 МБ.

Однако логическая структура файлов будет различаться от ситуации, в которой один файл был увеличен до 64 МБ.

### **4.2. Уровни ограничений при выделении пространства**

При добавлении данных Oracle должна учитывать несколько независимых ограничений.

Приведённая схема отражает упрощённую модель принятия решений при необходимости выделения дополнительного пространства.

Необходимо разграничивать:

- Свободные блоки внутри сегмента.
- Свободные экстенты табличного пространства.
- Пользовательские квоты.
- Максимальные размеры физических файлов.
- Свободное пространство файловой системы.

Увеличение одного из ограничений не устраняет автоматически остальные ограничения.

### **4.3. Различие между текущим и максимальным размером пространства**

Рассмотрим файл со следующими параметрами:

```
SIZE 48M
AUTOEXTEND ON
NEXT 16M
MAXSIZE 160M
```

В данном случае Oracle первоначально использует файл размером 48 МБ, который может автоматически увеличиваться до 160 МБ.

Потенциальный резерв роста составляет:

```
160 - 48 = 112 МБ
```

Однако эти 112 МБ не обязательно уже выделены на физическом накопителе.

При отсутствии достаточного свободного пространства файловой системы автоматическое увеличение может завершиться ошибкой задолго до достижения `MAXSIZE`.

Поэтому контроль параметра `MAXSIZE` необходимо сочетать с контролем свободного места средствами операционной системы.

### **4.4. Назначение ALLOCATE EXTENT**

Команда:

```
ALTER TABLE storage_probe
ALLOCATE EXTENT (SIZE 1M);
```

позволяет явно выделить дополнительное пространство сегменту таблицы.

При использовании пространства с фиксированным размером экстента 1 МБ данный подход позволяет исследовать работу механизмов хранения без генерации сотен тысяч пользовательских записей.

Необходимо учитывать, что выделение экстента является административной DDL-операцией.

Даже если таблица содержит всего одну запись, ей может быть выделено несколько мегабайт пространства.

Выполнение `ROLLBACK` не отменяет успешно завершённые DDL-команды и не освобождает выделенные таким способом экстенты.

### **4.5. Различие между исчерпанием квоты и исчерпанием пространства**

Рассмотрим две ситуации.

**Ситуация 1. Исчерпана квота пользователя.**

| Показатель              | Значение |
| ----------------------- | -------- |
| Свободное пространство  | 50 МБ    |
| Квота пользователя      | 12 МБ    |
| Выделено пользователю   | 12 МБ    |
| Требуется дополнительно | 1 МБ     |

Несмотря на наличие свободного пространства, пользователь не может выделить дополнительный экстент.

Для устранения проблемы администратор может увеличить квоту:

```
ALTER USER app_storage
QUOTA 48M ON ts_app_archive;
```

**Ситуация 2. Исчерпано пространство.**

| Показатель             | Значение |
| ---------------------- | -------- |
| Свободное пространство | 0 МБ     |
| Квота пользователя     | 48 МБ    |
| Выделено пользователю  | 12 МБ    |
| AUTOEXTEND             | OFF      |

В данной ситуации увеличение пользовательской квоты не устранит проблему.

Необходимо рассмотреть увеличение файла, включение автоматического расширения, добавление файла либо освобождение неиспользуемого пространства.

### **4.6. Назначение ALTER TABLE MOVE**

При выполнении команды:

```
ALTER TABLE orders
MOVE TABLESPACE ts_app_archive;
```

Oracle перемещает данные обычной heap-таблицы в новый сегмент целевого пространства.

При этом сохраняются:

- Имя таблицы.
- Владелец таблицы.
- Структура столбцов.
- Пользовательские записи.
- Определения ограничений.

Изменяются:

- Табличное пространство сегмента.
- Физическое расположение данных.
- Физические адреса строк.
- Идентификатор физического объекта хранения.
- Распределение экстентов.

Для перемещения необходимо предусмотреть достаточное пространство в целевом табличном пространстве, поскольку новый сегмент должен быть сформирован до завершения операции.

### **4.7. Причины необходимости перестроения индексов**

Обычный B-tree индекс содержит индексируемые значения и ссылки на соответствующие строки таблицы.

После перемещения heap-таблицы физические адреса строк изменяются.

В Oracle Database 11g обычная операция `ALTER TABLE MOVE` приводит к тому, что соответствующие индексы становятся непригодными для использования до их перестроения.

Для восстановления работоспособности индекса используется:

```
ALTER INDEX pk_orders
REBUILD;
```

Для перестроения с явным указанием пространства:

```
ALTER INDEX pk_orders
REBUILD TABLESPACE ts_app_index;
```

Во втором случае Oracle также получает указание, где необходимо разместить результирующий сегмент индекса.

В более поздних версиях Oracle существуют дополнительные возможности перемещения таблиц с сохранением доступности индексов, но они не используются в данном задании для обеспечения совместимости с Oracle Database 11g.

### **4.8. Различие между READ ONLY и OFFLINE**

| Характеристика                                 | ONLINE / READ WRITE | READ ONLY  | OFFLINE |
| ---------------------------------------------- | ------------------- | ---------- | ------- |
| Чтение данных таблицы                          | Да                  | Да         | Нет     |
| Изменение данных таблицы                       | Да                  | Нет        | Нет     |
| Доступность файлов данных для обычных операций | Да                  | Для чтения | Нет     |
| Возможность использования для статичных данных | Да                  | Да         | Нет     |
| Временное отключение объектов                  | Нет                 | Нет        | Да      |
| Требуется остановка всей базы                  | Нет                 | Нет        | Нет     |

Режим `READ ONLY` может использоваться для хранения исторических данных, которые не должны изменяться.

Состояние `OFFLINE` применяется для временного отключения табличного пространства, например при выполнении отдельных административных операций.

При этом необходимо учитывать, что отдельные операции с метаданными, расположенными в словаре данных, могут оставаться доступными даже при отключении соответствующих пользовательских файлов.

### **4.9. Различие между OFFLINE NORMAL и OFFLINE IMMEDIATE**

Oracle поддерживает несколько вариантов отключения постоянных табличных пространств.

| Вариант           | Назначение                                                     |
| ----------------- | -------------------------------------------------------------- |
| OFFLINE NORMAL    | Корректное отключение с выполнением контрольной точки          |
| OFFLINE TEMPORARY | Отключение с учётом доступности отдельных файлов               |
| OFFLINE IMMEDIATE | Немедленное отключение без обычной процедуры контрольной точки |

После использования `OFFLINE IMMEDIATE` может потребоваться восстановление файлов перед возвращением пространства в состояние `ONLINE`.

Для учебной работы используется безопасный штатный вариант:

```
ALTER TABLESPACE ts_app_archive
OFFLINE NORMAL;
```

После выполнения необходимых проверок пространство возвращается в рабочее состояние:

```
ALTER TABLESPACE ts_app_archive
ONLINE;
```

Дополнительные варианты отключения не следует применять к рабочим пространствам без понимания требований к восстановлению.

### **4.10. Различие между DELETE, TRUNCATE, SHRINK SPACE и RESIZE**

| Характеристика                      | DELETE     | TRUNCATE DROP STORAGE              | SHRINK SPACE   | RESIZE                                              |
| ----------------------------------- | ---------- | ---------------------------------- | -------------- | --------------------------------------------------- |
| Основной объект операции            | Строки     | Таблица                            | Сегмент        | Физический файл                                     |
| Удаление пользовательских записей   | Да         | Да                                 | Нет            | Нет                                                 |
| Возможность выборочного удаления    | Да         | Нет                                | Не применяется | Не применяется                                      |
| Возможность ROLLBACK самой операции | До COMMIT  | Нет                                | Нет            | Нет                                                 |
| Освобождение экстентов              | Обычно нет | Да, с учётом минимального хранения | Возможно       | Не предназначено для освобождения занятых экстентов |
| Уменьшение размера сегмента         | Обычно нет | Обычно да                          | Возможно       | Нет                                                 |
| Уменьшение физического файла        | Нет        | Нет                                | Нет            | Да                                                  |

Последовательность освобождения пространства может выглядеть следующим образом:

Необходимо понимать, что освобождение пространства внутри сегмента, освобождение экстентов и освобождение места на физическом накопителе являются разными операциями.

### **4.11. Понятие High Water Mark**

High Water Mark (HWM) представляет собой верхнюю границу области сегмента, до которой Oracle ранее использовала блоки.

После удаления большого количества строк посредством `DELETE` данная граница необязательно уменьшается.

Рассмотрим условное состояние сегмента:

Операция `SHRINK SPACE` позволяет перемещать строки, уплотнять сегмент, изменять HWM и при наличии соответствующих условий освобождать часть ранее выделенных экстентов.

Операция `SHRINK SPACE COMPACT` выполняет уплотнение, но откладывает заключительный этап освобождения пространства.

### **4.12. Почему уменьшение сегмента не уменьшает размер файла**

Рассмотрим пример:

| Показатель                        | До SHRINK SPACE | После SHRINK SPACE |
| --------------------------------- | --------------- | ------------------ |
| Размер файла данных               | 48 МБ           | 48 МБ              |
| Размер пользовательского сегмента | 12 МБ           | 3 МБ               |
| Свободное пространство файла      | 30 МБ           | 39 МБ              |

После уменьшения сегмента Oracle получает дополнительное свободное пространство внутри уже существующего файла данных.

Однако операционная система продолжает учитывать файл размером 48 МБ.

Для фактического уменьшения файла необходимо выполнить соответствующую команду `RESIZE`, предварительно убедившись в отсутствии используемых блоков за новой границей файла.

### **4.13. Администрирование временных файлов**

Для постоянного файла используются команды вида:

```
ALTER DATABASE DATAFILE
    '/path/to/datafile.dbf'
RESIZE 48M;
```

Для временного файла:

```
ALTER DATABASE TEMPFILE
    '/path/to/tempfile.dbf'
RESIZE 24M;
```

Необходимо использовать правильный тип файла.

Информация о постоянных файлах содержится в `DBA_DATA_FILES`, а о временных — в `DBA_TEMP_FILES`.

При необходимости временное пространство также можно расширить добавлением дополнительного файла:

```
ALTER TABLESPACE ts_app_temp
ADD TEMPFILE
    '/u02/oradata/app_storage/app_temp02.dbf'
SIZE 8M
AUTOEXTEND ON
NEXT 4M
MAXSIZE 32M;
```

Данная команда приведена для самостоятельного изучения. Добавлять второй временный файл в обязательной части текущего задания не требуется.

### **4.14. Особенности выполнения DDL-команд**

К DDL-командам, использованным в задании, относятся:

```
CREATE TABLESPACE
ALTER TABLESPACE
ALTER DATABASE
ALTER USER
ALTER TABLE
ALTER INDEX
TRUNCATE TABLE
```

Oracle обычно выполняет неявное подтверждение транзакции перед синтаксически корректной DDL-операцией и после её успешного завершения.

Поэтому следующая последовательность команд не позволяет отменить перемещение таблицы:

```
ALTER TABLE orders
MOVE TABLESPACE ts_app_archive;

ROLLBACK;
```

Для возврата таблицы в предыдущее пространство потребуется отдельная административная операция перемещения и соответствующее перестроение индексов.

По этой причине перед выполнением DDL-команд необходимо анализировать их последствия, доступность резервных копий и возможность восстановления исходной конфигурации.

### **4.15. Использование словаря данных для диагностики**

| Представление      | Назначение                                  |
| ------------------ | ------------------------------------------- |
| `DBA_TABLESPACES`  | Состояние и характеристики пространств      |
| `DBA_DATA_FILES`   | Размеры и настройки физических файлов       |
| `DBA_TEMP_FILES`   | Характеристики временных файлов             |
| `DBA_FREE_SPACE`   | Свободные экстенты                          |
| `DBA_SEGMENTS`     | Выделенное объектам пространство            |
| `DBA_EXTENTS`      | Физическое размещение экстентов             |
| `DBA_TS_QUOTAS`    | Использование пользовательских квот         |
| `DBA_USERS`        | Настройки пользователей                     |
| `USER_TABLES`      | Размещение пользовательских таблиц          |
| `USER_INDEXES`     | Размещение и состояние индексов             |
| `USER_OBJECTS`     | Идентификаторы и состояние объектов         |
| `USER_CONSTRAINTS` | Состояние ограничений                       |
| `V$RECOVER_FILE`   | Сведения о файлах, требующих восстановления |

Необходимо использовать несколько представлений совместно, поскольку ни одно из них не содержит полной информации обо всех уровнях организации хранения.

### **4.16. Распространённые ошибки при выполнении задания**

| Ошибка    | Возможная причина                                    | Рекомендуемое действие                         |
| --------- | ---------------------------------------------------- | ---------------------------------------------- |
| ORA-01031 | Недостаточно привилегий                              | Проверить текущего пользователя                |
| ORA-01536 | Исчерпана пользовательская квота                     | Проверить DBA_TS_QUOTAS                        |
| ORA-01950 | Отсутствует необходимая квота                        | Проверить полномочия на выделение пространства |
| ORA-01653 | Невозможно расширить сегмент таблицы                 | Проверить свободное пространство и AUTOEXTEND  |
| ORA-01654 | Невозможно расширить индекс                          | Проверить пространство индексов                |
| ORA-01652 | Невозможно расширить временный сегмент               | Проверить пространство, указанное в сообщении  |
| ORA-03297 | Используемые блоки находятся за новой границей файла | Пересмотреть размер RESIZE                     |
| ORA-03214 | Размер файла меньше допустимого минимума             | Увеличить запрашиваемый размер                 |
| ORA-01502 | Индекс находится в состоянии UNUSABLE                | Выполнить REBUILD                              |
| ORA-00372 | Файл недоступен для изменения                        | Проверить режим READ ONLY                      |
| ORA-00376 | Файл недоступен для чтения                           | Проверить состояние OFFLINE                    |
| ORA-10636 | Не разрешено перемещение строк                       | Проверить ENABLE ROW MOVEMENT                  |
| ORA-10635 | Недопустимый тип сегмента для SHRINK                 | Проверить ограничения операции                 |
| ORA-00054 | Объект занят другой операцией                        | Проверить наличие конфликтующих транзакций     |
| ORA-00955 | Объект с таким именем уже существует                 | Проверить результаты предыдущих запусков       |
| ORA-27040 | Не удалось создать физический файл                   | Проверить каталог и права доступа              |

Ошибки, специально моделируемые в рамках задания, должны быть сохранены в отчёте вместе с командами, которые их вызвали, и результатами последующего устранения.

## **5. Что проверить перед отправкой (чек-лист)**

### **Подготовка рабочего окружения**

- Используется база данных из предыдущего практического задания.
- Проверено имя экземпляра Oracle.
- Проверен DBID базы данных.
- Проверено доступное дисковое пространство.
- Проверено исходное состояние табличных пространств.
- Проверено исходное состояние пользовательских объектов.
- Зафиксированы исходные контрольные показатели данных.
- Организовано журналирование административных и пользовательских операций.

### **Управление физическими файлами**

- Увеличен размер первого файла TS_APP_DATA.
- Выполнено отключение AUTOEXTEND.
- Зафиксировано состояние файла с отключённым AUTOEXTEND.
- Выполнено повторное включение AUTOEXTEND.
- Изменён шаг автоматического расширения.
- Изменён максимальный размер файла.
- Добавлен второй файл данных.
- Увеличен размер файла пространства индексов.
- Изменены параметры автоматического расширения пространства индексов.
- Увеличен размер временного файла.
- Изменены параметры автоматического расширения временного файла.

### **Управление квотами и экспериментальное выделение пространства**

- Увеличена квота TS_APP_DATA.
- Увеличена квота TS_APP_INDEX.
- Создано пространство TS_APP_ARCHIVE.
- Назначена квота для нового пространства.
- Создана таблица STORAGE_PROBE.
- Выполнено ручное выделение экстентов.
- Подтверждено фактическое автоматическое расширение файла.
- Смоделировано исчерпание пользовательской квоты.
- Получено фактическое сообщение Oracle об ошибке.
- Исследовано поведение пользователя при нулевой квоте.
- Восстановлена необходимая квота.
- Подтверждено успешное выделение пространства после устранения ошибки.

### **Перемещение объектов**

- Зафиксировано исходное расположение таблицы ORDERS.
- Зафиксированы исходные ROWID.
- Таблица ORDERS перемещена в TS_APP_ARCHIVE.
- Проверено новое расположение сегмента.
- Получены новые значения ROWID.
- Выполнено сравнение OBJECT_ID и DATA_OBJECT_ID.
- Исследовано состояние индексов после перемещения.
- Выполнено перестроение индексов.
- Выполнено перемещение дополнительного индекса.
- Дополнительный индекс возвращён в TS_APP_INDEX.
- Проверена целостность пользовательских данных.

### **Управление доступностью табличных пространств**

- Пространство TS_APP_ARCHIVE переведено в READ ONLY.
- Проверена возможность чтения данных.
- Получена ошибка изменения данных.
- Проверена доступность объектов другого пространства.
- Пространство возвращено в READ WRITE.
- Проверена возможность изменения данных.
- Пространство переведено в OFFLINE NORMAL.
- Получена ошибка чтения отключённых данных.
- Проверена доступность других объектов.
- Пространство возвращено в ONLINE.
- Проверено отсутствие необходимости дополнительного восстановления файлов.

### **Исследование освобождения пространства**

- Создана таблица SPACE_RECLAIM_TEST.
- Добавлено 12 000 записей.
- Зафиксирован первоначальный размер сегмента.
- Удалено 9000 записей посредством DELETE.
- Исследован размер сегмента после DELETE.
- Выполнено ENABLE ROW MOVEMENT.
- Исследована операция SHRINK SPACE COMPACT.
- Выполнена операция SHRINK SPACE либо зафиксировано обоснованное ограничение.
- Проверена сохранность оставшихся 3000 записей.
- Выполнена операция TRUNCATE.
- Исследовано освобождение пространства.
- Повторно добавлено 100 записей.
- Исследована возможность уменьшения физического файла.

### **Завершение работы**

- Получено итоговое распределение сегментов.
- Получено итоговое распределение экстентов по файлам.
- Проверено использование пользовательских квот.
- Все необходимые табличные пространства находятся в рабочем состоянии.
- Все основные индексы имеют статус VALID.
- Сохранено 1000 клиентов.
- Сохранено 10 000 заказов.
- Общая сумма заказов осталась неизменной.
- Проверена возможность выполнения новых транзакций.
- Сохранены промежуточные результаты экспериментов.
- Сформирован итоговый отчёт.
- Приложены SQL-скрипты и журналы.
- Подготовлены ответы на вопросы для рефлексии.
- Все объекты сохранены для выполнения третьего практического задания.

## **6. Советы по улучшению работы**

### **6.1. Разделение административных операций на отдельные скрипты**

Рекомендуется организовать работу таким образом, чтобы каждую административную операцию можно было исследовать отдельно.

Пример структуры проекта:

```
oracle_tablespaces_practice_02/
│
├── 01_check_environment.sql
├── 02_initial_state.sql
├── 03_resize_datafiles.sql
├── 04_configure_autoextend.sql
├── 05_add_datafile.sql
├── 06_modify_quotas.sql
├── 07_create_archive_tablespace.sql
├── 08_test_autoextend.sql
├── 09_test_quota.sql
├── 10_move_table.sql
├── 11_rebuild_indexes.sql
├── 12_move_index.sql
├── 13_test_read_only.sql
├── 14_test_offline.sql
├── 15_modify_tempfile.sql
├── 16_reclaim_storage.sql
├── 17_final_validation.sql
│
├── results/
│   ├── initial_state.log
│   ├── tablespaces_admin.log
│   ├── tablespaces_user.log
│   ├── quota_errors.log
│   ├── object_movement.log
│   ├── space_reclaim.log
│   └── final_state.log
│
├── changes.md
└── report.md
```

Не следует автоматически запускать все скрипты без проверки текущего состояния. Некоторые команды создают объекты, изменяют конфигурацию или намеренно вызывают ошибки.

Повторное выполнение отдельного скрипта может потребовать адаптации команд.

### **6.2. Ведение журнала административных изменений**

Рекомендуется создать отдельный файл `changes.md`, содержащий перечень выполненных операций.

Пример:

```
# Журнал административных изменений

## Операция 01

Дата и время:

Объект: TS_APP_DATA

Операция: RESIZE

Исходный размер: 32 МБ

Новый размер: 48 МБ

SQL-команда:

Результат выполнения:

Диагностический запрос:

## Операция 02

Дата и время:

Объект: TS_APP_DATA

Операция: AUTOEXTEND OFF

Исходное состояние: YES

Новое состояние: NO

Результат выполнения:

Диагностический запрос:
```

Для каждой значимой операции рекомендуется фиксировать состояние до изменения, выполненную команду, результат операции и состояние после изменения.

Данный подход соответствует практике ведения журнала изменений инфраструктуры.

### **6.3. Создание универсального запроса для мониторинга файлов**

Подготовьте запрос, который будет выявлять файлы, приближающиеся к установленному максимальному размеру.

```
SELECT
    tablespace_name,
    file_name,

    ROUND(bytes / POWER(1024, 2), 2)
        AS current_mb,

    ROUND(maxbytes / POWER(1024, 2), 2)
        AS maximum_mb,

    ROUND(
        bytes / NULLIF(maxbytes, 0) * 100,
        2
    ) AS maximum_used_percent,

    CASE

        WHEN bytes >= maxbytes
            THEN 'MAXIMUM_REACHED'

        WHEN bytes / NULLIF(maxbytes, 0) >= 0.9
            THEN 'CRITICAL'

        WHEN bytes / NULLIF(maxbytes, 0) >= 0.75
            THEN 'WARNING'

        ELSE 'NORMAL'

    END AS file_status

FROM dba_data_files

WHERE autoextensible = 'YES'
  AND tablespace_name IN (
      'TS_APP_DATA',
      'TS_APP_INDEX',
      'TS_APP_ARCHIVE'
  )

ORDER BY maximum_used_percent DESC;
```

Указанный запрос характеризует приближение текущего размера файла к максимальному разрешённому размеру, но не показывает фактический процент заполнения файла пользовательскими данными.

Для полноценного мониторинга его необходимо дополнить анализом `DBA_FREE_SPACE` и состояния физического накопителя.

### **6.4. Создание запроса для мониторинга пользовательских квот**

Разработайте запрос, автоматически определяющий степень использования пользовательских квот.

```
SELECT
    username,
    tablespace_name,

    ROUND(bytes / POWER(1024, 2), 2)
        AS used_mb,

    ROUND(max_bytes / POWER(1024, 2), 2)
        AS quota_mb,

    ROUND(
        bytes / NULLIF(max_bytes, 0) * 100,
        2
    ) AS used_percent,

    CASE

        WHEN max_bytes = -1
            THEN 'UNLIMITED'

        WHEN max_bytes = 0
            THEN 'NO_QUOTA'

        WHEN bytes >= max_bytes
            THEN 'QUOTA_EXCEEDED'

        WHEN bytes / NULLIF(max_bytes, 0) >= 0.9
            THEN 'CRITICAL'

        WHEN bytes / NULLIF(max_bytes, 0) >= 0.75
            THEN 'WARNING'

        ELSE 'NORMAL'

    END AS quota_status

FROM dba_ts_quotas

WHERE username = 'APP_STORAGE'

ORDER BY tablespace_name;
```

Подготовленный запрос можно сохранить для использования в третьем практическом задании.

Пороговые значения 75% и 90% являются учебными примерами. В реальной инфраструктуре они должны определяться требованиями эксплуатации.

### **6.5. Автоматизированное выявление недоступных объектов**

Подготовьте запрос, выявляющий пользовательские индексы, требующие внимания администратора:

```
SELECT
    owner,
    index_name,
    table_name,
    tablespace_name,
    status
FROM dba_indexes
WHERE owner = 'APP_STORAGE'
  AND status <> 'VALID';
```

Подготовьте запрос для контроля состояния постоянных учебных пространств:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE'
)
AND status <> 'ONLINE';
```

В итоговом состоянии оба запроса должны возвращать пустой результат.

### **6.6. Проверка соблюдения архитектуры размещения объектов**

Разработайте запрос, позволяющий сравнить ожидаемое размещение таблиц с фактическим.

```
WITH expected_placement AS (

    SELECT
        'CUSTOMERS' AS table_name,
        'TS_APP_DATA' AS expected_tablespace
    FROM dual

    UNION ALL

    SELECT
        'ORDERS',
        'TS_APP_ARCHIVE'
    FROM dual

    UNION ALL

    SELECT
        'STORAGE_PROBE',
        'TS_APP_ARCHIVE'
    FROM dual

    UNION ALL

    SELECT
        'SPACE_RECLAIM_TEST',
        'TS_APP_DATA'
    FROM dual
)

SELECT
    e.table_name,
    e.expected_tablespace,
    t.tablespace_name AS actual_tablespace,

    CASE
        WHEN t.table_name IS NULL
            THEN 'OBJECT_NOT_FOUND'

        WHEN t.tablespace_name = e.expected_tablespace
            THEN 'CORRECT'

        ELSE 'INCORRECT'

    END AS placement_status

FROM expected_placement e

LEFT JOIN dba_tables t
    ON t.table_name = e.table_name
   AND t.owner = 'APP_STORAGE'

ORDER BY e.table_name;
```

Ожидаемый результат — статус `CORRECT` для всех четырёх таблиц.

Данный запрос позволяет обнаружить не только неправильное размещение объектов, но и отсутствие обязательной таблицы.

### **6.7. Расчёт эффективности освобождения пространства**

На основании результатов эксперимента с `SPACE_RECLAIM_TEST` рассчитайте процент освобождённого пространства.

Используйте формулу:

\\[ R = \frac{S\_{before} - S\_{after}}{S\_{before}} \times 100\\% \\]

где:

- \\(R\\) — процент освобождённого пространства;
- \\(S\_{before}\\) — размер сегмента до операции;
- \\(S\_{after}\\) — размер сегмента после операции.

Пример:

```
Размер сегмента после DELETE: 8 МБ
Размер сегмента после SHRINK SPACE: 2 МБ

Освобождено: 8 - 2 = 6 МБ

Процент освобождения: 6 / 8 × 100 = 75%
```

Подготовьте сравнительную таблицу эффективности операций.

| Операция             | Размер до | Размер после | Освобождено | Процент |
| -------------------- | --------- | ------------ | ----------- | ------- |
| DELETE               |           |              |             |         |
| SHRINK SPACE COMPACT |           |              |             |         |
| SHRINK SPACE         |           |              |             |         |
| TRUNCATE             |           |              |             |         |

Необходимо рассчитывать именно изменение выделенного сегменту пространства, а не изменение размера физического файла данных.

### **6.8. Использование статистики объектов**

После перемещения таблицы или существенного изменения количества записей может потребоваться обновление статистики, используемой оптимизатором Oracle.

В качестве дополнительного исследования под пользователем `APP_STORAGE` можно выполнить:

```
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(
        ownname => USER,
        tabname => 'ORDERS',
        cascade => TRUE
    );
END;
/
```

Получите информацию о статистике:

```
SELECT
    table_name,
    num_rows,
    blocks,
    avg_row_len,
    last_analyzed
FROM user_tables
WHERE table_name = 'ORDERS';
```

Сравните значения статистики с результатами фактических запросов.

Необходимо учитывать, что `NUM_ROWS` в представлении `USER_TABLES` не является результатом непосредственного подсчёта строк в текущий момент. Это статистическое значение, которое может быть устаревшим.

Для подтверждения фактического количества записей необходимо использовать:

```
SELECT COUNT(*)
FROM orders;
```

### **6.9. Подготовка регламента изменения табличных пространств**

На основании выполненной работы разработайте краткий регламент административных изменений.

Регламент должен учитывать, что успешное выполнение DDL-команды не гарантирует отсутствия побочных эффектов.

Например, успешное перемещение таблицы может привести к необходимости перестроения её индексов.

### **6.10. Планирование дальнейшего роста инфраструктуры**

После изменения параметров стандартная учебная инфраструктура имеет следующие ограничения.

| Файл              | Максимальный размер |
| ----------------- | ------------------- |
| app_data01.dbf    | 160 МБ              |
| app_data02.dbf    | 64 МБ               |
| app_index01.dbf   | 96 МБ               |
| app_archive01.dbf | 64 МБ               |
| app_temp01.dbf    | 80 МБ               |
| Итого             | 464 МБ              |

Для сравнения, в первой практической работе максимальный суммарный размер созданных файлов составлял 256 МБ.

Определите:

- На сколько увеличился максимально допустимый объём файлов.
- Какой объём уже фактически выделен.
- Какой резерв роста остаётся.
- Какие пользовательские квоты ограничивают использование пространства.
- Какой объём свободного места необходимо предусмотреть на накопителе.
- При каких условиях потребуется добавление новых файлов.

Максимальный размер файлов не является гарантией их дальнейшего увеличения. Необходимо учитывать возможности файловой системы, ограничения инфраструктуры и дополнительное пространство, необходимое для работы Oracle Database.

## **7. Вопросы для рефлексии (на подумать)**

**1. Почему увеличение пользовательской квоты не всегда позволяет устранить ошибку выделения нового экстента, даже если администратор назначил пользователю значительно больший объём пространства?**

Рассмотрите текущий размер файлов данных, настройки AUTOEXTEND, максимальные размеры файлов, доступность физических накопителей, размеры свободных экстентов и пользовательские ограничения.

Объясните, каким образом администратор должен определить, на каком именно уровне возникло ограничение.

**2. Почему после перемещения таблицы между табличными пространствами в Oracle Database 11g может потребоваться перестроение индексов, несмотря на то что структура таблицы и содержащиеся в ней данные не изменились?**

Рассмотрите физическую организацию heap-таблиц, идентификаторы объектов, назначение ROWID, структуру B-tree индекса и различие между логическим объектом и физическим сегментом.

Объясните, почему использование ROWID в качестве постоянного идентификатора записи может создавать проблемы при выполнении административных операций.

**3. Представьте, что организация хранит исторические данные за предыдущие десять лет. Эти данные необходимо регулярно читать, но запрещено изменять. Какой механизм управления табличными пространствами необходимо использовать?**

Сравните режимы `READ ONLY`, `READ WRITE` и `OFFLINE`. Рассмотрите доступность объектов, возможность выполнения запросов, защиту данных от изменения, особенности резервного копирования и необходимость последующего обслуживания.

Объясните, почему отключение табличного пространства не является подходящим решением для данной ситуации.

**4. Почему удаление 9000 из 12 000 записей посредством DELETE может не привести ни к уменьшению размера сегмента, ни к уменьшению размера физического файла?**

Рассмотрите особенности выделения экстентов, свободное пространство внутри блоков, High Water Mark, механизмы повторного использования пространства, операции SHRINK SPACE и RESIZE.

Предложите последовательность действий для ситуации, когда организации необходимо не только удалить данные, но и фактически освободить место на физическом накопителе.

**5. Администратор утверждает, что переводил табличное пространство в READ ONLY, отключал его, изменял пользовательские квоты, перемещал таблицы и перестраивал индексы. Однако в текущий момент все объекты доступны, а конфигурация выглядит корректно. Можно ли установить факт выполнения всех перечисленных операций исключительно по текущему состоянию словаря данных Oracle?**

Рассмотрите различия между текущим состоянием объекта и историей административных изменений, использование журналов SQL\*Plus, представлений словаря данных, диагностических журналов Oracle и механизмов аудита.

Определите, какие операции оставляют проверяемые изменения в текущей конфигурации, а для каких необходимо заранее организовывать сохранение промежуточных результатов или аудит.

## **8. Официальная документация для самостоятельного изучения**

| Документация                                                                                                                                                        | Содержание                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [ALTER TABLESPACE — Oracle Database 11g](https://docs.oracle.com/html/E26088_01/statements_3002.htm)                                                                | Изменение параметров и состояний табличных пространств |
| [Managing Tablespaces — Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tablespaces.html)                             | Управление табличными пространствами                   |
| [Managing Data Files and Temp Files — Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-data-files-and-temp-files.html) | Управление файлами данных и временными файлами         |
| [ALTER TABLE — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e17118/statements_3001.htm)                                                   | Перемещение таблиц и управление сегментами             |
| [Altering Tables — Oracle Database 11g](https://docs.oracle.com/cd/E18283_01/server.112/e17120/tables006.htm)                                                       | Администрирование таблиц и выделение экстентов         |
| [ALTER INDEX — Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-INDEX.html)                                               | Перестроение и перемещение индексов                    |
| [Managing Security for Oracle Database Users — Oracle 11g](https://docs.oracle.com/cd/E28271_01/network.1111/e16543/users.htm)                                      | Управление пользователями и квотами                    |
| [Reclaiming Wasted Space — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e17120/schema003.htm)                                             | Освобождение неиспользуемого пространства сегментов    |
| [Logical Storage Structures — Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)                 | Логическая организация хранения данных                 |

## **9. Ожидаемый результат практической работы**

После выполнения задания должна быть сформирована следующая конфигурация учебной инфраструктуры.

### **Табличные пространства**

| Табличное пространство | Тип       | Количество файлов | Максимальный суммарный размер | Состояние |
| ---------------------- | --------- | ----------------- | ----------------------------- | --------- |
| TS_APP_DATA            | PERMANENT | 2                 | 224 МБ                        | ONLINE    |
| TS_APP_INDEX           | PERMANENT | 1                 | 96 МБ                         | ONLINE    |
| TS_APP_ARCHIVE         | PERMANENT | 1                 | 64 МБ                         | ONLINE    |
| TS_APP_TEMP            | TEMPORARY | 1                 | 80 МБ                         | ONLINE    |

### **Пользовательские квоты**

| Пользователь | Табличное пространство | Квота  |
| ------------ | ---------------------- | ------ |
| APP_STORAGE  | TS_APP_DATA            | 160 МБ |
| APP_STORAGE  | TS_APP_INDEX           | 80 МБ  |
| APP_STORAGE  | TS_APP_ARCHIVE         | 48 МБ  |

### **Пользовательские объекты**

| Объект              | Тип   | Табличное пространство | Количество записей |
| ------------------- | ----- | ---------------------- | ------------------ |
| CUSTOMERS           | TABLE | TS_APP_DATA            | 1 000              |
| ORDERS              | TABLE | TS_APP_ARCHIVE         | 10 000             |
| STORAGE_PROBE       | TABLE | TS_APP_ARCHIVE         | 1                  |
| SPACE_RECLAIM_TEST  | TABLE | TS_APP_DATA            | 100                |
| PK_CUSTOMERS        | INDEX | TS_APP_INDEX           | —                  |
| PK_ORDERS           | INDEX | TS_APP_INDEX           | —                  |
| IDX_ORDERS_CUSTOMER | INDEX | TS_APP_INDEX           | —                  |

### **Контрольные показатели**

| Показатель                                | Ожидаемый результат |
| ----------------------------------------- | ------------------- |
| Количество постоянных учебных пространств | 3                   |
| Количество временных учебных пространств  | 1                   |
| Количество учебных файлов данных          | 4                   |
| Количество учебных временных файлов       | 1                   |
| Количество пользовательских таблиц        | 4                   |
| Количество пользовательских индексов      | 3                   |
| Количество клиентских записей             | 1 000               |
| Количество заказов                        | 10 000              |
| Общая сумма заказов                       | 500 050 000         |
| Количество заказов без клиента            | 0                   |
| Состояние основных индексов               | VALID               |
| Доступность основных таблиц               | Подтверждена        |
| Фактическое автоматическое расширение     | Подтверждено        |
| Исчерпание пользовательской квоты         | Подтверждено        |
| Перемещение таблицы ORDERS                | Подтверждено        |
| Проверка READ ONLY                        | Выполнена           |
| Проверка OFFLINE                          | Выполнена           |
| Исследование освобождения пространства    | Выполнено           |
| Журналы административных операций         | Сохранены           |
| Готовность к третьему заданию             | Обеспечена          |

Приведённые размеры, квоты и объёмы данных выбраны для контролируемого учебного эксперимента. Фактические пути, редакцию СУБД, исходные размеры файлов и доступные ресурсы необходимо учитывать при выполнении работы.

**Все созданные объекты и доказательства выполнения промежуточных операций будут использоваться в практическом задании № 3 «Контроль и аудит фактического выполнения операций с табличными пространствами Oracle Database».**
