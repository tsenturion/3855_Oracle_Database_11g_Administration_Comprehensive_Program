# **Практическое задание № 3. Контроль и аудит фактического выполнения операций с табличными пространствами Oracle Database**

## **1. Цель**

Получить практические навыки проверки результатов администрирования табличных пространств Oracle Database, научиться устанавливать соответствие фактического состояния базы данных установленным требованиям, анализировать историю административных изменений, выявлять ошибки конфигурации и подтверждать работоспособность инфраструктуры хранения на основании объективных результатов диагностических запросов.

Данная практическая работа является завершающим этапом блока из трёх взаимосвязанных заданий:

1. Создание и первоначальная настройка табличных пространств Oracle Database.
2. Администрирование табличных пространств и управление дисковым пространством Oracle Database.
3. Контроль и аудит фактического выполнения операций с табличными пространствами Oracle Database.

В отличие от предыдущих работ, основная задача заключается не в создании новых объектов и изменении конфигурации, а в проверке того, что необходимые административные операции действительно выполнялись, достигнуты предусмотренные результаты и сохранена работоспособность базы данных.

В результате выполнения практического задания необходимо научиться:

- Проверять соответствие фактической конфигурации Oracle установленным требованиям.
- Получать сведения о табличных пространствах из системного словаря данных.
- Проверять наличие, количество и характеристики физических файлов.
- Контролировать настройки автоматического расширения файлов.
- Подтверждать факт автоматического увеличения файлов на основании промежуточных результатов.
- Проверять пользовательские квоты и предоставленные полномочия.
- Контролировать размещение таблиц, индексов, сегментов и экстентов.
- Проверять результаты перемещения пользовательских объектов.
- Анализировать состояние индексов после административных операций.
- Проверять сохранность и целостность пользовательских данных.
- Сопоставлять исходное, промежуточное и итоговое состояние инфраструктуры.
- Анализировать журналы SQL\*Plus и диагностические журналы Oracle.
- Исследовать доступные записи аудита административных операций.
- Различать текущее состояние объекта и историю его изменений.
- Разрабатывать автоматизированные SQL-запросы для проверки конфигурации.
- Формировать отчёт о выявленных несоответствиях.
- Подготавливать воспроизводимые доказательства фактического выполнения практических работ.

## **2. Условия выполнения**

Практическое задание выполняется на доступной базе данных Oracle Database и доступном сервере, на котором установлена СУБД. Необходимо использовать ту же учебную инфраструктуру, на которой выполнялись практические задания № 1 и № 2.

При отсутствии собственной базы данных или доступного сервера задание можно выполнить на предоставленном учебном стенде, на котором имеется возможность устанавливать Oracle Database, создавать собственные базы данных и выполнять операции администрирования.

Если ранее созданная инфраструктура недоступна, необходимо восстановить её из резервной копии либо повторно выполнить необходимые этапы предыдущих заданий. Повторно созданная инфраструктура позволяет подтвердить текущее состояние и результаты нового выполнения, но не является доказательством выполнения операций в прошлом.

В качестве основной среды выполнения рассматривается Oracle Database 11g Release 2, установленная на сервере под управлением Linux. Допускается использование более поздних версий Oracle Database и других операционных систем с соответствующей адаптацией команд.

Для выполнения задания необходимо иметь:

- Доступ к базе данных Oracle Database.
- Доступ к операционной системе сервера, если предусмотрена проверка физических файлов и диагностических журналов.
- Административные полномочия для чтения системных представлений.
- Доступ к учебному пользователю `APP_STORAGE`.
- Отчёт по практическому заданию № 1.
- Отчёт по практическому заданию № 2.
- Файл исходного состояния `baseline.md`, если он был сформирован.
- Журнал административных изменений `changes.md`, если он был сформирован.
- Журналы выполнения SQL-команд.
- Ранее созданные SQL-скрипты.
- Промежуточные результаты административных экспериментов.

### **Требования безопасности**

Большинство операций текущего задания должны выполняться посредством запросов `SELECT`, не изменяющих конфигурацию базы данных.

При выполнении задания необходимо соблюдать следующие ограничения:

- Не удалять существующие табличные пространства.
- Не удалять пользовательские таблицы и индексы.
- Не изменять системные пространства `SYSTEM`, `SYSAUX` и UNDO.
- Не удалять физические файлы средствами операционной системы.
- Не изменять глобальные параметры аудита без разрешения администратора.
- Не очищать журналы Oracle и записи аудита.
- Не изменять ранее сохранённые результаты для достижения формального соответствия требованиям.
- Не повторять потенциально опасные административные операции исключительно ради получения скриншотов.
- Не предоставлять учебному пользователю дополнительные административные полномочия ради выполнения диагностических запросов.
- Не включать пароли и конфиденциальную информацию в итоговый отчёт.

Обнаруженные несоответствия необходимо сначала зафиксировать, проанализировать и только после этого рассматривать возможность их устранения.

Если предыдущая операция не была выполнена или отсутствуют доказательства её выполнения, данный факт должен быть отражён в отчёте.

## **3. Задание (шаги выполнения)**

### **Шаг 1. Изучение требований к итоговой конфигурации**

Перед началом проверки необходимо определить, какой должна быть инфраструктура после выполнения первых двух практических заданий.

#### **Ожидаемые табличные пространства**

| Табличное пространство | Тип       | Количество файлов | Максимальный суммарный размер | Состояние |
| ---------------------- | --------- | ----------------- | ----------------------------- | --------- |
| TS_APP_DATA            | PERMANENT | 2                 | 224 МБ                        | ONLINE    |
| TS_APP_INDEX           | PERMANENT | 1                 | 96 МБ                         | ONLINE    |
| TS_APP_ARCHIVE         | PERMANENT | 1                 | 64 МБ                         | ONLINE    |
| TS_APP_TEMP            | TEMPORARY | 1                 | 80 МБ                         | ONLINE    |

#### **Ожидаемые параметры физических файлов**

| Файл              | Текущий ожидаемый размер | Максимальный размер | Шаг AUTOEXTEND | AUTOEXTEND |
| ----------------- | ------------------------ | ------------------- | -------------- | ---------- |
| app_data01.dbf    | Не менее 48 МБ           | 160 МБ              | 16 МБ          | ON         |
| app_data02.dbf    | Не менее 16 МБ           | 64 МБ               | 8 МБ           | ON         |
| app_index01.dbf   | Не менее 24 МБ           | 96 МБ               | 8 МБ           | ON         |
| app_archive01.dbf | Более 8 МБ               | 64 МБ               | 4 МБ           | ON         |
| app_temp01.dbf    | Не менее 24 МБ           | 80 МБ               | 8 МБ           | ON         |

Текущие размеры файлов могут превышать приведённые значения вследствие автоматического расширения. Само по себе такое превышение не является ошибкой.

Если использовался механизм Oracle Managed Files, имена физических файлов будут отличаться. В этом случае необходимо сопоставить файлы по их принадлежности табличному пространству, идентификаторам и ранее сохранённым характеристикам.

#### **Ожидаемые настройки пользователя**

| Параметр                             | Значение    |
| ------------------------------------ | ----------- |
| Пользователь                         | APP_STORAGE |
| Постоянное пространство по умолчанию | TS_APP_DATA |
| Временное пространство               | TS_APP_TEMP |
| Квота TS_APP_DATA                    | 160 МБ      |
| Квота TS_APP_INDEX                   | 80 МБ       |
| Квота TS_APP_ARCHIVE                 | 48 МБ       |
| Роль DBA                             | Отсутствует |
| Привилегия UNLIMITED TABLESPACE      | Отсутствует |

#### **Ожидаемое размещение объектов**

| Объект              | Тип   | Табличное пространство |
| ------------------- | ----- | ---------------------- |
| CUSTOMERS           | TABLE | TS_APP_DATA            |
| ORDERS              | TABLE | TS_APP_ARCHIVE         |
| STORAGE_PROBE       | TABLE | TS_APP_ARCHIVE         |
| SPACE_RECLAIM_TEST  | TABLE | TS_APP_DATA            |
| PK_CUSTOMERS        | INDEX | TS_APP_INDEX           |
| PK_ORDERS           | INDEX | TS_APP_INDEX           |
| IDX_ORDERS_CUSTOMER | INDEX | TS_APP_INDEX           |

#### **Ожидаемые контрольные показатели**

| Показатель                                | Значение    |
| ----------------------------------------- | ----------- |
| Количество постоянных учебных пространств | 3           |
| Количество временных учебных пространств  | 1           |
| Количество файлов данных                  | 4           |
| Количество временных файлов               | 1           |
| Количество пользовательских таблиц        | 4           |
| Количество пользовательских индексов      | 3           |
| Количество клиентов                       | 1 000       |
| Количество заказов                        | 10 000      |
| Общая сумма заказов                       | 500 050 000 |
| Количество заказов на одного клиента      | 10          |
| Количество записей STORAGE_PROBE          | 1           |
| Количество записей SPACE_RECLAIM_TEST     | 100         |
| Количество заказов без клиента            | 0           |

Если в предыдущих работах параметры были обоснованно изменены в соответствии с возможностями учебной инфраструктуры, необходимо использовать согласованные фактические требования.

Изменять ожидаемые значения исключительно для получения успешных результатов проверки запрещается.

### **Шаг 2. Изучение процесса аудита**

В рамках работы необходимо провести проверку на трёх уровнях.

| Уровень проверки | Назначение                                                              |
| ---------------- | ----------------------------------------------------------------------- |
| Конфигурационный | Проверка текущих настроек табличных пространств, файлов и пользователей |
| Исторический     | Подтверждение фактического выполнения административных операций         |
| Функциональный   | Проверка доступности объектов и корректности пользовательских данных    |

Общая последовательность выполнения задания:

Для каждой проверки необходимо использовать один из следующих статусов.

| Статус         | Значение                                                |
| -------------- | ------------------------------------------------------- |
| PASS           | Требование выполнено и подтверждено                     |
| FAIL           | Обнаружено несоответствие требованию                    |
| WARNING        | Обнаружено некритическое отклонение, требующее внимания |
| NOT_VERIFIED   | Недостаточно информации для подтверждения результата    |
| NOT_APPLICABLE | Проверка неприменима к используемой конфигурации        |

Необходимо разграничивать отсутствие доказательств выполнения операции и доказанное невыполнение операции. Отсутствие записи в журнале не всегда означает, что соответствующая операция не выполнялась.

### **Шаг 3. Подготовка материалов предыдущих практических работ**

Подготовьте отчёты, журналы и SQL-скрипты, сформированные в рамках предыдущих заданий.

Рекомендуемая структура каталогов:

```
oracle_tablespaces_audit/
│
├── previous_results/
│   ├── practice_01_report.md
│   ├── practice_02_report.md
│   ├── baseline.md
│   ├── changes.md
│   ├── tablespaces_admin.log
│   └── tablespaces_user.log
│
├── scripts/
│
├── results/
│
└── audit_report.md
```

Необходимо проверить наличие следующих промежуточных результатов:

- Исходные размеры файлов.
- Размеры файлов после выполнения RESIZE.
- Состояние файлов при отключённом AUTOEXTEND.
- Размеры файлов после автоматического расширения.
- Исходные и изменённые квоты.
- Сообщения об исчерпании квоты.
- ROWID таблицы `ORDERS` до перемещения.
- ROWID таблицы `ORDERS` после перемещения.
- Состояние индексов до и после REBUILD.
- Результаты экспериментов с READ ONLY и OFFLINE.
- Размеры сегмента до и после DELETE.
- Размеры сегмента после SHRINK SPACE.
- Результаты TRUNCATE.
- Итоговые контрольные показатели пользовательских данных.

Если какой-либо материал отсутствует, необходимо зафиксировать это в отдельной таблице.

| Материал                             | Наличие | Достаточность для проверки | Примечание |
| ------------------------------------ | ------- | -------------------------- | ---------- |
| Исходное состояние файлов            |         |                            |            |
| Журнал административных операций     |         |                            |            |
| Ошибки выделения пространства        |         |                            |            |
| Сведения о ROWID                     |         |                            |            |
| Результаты проверки состояний        |         |                            |            |
| Результаты освобождения пространства |         |                            |            |

Не требуется искусственно формировать отсутствующие исторические результаты на основании предполагаемых значений.

### **Шаг 4. Подключение к базе данных и идентификация проверяемой инфраструктуры**

Подключитесь к серверу Oracle Database.

Проверьте параметры рабочего окружения:

```
whoami
hostname
echo $ORACLE_HOME
echo $ORACLE_SID
```

Подключитесь к SQL\*Plus с административными привилегиями:

```
sqlplus / as sysdba
```

Настройте отображение результатов:

```
SET LINESIZE 250
SET PAGESIZE 100
SET ECHO ON
SET TIMING ON
SET SERVEROUTPUT ON
```

Начните запись журнала проверки:

```
SPOOL tablespaces_final_audit.log
```

Получите сведения о текущем подключении:

```
SELECT
    USER AS current_user,
    SYS_CONTEXT('USERENV', 'SESSION_USER') AS session_user,
    SYS_CONTEXT('USERENV', 'SERVER_HOST') AS server_host,
    SYS_CONTEXT('USERENV', 'INSTANCE_NAME') AS instance_name,
    SYSTIMESTAMP AS audit_start_time
FROM dual;
```

Получите информацию о базе данных:

```
SELECT
    name,
    dbid,
    db_unique_name,
    created,
    open_mode,
    log_mode,
    database_role,
    current_scn
FROM v$database;
```

Получите информацию об экземпляре:

```
SELECT
    instance_name,
    host_name,
    version,
    startup_time,
    status
FROM v$instance;
```

Сравните полученные результаты с отчётами предыдущих работ.

| Параметр        | Задание № 1 | Задание № 2 | Задание № 3 | Соответствие |
| --------------- | ----------- | ----------- | ----------- | ------------ |
| Имя базы данных |             |             |             |              |
| DBID            |             |             |             |              |
| Имя экземпляра  |             |             |             |              |
| Имя сервера     |             |             |             |              |
| Версия Oracle   |             |             |             |              |

Совпадение DBID является важным признаком идентификации базы данных, однако само по себе не исключает использование её физической копии. Поэтому необходимо дополнительно учитывать имя экземпляра, сервер, пути файлов и историю развёртывания инфраструктуры.

При использовании Oracle Database 12c и более поздних версий дополнительно проверьте текущий контейнер:

```
SHOW CON_NAME;
```

Все последующие проверки должны выполняться в той же PDB, в которой создавались учебные объекты.

### **Шаг 5. Проверка наличия и состояния табличных пространств**

Получите информацию обо всех учебных табличных пространствах:

```
SELECT
    tablespace_name,
    contents,
    status,
    block_size,
    extent_management,
    allocation_type,
    segment_space_management,
    logging,
    bigfile
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE',
    'TS_APP_TEMP'
)
ORDER BY tablespace_name;
```

Проверьте количество пространств каждого типа:

```
SELECT
    contents,
    COUNT(*) AS tablespace_count
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE',
    'TS_APP_TEMP'
)
GROUP BY contents;
```

Необходимо подтвердить наличие трёх постоянных и одного временного табличного пространства.

Дополнительно проверьте отсутствие обязательных пространств, которые могли быть удалены или не созданы.

```
WITH expected_tablespaces AS (
    SELECT 'TS_APP_DATA' AS tablespace_name FROM dual
    UNION ALL
    SELECT 'TS_APP_INDEX' FROM dual
    UNION ALL
    SELECT 'TS_APP_ARCHIVE' FROM dual
    UNION ALL
    SELECT 'TS_APP_TEMP' FROM dual
)
SELECT
    e.tablespace_name
FROM expected_tablespaces e
LEFT JOIN dba_tablespaces t
    ON e.tablespace_name = t.tablespace_name
WHERE t.tablespace_name IS NULL;
```

Ожидаемый результат — отсутствие записей.

Проверьте наличие пространств, не находящихся в рабочем состоянии:

```
SELECT
    tablespace_name,
    status
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE',
    'TS_APP_TEMP'
)
AND status <> 'ONLINE';
```

Ожидаемый результат — отсутствие записей.

Зафиксируйте результаты проверок.

| Табличное пространство | Существует | Тип соответствует | Состояние соответствует | Итоговый статус |
| ---------------------- | ---------- | ----------------- | ----------------------- | --------------- |
| TS_APP_DATA            |            |                   |                         |                 |
| TS_APP_INDEX           |            |                   |                         |                 |
| TS_APP_ARCHIVE         |            |                   |                         |                 |
| TS_APP_TEMP            |            |                   |                         |                 |

### **Шаг 6. Автоматизированная проверка характеристик табличных пространств**

Разработайте запрос, который будет сравнивать фактические характеристики табличных пространств с ожидаемыми.

```
WITH expected AS (

    SELECT
        'TS_APP_DATA' AS ts_name,
        'PERMANENT' AS exp_contents,
        'SYSTEM' AS exp_allocation,
        'AUTO' AS exp_segment_management
    FROM dual

    UNION ALL

    SELECT
        'TS_APP_INDEX',
        'PERMANENT',
        'SYSTEM',
        'AUTO'
    FROM dual

    UNION ALL

    SELECT
        'TS_APP_ARCHIVE',
        'PERMANENT',
        'UNIFORM',
        'AUTO'
    FROM dual

    UNION ALL

    SELECT
        'TS_APP_TEMP',
        'TEMPORARY',
        'UNIFORM',
        NULL
    FROM dual
)

SELECT
    e.ts_name,
    t.contents,
    t.status,
    t.extent_management,
    t.allocation_type,
    t.segment_space_management,
    t.bigfile,

    CASE

        WHEN t.tablespace_name IS NULL
            THEN 'FAIL: NOT FOUND'

        WHEN t.contents <> e.exp_contents
            THEN 'FAIL: CONTENTS'

        WHEN t.status <> 'ONLINE'
            THEN 'FAIL: STATUS'

        WHEN t.extent_management <> 'LOCAL'
            THEN 'FAIL: EXTENT MANAGEMENT'

        WHEN t.allocation_type <> e.exp_allocation
            THEN 'FAIL: ALLOCATION TYPE'

        WHEN e.exp_segment_management IS NOT NULL
         AND NVL(t.segment_space_management, 'N/A')
             <> e.exp_segment_management
            THEN 'FAIL: SEGMENT MANAGEMENT'

        WHEN t.bigfile <> 'NO'
            THEN 'FAIL: BIGFILE'

        ELSE 'PASS'

    END AS audit_result

FROM expected e

LEFT JOIN dba_tablespaces t
    ON e.ts_name = t.tablespace_name

ORDER BY e.ts_name;
```

При корректной конфигурации ожидается статус `PASS` для всех четырёх пространств.

Дополнительно проверьте размер экстентов пространства `TS_APP_ARCHIVE`:

```
SELECT
    tablespace_name,
    allocation_type,
    initial_extent,
    next_extent
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Для стандартного сценария размер выделяемого экстента должен составлять 1 048 576 байт, то есть 1 МБ.

Проверьте размеры фактически выделенных экстентов:

```
SELECT
    segment_name,
    bytes AS extent_size_bytes,
    COUNT(*) AS extent_count
FROM dba_extents
WHERE owner = 'APP_STORAGE'
  AND tablespace_name = 'TS_APP_ARCHIVE'
GROUP BY
    segment_name,
    bytes
ORDER BY segment_name, bytes;
```

Убедитесь, что размещённые в данном пространстве пользовательские сегменты используют предусмотренный фиксированный размер экстентов.

### **Шаг 7. Проверка количества физических файлов**

Получите перечень файлов постоянных пространств:

```
SELECT
    tablespace_name,
    file_id,
    file_name,
    status,
    online_status,
    bytes
FROM dba_data_files
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE'
)
ORDER BY tablespace_name, file_id;
```

Получите перечень временных файлов:

```
SELECT
    tablespace_name,
    file_id,
    file_name,
    status,
    bytes
FROM dba_temp_files
WHERE tablespace_name = 'TS_APP_TEMP';
```

Проверьте количество файлов каждого пространства с помощью автоматизированного запроса:

```
WITH expected AS (

    SELECT
        'TS_APP_DATA' AS ts_name,
        2 AS expected_count
    FROM dual

    UNION ALL

    SELECT 'TS_APP_INDEX', 1 FROM dual

    UNION ALL

    SELECT 'TS_APP_ARCHIVE', 1 FROM dual

    UNION ALL

    SELECT 'TS_APP_TEMP', 1 FROM dual

),

all_files AS (

    SELECT
        tablespace_name,
        file_name
    FROM dba_data_files

    UNION ALL

    SELECT
        tablespace_name,
        file_name
    FROM dba_temp_files

),

actual AS (

    SELECT
        tablespace_name,
        COUNT(*) AS actual_count
    FROM all_files
    GROUP BY tablespace_name

)

SELECT
    e.ts_name,
    e.expected_count,
    NVL(a.actual_count, 0) AS actual_count,

    CASE
        WHEN NVL(a.actual_count, 0)
             = e.expected_count
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result

FROM expected e

LEFT JOIN actual a
    ON e.ts_name = a.tablespace_name

ORDER BY e.ts_name;
```

Ожидаемый результат:

| Табличное пространство | Ожидается файлов | Фактически | Статус |
| ---------------------- | ---------------- | ---------- | ------ |
| TS_APP_DATA            | 2                | 2          | PASS   |
| TS_APP_INDEX           | 1                | 1          | PASS   |
| TS_APP_ARCHIVE         | 1                | 1          | PASS   |
| TS_APP_TEMP            | 1                | 1          | PASS   |

Наличие двух файлов в `TS_APP_DATA` должно быть дополнительно сопоставлено с исходным состоянием после задания № 1, когда пространство содержало только один файл.

### **Шаг 8. Проверка размеров файлов и настроек AUTOEXTEND**

Получите объединённую информацию о постоянных и временных файлах.

```
WITH all_files AS (

    SELECT
        'DATAFILE' AS file_type,
        tablespace_name,
        file_id,
        file_name,
        bytes,
        maxbytes,
        autoextensible,
        increment_by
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
        file_id,
        file_name,
        bytes,
        maxbytes,
        autoextensible,
        increment_by
    FROM dba_temp_files
    WHERE tablespace_name = 'TS_APP_TEMP'

)

SELECT
    f.file_type,
    f.tablespace_name,
    f.file_id,
    f.file_name,

    ROUND(
        f.bytes / POWER(1024, 2), 2
    ) AS current_mb,

    f.autoextensible,

    ROUND(
        f.maxbytes / POWER(1024, 2), 2
    ) AS maximum_mb,

    ROUND(
        f.increment_by * t.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb,

    ROUND(
        CASE
            WHEN f.autoextensible = 'YES'
                THEN f.maxbytes - f.bytes
            ELSE 0
        END / POWER(1024, 2), 2
    ) AS growth_reserve_mb

FROM all_files f

JOIN dba_tablespaces t
    ON f.tablespace_name = t.tablespace_name

ORDER BY f.tablespace_name, f.file_id;
```

Сравните полученные результаты с параметрами, установленными во втором задании.

| Файл              | Текущий размер | Максимальный размер | Шаг увеличения | AUTOEXTEND | Статус проверки |
| ----------------- | -------------- | ------------------- | -------------- | ---------- | --------------- |
| app_data01.dbf    |                |                     |                |            |                 |
| app_data02.dbf    |                |                     |                |            |                 |
| app_index01.dbf   |                |                     |                |            |                 |
| app_archive01.dbf |                |                     |                |            |                 |
| app_temp01.dbf    |                |                     |                |            |                 |

Особое внимание уделите следующим обстоятельствам:

- Текущий размер файла может превышать размер, заданный последней командой `RESIZE`.
- Максимальный размер определяется отдельно от текущего размера.
- Шаг увеличения в `INCREMENT_BY` выражается в блоках Oracle, а не в байтах.
- Наличие `AUTOEXTENSIBLE = YES` подтверждает текущую настройку, но не факт её использования в прошлом.
- Автоматическое расширение ограничивается как настройками Oracle, так и возможностями физического накопителя.

### **Шаг 9. Автоматизированная проверка параметров файлов**

Для стандартного сценария подготовьте дополнительный запрос, проверяющий параметры каждого ожидаемого файла.

Данный запрос не зависит от физического имени файла, поэтому его можно использовать и при работе с Oracle Managed Files.

```
WITH expected AS (

    SELECT
        'TS_APP_DATA' AS ts_name,
        48 AS min_mb,
        160 AS max_mb,
        16 AS increment_mb
    FROM dual

    UNION ALL

    SELECT 'TS_APP_DATA', 16, 64, 8 FROM dual

    UNION ALL

    SELECT 'TS_APP_INDEX', 24, 96, 8 FROM dual

    UNION ALL

    SELECT 'TS_APP_ARCHIVE', 8, 64, 4 FROM dual

    UNION ALL

    SELECT 'TS_APP_TEMP', 24, 80, 8 FROM dual

),

all_files AS (

    SELECT
        tablespace_name,
        file_name,
        bytes,
        maxbytes,
        increment_by,
        autoextensible
    FROM dba_data_files

    UNION ALL

    SELECT
        tablespace_name,
        file_name,
        bytes,
        maxbytes,
        increment_by,
        autoextensible
    FROM dba_temp_files

),

actual AS (

    SELECT
        f.tablespace_name,
        f.file_name,
        f.bytes,
        f.maxbytes,
        f.increment_by * t.block_size
            AS increment_bytes,
        f.autoextensible
    FROM all_files f
    JOIN dba_tablespaces t
        ON f.tablespace_name = t.tablespace_name

)

SELECT
    e.ts_name,
    e.min_mb AS expected_min_mb,
    e.max_mb AS expected_max_mb,
    e.increment_mb AS expected_increment_mb,

    COUNT(a.file_name) AS matching_files,

    CASE
        WHEN COUNT(a.file_name) = 1
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result

FROM expected e

LEFT JOIN actual a
    ON a.tablespace_name = e.ts_name
   AND a.bytes >= e.min_mb * POWER(1024, 2)
   AND a.maxbytes = e.max_mb * POWER(1024, 2)
   AND a.increment_bytes =
       e.increment_mb * POWER(1024, 2)
   AND a.autoextensible = 'YES'

GROUP BY
    e.ts_name,
    e.min_mb,
    e.max_mb,
    e.increment_mb

ORDER BY e.ts_name, e.max_mb;
```

Запрос необходимо использовать совместно с проверкой количества файлов из предыдущего шага.

Он подтверждает наличие файлов с соответствующими характеристиками, но не устанавливает их историческую идентичность. Для подтверждения того, что изменялся именно первоначальный файл `app_data01.dbf`, необходимо дополнительно сравнить его идентификатор и имя с результатами первого задания.

Для пространства `TS_APP_ARCHIVE` факт роста выше первоначальных 8 МБ проверяется отдельно.

### **Шаг 10. Подтверждение фактического автоматического расширения файла**

Получите текущий размер файла пространства `TS_APP_ARCHIVE`:

```
SELECT
    tablespace_name,
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS current_mb,
    ROUND(maxbytes / POWER(1024, 2), 2) AS maximum_mb,
    autoextensible
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Получите информацию о сегменте `STORAGE_PROBE`:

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
  AND segment_name = 'STORAGE_PROBE'
  AND segment_type = 'TABLE';
```

Получите информацию о выделенных экстентах:

```
SELECT
    extent_id,
    file_id,
    block_id,
    blocks,
    bytes
FROM dba_extents
WHERE owner = 'APP_STORAGE'
  AND segment_name = 'STORAGE_PROBE'
ORDER BY extent_id;
```

Сопоставьте текущие результаты с промежуточными результатами второго задания.

| Показатель                  | До выделения экстентов | После выделения экстентов | Текущее состояние |
| --------------------------- | ---------------------- | ------------------------- | ----------------- |
| Размер файла TS_APP_ARCHIVE |                        |                           |                   |
| Размер STORAGE_PROBE        |                        |                           |                   |
| Количество экстентов        |                        |                           |                   |
| Количество записей          |                        |                           |                   |
| AUTOEXTEND                  |                        |                           |                   |

Для подтверждения именно автоматического расширения необходимо установить следующую последовательность:

1. Первоначальный размер файла составлял 8 МБ.
2. Автоматическое расширение было включено.
3. Выполнялось дополнительное выделение экстентов.
4. Размер файла увеличился.
5. В проверяемом интервале не выполнялось ручное увеличение соответствующего файла через `RESIZE`.

Если текущий размер файла превышает 8 МБ, это подтверждает факт увеличения его размера относительно исходного значения.

Однако без промежуточных результатов или соответствующих записей журналов нельзя однозначно определить, было ли увеличение автоматическим или ручным.

### **Шаг 11. Проверка физических файлов на уровне операционной системы**

При использовании обычной файловой системы Linux получите сведения о ранее созданных файлах.

```
ls -lh /u02/oradata/app_storage/
```

Определите точные размеры файлов в байтах:

```
stat -c '%n %s' /u02/oradata/app_storage/*.dbf
```

Определите фактически занимаемое дисковое пространство:

```
du -h /u02/oradata/app_storage/*.dbf
```

Проверьте доступное место на соответствующей файловой системе:

```
df -h /u02/oradata/app_storage/
```

Сопоставьте результаты команд операционной системы с информацией из `DBA_DATA_FILES` и `DBA_TEMP_FILES`.

| Файл              | Размер по данным Oracle | Размер по данным ОС | Фактически занято на диске |
| ----------------- | ----------------------- | ------------------- | -------------------------- |
| app_data01.dbf    |                         |                     |                            |
| app_data02.dbf    |                         |                     |                            |
| app_index01.dbf   |                         |                     |                            |
| app_archive01.dbf |                         |                     |                            |
| app_temp01.dbf    |                         |                     |                            |

Необходимо учитывать, что значение, полученное посредством `du`, может отличаться от логического размера файла вследствие особенностей файловой системы и разреженного хранения.

При использовании ASM данную проверку необходимо адаптировать к соответствующей архитектуре хранения. Если доступ к физическим файлам отсутствует, проверка выполняется средствами Oracle, а ограничение фиксируется в отчёте.

Не изменяйте права доступа, содержимое и размеры файлов средствами операционной системы.

### **Шаг 12. Проверка настроек учебного пользователя**

Получите сведения о пользователе:

```
SELECT
    username,
    user_id,
    account_status,
    default_tablespace,
    temporary_tablespace,
    profile,
    created
FROM dba_users
WHERE username = 'APP_STORAGE';
```

Подготовьте автоматизированную проверку настроек:

```
SELECT
    'APP_STORAGE configuration' AS check_name,

    CASE
        WHEN COUNT(*) = 1
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result

FROM dba_users

WHERE username = 'APP_STORAGE'
  AND account_status = 'OPEN'
  AND default_tablespace = 'TS_APP_DATA'
  AND temporary_tablespace = 'TS_APP_TEMP';
```

Проверьте предоставленные системные привилегии:

```
SELECT
    grantee,
    privilege,
    admin_option
FROM dba_sys_privs
WHERE grantee = 'APP_STORAGE'
ORDER BY privilege;
```

Проверьте предоставленные роли:

```
SELECT
    grantee,
    granted_role,
    admin_option,
    default_role
FROM dba_role_privs
WHERE grantee = 'APP_STORAGE';
```

Необходимо убедиться, что пользователь обладает правами, необходимыми для подключения и работы с собственными таблицами.

В стандартном сценарии пользователю непосредственно предоставлены следующие привилегии:

```
CREATE SESSION
CREATE TABLE
```

Проверьте отсутствие прямого предоставления роли `DBA`:

```
SELECT COUNT(*) AS dba_role_count
FROM dba_role_privs
WHERE grantee = 'APP_STORAGE'
  AND granted_role = 'DBA';
```

Ожидаемое значение — 0.

Проверьте отсутствие привилегии `UNLIMITED TABLESPACE`:

```
SELECT COUNT(*) AS unlimited_privilege_count
FROM dba_sys_privs
WHERE grantee = 'APP_STORAGE'
  AND privilege = 'UNLIMITED TABLESPACE';
```

Ожидаемое значение — 0.

Если пользователю предоставлены дополнительные роли, необходимо отдельно проверить наследуемые через них полномочия.

Прямое отсутствие роли `DBA` ещё не является полной проверкой всех эффективных привилегий пользователя.

### **Шаг 13. Проверка пользовательских квот**

Получите фактические сведения о квотах пользователя:

```
SELECT
    username,
    tablespace_name,

    ROUND(
        bytes / POWER(1024, 2), 3
    ) AS used_mb,

    CASE
        WHEN max_bytes = -1
            THEN 'UNLIMITED'
        ELSE TO_CHAR(
            ROUND(max_bytes / POWER(1024, 2), 3)
        )
    END AS quota_mb,

    CASE
        WHEN max_bytes >= 0
            THEN ROUND(
                (max_bytes - bytes)
                / POWER(1024, 2), 3
            )
    END AS remaining_mb

FROM dba_ts_quotas

WHERE username = 'APP_STORAGE'

ORDER BY tablespace_name;
```

Разработайте запрос, сравнивающий ожидаемые квоты с фактическими:

```
WITH expected AS (

    SELECT
        'TS_APP_DATA' AS ts_name,
        160 AS quota_mb
    FROM dual

    UNION ALL

    SELECT 'TS_APP_INDEX', 80 FROM dual

    UNION ALL

    SELECT 'TS_APP_ARCHIVE', 48 FROM dual

)

SELECT
    e.ts_name,
    e.quota_mb AS expected_quota_mb,

    ROUND(
        q.max_bytes / POWER(1024, 2), 2
    ) AS actual_quota_mb,

    ROUND(
        q.bytes / POWER(1024, 2), 2
    ) AS used_mb,

    CASE
        WHEN q.tablespace_name IS NULL
            THEN 'FAIL: NO QUOTA'

        WHEN q.max_bytes = -1
            THEN 'FAIL: UNLIMITED'

        WHEN q.max_bytes <>
             e.quota_mb * POWER(1024, 2)
            THEN 'FAIL: INCORRECT QUOTA'

        WHEN q.bytes > q.max_bytes
            THEN 'WARNING: ABOVE LIMIT'

        ELSE 'PASS'
    END AS audit_result

FROM expected e

LEFT JOIN dba_ts_quotas q
    ON e.ts_name = q.tablespace_name
   AND q.username = 'APP_STORAGE'

ORDER BY e.ts_name;
```

Дополнительно сравните значения с исходными параметрами первого задания.

| Пространство   | После задания № 1 | После задания № 2 | Фактическая квота | Статус |
| -------------- | ----------------- | ----------------- | ----------------- | ------ |
| TS_APP_DATA    | 100 МБ            | 160 МБ            |                   |        |
| TS_APP_INDEX   | 48 МБ             | 80 МБ             |                   |        |
| TS_APP_ARCHIVE | Отсутствовала     | 48 МБ             |                   |        |

Необходимо подтвердить, что после экспериментов с ограничением и исчерпанием квоты были восстановлены предусмотренные итоговые значения.

### **Шаг 14. Подтверждение факта эксперимента с исчерпанием квоты**

Изучите журнал пользовательских операций второго задания.

При использовании Linux выполните поиск соответствующих сообщений:

```
grep -nE 'ORA-01536|ORA-01950' tablespaces_user.log
```

Дополнительно найдите административные операции изменения квот:

```
grep -niE 'QUOTA|TS_APP_ARCHIVE' tablespaces_admin.log
```

Необходимо найти следующие последовательности событий:

- Уменьшение квоты пользователя.
- Попытка выделения нового экстента.
- Получение ошибки Oracle.
- Установка нулевой квоты.
- Проверка доступности ранее созданного объекта.
- Восстановление квоты до 48 МБ.
- Успешное выделение дополнительного экстента.

Сформируйте таблицу доказательств.

| Операция                      | Дата и время | Файл журнала | Строки журнала | Результат |
| ----------------------------- | ------------ | ------------ | -------------- | --------- |
| Уменьшение квоты              |              |              |                |           |
| Попытка выделения экстента    |              |              |                |           |
| Ошибка выделения пространства |              |              |                |           |
| Установка нулевой квоты       |              |              |                |           |
| Восстановление квоты          |              |              |                |           |
| Успешное выделение экстента   |              |              |                |           |

Сопоставьте исторические результаты с текущим состоянием объекта `STORAGE_PROBE`.

Необходимо объяснить, почему действующая квота 48 МБ не подтверждает, что ранее она действительно уменьшалась до 12 МБ или нуля.

Если соответствующие сообщения не были сохранены, результат исторической проверки следует обозначить как `NOT_VERIFIED`.

### **Шаг 15. Проверка размещения пользовательских таблиц**

Получите информацию обо всех таблицах учебной схемы:

```
SELECT
    owner,
    table_name,
    tablespace_name,
    segment_created,
    row_movement,
    num_rows,
    last_analyzed
FROM dba_tables
WHERE owner = 'APP_STORAGE'
ORDER BY table_name;
```

Проверьте соответствие фактического размещения ожидаемой архитектуре.

```
WITH expected AS (

    SELECT
        'CUSTOMERS' AS table_name,
        'TS_APP_DATA' AS expected_ts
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
    e.expected_ts,
    t.tablespace_name AS actual_ts,
    t.segment_created,

    CASE
        WHEN t.table_name IS NULL
            THEN 'FAIL: TABLE NOT FOUND'

        WHEN NVL(t.tablespace_name, 'N/A')
             <> e.expected_ts
            THEN 'FAIL: WRONG TABLESPACE'

        WHEN t.segment_created <> 'YES'
            THEN 'FAIL: SEGMENT NOT CREATED'

        ELSE 'PASS'
    END AS audit_result

FROM expected e

LEFT JOIN dba_tables t
    ON e.table_name = t.table_name
   AND t.owner = 'APP_STORAGE'

ORDER BY e.table_name;
```

Ожидаемый результат — статус `PASS` для всех четырёх таблиц.

Дополнительно проверьте количество пользовательских таблиц:

```
SELECT COUNT(*) AS table_count
FROM dba_tables
WHERE owner = 'APP_STORAGE';
```

Для стандартной выделенной учебной схемы ожидается четыре таблицы. Если в данной схеме выполнялись дополнительные работы, необходимо отдельно определить принадлежность остальных объектов.

### **Шаг 16. Подтверждение перемещения таблицы ORDERS**

Получите сведения о текущем физическом сегменте таблицы:

```
SELECT
    owner,
    segment_name,
    segment_type,
    tablespace_name,
    bytes,
    blocks,
    extents,
    header_file,
    header_block
FROM dba_segments
WHERE owner = 'APP_STORAGE'
  AND segment_name = 'ORDERS'
  AND segment_type = 'TABLE';
```

Получите сведения об идентификаторах объекта:

```
SELECT
    owner,
    object_name,
    object_type,
    object_id,
    data_object_id,
    created,
    last_ddl_time,
    status
FROM dba_objects
WHERE owner = 'APP_STORAGE'
  AND object_name = 'ORDERS'
  AND object_type = 'TABLE';
```

Подключитесь под пользователем `APP_STORAGE` и получите физические адреса строк:

```
SELECT
    order_id,
    ROWIDTOCHAR(ROWID) AS row_address,

    DBMS_ROWID.ROWID_OBJECT(ROWID)
        AS data_object_id,

    DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID)
        AS relative_file_id,

    DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID)
        AS block_number

FROM orders

WHERE order_id BETWEEN 1 AND 10

ORDER BY order_id;
```

Сравните результаты с исходными сведениями первого и второго заданий.

| Показатель           | До MOVE     | После MOVE     | Текущее значение |
| -------------------- | ----------- | -------------- | ---------------- |
| TABLESPACE_NAME      | TS_APP_DATA | TS_APP_ARCHIVE |                  |
| OBJECT_ID            |             |                |                  |
| DATA_OBJECT_ID       |             |                |                  |
| HEADER_FILE          |             |                |                  |
| HEADER_BLOCK         |             |                |                  |
| Количество экстентов |             |                |                  |

Для строк таблицы сформируйте отдельную сравнительную таблицу.

| ORDER_ID | Исходный ROWID | Текущий ROWID | Изменение подтверждено |
| -------- | -------------- | ------------- | ---------------------- |
| 1        |                |               |                        |
| 2        |                |               |                        |
| 3        |                |               |                        |
| 4        |                |               |                        |
| 5        |                |               |                        |
| 6        |                |               |                        |
| 7        |                |               |                        |
| 8        |                |               |                        |
| 9        |                |               |                        |
| 10       |                |               |                        |

Необходимо установить, что:

- Таблица сохранила логическую идентичность.
- Её сегмент находится в новом табличном пространстве.
- Физические адреса строк изменились.
- Пользовательские данные сохранились.

Дополнительно найдите в журнале непосредственное выполнение команды:

```
ALTER TABLE orders
MOVE TABLESPACE ts_app_archive;
```

Изменение `DATA_OBJECT_ID` и ROWID согласуется с результатом перемещения таблицы, но не является уникальным доказательством выполнения именно команды `MOVE`. Некоторые другие операции также могут изменять физическую организацию сегмента.

Поэтому необходимо использовать совокупность результатов словаря данных, исходных сведений и журнала административных операций.

### **Шаг 17. Проверка размещения и работоспособности индексов**

В административном подключении получите сведения об индексах учебного пользователя:

```
SELECT
    owner,
    index_name,
    index_type,
    table_name,
    tablespace_name,
    uniqueness,
    status,
    blevel,
    leaf_blocks,
    last_analyzed
FROM dba_indexes
WHERE owner = 'APP_STORAGE'
ORDER BY index_name;
```

Получите сведения об индексируемых столбцах:

```
SELECT
    index_name,
    table_name,
    column_name,
    column_position
FROM dba_ind_columns
WHERE index_owner = 'APP_STORAGE'
ORDER BY index_name, column_position;
```

Ожидаемая структура индексов:

| Индекс              | Таблица   | Столбец     | Уникальность | Состояние |
| ------------------- | --------- | ----------- | ------------ | --------- |
| PK_CUSTOMERS        | CUSTOMERS | CUSTOMER_ID | UNIQUE       | VALID     |
| PK_ORDERS           | ORDERS    | ORDER_ID    | UNIQUE       | VALID     |
| IDX_ORDERS_CUSTOMER | ORDERS    | CUSTOMER_ID | NONUNIQUE    | VALID     |

Подготовьте автоматизированную проверку индексов:

```
WITH expected AS (

    SELECT
        'PK_CUSTOMERS' AS index_name,
        'CUSTOMERS' AS table_name,
        'UNIQUE' AS uniqueness
    FROM dual

    UNION ALL

    SELECT
        'PK_ORDERS',
        'ORDERS',
        'UNIQUE'
    FROM dual

    UNION ALL

    SELECT
        'IDX_ORDERS_CUSTOMER',
        'ORDERS',
        'NONUNIQUE'
    FROM dual

)

SELECT
    e.index_name,
    i.table_name,
    i.tablespace_name,
    i.uniqueness,
    i.status,

    CASE
        WHEN i.index_name IS NULL
            THEN 'FAIL: INDEX NOT FOUND'

        WHEN i.table_name <> e.table_name
            THEN 'FAIL: WRONG TABLE'

        WHEN NVL(i.tablespace_name, 'N/A')
             <> 'TS_APP_INDEX'
            THEN 'FAIL: WRONG TABLESPACE'

        WHEN i.uniqueness <> e.uniqueness
            THEN 'FAIL: UNIQUENESS'

        WHEN i.status <> 'VALID'
            THEN 'FAIL: INDEX NOT VALID'

        ELSE 'PASS'
    END AS audit_result

FROM expected e

LEFT JOIN dba_indexes i
    ON i.index_name = e.index_name
   AND i.owner = 'APP_STORAGE'

ORDER BY e.index_name;
```

Ожидаемый результат — статус `PASS` для всех трёх индексов.

Дополнительно проверьте наличие непригодных для использования индексов:

```
SELECT
    index_name,
    table_name,
    status
FROM dba_indexes
WHERE owner = 'APP_STORAGE'
  AND status = 'UNUSABLE';
```

Ожидается отсутствие записей.

### **Шаг 18. Подтверждение перестроения и перемещения индексов**

Изучите результаты выполнения второго задания.

Необходимо найти подтверждение выполнения следующих операций:

```
ALTER TABLE orders
MOVE TABLESPACE ts_app_archive;
```

```
ALTER INDEX pk_orders
REBUILD TABLESPACE ts_app_index;
```

```
ALTER INDEX idx_orders_customer
REBUILD TABLESPACE ts_app_index;
```

```
ALTER INDEX idx_orders_customer
REBUILD TABLESPACE ts_app_archive;
```

```
ALTER INDEX idx_orders_customer
REBUILD TABLESPACE ts_app_index;
```

Сформируйте последовательность изменений состояния индексов.

| Этап                                      | PK_ORDERS | IDX_ORDERS_CUSTOMER    | Источник подтверждения |
| ----------------------------------------- | --------- | ---------------------- | ---------------------- |
| До перемещения таблицы                    | VALID     | VALID                  |                        |
| После перемещения таблицы                 | UNUSABLE  | UNUSABLE               |                        |
| После перестроения                        | VALID     | VALID                  |                        |
| После перемещения дополнительного индекса | VALID     | VALID в TS_APP_ARCHIVE |                        |
| После возврата индекса                    | VALID     | VALID в TS_APP_INDEX   |                        |

Приведённые промежуточные состояния соответствуют стандартному сценарию Oracle Database 11g. При использовании другой версии или способа перемещения необходимо фиксировать фактическое поведение.

Получите информацию о времени последних DDL-операций:

```
SELECT
    object_name,
    object_type,
    object_id,
    data_object_id,

    TO_CHAR(
        created,
        'YYYY-MM-DD HH24:MI:SS'
    ) AS created_time,

    TO_CHAR(
        last_ddl_time,
        'YYYY-MM-DD HH24:MI:SS'
    ) AS last_ddl_time

FROM dba_objects

WHERE owner = 'APP_STORAGE'

AND object_name IN (
    'ORDERS',
    'PK_ORDERS',
    'IDX_ORDERS_CUSTOMER'
)

ORDER BY object_type, object_name;
```

Сопоставьте время последних изменений с датой выполнения практической работы.

Необходимо учитывать, что `LAST_DDL_TIME` показывает время последнего соответствующего DDL-изменения объекта, а не полную историю операций. Последующие команды могут изменить это значение.

Текущее расположение индекса в `TS_APP_INDEX` не позволяет самостоятельно доказать, что индекс ранее перемещался в `TS_APP_ARCHIVE`, а затем был возвращён обратно.

### **Шаг 19. Проверка сегментов и распределения объектов**

Получите сведения обо всех сегментах учебного пользователя:

```
SELECT
    owner,
    segment_name,
    segment_type,
    tablespace_name,

    ROUND(
        bytes / POWER(1024, 2), 3
    ) AS allocated_mb,

    blocks,
    extents,
    header_file,
    header_block

FROM dba_segments

WHERE owner = 'APP_STORAGE'

ORDER BY tablespace_name, segment_type, segment_name;
```

Получите суммарные характеристики размещения сегментов:

```
SELECT
    tablespace_name,
    segment_type,
    COUNT(*) AS segment_count,

    ROUND(
        SUM(bytes) / POWER(1024, 2), 3
    ) AS allocated_mb,

    SUM(blocks) AS total_blocks,
    SUM(extents) AS total_extents

FROM dba_segments

WHERE owner = 'APP_STORAGE'

GROUP BY tablespace_name, segment_type

ORDER BY tablespace_name, segment_type;
```

Ожидаемое распределение основных сегментов:

| Табличное пространство | Тип сегмента | Количество |
| ---------------------- | ------------ | ---------- |
| TS_APP_DATA            | TABLE        | 2          |
| TS_APP_ARCHIVE         | TABLE        | 2          |
| TS_APP_INDEX           | INDEX        | 3          |

Дополнительно найдите сегменты, расположенные за пределами предусмотренных учебных пространств:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    bytes
FROM dba_segments
WHERE owner = 'APP_STORAGE'
  AND tablespace_name NOT IN (
      'TS_APP_DATA',
      'TS_APP_INDEX',
      'TS_APP_ARCHIVE'
  );
```

При использовании выделенной учебной схемы ожидается отсутствие записей.

Если имеются дополнительные сегменты, необходимо определить их назначение. Не следует автоматически считать любой дополнительный сегмент ошибкой без анализа его происхождения.

### **Шаг 20. Проверка соответствия сегментов и экстентов**

Получите агрегированную информацию об экстентах:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    COUNT(*) AS extent_count,
    SUM(blocks) AS extent_blocks,
    SUM(bytes) AS extent_bytes
FROM dba_extents
WHERE owner = 'APP_STORAGE'
GROUP BY
    segment_name,
    segment_type,
    tablespace_name
ORDER BY segment_name;
```

Сравните информацию из `DBA_SEGMENTS` и `DBA_EXTENTS`.

```
WITH extent_info AS (

    SELECT
        owner,
        segment_name,
        segment_type,
        tablespace_name,
        COUNT(*) AS extent_count,
        SUM(bytes) AS extent_bytes,
        SUM(blocks) AS extent_blocks

    FROM dba_extents

    WHERE owner = 'APP_STORAGE'

    GROUP BY
        owner,
        segment_name,
        segment_type,
        tablespace_name

)

SELECT
    s.segment_name,
    s.segment_type,
    s.tablespace_name,

    s.extents AS segment_extents,
    NVL(e.extent_count, 0) AS actual_extents,

    s.bytes AS segment_bytes,
    NVL(e.extent_bytes, 0) AS actual_bytes,

    s.blocks AS segment_blocks,
    NVL(e.extent_blocks, 0) AS actual_blocks,

    CASE
        WHEN s.extents <> NVL(e.extent_count, 0)
            THEN 'FAIL: EXTENT COUNT'

        WHEN s.bytes <> NVL(e.extent_bytes, 0)
            THEN 'FAIL: BYTES'

        WHEN s.blocks <> NVL(e.extent_blocks, 0)
            THEN 'FAIL: BLOCKS'

        ELSE 'PASS'
    END AS audit_result

FROM dba_segments s

LEFT JOIN extent_info e
    ON s.owner = e.owner
   AND s.segment_name = e.segment_name
   AND s.segment_type = e.segment_type
   AND s.tablespace_name = e.tablespace_name

WHERE s.owner = 'APP_STORAGE'
  AND s.segment_type IN ('TABLE', 'INDEX')

ORDER BY s.segment_name;
```

Для созданных в предыдущих заданиях обычных непартиционированных таблиц и индексов ожидается согласованность этих показателей.

Проверку необходимо выполнять в период, когда другие сессии не изменяют исследуемые сегменты.

Сделайте вывод о взаимосвязи между размером сегмента, количеством экстентов и количеством выделенных блоков.

### **Шаг 21. Проверка распределения экстентов по физическим файлам**

Получите сведения о размещении пользовательских экстентов:

```
SELECT
    e.tablespace_name,
    e.segment_name,
    e.segment_type,
    e.file_id,
    f.file_name,

    COUNT(*) AS extent_count,

    SUM(e.blocks) AS block_count,

    ROUND(
        SUM(e.bytes) / POWER(1024, 2), 3
    ) AS allocated_mb

FROM dba_extents e

JOIN dba_data_files f
    ON e.file_id = f.file_id
   AND e.tablespace_name = f.tablespace_name

WHERE e.owner = 'APP_STORAGE'

GROUP BY
    e.tablespace_name,
    e.segment_name,
    e.segment_type,
    e.file_id,
    f.file_name

ORDER BY
    e.tablespace_name,
    e.file_id,
    e.segment_name;
```

Необходимо подтвердить, что экстенты каждого сегмента располагаются в физических файлах соответствующего табличного пространства.

Особое внимание уделите пространству `TS_APP_DATA`.

```
SELECT
    f.file_id,
    f.file_name,

    COUNT(e.extent_id) AS extent_count,

    ROUND(
        NVL(SUM(e.bytes), 0)
        / POWER(1024, 2), 3
    ) AS allocated_mb

FROM dba_data_files f

LEFT JOIN dba_extents e
    ON f.file_id = e.file_id
   AND e.owner = 'APP_STORAGE'

WHERE f.tablespace_name = 'TS_APP_DATA'

GROUP BY f.file_id, f.file_name

ORDER BY f.file_id;
```

Определите, используются ли оба физических файла.

Если второй файл существует, но не содержит экстентов пользователя, это не означает, что операция `ADD DATAFILE` выполнена неправильно. Oracle самостоятельно определяет размещение новых экстентов.

### **Шаг 22. Анализ свободного пространства и резервов роста**

Подготовьте запрос для получения итоговой информации о заполнении постоянных табличных пространств.

```
WITH files_info AS (

    SELECT
        tablespace_name,
        SUM(bytes) AS total_bytes,
        SUM(user_bytes) AS user_capacity_bytes,

        SUM(
            CASE
                WHEN autoextensible = 'YES'
                    THEN GREATEST(maxbytes, bytes)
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

    ROUND(
        f.total_bytes / POWER(1024, 2), 2
    ) AS total_mb,

    ROUND(
        f.user_capacity_bytes / POWER(1024, 2), 2
    ) AS user_capacity_mb,

    ROUND(
        NVL(s.free_bytes, 0)
        / POWER(1024, 2), 2
    ) AS free_mb,

    ROUND(
        (f.user_capacity_bytes - NVL(s.free_bytes, 0))
        / POWER(1024, 2), 2
    ) AS allocated_user_mb,

    ROUND(
        (f.user_capacity_bytes - NVL(s.free_bytes, 0))
        / NULLIF(f.user_capacity_bytes, 0) * 100,
        2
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

Данный расчёт необходимо выполнять после подтверждения того, что все исследуемые постоянные пространства и их файлы доступны.

Заполните итоговую таблицу.

| Показатель                               | TS_APP_DATA | TS_APP_INDEX | TS_APP_ARCHIVE |
| ---------------------------------------- | ----------- | ------------ | -------------- |
| Текущий размер файлов                    |             |              |                |
| Пространство для пользовательских данных |             |              |                |
| Свободное пространство                   |             |              |                |
| Выделенное пространство                  |             |              |                |
| Процент заполнения                       |             |              |                |
| Максимальный размер                      |             |              |                |
| Резерв автоматического увеличения        |             |              |                |
| Максимальный свободный экстент           |             |              |                |

На основании полученных результатов определите, существует ли риск исчерпания пространства в ближайшее время.

Используйте следующие учебные критерии:

| Заполнение текущего доступного пространства | Статус   |
| ------------------------------------------- | -------- |
| Менее 70%                                   | NORMAL   |
| От 70% до менее 90%                         | WARNING  |
| 90% и более                                 | CRITICAL |

Данные пороговые значения являются условными. Для окончательной оценки необходимо дополнительно учитывать настройки AUTOEXTEND, размер свободного места на накопителе, квоты пользователей и скорость роста данных.

### **Шаг 23. Проверка временного табличного пространства**

Получите информацию о временном пространстве:

```
SELECT
    tablespace_name,
    contents,
    status,
    block_size,
    extent_management,
    allocation_type
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_TEMP';
```

Проверьте характеристики временного файла:

```
SELECT
    file_name,
    status,

    ROUND(
        bytes / POWER(1024, 2), 2
    ) AS current_mb,

    autoextensible,

    ROUND(
        maxbytes / POWER(1024, 2), 2
    ) AS maximum_mb

FROM dba_temp_files

WHERE tablespace_name = 'TS_APP_TEMP';
```

Получите сведения об использовании временного пространства:

```
SELECT
    tablespace_name,
    file_id,

    ROUND(
        bytes_used / POWER(1024, 2), 2
    ) AS used_mb,

    ROUND(
        bytes_free / POWER(1024, 2), 2
    ) AS free_mb

FROM v$temp_space_header

WHERE tablespace_name = 'TS_APP_TEMP';
```

Проверьте наличие активных временных сегментов:

```
SELECT
    username,
    tablespace,
    segtype,
    sql_id,
    extents,
    blocks
FROM v$tempseg_usage
WHERE tablespace = 'TS_APP_TEMP';
```

Проверьте назначение временного пространства пользователю:

```
SELECT
    username,
    temporary_tablespace
FROM dba_users
WHERE username = 'APP_STORAGE';
```

Необходимо подтвердить следующие результаты:

- Временное пространство существует.
- Оно имеет тип `TEMPORARY`.
- Временный файл имеет предусмотренные параметры.
- Пространство назначено учебному пользователю.
- Временные операции могут использовать данное пространство при необходимости.

Отсутствие активных временных сегментов в момент проверки не является ошибкой. Oracle может выполнить сортировку или группировку полностью в оперативной памяти.

Кроме того, показатели `V$TEMP_SPACE_HEADER` могут отражать пространство, выделенное для временных сегментов, которое впоследствии доступно для повторного использования. Они не обязательно характеризуют объём, активно используемый текущими запросами.

### **Шаг 24. Подтверждение экспериментов с READ ONLY и READ WRITE**

Изучите административный журнал второго задания.

Найдите команды:

```
ALTER TABLESPACE ts_app_archive READ ONLY;
```

```
ALTER TABLESPACE ts_app_archive READ WRITE;
```

При использовании Linux можно выполнить:

```
grep -niE 'READ ONLY|READ WRITE' tablespaces_admin.log
```

В пользовательском журнале найдите сообщения об ошибках:

```
grep -nE 'ORA-00372|ORA-01110|ORA-16000' tablespaces_user.log
```

Приведённый перечень кодов не является исчерпывающим. Необходимо учитывать полный текст фактически полученных сообщений.

Составьте таблицу результатов.

| Этап       | Операция               | Ожидаемый результат | Фактический результат | Источник |
| ---------- | ---------------------- | ------------------- | --------------------- | -------- |
| READ ONLY  | SELECT из ORDERS       | Успешно             |                       |          |
| READ ONLY  | UPDATE ORDERS          | Ошибка              |                       |          |
| READ ONLY  | INSERT в STORAGE_PROBE | Ошибка              |                       |          |
| READ ONLY  | INSERT в CUSTOMERS     | Успешно             |                       |          |
| READ WRITE | UPDATE ORDERS          | Успешно             |                       |          |
| READ WRITE | ROLLBACK               | Изменение отменено  |                       |          |

Для подтверждения эксперимента необходимо сопоставить результаты административной и пользовательской сессий.

Текущее состояние пространства должно соответствовать режиму чтения и записи:

```
SELECT
    tablespace_name,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Ожидаемое значение — `ONLINE`.

Необходимо отдельно указать:

- Подтверждено ли текущее состояние.
- Подтверждено ли предыдущее состояние `READ ONLY`.
- Подтверждён ли запрет изменения данных.
- Подтверждено ли восстановление возможности записи.

### **Шаг 25. Подтверждение экспериментов с OFFLINE и ONLINE**

Изучите административный журнал.

Найдите выполнение команд:

```
ALTER TABLESPACE ts_app_archive
OFFLINE NORMAL;
```

```
ALTER TABLESPACE ts_app_archive
ONLINE;
```

В пользовательском журнале найдите сообщения об ошибках чтения:

```
grep -nE 'ORA-00376|ORA-01110' tablespaces_user.log
```

Проверьте, что при отключённом пространстве выполнялись запросы к таблицам, физически размещённым в разных пространствах.

| Объект        | Размещение     | Результат при OFFLINE | Результат после ONLINE |
| ------------- | -------------- | --------------------- | ---------------------- |
| ORDERS        | TS_APP_ARCHIVE |                       |                        |
| STORAGE_PROBE | TS_APP_ARCHIVE |                       |                        |
| CUSTOMERS     | TS_APP_DATA    |                       |                        |

Дополнительно необходимо установить, что база данных продолжала работать, несмотря на отключение одного пользовательского пространства.

Проверьте текущую доступность файлов:

```
SELECT
    file_id,
    file_name,
    tablespace_name,
    status,
    online_status
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

Проверьте наличие файлов, требующих восстановления:

```
SELECT
    r.file#,
    r.error,
    r.change#,
    r.time,
    d.file_name
FROM v$recover_file r
JOIN dba_data_files d
    ON r.file# = d.file_id
WHERE d.tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_ARCHIVE'
);
```

В исправной учебной базе ожидается отсутствие записей.

Если история переключения состояний не была сохранена, не следует автоматически присваивать эксперименту статус `PASS` только на основании текущей доступности пространства.

### **Шаг 26. Проверка результатов экспериментов с освобождением пространства**

Получите текущие сведения о таблице `SPACE_RECLAIM_TEST`:

```
SELECT
    owner,
    table_name,
    tablespace_name,
    row_movement,
    segment_created
FROM dba_tables
WHERE owner = 'APP_STORAGE'
  AND table_name = 'SPACE_RECLAIM_TEST';
```

Получите текущие характеристики сегмента:

```
SELECT
    segment_name,
    tablespace_name,
    bytes,
    blocks,
    extents,

    ROUND(
        bytes / POWER(1024, 2), 3
    ) AS allocated_mb

FROM dba_segments

WHERE owner = 'APP_STORAGE'
  AND segment_name = 'SPACE_RECLAIM_TEST'
  AND segment_type = 'TABLE';
```

Под пользователем `APP_STORAGE` выполните:

```
SELECT
    COUNT(*) AS row_count,
    MIN(id) AS min_id,
    MAX(id) AS max_id,
    SUM(LENGTH(payload)) AS total_characters
FROM space_reclaim_test;
```

Ожидаемые итоговые значения:

| Показатель                         | Значение |
| ---------------------------------- | -------- |
| Количество записей                 | 100      |
| Минимальный ID                     | 1        |
| Максимальный ID                    | 100      |
| Суммарная длина текстовых значений | 50 000   |
| ROW_MOVEMENT                       | DISABLED |

Сопоставьте текущие результаты с промежуточными измерениями второго задания.

| Этап                        | Количество записей | Размер сегмента | Экстенты | Подтверждение |
| --------------------------- | ------------------ | --------------- | -------- | ------------- |
| Первоначальное заполнение   | 12 000             |                 |          |               |
| После DELETE                | 3 000              |                 |          |               |
| После SHRINK COMPACT        | 3 000              |                 |          |               |
| После SHRINK SPACE          | 3 000              |                 |          |               |
| После TRUNCATE              | 0                  |                 |          |               |
| После повторного заполнения | 100                |                 |          |               |

На основании промежуточных результатов рассчитайте объём пространства, освобождённого посредством каждой операции.

Для расчёта используйте формулу:

```
Освобождённое пространство =
Размер сегмента до операции - Размер сегмента после операции
```

Процент освобождения рассчитывается следующим образом:

```
Процент освобождения =
(Размер до - Размер после) / Размер до × 100%
```

Расчёт выполняется только при наличии исходных и итоговых измерений и ненулевом размере до операции.

Необходимо объяснить:

1. Почему после DELETE размер сегмента мог остаться неизменным.
2. Почему SHRINK COMPACT мог не освободить экстенты.
3. Как SHRINK SPACE изменил характеристики сегмента.
4. Как TRUNCATE повлиял на количество строк и выделенное пространство.
5. Почему размер физического файла не уменьшился автоматически.

Если `SHRINK SPACE` не поддерживался для используемого объекта или конфигурации, необходимо приложить фактическое сообщение об ограничении и обосновать статус проверки.

### **Шаг 27. Проверка истории операций через диагностический журнал Oracle**

Получите сведения о расположении диагностических каталогов:

```
SELECT
    name,
    value
FROM v$diag_info
WHERE name IN (
    'ADR Base',
    'ADR Home',
    'Diag Trace',
    'Diag Alert'
);
```

В Oracle Database 11g диагностическая информация хранится в инфраструктуре Automatic Diagnostic Repository (ADR).

В каталоге `Diag Trace` обычно располагается текстовое представление Alert Log.

Пример расположения:

```
/u01/app/oracle/diag/rdbms/orcl/orcl/trace/alert_orcl.log
```

Используйте фактический путь, полученный в собственной базе данных.

При наличии соответствующих прав выполните поиск сообщений, связанных с учебными табличными пространствами:

```
grep -niE \
'TS_APP_DATA|TS_APP_INDEX|TS_APP_ARCHIVE|TS_APP_TEMP' \
alert_orcl.log
```

Дополнительно выполните поиск сообщений о созданных физических файлах:

```
grep -niE \
'app_data01|app_data02|app_index01|app_archive01|app_temp01' \
alert_orcl.log
```

При использовании OMF подставьте фактические имена файлов.

Для отображения соседних строк, которые могут содержать дату, время и результат операции, используйте:

```
grep -ni -B 3 -A 5 'TS_APP_ARCHIVE' alert_orcl.log
```

Альтернативным способом просмотра диагностического журнала является ADRCI.

Запустите утилиту:

```
adrci
```

Получите список диагностических областей:

```
SHOW HOMES
```

Выберите диагностическую область собственного экземпляра:

```
SET HOMEPATH diag/rdbms/orcl/orcl
```

Получите последние сообщения:

```
SHOW ALERT -TAIL 100
```

Выполните поиск сообщений, связанных с учебным пространством:

```
SHOW ALERT -P "MESSAGE_TEXT LIKE '%TS_APP_ARCHIVE%'"
```

Фактический путь диагностической области необходимо получить из результата `SHOW HOMES`.

Документация: [Viewing the Alert Log — Oracle Database 11g](https://docs.oracle.com/html/E25494_01/diag005.htm).

Alert Log является дополнительным источником подтверждения административных операций, но не представляет собой полный журнал всех SQL-команд.

Отсутствие определённой команды в Alert Log не позволяет однозначно утверждать, что она не выполнялась.

На общем сервере необходимо работать только с разрешёнными фрагментами диагностических журналов и не включать в отчёт сведения об операциях других пользователей.

### **Шаг 28. Изучение настроек аудита Oracle Database**

В административном подключении проверьте действующие параметры аудита:

```
SELECT
    name,
    value
FROM v$parameter
WHERE name IN (
    'audit_trail',
    'audit_sys_operations',
    'audit_file_dest'
)
ORDER BY name;
```

Разберите назначение параметров.

| Параметр             | Назначение                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------- |
| AUDIT_TRAIL          | Определяет используемый механизм и место сохранения традиционного аудита                 |
| AUDIT_SYS_OPERATIONS | Управляет дополнительным аудитом операций привилегированных административных подключений |
| AUDIT_FILE_DEST      | Определяет каталог соответствующих файлов аудита                                         |

Для Oracle Database 11g могут встречаться следующие значения `AUDIT_TRAIL`.

| Значение      | Назначение                                                                         |
| ------------- | ---------------------------------------------------------------------------------- |
| NONE          | Традиционный настраиваемый аудит отключён                                          |
| DB            | Записи традиционного аудита сохраняются в базе данных                              |
| DB, EXTENDED  | Дополнительно сохраняются SQL-текст и значения bind-переменных, когда они доступны |
| OS            | Записи сохраняются средствами операционной системы                                 |
| XML           | Записи сохраняются в XML-файлах                                                    |
| XML, EXTENDED | XML-аудит с дополнительной информацией о SQL-командах                              |

Проверьте настроенные параметры аудита SQL-операций:

```
SELECT
    user_name,
    audit_option,
    success,
    failure
FROM dba_stmt_audit_opts
WHERE user_name = 'APP_STORAGE'
   OR user_name IS NULL
ORDER BY user_name, audit_option;
```

Проверьте настройки аудита объектов учебной схемы:

```
SELECT
    owner,
    object_name,
    object_type,
    alt,
    aud,
    del,
    ins,
    sel,
    upd
FROM dba_obj_audit_opts
WHERE owner = 'APP_STORAGE'
ORDER BY object_name;
```

Необходимо определить, какие операции могли регистрироваться действующим механизмом аудита.

Не выполняйте изменение параметров `AUDIT_TRAIL` и `AUDIT_SYS_OPERATIONS` в рамках основной работы.

Включение аудита после завершения административных экспериментов не позволит получить отсутствующие записи о ранее выполненных операциях.

### **Шаг 29. Поиск записей аудита административных операций**

При использовании традиционного аудита с сохранением записей в базе данных исследуйте представление `DBA_AUDIT_TRAIL`.

```
SELECT
    username,
    owner,
    obj_name,
    action_name,

    TO_CHAR(
        timestamp,
        'YYYY-MM-DD HH24:MI:SS'
    ) AS action_time,

    returncode,
    sql_text

FROM dba_audit_trail

WHERE (
        owner = 'APP_STORAGE'

        OR username = 'APP_STORAGE'

        OR obj_name IN (
            'TS_APP_DATA',
            'TS_APP_INDEX',
            'TS_APP_ARCHIVE',
            'TS_APP_TEMP',
            'APP_STORAGE'
        )
      )

AND timestamp >= SYSDATE - 7

ORDER BY timestamp;
```

В данном примере анализируются записи за последние семь дней. При необходимости необходимо установить точный временной интервал, соответствующий датам выполнения предыдущих заданий.

Проанализируйте следующие поля.

| Поле        | Назначение                                    |
| ----------- | --------------------------------------------- |
| USERNAME    | Пользователь, выполнивший аудируемое действие |
| OWNER       | Владелец объекта                              |
| OBJ_NAME    | Название объекта                              |
| ACTION_NAME | Тип зарегистрированной операции               |
| TIMESTAMP   | Время регистрации действия                    |
| RETURNCODE  | Код результата операции                       |
| SQL_TEXT    | Текст SQL-команды, если он был сохранён       |

Значение `RETURNCODE = 0` означает успешное завершение зарегистрированной операции. Ненулевое значение соответствует коду ошибки Oracle.

Для получения сведений о неуспешных операциях выполните:

```
SELECT
    username,
    owner,
    obj_name,
    action_name,
    timestamp,
    returncode
FROM dba_audit_trail
WHERE username = 'APP_STORAGE'
  AND returncode <> 0
  AND timestamp >= SYSDATE - 7
ORDER BY timestamp;
```

Необходимо проверить, присутствуют ли среди результатов сообщения об исчерпании квоты или недоступности табличного пространства.

Наличие записей зависит от настроек аудита, действовавших на момент выполнения соответствующих команд. При подключениях с привилегиями `SYSDBA` часть записей может находиться в файлах аудита операционной системы, а не в `DBA_AUDIT_TRAIL`.

Кроме того, некоторые операции могут не содержать имени объекта в ожидаемом поле. Приведённый запрос является целевым поиском по учебным объектам, а не исчерпывающей выборкой всех административных действий.

Для Oracle Database 12c и более поздних версий при использовании Unified Auditing необходимо исследовать представление `UNIFIED_AUDIT_TRAIL`.

Документация:

- [DBA_AUDIT_TRAIL — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e24448/statviews_3081.htm).
- [Verifying Security Access with Auditing — Oracle Database 11g](https://docs.oracle.com/cd/E29505_01/network.1111/e16543/auditing.htm).

Если механизм аудита не был настроен для регистрации исследуемых действий, данный факт необходимо отразить в отчёте. Настраивать аудит задним числом для подтверждения предыдущих работ не требуется.

### **Шаг 30. Формирование сводной истории административных операций**

На основании журналов SQL\*Plus, диагностических журналов Oracle, доступных записей аудита и результатов предыдущих заданий сформируйте хронологию выполнения административных операций.

| №   | Операция                    | Объект              | Дата и время | Источник подтверждения | Результат |
| --- | --------------------------- | ------------------- | ------------ | ---------------------- | --------- |
| 1   | CREATE TABLESPACE           | TS_APP_DATA         |              |                        |           |
| 2   | CREATE TABLESPACE           | TS_APP_INDEX        |              |                        |           |
| 3   | CREATE TEMPORARY TABLESPACE | TS_APP_TEMP         |              |                        |           |
| 4   | CREATE USER                 | APP_STORAGE         |              |                        |           |
| 5   | CREATE TABLE                | CUSTOMERS           |              |                        |           |
| 6   | CREATE TABLE                | ORDERS              |              |                        |           |
| 7   | RESIZE                      | app_data01.dbf      |              |                        |           |
| 8   | AUTOEXTEND OFF              | app_data01.dbf      |              |                        |           |
| 9   | AUTOEXTEND ON               | app_data01.dbf      |              |                        |           |
| 10  | ADD DATAFILE                | TS_APP_DATA         |              |                        |           |
| 11  | ALTER USER QUOTA            | APP_STORAGE         |              |                        |           |
| 12  | CREATE TABLESPACE           | TS_APP_ARCHIVE      |              |                        |           |
| 13  | ALLOCATE EXTENT             | STORAGE_PROBE       |              |                        |           |
| 14  | Автоматическое расширение   | app_archive01.dbf   |              |                        |           |
| 15  | Исчерпание квоты            | APP_STORAGE         |              |                        |           |
| 16  | Восстановление квоты        | APP_STORAGE         |              |                        |           |
| 17  | MOVE TABLESPACE             | ORDERS              |              |                        |           |
| 18  | REBUILD                     | PK_ORDERS           |              |                        |           |
| 19  | REBUILD                     | IDX_ORDERS_CUSTOMER |              |                        |           |
| 20  | Перемещение индекса         | IDX_ORDERS_CUSTOMER |              |                        |           |
| 21  | READ ONLY                   | TS_APP_ARCHIVE      |              |                        |           |
| 22  | READ WRITE                  | TS_APP_ARCHIVE      |              |                        |           |
| 23  | OFFLINE NORMAL              | TS_APP_ARCHIVE      |              |                        |           |
| 24  | ONLINE                      | TS_APP_ARCHIVE      |              |                        |           |
| 25  | RESIZE                      | app_temp01.dbf      |              |                        |           |
| 26  | DELETE                      | SPACE_RECLAIM_TEST  |              |                        |           |
| 27  | SHRINK SPACE COMPACT        | SPACE_RECLAIM_TEST  |              |                        |           |
| 28  | SHRINK SPACE                | SPACE_RECLAIM_TEST  |              |                        |           |
| 29  | TRUNCATE                    | SPACE_RECLAIM_TEST  |              |                        |           |
| 30  | Повторное заполнение        | SPACE_RECLAIM_TEST  |              |                        |           |

Для каждой операции необходимо определить степень подтверждения:

| Уровень | Характеристика                                                                                                                     |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| A       | Имеется соответствующая запись серверного аудита или диагностического журнала, подтверждающая необходимое действие и его результат |
| B       | Имеются журналы выполнения команд и промежуточные результаты диагностических запросов                                              |
| C       | Имеются косвенные признаки выполнения операции в текущем состоянии базы данных                                                     |
| D       | Отсутствуют достаточные сведения для подтверждения                                                                                 |

Необходимо учитывать, что уровень подтверждения и успешность выполнения операции являются различными характеристиками.

Например, запись аудита может достоверно подтверждать, что команда выполнялась, но завершилась ошибкой. В данном случае факт попытки выполнения подтверждён, однако требуемый результат мог быть не достигнут.

### **Шаг 31. Проверка фактического количества пользовательских записей**

Подключитесь под пользователем `APP_STORAGE`.

Необходимо проверить фактическое содержимое всех четырёх таблиц.

```
SELECT
    'CUSTOMERS' AS table_name,
    COUNT(*) AS expected_rows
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

Полученные значения являются фактическим количеством записей, несмотря на название вычисляемого столбца. При сохранении запроса в итоговый скрипт рекомендуется использовать более точный псевдоним `actual_rows`.

Подготовьте автоматизированную проверку количества записей:

```
WITH actual AS (

    SELECT
        'CUSTOMERS' AS table_name,
        1000 AS expected_rows,
        COUNT(*) AS actual_rows
    FROM customers

    UNION ALL

    SELECT
        'ORDERS',
        10000,
        COUNT(*)
    FROM orders

    UNION ALL

    SELECT
        'STORAGE_PROBE',
        1,
        COUNT(*)
    FROM storage_probe

    UNION ALL

    SELECT
        'SPACE_RECLAIM_TEST',
        100,
        COUNT(*)
    FROM space_reclaim_test

)

SELECT
    table_name,
    expected_rows,
    actual_rows,

    actual_rows - expected_rows AS difference,

    CASE
        WHEN expected_rows = actual_rows
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result

FROM actual

ORDER BY table_name;
```

Ожидаемый результат:

| Таблица            | Ожидаемое количество | Фактическое количество | Разница | Статус |
| ------------------ | -------------------- | ---------------------- | ------- | ------ |
| CUSTOMERS          | 1 000                | 1 000                  | 0       | PASS   |
| ORDERS             | 10 000               | 10 000                 | 0       | PASS   |
| STORAGE_PROBE      | 1                    | 1                      | 0       | PASS   |
| SPACE_RECLAIM_TEST | 100                  | 100                    | 0       | PASS   |

Общее количество пользовательских записей должно составлять 11 101.

Если какая-либо таблица отсутствует или недоступна, необходимо зафиксировать соответствующее сообщение Oracle и установить причину. Нельзя считать отсутствие результатов запроса успешным прохождением проверки.

### **Шаг 32. Проверка контрольных показателей заказов**

Получите фактические сведения о таблице `ORDERS`:

```
SELECT
    COUNT(*) AS order_count,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(amount) AS total_amount,
    MIN(amount) AS minimum_amount,
    MAX(amount) AS maximum_amount,
    AVG(amount) AS average_amount
FROM orders;
```

Ожидаемые значения:

| Показатель                     | Значение    |
| ------------------------------ | ----------- |
| Количество заказов             | 10 000      |
| Количество уникальных клиентов | 1 000       |
| Общая сумма заказов            | 500 050 000 |
| Минимальная сумма заказа       | 10          |
| Максимальная сумма заказа      | 100 000     |
| Средняя сумма заказа           | 50 005      |

Получите распределение заказов по статусам:

```
SELECT
    order_status,
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders
GROUP BY order_status
ORDER BY order_status;
```

Для стандартного набора данных ожидаются следующие результаты:

| Статус     | Количество заказов | Общая сумма |
| ---------- | ------------------ | ----------- |
| CANCELLED  | 2 500              | 125 025 000 |
| COMPLETED  | 2 500              | 125 000 000 |
| NEW        | 2 500              | 125 050 000 |
| PROCESSING | 2 500              | 124 975 000 |

Дополнительно проверьте соответствие количества заказов каждому клиенту:

```
SELECT
    c.customer_id,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY c.customer_id
HAVING COUNT(o.order_id) <> 10;
```

Ожидается отсутствие записей.

Проверьте отсутствие заказов без соответствующих клиентов:

```
SELECT COUNT(*) AS orphan_orders
FROM orders o
LEFT JOIN customers c
    ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

Ожидаемое значение — 0.

### **Шаг 33. Углублённая проверка содержимого пользовательских данных**

Совпадение количества строк и общей суммы не гарантирует, что содержимое таблицы полностью соответствует исходному набору данных.

Например, изменение двух заказов на одинаковую сумму в противоположных направлениях может не повлиять на общую сумму.

Поскольку в первом задании использовался детерминированный алгоритм генерации данных, необходимо сформировать ожидаемый набор заказов и сравнить его с фактическими записями.

```
WITH expected_orders AS (

    SELECT
        LEVEL AS order_id,

        MOD(LEVEL - 1, 1000) + 1
            AS customer_id,

        DATE '2026-01-01' + MOD(LEVEL, 90)
            AS order_date,

        LEVEL * 10 AS amount,

        CASE MOD(LEVEL, 4)
            WHEN 0 THEN 'NEW'
            WHEN 1 THEN 'PROCESSING'
            WHEN 2 THEN 'COMPLETED'
            ELSE 'CANCELLED'
        END AS order_status,

        RPAD(
            'Order description ' || LEVEL,
            300,
            'X'
        ) AS description

    FROM dual

    CONNECT BY LEVEL <= 10000

)

SELECT
    COUNT(*) AS missing_or_changed_rows

FROM (

    SELECT
        order_id,
        customer_id,
        order_date,
        amount,
        order_status,
        description

    FROM expected_orders

    MINUS

    SELECT
        order_id,
        customer_id,
        order_date,
        amount,
        order_status,
        description

    FROM orders

);
```

Ожидаемый результат:

```
MISSING_OR_CHANGED_ROWS = 0
```

Запрос позволяет обнаружить ожидаемые записи, которые отсутствуют или отличаются от фактических.

Для полноценного двустороннего сравнения выполните обратную операцию `MINUS`, разместив фактическую таблицу `ORDERS` перед ожидаемым набором.

Таким образом необходимо проверить оба направления:

Самостоятельно подготовьте аналогичную проверку для таблицы `CUSTOMERS`, используя алгоритм генерации данных из первого задания.

Если первоначальные данные отличались от предложенного учебного набора, необходимо сравнивать их с собственными ранее сохранёнными результатами.

Проверка содержимого не должна изменять пользовательские данные.

### **Шаг 34. Проверка ограничений целостности**

Получите сведения об ограничениях:

```
SELECT
    constraint_name,
    table_name,
    constraint_type,
    status,
    validated,
    index_name,
    r_constraint_name
FROM user_constraints
WHERE table_name IN (
    'CUSTOMERS',
    'ORDERS'
)
ORDER BY table_name, constraint_name;
```

Необходимо подтвердить наличие следующих именованных ограничений:

| Ограничение        | Таблица   | Тип         |
| ------------------ | --------- | ----------- |
| PK_CUSTOMERS       | CUSTOMERS | PRIMARY KEY |
| PK_ORDERS          | ORDERS    | PRIMARY KEY |
| FK_ORDERS_CUSTOMER | ORDERS    | FOREIGN KEY |
| CHK_ORDERS_AMOUNT  | ORDERS    | CHECK       |

Подготовьте автоматизированную проверку:

```
WITH expected AS (

    SELECT
        'PK_CUSTOMERS' AS constraint_name,
        'CUSTOMERS' AS table_name,
        'P' AS expected_type
    FROM dual

    UNION ALL

    SELECT
        'PK_ORDERS',
        'ORDERS',
        'P'
    FROM dual

    UNION ALL

    SELECT
        'FK_ORDERS_CUSTOMER',
        'ORDERS',
        'R'
    FROM dual

    UNION ALL

    SELECT
        'CHK_ORDERS_AMOUNT',
        'ORDERS',
        'C'
    FROM dual

)

SELECT
    e.constraint_name,
    c.table_name,
    c.constraint_type,
    c.status,
    c.validated,

    CASE
        WHEN c.constraint_name IS NULL
            THEN 'FAIL: NOT FOUND'

        WHEN c.table_name <> e.table_name
            THEN 'FAIL: WRONG TABLE'

        WHEN c.constraint_type <> e.expected_type
            THEN 'FAIL: WRONG TYPE'

        WHEN c.status <> 'ENABLED'
            THEN 'FAIL: DISABLED'

        WHEN c.validated <> 'VALIDATED'
            THEN 'FAIL: NOT VALIDATED'

        ELSE 'PASS'
    END AS audit_result

FROM expected e

LEFT JOIN user_constraints c
    ON c.constraint_name = e.constraint_name

ORDER BY e.constraint_name;
```

Получите сведения о столбцах ограничений:

```
SELECT
    constraint_name,
    table_name,
    column_name,
    position
FROM user_cons_columns
WHERE table_name IN (
    'CUSTOMERS',
    'ORDERS'
)
ORDER BY constraint_name, position;
```

Дополнительно необходимо убедиться, что внешний ключ `FK_ORDERS_CUSTOMER` действительно связан с первичным ключом таблицы `CUSTOMERS`, а не только существует под ожидаемым именем.

```
SELECT
    c.constraint_name,
    c.table_name AS child_table,
    p.table_name AS parent_table,
    p.constraint_name AS parent_constraint
FROM user_constraints c
JOIN user_constraints p
    ON c.r_constraint_name = p.constraint_name
   AND c.r_owner = USER
WHERE c.constraint_name = 'FK_ORDERS_CUSTOMER';
```

Ожидаемая родительская таблица — `CUSTOMERS`, родительское ограничение — `PK_CUSTOMERS`.

### **Шаг 35. Функциональная проверка выполнения транзакций**

Необходимо подтвердить, что итоговая инфраструктура позволяет выполнять новые транзакции с объектами, расположенными в разных табличных пространствах.

Данный этап выполняется под пользователем `APP_STORAGE` в отдельной сессии с отключённым автоматическим подтверждением транзакций.

При использовании SQL\*Plus выполните:

```
SET AUTOCOMMIT OFF
```

Убедитесь в отсутствии незавершённых изменений в данной сессии.

Проверьте, что выбранные контрольные идентификаторы свободны:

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

Создайте точку сохранения транзакции:

```
SAVEPOINT before_final_test;
```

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
    'Final Audit Customer',
    'final_audit@example.com',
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
    2500,
    'NEW',
    'Final functional audit'
);
```

Выполните соединение таблиц:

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

Измените контрольный заказ:

```
UPDATE orders
SET
    amount = 3000,
    order_status = 'COMPLETED'
WHERE order_id = 10001;
```

Проверьте изменения:

```
SELECT
    order_id,
    amount,
    order_status
FROM orders
WHERE order_id = 10001;
```

Удалите контрольный заказ:

```
DELETE FROM orders
WHERE order_id = 10001;
```

Проверьте его отсутствие:

```
SELECT COUNT(*)
FROM orders
WHERE order_id = 10001;
```

Отмените всю контрольную транзакцию:

```
ROLLBACK TO before_final_test;

ROLLBACK;
```

Повторно проверьте количество клиентов, заказов и общую сумму заказов.

```
SELECT COUNT(*)
FROM customers;
```

```
SELECT
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders;
```

Ожидаемые результаты — 1000 клиентов, 10 000 заказов и общая сумма 500 050 000.

В ходе данного эксперимента не допускается выполнение DDL-команд между созданием точки сохранения и откатом транзакции.

Функциональный тест подтверждает, что Oracle может одновременно работать с таблицами из `TS_APP_DATA` и `TS_APP_ARCHIVE`, а также обновлять обслуживающие их индексы в `TS_APP_INDEX`.

### **Шаг 36. Функциональная проверка ограничений целостности**

Проведите три контролируемых эксперимента с нарушением ограничений.

#### **Эксперимент 1. Нарушение первичного ключа**

Попробуйте добавить клиента с уже существующим идентификатором:

```
INSERT INTO customers (
    customer_id,
    full_name
)
VALUES (
    1,
    'Duplicate Customer'
);
```

Ожидаемая ошибка:

```
ORA-00001: unique constraint violated
```

#### **Эксперимент 2. Нарушение внешнего ключа**

Попробуйте добавить заказ для отсутствующего клиента:

```
INSERT INTO orders (
    order_id,
    customer_id,
    order_date,
    amount
)
VALUES (
    10002,
    999999,
    SYSDATE,
    1000
);
```

Ожидаемая ошибка:

```
ORA-02291: integrity constraint violated -
parent key not found
```

#### **Эксперимент 3. Нарушение проверочного ограничения**

Попробуйте добавить заказ с отрицательной суммой:

```
INSERT INTO orders (
    order_id,
    customer_id,
    order_date,
    amount
)
VALUES (
    10003,
    1,
    SYSDATE,
    -100
);
```

Ожидаемая ошибка:

```
ORA-02290: check constraint violated
```

Завершите эксперименты командой:

```
ROLLBACK;
```

Заполните таблицу:

| Проверяемое ограничение | Ожидаемый код ошибки | Фактический код ошибки | Статус |
| ----------------------- | -------------------- | ---------------------- | ------ |
| PRIMARY KEY             | ORA-00001            |                        |        |
| FOREIGN KEY             | ORA-02291            |                        |        |
| CHECK                   | ORA-02290            |                        |        |

В данном случае появление предусмотренной ошибки считается успешным результатом проверки, поскольку подтверждает функционирование механизма обеспечения целостности.

Если какой-либо запрос завершился успешно, необходимо откатить изменения и зарегистрировать несоответствие.

### **Шаг 37. Разработка автоматизированного итогового проверочного скрипта**

На основании выполненных проверок необходимо сформировать единый SQL-скрипт, позволяющий повторно проверить основную конфигурацию учебной инфраструктуры.

Создайте файл:

```
audit_configuration.sql
```

Включите в него следующий базовый блок проверок.

```
WITH checks AS (

    SELECT
        'CFG-01' AS check_id,
        'Required tablespaces' AS check_name,
        4 AS expected_value,
        COUNT(*) AS actual_value
    FROM dba_tablespaces
    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX',
        'TS_APP_ARCHIVE',
        'TS_APP_TEMP'
    )

    UNION ALL

    SELECT
        'CFG-02',
        'Online tablespaces',
        4,
        COUNT(*)
    FROM dba_tablespaces
    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX',
        'TS_APP_ARCHIVE',
        'TS_APP_TEMP'
    )
    AND status = 'ONLINE'

    UNION ALL

    SELECT
        'CFG-03',
        'Permanent datafiles',
        4,
        COUNT(*)
    FROM dba_data_files
    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX',
        'TS_APP_ARCHIVE'
    )

    UNION ALL

    SELECT
        'CFG-04',
        'Temporary files',
        1,
        COUNT(*)
    FROM dba_temp_files
    WHERE tablespace_name = 'TS_APP_TEMP'

    UNION ALL

    SELECT
        'CFG-05',
        'Autoextend enabled datafiles',
        4,
        COUNT(*)
    FROM dba_data_files
    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX',
        'TS_APP_ARCHIVE'
    )
    AND autoextensible = 'YES'

    UNION ALL

    SELECT
        'CFG-06',
        'Autoextend enabled tempfiles',
        1,
        COUNT(*)
    FROM dba_temp_files
    WHERE tablespace_name = 'TS_APP_TEMP'
      AND autoextensible = 'YES'

    UNION ALL

    SELECT
        'CFG-07',
        'Correct user configuration',
        1,
        COUNT(*)
    FROM dba_users
    WHERE username = 'APP_STORAGE'
      AND account_status = 'OPEN'
      AND default_tablespace = 'TS_APP_DATA'
      AND temporary_tablespace = 'TS_APP_TEMP'

    UNION ALL

    SELECT
        'CFG-08',
        'Data quota bytes',
        160 * POWER(1024, 2),
        NVL(MAX(max_bytes), -2)
    FROM dba_ts_quotas
    WHERE username = 'APP_STORAGE'
      AND tablespace_name = 'TS_APP_DATA'

    UNION ALL

    SELECT
        'CFG-09',
        'Index quota bytes',
        80 * POWER(1024, 2),
        NVL(MAX(max_bytes), -2)
    FROM dba_ts_quotas
    WHERE username = 'APP_STORAGE'
      AND tablespace_name = 'TS_APP_INDEX'

    UNION ALL

    SELECT
        'CFG-10',
        'Archive quota bytes',
        48 * POWER(1024, 2),
        NVL(MAX(max_bytes), -2)
    FROM dba_ts_quotas
    WHERE username = 'APP_STORAGE'
      AND tablespace_name = 'TS_APP_ARCHIVE'

    UNION ALL

    SELECT
        'CFG-11',
        'Correct table placement',
        4,
        COUNT(*)
    FROM dba_tables
    WHERE owner = 'APP_STORAGE'
      AND (
          (
              table_name IN (
                  'CUSTOMERS',
                  'SPACE_RECLAIM_TEST'
              )
              AND tablespace_name = 'TS_APP_DATA'
          )

          OR

          (
              table_name IN (
                  'ORDERS',
                  'STORAGE_PROBE'
              )
              AND tablespace_name = 'TS_APP_ARCHIVE'
          )
      )

    UNION ALL

    SELECT
        'CFG-12',
        'Correct and valid indexes',
        3,
        COUNT(*)
    FROM dba_indexes
    WHERE owner = 'APP_STORAGE'
      AND index_name IN (
          'PK_CUSTOMERS',
          'PK_ORDERS',
          'IDX_ORDERS_CUSTOMER'
      )
      AND tablespace_name = 'TS_APP_INDEX'
      AND status = 'VALID'

    UNION ALL

    SELECT
        'CFG-13',
        'Unusable indexes',
        0,
        COUNT(*)
    FROM dba_indexes
    WHERE owner = 'APP_STORAGE'
      AND status = 'UNUSABLE'

    UNION ALL

    SELECT
        'CFG-14',
        'Direct DBA role grants',
        0,
        COUNT(*)
    FROM dba_role_privs
    WHERE grantee = 'APP_STORAGE'
      AND granted_role = 'DBA'

    UNION ALL

    SELECT
        'CFG-15',
        'Unlimited tablespace privilege',
        0,
        COUNT(*)
    FROM dba_sys_privs
    WHERE grantee = 'APP_STORAGE'
      AND privilege = 'UNLIMITED TABLESPACE'

    UNION ALL

    SELECT
        'CFG-16',
        'Archive datafile expanded',
        1,
        COUNT(*)
    FROM dba_data_files
    WHERE tablespace_name = 'TS_APP_ARCHIVE'
      AND bytes > 8 * POWER(1024, 2)

)

SELECT
    check_id,
    check_name,
    expected_value,
    actual_value,

    CASE
        WHEN expected_value = actual_value
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result

FROM checks

ORDER BY check_id;
```

Выполните скрипт и проанализируйте результаты.

Данный скрипт представляет собой базовый автоматизированный контроль итоговой конфигурации.

Проверка `CFG-16` подтверждает увеличение файла относительно первоначального размера, но не устанавливает причину увеличения. Подтверждение использования AUTOEXTEND выполняется отдельно на основании истории операций.

Самостоятельно дополните скрипт следующими проверками:

- Соответствие количества файлов каждому пространству.
- Соответствие максимальных размеров файлов.
- Соответствие шагов AUTOEXTEND.
- Соответствие размера экстентов `TS_APP_ARCHIVE`.
- Отсутствие отсутствующих обязательных объектов.
- Наличие и состояние необходимых ограничений.
- Отсутствие учебных файлов, требующих восстановления.

Для каждой дополнительной проверки необходимо присвоить уникальный идентификатор, определить ожидаемый результат и сформировать итоговый статус.

### **Шаг 38. Разработка автоматизированного скрипта проверки пользовательских данных**

Создайте отдельный файл:

```
audit_data.sql
```

Данный скрипт должен выполняться под пользователем `APP_STORAGE`.

```
WITH checks AS (

    SELECT
        'DATA-01' AS check_id,
        'Customers count' AS check_name,
        1000 AS expected_value,
        COUNT(*) AS actual_value
    FROM customers

    UNION ALL

    SELECT
        'DATA-02',
        'Orders count',
        10000,
        COUNT(*)
    FROM orders

    UNION ALL

    SELECT
        'DATA-03',
        'Total order amount',
        500050000,
        SUM(amount)
    FROM orders

    UNION ALL

    SELECT
        'DATA-04',
        'Minimum order amount',
        10,
        MIN(amount)
    FROM orders

    UNION ALL

    SELECT
        'DATA-05',
        'Maximum order amount',
        100000,
        MAX(amount)
    FROM orders

    UNION ALL

    SELECT
        'DATA-06',
        'Unique customers in orders',
        1000,
        COUNT(DISTINCT customer_id)
    FROM orders

    UNION ALL

    SELECT
        'DATA-07',
        'Orphan orders',
        0,
        COUNT(*)
    FROM orders o
    LEFT JOIN customers c
        ON o.customer_id = c.customer_id
    WHERE c.customer_id IS NULL

    UNION ALL

    SELECT
        'DATA-08',
        'Storage probe rows',
        1,
        COUNT(*)
    FROM storage_probe

    UNION ALL

    SELECT
        'DATA-09',
        'Reclaim test rows',
        100,
        COUNT(*)
    FROM space_reclaim_test

    UNION ALL

    SELECT
        'DATA-10',
        'Reclaim test payload length',
        50000,
        SUM(LENGTH(payload))
    FROM space_reclaim_test

    UNION ALL

    SELECT
        'DATA-11',
        'Negative order amounts',
        0,
        COUNT(*)
    FROM orders
    WHERE amount < 0

    UNION ALL

    SELECT
        'DATA-12',
        'Customers with wrong order count',
        0,
        COUNT(*)
    FROM (
        SELECT
            c.customer_id
        FROM customers c
        LEFT JOIN orders o
            ON c.customer_id = o.customer_id
        GROUP BY c.customer_id
        HAVING COUNT(o.order_id) <> 10
    )

)

SELECT
    check_id,
    check_name,
    expected_value,
    actual_value,

    CASE
        WHEN expected_value = actual_value
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result

FROM checks

ORDER BY check_id;
```

Выполните скрипт.

Необходимо получить перечень результатов всех проверок и проанализировать обнаруженные отклонения.

Самостоятельно дополните скрипт проверками содержимого таблиц через двустороннее сравнение с ожидаемыми наборами данных.

### **Шаг 39. Формирование автоматически сохраняемого SQL-отчёта**

Организуйте запуск подготовленных проверок с сохранением результатов.

Создайте файл `run_configuration_audit.sql`:

```
WHENEVER SQLERROR EXIT FAILURE ROLLBACK
WHENEVER OSERROR EXIT FAILURE ROLLBACK

SET ECHO ON
SET TIMING ON
SET LINESIZE 250
SET PAGESIZE 100

SPOOL results/configuration_audit.log

PROMPT ========================================
PROMPT ORACLE TABLESPACES CONFIGURATION AUDIT
PROMPT ========================================

SELECT
    name,
    dbid,
    db_unique_name,
    open_mode
FROM v$database;

SELECT
    USER,
    SYSTIMESTAMP
FROM dual;

@audit_configuration.sql

PROMPT ========================================
PROMPT CONFIGURATION AUDIT FINISHED
PROMPT ========================================

SPOOL OFF

EXIT SUCCESS ROLLBACK
```

Создайте файл `run_data_audit.sql`:

```
WHENEVER SQLERROR EXIT FAILURE ROLLBACK
WHENEVER OSERROR EXIT FAILURE ROLLBACK

SET ECHO ON
SET TIMING ON
SET LINESIZE 250
SET PAGESIZE 100

SPOOL results/data_audit.log

PROMPT ========================================
PROMPT ORACLE USER DATA AUDIT
PROMPT ========================================

SELECT
    USER,
    SYSTIMESTAMP
FROM dual;

@audit_data.sql

PROMPT ========================================
PROMPT DATA AUDIT FINISHED
PROMPT ========================================

SPOOL OFF

EXIT SUCCESS ROLLBACK
```

Перед выполнением убедитесь, что каталог `results` существует:

```
mkdir -p results
```

Запустите административную проверку:

```
sqlplus / as sysdba @run_configuration_audit.sql
```

Запустите пользовательскую проверку:

```
sqlplus app_storage @run_data_audit.sql
```

При использовании сетевого подключения укажите соответствующий идентификатор службы Oracle.

Пароль необходимо вводить по запросу, а не передавать в аргументах командной строки.

Проверьте наличие сформированных журналов:

```
ls -lh results/
```

Проанализируйте результаты:

```
grep -nE 'PASS|FAIL|WARNING' results/configuration_audit.log
```

```
grep -nE 'PASS|FAIL|WARNING' results/data_audit.log
```

Обратите внимание: наличие текста `PASS` или `FAIL` внутри самой записанной SQL-команды не является результатом проверки. При анализе журнала необходимо отделять текст запроса от строк возвращаемых данных.

Команда `WHENEVER SQLERROR` позволяет завершить скрипт при ошибке SQL или PL/SQL. Однако возврат значения `FAIL` внутри выражения `CASE` не является ошибкой SQL и самостоятельно не приводит к ненулевому коду завершения процесса.

В качестве дополнительного улучшения необходимо реализовать отдельный механизм, завершающий проверку с ненулевым кодом при обнаружении критических несоответствий.

### **Шаг 40. Формирование реестра выявленных несоответствий**

На основании всех выполненных проверок составьте реестр проблем.

| ID     | Проверяемый компонент | Ожидаемое состояние | Фактическое состояние | Критичность | Рекомендация |
| ------ | --------------------- | ------------------- | --------------------- | ----------- | ------------ |
| INC-01 |                       |                     |                       |             |              |
| INC-02 |                       |                     |                       |             |              |
| INC-03 |                       |                     |                       |             |              |

Используйте следующие категории критичности.

| Категория        | Описание                                                 | Пример                                    |
| ---------------- | -------------------------------------------------------- | ----------------------------------------- |
| CRITICAL         | Нарушена работоспособность или целостность данных        | Отсутствует ORDERS, потеряны записи       |
| HIGH             | Не выполнено существенное требование конфигурации        | Индекс UNUSABLE, пространство OFFLINE     |
| MEDIUM           | Конфигурация работоспособна, но отличается от требований | Неправильная квота или шаг AUTOEXTEND     |
| LOW              | Некритическое отклонение                                 | Неудачная система именования              |
| EVIDENCE_MISSING | Недостаточно доказательств исторической операции         | Отсутствует журнал эксперимента READ ONLY |

Категория `EVIDENCE_MISSING` характеризует недостаточность доказательств, а не техническую неисправность базы данных.

Для каждого обнаруженного несоответствия необходимо определить:

1. Какой запрос позволил его обнаружить.
2. Каково ожидаемое состояние.
3. Каково фактическое состояние.
4. Какова возможная причина.
5. Какие последствия может иметь несоответствие.
6. Какие команды могут использоваться для его устранения.
7. Требуется ли согласование административного изменения.
8. Каким запросом необходимо проверить результат устранения.

Если несоответствия отсутствуют, необходимо явно указать, что они не обнаружены в пределах выполненного набора проверок.

### **Шаг 41. Подготовка плана устранения несоответствий**

Если в ходе проверки были выявлены проблемы, подготовьте рекомендации по их устранению.

| Несоответствие                                | Возможный способ устранения                          | Проверка результата             |
| --------------------------------------------- | ---------------------------------------------------- | ------------------------------- |
| AUTOEXTEND выключен                           | Изменение параметров файла                           | DBA_DATA_FILES                  |
| Неправильная квота                            | ALTER USER QUOTA                                     | DBA_TS_QUOTAS                   |
| Индекс UNUSABLE                               | ALTER INDEX REBUILD                                  | DBA_INDEXES                     |
| Таблица находится в неправильном пространстве | ALTER TABLE MOVE                                     | DBA_TABLES и DBA_SEGMENTS       |
| Пространство READ ONLY                        | ALTER TABLESPACE READ WRITE                          | DBA_TABLESPACES                 |
| Пространство OFFLINE                          | Анализ состояния файлов и восстановление доступности | DBA_TABLESPACES, V$RECOVER_FILE |
| Недостаточно свободного пространства          | RESIZE, ADD DATAFILE или изменение AUTOEXTEND        | DBA_FREE_SPACE                  |
| Отсутствуют исторические доказательства       | Организация нового контролируемого эксперимента      | Новый журнал выполнения         |

В рамках основной части задания автоматически выполнять исправления не требуется.

Если преподавателем разрешено устранение несоответствий, необходимо сохранить результаты первоначального аудита и после исправления сформировать отдельный повторный отчёт.

Не допускается заменять первоначальный результат проверки исправленным результатом без документирования изменений.

При отсутствии исторических доказательств допускается повторить отдельный эксперимент на собственной учебной инфраструктуре при соблюдении необходимых ограничений.

Такое повторное выполнение должно иметь собственную дату и журнал. Оно подтверждает выполнение нового эксперимента, но не доказывает, что аналогичная операция выполнялась во втором задании.

### **Шаг 42. Расчёт итоговых показателей аудита**

Определите количество проведённых проверок по каждому статусу.

| Категория      | Количество |
| -------------- | ---------- |
| PASS           |            |
| FAIL           |            |
| WARNING        |            |
| NOT_VERIFIED   |            |
| NOT_APPLICABLE |            |
| Всего          |            |

Отдельно сформируйте статистику по трём направлениям.

| Направление            | Всего проверок | PASS | FAIL | WARNING | NOT_VERIFIED | NOT_APPLICABLE |
| ---------------------- | -------------- | ---- | ---- | ------- | ------------ | -------------- |
| Конфигурационный аудит |                |      |      |         |              |                |
| Исторический аудит     |                |      |      |         |              |                |
| Функциональный аудит   |                |      |      |         |              |                |

Рассчитайте процент подтверждённых требований.

```
Количество применимых проверок =
Общее количество проверок - NOT_APPLICABLE

Процент подтверждённых требований =
PASS / Количество применимых проверок × 100%
```

Проверки со статусом `NOT_VERIFIED` не должны автоматически считаться успешными.

Пример расчёта:

```
Всего проверок: 60
PASS: 54
FAIL: 2
WARNING: 1
NOT_VERIFIED: 3
NOT_APPLICABLE: 0

Процент подтверждённых требований:

54 / 60 × 100% = 90%
```

Высокий общий процент успешных проверок не гарантирует приемлемое состояние инфраструктуры.

Например, одна критическая ошибка, связанная с потерей пользовательских данных, может иметь значительно большее значение, чем десятки успешно выполненных конфигурационных проверок.

Итоговый вывод необходимо формировать с учётом критичности обнаруженных несоответствий.

### **Шаг 43. Подготовка итогового отчёта**

Сформируйте итоговый отчёт в формате Markdown.

Рекомендуемая структура:

```
oracle_tablespaces_audit/
│
├── previous_results/
│   ├── practice_01_report.md
│   ├── practice_02_report.md
│   ├── baseline.md
│   ├── changes.md
│   ├── tablespaces_admin.log
│   └── tablespaces_user.log
│
├── scripts/
│   ├── audit_configuration.sql
│   ├── audit_data.sql
│   ├── audit_history.sql
│   ├── audit_segments.sql
│   ├── audit_extents.sql
│   ├── audit_quotas.sql
│   ├── audit_constraints.sql
│   ├── run_configuration_audit.sql
│   └── run_data_audit.sql
│
├── results/
│   ├── configuration_audit.log
│   ├── data_audit.log
│   ├── historical_audit.log
│   ├── functional_test.log
│   └── relevant_alert_log.txt
│
├── evidence_matrix.md
├── incidents.md
└── audit_report.md
```

Структура каталогов может быть адаптирована. При использовании приведённых команд запуска необходимо учитывать фактическое расположение SQL-скриптов и каталога результатов.

Файл `audit_report.md` должен содержать следующие разделы:

```
# Итоговый аудит табличных пространств Oracle Database

## 1. Сведения об исполнителе

## 2. Описание рабочего окружения

## 3. Идентификация базы данных

## 4. Требования к итоговой конфигурации

## 5. Проверка табличных пространств

## 6. Проверка физических файлов

## 7. Проверка AUTOEXTEND

## 8. Проверка пользовательских квот

## 9. Проверка размещения таблиц

## 10. Проверка размещения индексов

## 11. Проверка сегментов и экстентов

## 12. Анализ свободного пространства

## 13. Подтверждение административных операций

## 14. Анализ диагностических журналов

## 15. Анализ записей аудита

## 16. Проверка пользовательских данных

## 17. Проверка ограничений целостности

## 18. Функциональная проверка

## 19. Результаты автоматизированного аудита

## 20. Выявленные несоответствия

## 21. Рекомендации по устранению

## 22. Итоговая оценка инфраструктуры

## 23. Ответы на вопросы для рефлексии

## 24. Заключение
```

В отчёте необходимо привести фактические результаты выполнения SQL-запросов.

Одного указания ожидаемых значений или описания SQL-команд недостаточно.

Для каждого существенного утверждения о выполненной операции необходимо указывать источник подтверждения: результат диагностического запроса, строку журнала, запись аудита или сохранённое промежуточное состояние.

## **4. Подсказки по ключевым частям**

### **4.1. Различие между проверкой текущего состояния и подтверждением истории**

Необходимо разграничивать два принципиально разных вопроса.

Первый вопрос: соответствует ли объект установленным требованиям в настоящий момент?

Второй вопрос: выполнялись ли ранее определённые административные операции?

Например, запрос:

```
SELECT
    tablespace_name,
    status
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_ARCHIVE';
```

может возвратить:

```
TS_APP_ARCHIVE    ONLINE
```

Данный результат подтверждает текущее состояние пространства.

Однако он не позволяет установить:

- Переводилось ли пространство в READ ONLY.
- Отключалось ли пространство посредством OFFLINE.
- Когда выполнялось переключение состояния.
- Кто выполнял соответствующую команду.
- Возникали ли ошибки.
- Сколько времени пространство было недоступно.

Для получения исторических сведений необходимы дополнительные источники.

| Источник        | Текущее состояние                | История операций                   |
| --------------- | -------------------------------- | ---------------------------------- |
| DBA_TABLESPACES | Да                               | Нет                                |
| DBA_DATA_FILES  | Да                               | Нет                                |
| DBA_SEGMENTS    | Да                               | Нет                                |
| DBA_OBJECTS     | Частично                         | Ограниченно                        |
| SQL\*Plus SPOOL | На момент выполнения запросов    | Да, в пределах журнала             |
| Alert Log       | Частично                         | Отдельные административные события |
| DBA_AUDIT_TRAIL | Не является основным назначением | Да, для аудируемых операций        |

### **4.2. Принцип сравнения ожидаемого и фактического состояния**

Большинство автоматизированных проверок строится на сопоставлении двух наборов информации:

- Требуемого состояния, определённого условиями задания.
- Фактического состояния, полученного из Oracle Database.

Пример простой проверки:

```
SELECT
    CASE
        WHEN COUNT(*) = 1
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_DATA';
```

Более подробная проверка должна учитывать не только существование пространства, но и его характеристики.

```
SELECT
    CASE
        WHEN COUNT(*) = 1
            THEN 'PASS'
        ELSE 'FAIL'
    END AS audit_result
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_DATA'
  AND contents = 'PERMANENT'
  AND status = 'ONLINE'
  AND extent_management = 'LOCAL';
```

Самостоятельно определите, какие дополнительные параметры необходимо включить в проверку для полного соответствия требованиям первого и второго заданий.

### **4.3. Почему при аудите используется LEFT JOIN**

При проверке существования объектов необходимо учитывать возможность того, что обязательный объект отсутствует.

Рассмотрим запрос:

```
SELECT
    table_name,
    tablespace_name
FROM dba_tables
WHERE owner = 'APP_STORAGE'
  AND table_name = 'ORDERS';
```

Если таблица `ORDERS` отсутствует, запрос не вернёт ни одной записи.

При большом количестве проверяемых объектов отсутствие отдельной записи можно не заметить.

Для решения проблемы формируется ожидаемый набор объектов:

```
WITH expected AS (
    SELECT 'CUSTOMERS' AS table_name FROM dual
    UNION ALL
    SELECT 'ORDERS' FROM dual
)
SELECT
    e.table_name,
    t.tablespace_name,

    CASE
        WHEN t.table_name IS NULL
            THEN 'FAIL'
        ELSE 'PASS'
    END AS audit_result

FROM expected e

LEFT JOIN dba_tables t
    ON e.table_name = t.table_name
   AND t.owner = 'APP_STORAGE';
```

В данном случае отсутствующий объект будет явно представлен в результате проверки.

Использование обычного `INNER JOIN` могло бы исключить отсутствующий объект из итогового набора.

### **4.4. Проверка фактического увеличения файла**

Необходимо разграничивать следующие показатели:

| Показатель     | Значение                                                 |
| -------------- | -------------------------------------------------------- |
| AUTOEXTENSIBLE | Разрешение автоматического увеличения                    |
| BYTES          | Текущий размер файла                                     |
| MAXBYTES       | Максимальный размер файла при соответствующих настройках |
| INCREMENT_BY   | Шаг автоматического увеличения в блоках Oracle           |

Рассмотрим условное состояние файла:

```
Первоначальный размер: 8 МБ
Текущий размер: 20 МБ
Максимальный размер: 64 МБ
AUTOEXTEND: YES
```

Из данной информации можно достоверно установить, что текущий размер превышает первоначальный на 12 МБ.

Однако нельзя однозначно установить, была ли выполнена команда `RESIZE` или файл увеличился посредством AUTOEXTEND.

Для подтверждения конкретного механизма необходима история изменений.

### **4.5. Использование идентификаторов объектов**

При анализе объектов используются два важных идентификатора.

```
SELECT
    object_name,
    object_id,
    data_object_id
FROM user_objects
WHERE object_name = 'ORDERS';
```

| Параметр       | Назначение                                                  |
| -------------- | ----------------------------------------------------------- |
| OBJECT_ID      | Идентификатор логического объекта в словаре данных          |
| DATA_OBJECT_ID | Идентификатор соответствующего физического объекта хранения |

При обычном перемещении heap-таблицы формируется новый сегмент.

Значения идентификаторов в диаграмме являются условными.

Сравнение идентификаторов и ROWID позволяет исследовать изменение физической организации хранения, но должно сопровождаться проверкой фактически выполненных команд.

### **4.6. Ограничения использования LAST_DDL_TIME**

Получить сведения о времени последнего DDL-изменения можно следующим запросом:

```
SELECT
    object_name,
    created,
    last_ddl_time
FROM user_objects
WHERE object_name = 'ORDERS';
```

Необходимо учитывать, что поле `LAST_DDL_TIME` может изменяться вследствие различных DDL-операций, включая изменение структуры объекта и отдельные операции управления привилегиями.

Например, если таблица была перемещена в понедельник, а во вторник была выполнена другая DDL-операция с данной таблицей, значение `LAST_DDL_TIME` может соответствовать вторнику.

Поэтому данный столбец нельзя использовать как универсальный журнал административных операций.

### **4.7. Различие между журналированием SQL\*Plus и серверным аудитом**

Команда:

```
SPOOL operations.log
```

позволяет сохранять вывод SQL*Plus в текстовый файл на компьютере, где запущен клиент SQL*Plus.

С помощью дополнительных настроек:

```
SET ECHO ON
SET TIMING ON
```

можно сохранять выполняемые из скрипта команды и сведения о продолжительности их выполнения.

Однако журналы SQL\*Plus имеют следующие ограничения:

- Они создаются только при включённом журналировании.
- Они относятся к определённому клиентскому подключению.
- Они не содержат автоматически действия других пользователей.
- Они могут быть изменены средствами операционной системы.
- Они не являются независимым защищённым серверным аудитом.

Механизм аудита Oracle формирует записи на уровне СУБД в соответствии с действующими настройками и политиками.

Для повышения достоверности проверки рекомендуется сопоставлять клиентские журналы с серверными источниками информации и текущим состоянием объектов.

### **4.8. Почему отсутствие записи аудита не доказывает отсутствие операции**

Рассмотрим ситуацию, при которой администратор выполнил:

```
ALTER TABLESPACE ts_app_archive READ ONLY;
```

Однако соответствующая запись отсутствует в `DBA_AUDIT_TRAIL`.

Возможные причины:

- Аудит данной операции не был включён.
- Записи сохранялись средствами операционной системы.
- Операция выполнялась через привилегированное подключение.
- Запись находилась в другом механизме аудита.
- Записи были архивированы в соответствии с действующей политикой хранения.
- Использованный диагностический запрос не охватывает необходимый временной интервал.
- Запись не содержит ожидаемого имени объекта.

Таким образом, отсутствие записи необходимо классифицировать как недостаточность доказательств до проведения дополнительного исследования.

### **4.9. Проверка размеров сегментов и свободного пространства**

Существует несколько различных показателей объёма хранения.

| Показатель                                     | Источник                  |
| ---------------------------------------------- | ------------------------- |
| Полный размер физического файла                | DBA_DATA_FILES.BYTES      |
| Пространство файла для пользовательских данных | DBA_DATA_FILES.USER_BYTES |
| Выделенное сегменту пространство               | DBA_SEGMENTS.BYTES        |
| Размер отдельного экстента                     | DBA_EXTENTS.BYTES         |
| Свободное пространство                         | DBA_FREE_SPACE.BYTES      |
| Использованная пользовательская квота          | DBA_TS_QUOTAS.BYTES       |

Необходимо учитывать, что эти показатели описывают разные уровни хранения.

Например, размер файла 48 МБ не означает, что пользовательскими таблицами занято 48 МБ.

Часть пространства может использоваться для служебных структур Oracle, а часть — оставаться свободной для выделения новых экстентов.

Размер сегмента также не равен точному объёму содержащихся в нём пользовательских записей.

### **4.10. Почему нельзя использовать NUM_ROWS для подтверждения сохранности данных**

Представление `USER_TABLES` содержит информацию о статистике таблиц:

```
SELECT
    table_name,
    num_rows,
    last_analyzed
FROM user_tables;
```

Значение `NUM_ROWS` может быть устаревшим, поскольку отражает статистическую информацию, собранную в определённый момент времени.

Для подтверждения фактического количества записей необходимо выполнять:

```
SELECT COUNT(*)
FROM orders;
```

В рамках итогового аудита использование только `NUM_ROWS` является недостаточным доказательством сохранности пользовательских данных.

Дополнительно необходимо проверять контрольные суммы значений, диапазоны идентификаторов, распределение записей и связи между таблицами.

### **4.11. Различие между отрицательным тестом и ошибкой выполнения задания**

Некоторые операции предыдущих практических работ намеренно должны завершаться ошибками.

Например:

```
INSERT INTO orders (
    order_id,
    customer_id,
    order_date,
    amount
)
VALUES (
    10003,
    1,
    SYSDATE,
    -100
);
```

Если существует корректное ограничение:

```
CHECK (amount >= 0)
```

Oracle должна отклонить вставку.

В данном случае ошибка `ORA-02290` является ожидаемым результатом отрицательного теста.

| Ожидаемый результат                            | Фактический результат     | Статус проверки  |
| ---------------------------------------------- | ------------------------- | ---------------- |
| Операция должна завершиться успешно            | Успешно                   | PASS             |
| Операция должна завершиться успешно            | Ошибка                    | FAIL             |
| Операция должна завершиться ошибкой            | Получена ожидаемая ошибка | PASS             |
| Операция должна завершиться ошибкой            | Успешно                   | FAIL             |
| Операция должна завершиться конкретной ошибкой | Получена другая ошибка    | Требуется анализ |

Данный принцип необходимо применять при проверке квот, ограничений целостности, READ ONLY и OFFLINE.

### **4.12. Проверка фактического выполнения операций без изменения данных**

Для повторяемого аудита следует преимущественно использовать операции чтения.

```
SELECT ...
```

Такие проверки позволяют многократно исследовать конфигурацию, не изменяя состояние объектов.

Однако для проверки функциональной работоспособности могут потребоваться контролируемые DML-операции.

```
SAVEPOINT test_start;

INSERT INTO customers (
    customer_id,
    full_name
)
VALUES (
    1001,
    'Audit Test'
);

ROLLBACK TO test_start;
```

Подобный тест необходимо выполнять при отключённом автоматическом подтверждении транзакций.

Следует учитывать, что DDL-команды могут неявно подтверждать транзакции. Поэтому их нельзя включать между созданием точки сохранения и откатом контрольной DML-операции.

### **4.13. Проверка корректности автоматизированного аудита**

Успешное выполнение SQL-запроса означает только то, что Oracle смогла обработать соответствующую команду.

Например:

```
SELECT
    CASE
        WHEN COUNT(*) = 1
            THEN 'PASS'
        ELSE 'FAIL'
    END
FROM dba_tablespaces
WHERE tablespace_name = 'NON_EXISTENT_TS';
```

SQL-запрос завершится успешно, но результатом проверки будет `FAIL`.

Следовательно, необходимо разграничивать:

- Технический результат выполнения SQL-команды.
- Результат логической проверки конфигурации.
- Результат выполнения всего проверочного скрипта.

Если скрипт используется в автоматизированной системе мониторинга, рекомендуется предусмотреть обработку логических несоответствий и формирование соответствующего кода завершения.

### **4.14. Проверка воспроизводимости результатов**

Для подтверждения качества аудита необходимо повторно выполнить созданные проверочные скрипты.

При отсутствии изменений инфраструктуры следующие показатели должны оставаться стабильными:

- Количество табличных пространств.
- Количество физических файлов.
- Назначенные квоты.
- Размещение таблиц.
- Размещение индексов.
- Количество пользовательских записей.
- Общая сумма заказов.
- Состояние ограничений.

При этом некоторые динамические показатели могут изменяться:

- Текущий SCN.
- Время выполнения запросов.
- Использование временного пространства.
- Размер свободного пространства вследствие фоновых или пользовательских операций.
- Содержимое отдельных диагностических представлений.

Изменение динамического показателя не обязательно является признаком ошибки.

## **5. Что проверить перед отправкой (чек-лист)**

### **Подготовка**

- Используется инфраструктура предыдущих практических заданий.
- Проверено имя базы данных.
- Проверен DBID.
- Проверена версия Oracle Database.
- Проверен целевой экземпляр.
- Проверена PDB, если используется многоконтейнерная архитектура.
- Подготовлены предыдущие отчёты.
- Подготовлены журналы административных операций.
- Подготовлены исходные результаты измерений.

### **Проверка табличных пространств**

- Подтверждено существование TS_APP_DATA.
- Подтверждено существование TS_APP_INDEX.
- Подтверждено существование TS_APP_ARCHIVE.
- Подтверждено существование TS_APP_TEMP.
- Проверены типы пространств.
- Проверены состояния пространств.
- Проверены способы управления экстентами.
- Проверены параметры управления сегментами.
- Проверен размер экстентов TS_APP_ARCHIVE.
- Выполнена автоматизированная проверка характеристик.

### **Проверка физических файлов**

- Подтверждено наличие четырёх файлов данных.
- Подтверждено наличие одного временного файла.
- Подтверждено наличие двух файлов в TS_APP_DATA.
- Проверены текущие размеры файлов.
- Проверены максимальные размеры файлов.
- Проверены настройки AUTOEXTEND.
- Проверены шаги автоматического увеличения.
- Исследован резерв дальнейшего роста.
- Проверены физические файлы средствами ОС либо описано ограничение доступа.

### **Проверка пользовательских квот**

- Подтверждено существование APP_STORAGE.
- Проверено постоянное пространство по умолчанию.
- Проверено назначенное временное пространство.
- Проверены системные привилегии.
- Проверено отсутствие прямого предоставления роли DBA.
- Проверено отсутствие UNLIMITED TABLESPACE.
- Подтверждена квота TS_APP_DATA.
- Подтверждена квота TS_APP_INDEX.
- Подтверждена квота TS_APP_ARCHIVE.
- Исследован факт исчерпания квоты.
- Исследован факт восстановления квоты.

### **Проверка размещения объектов**

- Подтверждено существование CUSTOMERS.
- Подтверждено существование ORDERS.
- Подтверждено существование STORAGE_PROBE.
- Подтверждено существование SPACE_RECLAIM_TEST.
- Проверено размещение всех четырёх таблиц.
- Проверено размещение всех трёх индексов.
- Проверено состояние индексов.
- Проверены сегменты.
- Проверены экстенты.
- Проверено распределение экстентов по файлам.
- Выполнено сравнение ROWID.
- Выполнено сравнение DATA_OBJECT_ID.

### **Исторический аудит**

- Проанализировано выполнение RESIZE.
- Проанализировано отключение AUTOEXTEND.
- Проанализировано повторное включение AUTOEXTEND.
- Проанализировано добавление файла данных.
- Исследовано фактическое автоматическое расширение.
- Проанализировано перемещение таблицы.
- Проанализировано перестроение индексов.
- Проанализировано перемещение дополнительного индекса.
- Проанализированы эксперименты READ ONLY и READ WRITE.
- Проанализированы эксперименты OFFLINE и ONLINE.
- Проанализированы результаты DELETE.
- Проанализированы результаты SHRINK SPACE.
- Проанализированы результаты TRUNCATE.
- Исследован Alert Log при наличии доступа.
- Исследованы настройки аудита Oracle.
- Проверены доступные записи аудита.
- Сформирована хронология административных операций.
- Отмечены операции с недостаточными доказательствами.

### **Функциональная проверка**

- Подтверждено наличие 1000 клиентов.
- Подтверждено наличие 10 000 заказов.
- Подтверждена общая сумма заказов.
- Проверено распределение заказов по статусам.
- Проверено количество заказов на каждого клиента.
- Проверено отсутствие заказов без клиента.
- Проверено содержимое STORAGE_PROBE.
- Проверено содержимое SPACE_RECLAIM_TEST.
- Проверены первичные ключи.
- Проверен внешний ключ.
- Проверено ограничение CHECK.
- Выполнены отрицательные тесты.
- Выполнены контрольные операции INSERT, UPDATE и DELETE.
- Выполнен ROLLBACK контрольных изменений.
- Повторно подтверждена сохранность основных данных.

### **Подготовка итоговых материалов**

- Создан файл audit_configuration.sql.
- Создан файл audit_data.sql.
- Созданы скрипты запуска проверок.
- Сформированы журналы автоматизированных проверок.
- Сформирована матрица доказательств.
- Сформирован реестр несоответствий.
- Подготовлены рекомендации по устранению проблем.
- Рассчитан процент подтверждённых требований.
- Подготовлен итоговый отчёт в Markdown.
- Отчёт содержит фактические результаты выполнения.
- Пароли и конфиденциальные данные исключены из материалов.
- Подготовлены ответы на вопросы для рефлексии.

## **6. Советы по улучшению работы**

### **6.1. Создание единой системы идентификации проверок**

Рекомендуется присваивать каждой проверке уникальный идентификатор.

| Префикс | Категория                      |
| ------- | ------------------------------ |
| CFG     | Проверка конфигурации          |
| FILE    | Проверка физических файлов     |
| QUOTA   | Проверка пользовательских квот |
| SEG     | Проверка сегментов             |
| EXT     | Проверка экстентов             |
| HIST    | Историческая проверка          |
| DATA    | Проверка данных                |
| FUNC    | Функциональное тестирование    |
| SEC     | Проверка полномочий            |

Пример:

```
CFG-01 — Наличие обязательных табличных пространств
FILE-01 — Наличие второго файла TS_APP_DATA
QUOTA-01 — Соответствие квоты TS_APP_DATA
HIST-01 — Подтверждение фактического AUTOEXTEND
DATA-01 — Количество клиентов
FUNC-01 — Проверка INSERT
```

Такая система позволяет связывать результаты SQL-запросов, обнаруженные проблемы, отчёты и рекомендации.

### **6.2. Создание стандартизированного формата результатов проверки**

Рекомендуется формировать результаты автоматизированных проверок в едином виде.

| CHECK_ID | CHECK_NAME        | EXPECTED | ACTUAL | STATUS |
| -------- | ----------------- | -------- | ------ | ------ |
| CFG-01   | Tablespaces count | 4        | 4      | PASS   |
| FILE-01  | TS_APP_DATA files | 2        | 2      | PASS   |
| QUOTA-01 | Data quota MB     | 160      | 160    | PASS   |
| DATA-01  | Customers count   | 1000     | 1000   | PASS   |
| DATA-02  | Orders count      | 10000    | 10000  | PASS   |

Единый формат позволяет в дальнейшем сохранять результаты в CSV, анализировать их посредством Python и интегрировать проверочные скрипты с системами мониторинга.

### **6.3. Разработка механизма проверки наследуемых ролей**

В основной части задания проверяется непосредственное предоставление роли `DBA`.

В качестве дополнительного исследования проверьте иерархию ролей пользователя.

```
SELECT
    LEVEL AS role_level,
    grantee,
    granted_role,
    SYS_CONNECT_BY_PATH(
        granted_role,
        ' -> '
    ) AS role_path
FROM dba_role_privs
START WITH grantee = 'APP_STORAGE'
CONNECT BY NOCYCLE
    PRIOR granted_role = grantee;
```

Полученные результаты позволяют установить, какие дополнительные роли могут быть доступны пользователю через другие роли.

Также рекомендуется исследовать представления:

```
SELECT *
FROM session_privs;
```

```
SELECT *
FROM session_roles;
```

Последние два запроса необходимо выполнять под проверяемым пользователем, а не под `SYS`.

### **6.4. Создание контрольных сумм пользовательских данных**

В качестве дополнительного исследования можно разработать набор контрольных показателей содержимого таблиц.

Например:

```
SELECT
    COUNT(*) AS row_count,
    SUM(order_id) AS id_checksum,
    SUM(amount) AS amount_checksum,
    SUM(customer_id) AS customer_checksum,
    SUM(LENGTH(description)) AS description_checksum
FROM orders;
```

Такие показатели позволяют обнаружить часть изменений пользовательских данных.

Однако совпадение агрегированных контрольных показателей не гарантирует полную идентичность наборов данных.

Для более строгого контроля необходимо использовать детальное сравнение записей или корректно организованный механизм хеширования содержимого.

### **6.5. Формирование контрольных сумм файлов отчёта**

Для обнаружения случайных изменений сформированных журналов можно создать файл с контрольными суммами SHA-256.

```
sha256sum results/*.log > checksums.sha256
```

Для последующей проверки:

```
sha256sum -c checksums.sha256
```

При совпадении контрольных сумм выводится результат `OK`.

Контрольные суммы позволяют проверить, изменились ли файлы после формирования соответствующего списка хешей.

Однако самостоятельно сформированная контрольная сумма не подтверждает подлинность содержимого журнала. Для более надёжного подтверждения необходим доверенный способ хранения или независимая фиксация контрольной суммы.

### **6.6. Подготовка автоматизированного запуска через Bash**

В качестве дополнительного задания подготовьте Bash-скрипт, запускающий административный аудит.

Пример файла `run_audit.sh`:

```
#!/bin/bash

set -euo pipefail

if [ -z "${ORACLE_HOME:-}" ]; then
    echo "ORACLE_HOME is not configured"
    exit 1
fi

if [ -z "${ORACLE_SID:-}" ]; then
    echo "ORACLE_SID is not configured"
    exit 1
fi

echo "Oracle SID: $ORACLE_SID"

mkdir -p results

"$ORACLE_HOME/bin/sqlplus" \
    -L / as sysdba \
    @run_configuration_audit.sql

echo "SQL audit script completed"
```

Скрипт должен запускаться только пользователем, которому разрешено соответствующее административное подключение.

Дополнительно рекомендуется предусмотреть:

- Проверку целевого экземпляра.
- Проверку DBID.
- Проверку существования SQL-скрипта.
- Создание уникальных имён журналов.
- Обработку ошибок операционной системы.
- Обработку ошибок SQL.
- Подсчёт логических результатов `PASS` и `FAIL`.
- Формирование итогового отчёта.

Автоматизированный запуск должен использоваться преимущественно для диагностических запросов, а не для автоматического изменения конфигурации.

### **6.7. Разработка собственной системы мониторинга табличных пространств**

На основании выполненных проверок предложите структуру системы регулярного мониторинга.

Предложите периодичность выполнения отдельных проверок.

| Проверка                                 | Рекомендуемая учебная периодичность       |
| ---------------------------------------- | ----------------------------------------- |
| Доступность табличных пространств        | Каждые 5 минут                            |
| Заполнение файлов                        | Каждые 15 минут                           |
| Использование квот                       | Каждый час                                |
| Состояние индексов                       | Каждый час                                |
| Скорость роста сегментов                 | Ежедневно                                 |
| Соответствие конфигурации                | Ежедневно                                 |
| Анализ истории административных операций | Еженедельно                               |
| Полный функциональный аудит              | После значимых административных изменений |

Предложенные интервалы являются учебным примером. В реальной инфраструктуре периодичность определяется масштабом системы, допустимой нагрузкой и требованиями эксплуатации.

### **6.8. Разработка механизма обнаружения изменений конфигурации**

Предложите механизм сравнения двух снимков состояния базы данных:

Для реализации можно использовать периодический экспорт результатов следующих представлений:

- `DBA_TABLESPACES`.
- `DBA_DATA_FILES`.
- `DBA_TEMP_FILES`.
- `DBA_TS_QUOTAS`.
- `DBA_SEGMENTS`.
- `DBA_TABLES`.
- `DBA_INDEXES`.

Сравнение последовательных снимков позволяет выявлять изменения конфигурации даже при отсутствии полной истории SQL-команд.

Однако такой механизм определяет различия состояний, а не всегда точный способ, последовательность и причину произошедших изменений.

### **6.9. Разработка регламента аудита административных изменений**

На основании выполненных практических работ разработайте собственный регламент контроля изменений.

| Этап | Действие                             |
| ---- | ------------------------------------ |
| 1    | Определение требований к изменению   |
| 2    | Фиксация исходного состояния         |
| 3    | Проверка необходимых ресурсов        |
| 4    | Проверка полномочий                  |
| 5    | Выполнение административной операции |
| 6    | Сохранение журнала выполнения        |
| 7    | Проверка нового состояния            |
| 8    | Проверка работоспособности объектов  |
| 9    | Проверка сохранности данных          |
| 10   | Регистрация несоответствий           |
| 11   | Устранение проблем при необходимости |
| 12   | Повторный аудит                      |
| 13   | Формирование итогового отчёта        |

Регламент должен обеспечивать возможность последующего воспроизведения проверки другим администратором.

## **7. Вопросы для рефлексии (на подумать)**

**1. Почему текущее корректное состояние табличного пространства не является достаточным доказательством выполнения всех ранее запланированных административных операций?**

Рассмотрите различия между состоянием объекта и историей его изменений, особенности представлений словаря данных, назначение Alert Log, клиентских журналов и механизмов аудита Oracle.

Объясните, каким образом можно подтвердить факт временного перевода пространства в READ ONLY, если в настоящий момент оно снова доступно для чтения и записи.

**2. Каким образом можно установить, что физический файл действительно увеличился автоматически, а не был увеличен администратором посредством команды RESIZE?**

Рассмотрите первоначальные размеры файлов, промежуточные измерения, параметры AUTOEXTEND, выделение дополнительных экстентов и необходимость сохранения истории административных действий.

Предложите последовательность диагностических операций, позволяющую наиболее убедительно подтвердить использование автоматического расширения.

**3. Почему совпадение количества строк и общей суммы заказов до и после перемещения таблицы не гарантирует полной сохранности пользовательских данных?**

Рассмотрите ситуации, при которых отдельные записи могут измениться без изменения общего количества строк и суммы значений.

Предложите более строгие методы проверки, включая сравнение отдельных записей, использование оператора MINUS, контрольные суммы и проверку ограничений целостности.

**4. Представьте, что администратор разработал автоматизированный SQL-скрипт, который успешно завершился и обнаружил 95% соответствующих требованиям объектов. Можно ли считать состояние базы данных удовлетворительным?**

Рассмотрите критичность обнаруженных ошибок, различия между техническим выполнением SQL-команды и результатом логической проверки, возможную потерю данных, недоступность отдельных объектов и отсутствие исторических доказательств.

Объясните, почему итоговая оценка должна учитывать не только процент успешных проверок, но и характер выявленных проблем.

**5. Как необходимо организовать процесс администрирования Oracle Database, чтобы через несколько месяцев другой администратор мог установить, какие изменения выполнялись, кем, когда, по какой причине и к каким результатам они привели?**

Рассмотрите использование серверного аудита, журналов выполнения SQL-команд, регламентов административных изменений, периодических снимков конфигурации, защищённого хранения журналов, резервного копирования и автоматизированных проверок.

Предложите архитектуру процесса, позволяющего контролировать как текущее состояние инфраструктуры, так и историю её изменения.

## **8. Официальная документация для самостоятельного изучения**

| Документация                                                                                                                             | Содержание                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Tablespace Data Dictionary Views — Oracle Database 11g](https://docs.oracle.com/html/E25494_01/tspaces014.htm)                          | Представления словаря данных для администрирования табличных пространств |
| [DBA_DATA_FILES — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e24448/statviews_3143.htm)                      | Характеристики физических файлов данных                                  |
| [DBA_TS_QUOTAS — Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/18/refrn/DBA_TS_QUOTAS.html)                | Информация о пользовательских квотах                                     |
| [DBA_AUDIT_TRAIL — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e24448/statviews_3081.htm)                     | Представление традиционного аудита                                       |
| [AUDIT_TRAIL — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e24448/initparams017.htm)                          | Параметр настройки традиционного аудита                                  |
| [Verifying Security Access with Auditing — Oracle Database 11g](https://docs.oracle.com/cd/E29505_01/network.1111/e16543/auditing.htm)   | Организация и анализ аудита                                              |
| [Managing Diagnostic Data — Oracle Database 11g](https://docs.oracle.com/cd/E11882_01/server.112/e25494/diag.htm)                        | Диагностическая инфраструктура Oracle                                    |
| [Viewing the Alert Log — Oracle Database 11g](https://docs.oracle.com/html/E25494_01/diag005.htm)                                        | Работа с диагностическим журналом                                        |
| [ADRCI — Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-adr-command-interpreter-adrci.html) | Использование диагностической утилиты ADRCI                              |
| [WHENEVER SQLERROR — SQL\*Plus](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/WHENEVER-SQLERROR.html)              | Обработка ошибок при выполнении SQL-скриптов                             |
| [WHENEVER OSERROR — SQL\*Plus](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/WHENEVER-OSERROR.html)                | Обработка ошибок операционной системы                                    |

## **9. Ожидаемый результат практической работы**

По результатам выполнения завершающего практического задания необходимо подтвердить фактическое состояние инфраструктуры, сформированной в предыдущих двух работах.

| Компонент                                    | Ожидаемый результат      |
| -------------------------------------------- | ------------------------ |
| Постоянные табличные пространства            | 3                        |
| Временные табличные пространства             | 1                        |
| Файлы данных                                 | 4                        |
| Временные файлы                              | 1                        |
| Максимальный суммарный размер учебных файлов | 464 МБ                   |
| Пользовательские схемы                       | 1                        |
| Пользовательские таблицы                     | 4                        |
| Пользовательские индексы                     | 3                        |
| Индексы в состоянии VALID                    | 3                        |
| Клиенты                                      | 1 000                    |
| Заказы                                       | 10 000                   |
| Общая сумма заказов                          | 500 050 000              |
| Записи STORAGE_PROBE                         | 1                        |
| Записи SPACE_RECLAIM_TEST                    | 100                      |
| Общее количество записей                     | 11 101                   |
| Заказы без клиента                           | 0                        |
| Автоматизированные SQL-скрипты               | Подготовлены и выполнены |
| Конфигурационный аудит                       | Выполнен                 |
| Исторический аудит                           | Выполнен                 |
| Функциональный аудит                         | Выполнен                 |
| Матрица доказательств                        | Сформирована             |
| Реестр несоответствий                        | Сформирован              |
| Итоговый отчёт                               | Подготовлен              |

**Основным результатом является не только корректная конфигурация Oracle Database, но и возможность объективно подтвердить достижение результатов предыдущих практических заданий посредством воспроизводимых диагностических запросов, фактических результатов выполнения, журналов и других доступных источников информации.**

Если часть исторических операций не удалось подтвердить, это должно быть явно отражено в итоговом отчёте.
