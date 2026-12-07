# **Блок практических заданий. Создание и администрирование табличных пространств Oracle Database**

Блок состоит из трёх взаимосвязанных практических заданий, выполняемых последовательно на одной базе данных.

| №   | Название практического задания                                                | Содержание                                                                                                                                                                                                    |
| --- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Создание и первоначальная настройка табличных пространств                     | Создание постоянных и временных табличных пространств, настройка файлов данных, создание пользователей, распределение таблиц и индексов, настройка квот                                                       |
| 2   | Администрирование табличных пространств и управление дисковым пространством   | Изменение размеров файлов данных, добавление файлов, управление AUTOEXTEND, изменение состояний табличных пространств, перемещение объектов, управление квотами                                               |
| 3   | Контроль и аудит фактического выполнения операций с табличными пространствами | Проверка результатов предыдущих работ средствами словаря данных Oracle, анализ распределения пространства, выявление несоответствий, подтверждение работоспособности объектов и формирование итогового отчёта |

Все созданные в рамках первого задания объекты необходимо сохранить для выполнения последующих практических работ.

# **Практическое задание № 1. Создание и первоначальная настройка табличных пространств Oracle Database**

## **1. Цель**

Получить практические навыки создания и первоначальной настройки табличных пространств Oracle Database, изучить взаимосвязь между логической и физической организацией хранения данных, научиться управлять размещением пользовательских объектов, файлами данных и квотами пользователей.

В результате выполнения практического задания необходимо научиться:

- Получать информацию о существующих табличных пространствах.
- Различать постоянные, временные и UNDO-табличные пространства.
- Определять расположение физических файлов базы данных.
- Создавать постоянные табличные пространства.
- Создавать временные табличные пространства.
- Настраивать первоначальные размеры файлов данных.
- Настраивать автоматическое увеличение размеров файлов с использованием AUTOEXTEND.
- Устанавливать ограничения максимального размера файлов данных.
- Настраивать локальное управление экстентами.
- Настраивать автоматическое управление пространством сегментов.
- Создавать пользователей и назначать им табличные пространства.
- Настраивать квоты пользователей.
- Размещать таблицы и индексы в различных табличных пространствах.
- Загружать тестовые данные.
- Анализировать сегменты, экстенты и блоки.
- Определять объём занятого и свободного пространства.
- Использовать системные представления словаря данных Oracle для контроля организации хранения.

## **2. Условия выполнения**

Практическое задание выполняется на доступной базе данных Oracle Database и доступном сервере, на котором установлена СУБД. Допускается использование локальной установки Oracle Database, виртуальной машины, удалённого сервера или другой доступной учебной инфраструктуры.

При отсутствии собственной базы данных или доступного сервера задание можно выполнить на предоставленном учебном стенде, на котором имеется возможность устанавливать Oracle Database, создавать собственные базы данных и выполнять операции администрирования.

В качестве основной среды выполнения рассматривается Oracle Database 11g Release 2, установленная на сервере под управлением Linux. Допускается использование более поздних версий Oracle Database и других операционных систем с соответствующей адаптацией команд.

Для выполнения задания потребуется доступ к SQL\*Plus, Oracle SQL Developer, DBeaver или другому инструменту, позволяющему выполнять SQL-команды с необходимыми административными привилегиями.

При выполнении задания необходимо соблюдать следующие требования:

- Не изменять системные табличные пространства `SYSTEM` и `SYSAUX`.
- Не изменять существующие UNDO-табличные пространства.
- Не удалять существующие файлы данных.
- Не изменять параметры табличных пространств других пользователей.
- Не создавать пользовательские таблицы в схемах `SYS` и `SYSTEM`.
- Не предоставлять учебному пользователю роль `DBA`.
- Не использовать неограниченные квоты без необходимости.
- Не создавать файлы данных без предварительной проверки доступного дискового пространства.
- Не удалять созданные объекты после завершения задания.

При работе на общей базе данных необходимо использовать уникальные имена табличных пространств, пользователей и файлов данных. Например, к предлагаемым именам можно добавить собственный идентификатор.

## **3. Задание (шаги выполнения)**

### **Шаг 1. Изучение архитектуры создаваемого решения**

В рамках практической работы необходимо организовать логическое разделение пользовательских данных, индексов и временных операций.

Предполагается, что база данных используется условной информационной системой, в которой хранятся сведения о клиентах и их заказах.

Для организации хранения необходимо создать три табличных пространства.

| Табличное пространство | Тип       | Назначение                                             |
| ---------------------- | --------- | ------------------------------------------------------ |
| `TS_APP_DATA`          | PERMANENT | Хранение пользовательских таблиц и данных              |
| `TS_APP_INDEX`         | PERMANENT | Хранение индексов                                      |
| `TS_APP_TEMP`          | TEMPORARY | Выполнение операций, требующих временного пространства |

Дополнительно необходимо создать пользователя `APP_STORAGE`, который будет владельцем учебных таблиц и индексов.

Общая архитектура создаваемого решения:

```mermaid
flowchart TD
    DB[Oracle Database]

    DB --> DATA[TS_APP_DATA]
    DB --> IDX[TS_APP_INDEX]
    DB --> TEMP[TS_APP_TEMP]

    DATA --> DF1[app_data01.dbf]
    IDX --> DF2[app_index01.dbf]
    TEMP --> TF1[app_temp01.dbf]

    U[Пользователь APP_STORAGE]

    U --> T1[Таблица CUSTOMERS]
    U --> T2[Таблица ORDERS]
    U --> I1[Индексы]
    U --> TMP[Временные операции]

    T1 -. Размещение .-> DATA
    T2 -. Размещение .-> DATA
    I1 -. Размещение .-> IDX
    TMP -. Использование .-> TEMP
```

Разделение таблиц и индексов по различным табличным пространствам используется в данном задании для изучения механизмов администрирования и управления хранением. Само по себе такое разделение не гарантирует увеличения производительности базы данных.

### **Шаг 2. Подготовка рабочего окружения**

Подключитесь к доступному серверу Oracle Database.

При использовании Linux проверьте параметры рабочего окружения:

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

Проверьте доступность SQL\*Plus:

```
which sqlplus
```

Подключитесь к Oracle Database с административными привилегиями:

```
sqlplus / as sysdba
```

При использовании графического клиента создайте соответствующее административное подключение.

Получите информацию о версии Oracle Database:

```
SELECT *
FROM v$version;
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

Определите размер стандартного блока базы данных:

```
SHOW PARAMETER db_block_size;
```

Также можно использовать SQL-запрос:

```
SELECT
    name,
    value
FROM v$parameter
WHERE name = 'db_block_size';
```

Зафиксируйте в отчёте версию Oracle Database, имя базы данных, имя экземпляра, операционную систему и размер блока.

### **Шаг 3. Изучение существующих табличных пространств**

Перед созданием собственных табличных пространств необходимо исследовать текущую логическую структуру хранения базы данных.

Выполните запрос:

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
ORDER BY tablespace_name;
```

Проанализируйте полученные результаты.

| Столбец                    | Назначение                                                 |
| -------------------------- | ---------------------------------------------------------- |
| `TABLESPACE_NAME`          | Название табличного пространства                           |
| `CONTENTS`                 | Тип содержимого                                            |
| `STATUS`                   | Текущее состояние                                          |
| `BLOCK_SIZE`               | Размер блока                                               |
| `EXTENT_MANAGEMENT`        | Способ управления экстентами                               |
| `ALLOCATION_TYPE`          | Способ выделения экстентов                                 |
| `SEGMENT_SPACE_MANAGEMENT` | Способ управления свободным пространством внутри сегментов |
| `LOGGING`                  | Режим журналирования по умолчанию                          |
| `BIGFILE`                  | Принадлежность к типу Bigfile Tablespace                   |

Определите количество табличных пространств каждого типа:

```
SELECT
    contents,
    COUNT(*) AS tablespace_count
FROM dba_tablespaces
GROUP BY contents
ORDER BY contents;
```

Найдите системные табличные пространства:

```
SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name IN ('SYSTEM', 'SYSAUX');
```

Найдите временные табличные пространства:

```
SELECT
    tablespace_name,
    status,
    block_size
FROM dba_tablespaces
WHERE contents = 'TEMPORARY';
```

Найдите UNDO-табличные пространства:

```
SELECT
    tablespace_name,
    status
FROM dba_tablespaces
WHERE contents = 'UNDO';
```

Определите используемое экземпляром UNDO-табличное пространство:

```
SHOW PARAMETER undo_tablespace;
```

Определите постоянное и временное табличные пространства, назначенные по умолчанию на уровне базы данных:

```
SELECT
    property_name,
    property_value
FROM database_properties
WHERE property_name IN (
    'DEFAULT_PERMANENT_TABLESPACE',
    'DEFAULT_TEMP_TABLESPACE'
);
```

По результатам выполнения запросов составьте таблицу существующих табличных пространств.

| Название            | Тип | Состояние | Размер блока | Назначение |
| ------------------- | --- | --------- | ------------ | ---------- |
| SYSTEM              |     |           |              |            |
| SYSAUX              |     |           |              |            |
| USERS               |     |           |              |            |
| TEMP                |     |           |              |            |
| UNDOTBS1            |     |           |              |            |
| Другие пространства |     |           |              |            |

Фактические названия табличных пространств могут отличаться в зависимости от конфигурации базы данных.

### **Шаг 4. Изучение физических файлов существующих табличных пространств**

Получите информацию о файлах данных:

```
SELECT
    file_id,
    tablespace_name,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_size_mb,
    status,
    online_status
FROM dba_data_files
ORDER BY tablespace_name, file_id;
```

Получите информацию о временных файлах:

```
SELECT
    file_id,
    tablespace_name,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_size_mb,
    status
FROM dba_temp_files
ORDER BY tablespace_name, file_id;
```

Определите количество файлов данных для каждого постоянного табличного пространства:

```
SELECT
    tablespace_name,
    COUNT(*) AS file_count,
    ROUND(SUM(bytes) / POWER(1024, 2), 2) AS total_mb
FROM dba_data_files
GROUP BY tablespace_name
ORDER BY tablespace_name;
```

Сравните полученные результаты.

Необходимо определить:

- В каких каталогах размещаются файлы данных.
- Какие табличные пространства используют несколько файлов.
- Какие файлы имеют включённое автоматическое увеличение.
- Какой объём пространства уже выделен базе данных.
- Как отличаются файлы постоянных и временных табличных пространств.

Особое внимание уделите различию между логическим табличным пространством и физическим файлом данных.

Одно постоянное табличное пространство типа Smallfile может включать несколько файлов данных. Каждый файл данных относится только к одному табличному пространству.

### **Шаг 5. Проектирование параметров новых табличных пространств**

Перед выполнением команд создания необходимо определить параметры хранения.

В рамках задания используются следующие настройки:

| Параметр              | TS_APP_DATA  | TS_APP_INDEX | TS_APP_TEMP    |
| --------------------- | ------------ | ------------ | -------------- |
| Тип                   | PERMANENT    | PERMANENT    | TEMPORARY      |
| Тип файла             | DATAFILE     | DATAFILE     | TEMPFILE       |
| Первоначальный размер | 32 МБ        | 16 МБ        | 16 МБ          |
| AUTOEXTEND            | ON           | ON           | ON             |
| Шаг увеличения        | 8 МБ         | 4 МБ         | 4 МБ           |
| Максимальный размер   | 128 МБ       | 64 МБ        | 64 МБ          |
| Управление экстентами | LOCAL        | LOCAL        | LOCAL          |
| Выделение экстентов   | AUTOALLOCATE | AUTOALLOCATE | UNIFORM 1M     |
| Управление сегментами | AUTO         | AUTO         | Не применяется |

Суммарный первоначальный размер файлов составит:

```
32 + 16 + 16 = 64 МБ
```

Суммарный максимальный размер файлов при автоматическом увеличении:

```
128 + 64 + 64 = 256 МБ
```

При выделении дискового пространства необходимо предусмотреть дополнительный резерв для работы самой базы данных, журналов повторного выполнения, UNDO и других компонентов.

Обоснуйте в отчёте следующие решения:

1. Почему данные и индексы размещаются отдельно.
2. Почему используется автоматическое увеличение файлов.
3. Почему устанавливается максимальный размер.
4. Почему для временных операций создаётся отдельное пространство.
5. Почему не используется системное табличное пространство `SYSTEM`.

### **Шаг 6. Подготовка каталогов для файлов данных**

Определите, используется ли механизм Oracle Managed Files (OMF):

```
SHOW PARAMETER db_create_file_dest;
```

Если параметр не установлен, необходимо явно указывать расположение создаваемых файлов.

При наличии разрешения создайте отдельный каталог для учебных файлов данных.

Пример для Linux:

```
mkdir -p /u02/oradata/app_storage
```

Проверьте права доступа:

```
ls -ld /u02/oradata/app_storage
```

Проверьте доступное дисковое пространство:

```
df -h /u02/oradata/app_storage
```

Убедитесь, что пользователь операционной системы, от имени которого работает Oracle Database, имеет необходимые права на запись в данный каталог.

При отсутствии прав на создание каталога используйте согласованный с администратором существующий каталог.

Для дальнейших примеров используется путь:

```
/u02/oradata/app_storage/
```

При выполнении задания необходимо заменить данный путь на фактически доступный каталог сервера.

Если используется Oracle Managed Files и настроен параметр `DB_CREATE_FILE_DEST`, допускается не указывать физические имена файлов в SQL-командах. В таком случае Oracle самостоятельно сформирует имена и расположение файлов.

Изменять глобальный параметр `DB_CREATE_FILE_DEST` для выполнения задания на общей базе данных не требуется.

### **Шаг 7. Проверка отсутствия конфликтов имён**

Перед созданием новых объектов убедитесь, что выбранные имена ещё не используются.

Выполните:

```
SELECT
    tablespace_name
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_TEMP'
);
```

Проверьте наличие пользователя:

```
SELECT
    username,
    account_status
FROM dba_users
WHERE username = 'APP_STORAGE';
```

Проверьте зарегистрированные физические файлы:

```
SELECT
    file_name
FROM dba_data_files
WHERE file_name LIKE '%app_storage%'

UNION ALL

SELECT
    file_name
FROM dba_temp_files
WHERE file_name LIKE '%app_storage%';
```

Дополнительно проверьте содержимое выбранного каталога средствами операционной системы:

```
ls -lh /u02/oradata/app_storage
```

Если объекты или файлы с такими именами уже существуют, необходимо использовать другие уникальные имена.

Удалять ранее созданные объекты и использовать параметр `REUSE` для перезаписи существующих файлов в рамках данного задания не требуется.

### **Шаг 8. Создание постоянного табличного пространства для данных**

Создайте табличное пространство, предназначенное для хранения пользовательских таблиц.

```
CREATE SMALLFILE TABLESPACE ts_app_data
DATAFILE '/u02/oradata/app_storage/app_data01.dbf'
SIZE 32M
AUTOEXTEND ON
NEXT 8M
MAXSIZE 128M
LOGGING
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;
```

Разберите назначение каждого элемента команды.

| Элемент                         | Назначение                                                                  |
| ------------------------------- | --------------------------------------------------------------------------- |
| `CREATE TABLESPACE`             | Создание постоянного табличного пространства                                |
| `SMALLFILE`                     | Использование табличного пространства, допускающего несколько файлов данных |
| `DATAFILE`                      | Определение физического файла данных                                        |
| `SIZE 32M`                      | Первоначальный размер файла                                                 |
| `AUTOEXTEND ON`                 | Разрешение автоматического увеличения                                       |
| `NEXT 8M`                       | Размер очередного увеличения файла                                          |
| `MAXSIZE 128M`                  | Максимальный размер файла                                                   |
| `LOGGING`                       | Установка режима журналирования по умолчанию                                |
| `EXTENT MANAGEMENT LOCAL`       | Локальное управление экстентами                                             |
| `AUTOALLOCATE`                  | Автоматический выбор размеров экстентов                                     |
| `SEGMENT SPACE MANAGEMENT AUTO` | Автоматическое управление свободным пространством внутри сегментов          |

После выполнения команды проверьте созданное табличное пространство:

```
SELECT
    tablespace_name,
    contents,
    status,
    extent_management,
    allocation_type,
    segment_space_management
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_DATA';
```

Ожидаемые характеристики:

| Параметр                 | Значение    |
| ------------------------ | ----------- |
| TABLESPACE_NAME          | TS_APP_DATA |
| CONTENTS                 | PERMANENT   |
| STATUS                   | ONLINE      |
| EXTENT_MANAGEMENT        | LOCAL       |
| ALLOCATION_TYPE          | SYSTEM      |
| SEGMENT_SPACE_MANAGEMENT | AUTO        |

Обратите внимание, что режим `AUTOALLOCATE` в представлении `DBA_TABLESPACES` отображается как `SYSTEM` в столбце `ALLOCATION_TYPE`.

Проверьте созданный файл:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_size_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_DATA';
```

Убедитесь, что первоначальный и максимальный размеры соответствуют заданным параметрам.

### **Шаг 9. Создание постоянного табличного пространства для индексов**

Создайте отдельное табличное пространство для размещения индексов.

```
CREATE SMALLFILE TABLESPACE ts_app_index
DATAFILE '/u02/oradata/app_storage/app_index01.dbf'
SIZE 16M
AUTOEXTEND ON
NEXT 4M
MAXSIZE 64M
LOGGING
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;
```

Проверьте наличие пространства:

```
SELECT
    tablespace_name,
    contents,
    status,
    extent_management,
    segment_space_management
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_INDEX';
```

Проверьте параметры файла данных:

```
SELECT
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_size_mb
FROM dba_data_files
WHERE tablespace_name = 'TS_APP_INDEX';
```

Сравните параметры `TS_APP_DATA` и `TS_APP_INDEX`.

Определите, какие характеристики являются одинаковыми, а какие отличаются.

Подготовьте объяснение, почему размер пространства индексов необязательно должен совпадать с размером пространства пользовательских данных.

### **Шаг 10. Создание временного табличного пространства**

Создайте отдельное временное табличное пространство, которое будет использоваться учебным пользователем.

```
CREATE SMALLFILE TEMPORARY TABLESPACE ts_app_temp
TEMPFILE '/u02/oradata/app_storage/app_temp01.dbf'
SIZE 16M
AUTOEXTEND ON
NEXT 4M
MAXSIZE 64M
EXTENT MANAGEMENT LOCAL UNIFORM SIZE 1M;
```

Обратите внимание на отличия от создания постоянного табличного пространства.

| Постоянное пространство             | Временное пространство                |
| ----------------------------------- | ------------------------------------- |
| `CREATE TABLESPACE`                 | `CREATE TEMPORARY TABLESPACE`         |
| `DATAFILE`                          | `TEMPFILE`                            |
| Хранение постоянных объектов        | Хранение временных сегментов          |
| Поддерживает пользовательские квоты | Пользовательские квоты не назначаются |
| Информация в `DBA_DATA_FILES`       | Информация в `DBA_TEMP_FILES`         |

Проверьте созданное пространство:

```
SELECT
    tablespace_name,
    contents,
    status,
    extent_management,
    allocation_type,
    segment_space_management
FROM dba_tablespaces
WHERE tablespace_name = 'TS_APP_TEMP';
```

Проверьте временный файл:

```
SELECT
    file_id,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_size_mb
FROM dba_temp_files
WHERE tablespace_name = 'TS_APP_TEMP';
```

Убедитесь, что пространство имеет тип `TEMPORARY`, а файл зарегистрирован в представлении `DBA_TEMP_FILES`.

Не назначайте данное пространство временным пространством по умолчанию для всей базы данных. Оно должно использоваться только учебным пользователем.

### **Шаг 11. Проверка физического создания файлов**

Перейдите в терминал операционной системы.

Получите список файлов:

```
ls -lh /u02/oradata/app_storage
```

Ожидаемый состав каталога:

```
app_data01.dbf
app_index01.dbf
app_temp01.dbf
```

Определите фактически занимаемое файлами пространство:

```
du -h /u02/oradata/app_storage/*
```

Определите общий размер каталога:

```
du -sh /u02/oradata/app_storage
```

Сравните результаты команд `ls` и `du` с результатами SQL-запросов.

Необходимо учитывать, что логический размер файла и фактически выделенное операционной системой дисковое пространство могут отличаться. Это особенно характерно для временных файлов и файлов, использующих механизмы разреженного хранения.

Сформируйте таблицу:

| Файл            | Табличное пространство | Размер по данным Oracle | Размер по данным ОС |
| --------------- | ---------------------- | ----------------------- | ------------------- |
| app_data01.dbf  | TS_APP_DATA            |                         |                     |
| app_index01.dbf | TS_APP_INDEX           |                         |                     |
| app_temp01.dbf  | TS_APP_TEMP            |                         |                     |

При использовании OMF или ASM вместо предложенных имён необходимо использовать фактические имена, сформированные Oracle.

### **Шаг 12. Создание учебного пользователя**

Создайте отдельного пользователя, который будет владельцем таблиц и индексов условного приложения.

```
CREATE USER app_storage
IDENTIFIED BY "ReplaceWithStrongPassword"
DEFAULT TABLESPACE ts_app_data
TEMPORARY TABLESPACE ts_app_temp
QUOTA 100M ON ts_app_data
QUOTA 48M ON ts_app_index
ACCOUNT UNLOCK;
```

Указанный пароль является заполнителем. Перед выполнением команды необходимо заменить его собственным паролем, соответствующим требованиям профиля безопасности Oracle.

Предоставьте пользователю минимально необходимые полномочия:

```
GRANT CREATE SESSION TO app_storage;

GRANT CREATE TABLE TO app_storage;
```

Предоставлять отдельную системную привилегию `CREATE ANY INDEX` не требуется, поскольку пользователь будет создавать индексы для собственных таблиц.

Проанализируйте параметры созданного пользователя.

| Параметр                             | Значение    |
| ------------------------------------ | ----------- |
| Имя пользователя                     | APP_STORAGE |
| Постоянное пространство по умолчанию | TS_APP_DATA |
| Временное пространство               | TS_APP_TEMP |
| Квота для данных                     | 100 МБ      |
| Квота для индексов                   | 48 МБ       |

Квота определяет максимальный объём пространства, который может быть выделен объектам конкретного пользователя в соответствующем постоянном табличном пространстве.

Наличие квоты размером 100 МБ не означает, что Oracle немедленно резервирует для пользователя 100 МБ дискового пространства.

### **Шаг 13. Проверка настроек и полномочий пользователя**

Получите сведения о созданной учётной записи:

```
SELECT
    username,
    account_status,
    default_tablespace,
    temporary_tablespace,
    created
FROM dba_users
WHERE username = 'APP_STORAGE';
```

Получите сведения о квотах:

```
SELECT
    username,
    tablespace_name,
    ROUND(bytes / POWER(1024, 2), 2) AS used_mb,
    ROUND(max_bytes / POWER(1024, 2), 2) AS quota_mb
FROM dba_ts_quotas
WHERE username = 'APP_STORAGE'
ORDER BY tablespace_name;
```

Получите сведения о предоставленных системных привилегиях:

```
SELECT
    grantee,
    privilege,
    admin_option
FROM dba_sys_privs
WHERE grantee = 'APP_STORAGE'
ORDER BY privilege;
```

Проверьте, что пользователю не предоставлена роль `DBA`:

```
SELECT
    grantee,
    granted_role
FROM dba_role_privs
WHERE grantee = 'APP_STORAGE';
```

Сравните фактические настройки с запланированными.

До создания пользовательских объектов объём пространства, используемого данным пользователем, должен быть равен нулю.

### **Шаг 14. Подключение под учебным пользователем**

Завершите административное подключение или создайте отдельную пользовательскую сессию.

При использовании SQL\*Plus выполните:

```
sqlplus app_storage
```

Введите пароль по запросу.

Если подключение осуществляется через сетевую службу Oracle, используйте соответствующий идентификатор подключения:

```
sqlplus app_storage@ORCL
```

Значение `ORCL` необходимо заменить фактическим именем сетевой службы.

Проверьте текущего пользователя:

```
SHOW USER;
```

Альтернативный SQL-запрос:

```
SELECT USER
FROM dual;
```

Ожидаемый результат:

```
APP_STORAGE
```

Получите доступную пользователю информацию о его настройках:

```
SELECT
    username,
    default_tablespace,
    temporary_tablespace
FROM user_users;
```

Получите информацию о квотах текущего пользователя:

```
SELECT
    tablespace_name,
    bytes,
    max_bytes
FROM user_ts_quotas;
```

Все последующие команды создания пользовательских таблиц и индексов должны выполняться именно в схеме `APP_STORAGE`.

### **Шаг 15. Создание таблицы клиентов**

Создайте таблицу `CUSTOMERS`.

При создании данной таблицы намеренно не указывайте параметр `TABLESPACE`. Это позволит проверить использование постоянного табличного пространства, назначенного пользователю по умолчанию.

```
CREATE TABLE customers (
    customer_id NUMBER NOT NULL,
    full_name VARCHAR2(100) NOT NULL,
    email VARCHAR2(150),
    city VARCHAR2(100),
    created_at DATE DEFAULT SYSDATE,

    CONSTRAINT pk_customers
        PRIMARY KEY (customer_id)
        USING INDEX TABLESPACE ts_app_index
);
```

В результате выполнения команды таблица должна быть размещена в пространстве `TS_APP_DATA`, поскольку оно назначено пользователю в качестве постоянного пространства по умолчанию.

Индекс, обеспечивающий выполнение ограничения первичного ключа, должен быть размещён в `TS_APP_INDEX`.

Получите сведения о таблице:

```
SELECT
    table_name,
    tablespace_name
FROM user_tables
WHERE table_name = 'CUSTOMERS';
```

Получите сведения об индексе:

```
SELECT
    index_name,
    table_name,
    uniqueness,
    tablespace_name,
    status
FROM user_indexes
WHERE table_name = 'CUSTOMERS';
```

Ожидаемое распределение:

| Объект       | Тип   | Табличное пространство |
| ------------ | ----- | ---------------------- |
| CUSTOMERS    | TABLE | TS_APP_DATA            |
| PK_CUSTOMERS | INDEX | TS_APP_INDEX           |

Необходимо понимать, что таблица и индекс являются самостоятельными объектами хранения и могут размещаться в разных табличных пространствах.

### **Шаг 16. Создание таблицы заказов**

Создайте таблицу `ORDERS`, содержащую информацию о заказах клиентов.

В отличие от предыдущего примера, здесь необходимо явно указать табличное пространство.

```
CREATE TABLE orders (
    order_id NUMBER NOT NULL,
    customer_id NUMBER NOT NULL,
    order_date DATE NOT NULL,
    amount NUMBER(12, 2) NOT NULL,
    order_status VARCHAR2(30),
    description VARCHAR2(500),

    CONSTRAINT pk_orders
        PRIMARY KEY (order_id)
        USING INDEX TABLESPACE ts_app_index,

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id),

    CONSTRAINT chk_orders_amount
        CHECK (amount >= 0)
)
TABLESPACE ts_app_data;
```

Создайте дополнительный индекс по идентификатору клиента:

```
CREATE INDEX idx_orders_customer
ON orders(customer_id)
TABLESPACE ts_app_index;
```

Проверьте размещение таблиц:

```
SELECT
    table_name,
    tablespace_name
FROM user_tables
ORDER BY table_name;
```

Проверьте размещение индексов:

```
SELECT
    index_name,
    table_name,
    uniqueness,
    tablespace_name,
    status
FROM user_indexes
ORDER BY index_name;
```

Ожидаемое распределение объектов:

| Объект              | Тип   | Табличное пространство |
| ------------------- | ----- | ---------------------- |
| CUSTOMERS           | TABLE | TS_APP_DATA            |
| ORDERS              | TABLE | TS_APP_DATA            |
| PK_CUSTOMERS        | INDEX | TS_APP_INDEX           |
| PK_ORDERS           | INDEX | TS_APP_INDEX           |
| IDX_ORDERS_CUSTOMER | INDEX | TS_APP_INDEX           |

Логическая структура пользовательских данных:

```mermaid
erDiagram
CUSTOMERS ||--o{ ORDERS : places

    CUSTOMERS {
        NUMBER customer_id PK
        VARCHAR2 full_name
        VARCHAR2 email
        VARCHAR2 city
        DATE created_at
    }

    ORDERS {
        NUMBER order_id PK
        NUMBER customer_id FK
        DATE order_date
        NUMBER amount
        VARCHAR2 order_status
        VARCHAR2 description
    }
```

### **Шаг 17. Изучение сегментов до добавления данных**

До загрузки записей получите информацию о сегментах созданных объектов.

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    bytes,
    blocks,
    extents
FROM user_segments
ORDER BY segment_type, segment_name;
```

Дополнительно проверьте состояние создания сегментов таблиц:

```
SELECT
    table_name,
    tablespace_name,
    segment_created
FROM user_tables
WHERE table_name IN ('CUSTOMERS', 'ORDERS');
```

Проверьте сегменты индексов:

```
SELECT
    index_name,
    tablespace_name,
    segment_created
FROM user_indexes
ORDER BY index_name;
```

В Oracle Database 11g Release 2 при соответствующей конфигурации применяется механизм отложенного создания сегментов — Deferred Segment Creation.

При использовании данного механизма информация о таблице появляется в словаре данных непосредственно после выполнения `CREATE TABLE`, однако пространство для её сегмента может быть выделено только после добавления первой записи.

Поэтому отсутствие пустой таблицы в `USER_SEGMENTS` не обязательно является ошибкой. Подробнее данный механизм описан в документации Oracle 11g.;

Зафиксируйте состояние сегментов до загрузки данных. В дальнейшем необходимо сравнить его с состоянием после выполнения операций `INSERT`.

### **Шаг 18. Загрузка тестовых данных в таблицу клиентов**

Добавьте в таблицу `CUSTOMERS` 1000 записей.

Для генерации данных используйте иерархический запрос с конструкцией `CONNECT BY LEVEL`.

```
INSERT INTO customers (
    customer_id,
    full_name,
    email,
    city,
    created_at
)
SELECT
    LEVEL,
    'Customer ' || LEVEL,
    'customer' || LEVEL || '@example.com',

    CASE MOD(LEVEL, 5)
        WHEN 0 THEN 'Moscow'
        WHEN 1 THEN 'Chelyabinsk'
        WHEN 2 THEN 'Kazan'
        WHEN 3 THEN 'Yekaterinburg'
        ELSE 'Novosibirsk'
    END,

    DATE '2026-01-01' + MOD(LEVEL, 365)

FROM dual
CONNECT BY LEVEL <= 1000;
```

Подтвердите транзакцию:

```
COMMIT;
```

Проверьте количество записей:

```
SELECT COUNT(*) AS customer_count
FROM customers;
```

Ожидаемый результат:

```
1000
```

Получите первые десять записей:

```
SELECT *
FROM (
    SELECT *
    FROM customers
    ORDER BY customer_id
)
WHERE ROWNUM <= 10;
```

Получите распределение клиентов по городам:

```
SELECT
    city,
    COUNT(*) AS customer_count
FROM customers
GROUP BY city
ORDER BY customer_count DESC, city;
```

После загрузки данных повторно получите информацию о сегментах:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    ROUND(bytes / 1024, 2) AS size_kb,
    blocks,
    extents
FROM user_segments
ORDER BY segment_name;
```

Определите, какие сегменты появились после добавления записей.

### **Шаг 19. Загрузка тестовых данных в таблицу заказов**

Добавьте в таблицу `ORDERS` 10 000 записей.

```
INSERT INTO orders (
    order_id,
    customer_id,
    order_date,
    amount,
    order_status,
    description
)
SELECT
    LEVEL,

    MOD(LEVEL - 1, 1000) + 1,

    DATE '2026-01-01' + MOD(LEVEL, 90),

    LEVEL * 10,

    CASE MOD(LEVEL, 4)
        WHEN 0 THEN 'NEW'
        WHEN 1 THEN 'PROCESSING'
        WHEN 2 THEN 'COMPLETED'
        ELSE 'CANCELLED'
    END,

    RPAD('Order description ' || LEVEL, 300, 'X')

FROM dual
CONNECT BY LEVEL <= 10000;
```

Подтвердите транзакцию:

```
COMMIT;
```

Проверьте количество записей:

```
SELECT COUNT(*) AS order_count
FROM orders;
```

Ожидаемый результат:

```
10000
```

Получите контрольные показатели:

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

| Показатель                     | Значение    |
| ------------------------------ | ----------- |
| Количество заказов             | 10 000      |
| Количество уникальных клиентов | 1 000       |
| Общая сумма заказов            | 500 050 000 |
| Минимальная сумма заказа       | 10          |
| Максимальная сумма заказа      | 100 000     |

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

Для каждого из четырёх статусов должно быть создано по 2500 заказов.

Использование поля `description` длиной 300 символов позволяет увеличить объём тестовых данных, чтобы в последующих практических заданиях можно было исследовать выделение пространства, увеличение файлов и перемещение объектов.

### **Шаг 20. Изучение размещения сегментов после загрузки данных**

Получите информацию обо всех пользовательских сегментах:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    ROUND(bytes / 1024, 2) AS allocated_kb,
    blocks,
    extents
FROM user_segments
ORDER BY tablespace_name, segment_name;
```

Определите общий размер сегментов в каждом табличном пространстве:

```
SELECT
    tablespace_name,
    COUNT(*) AS segment_count,
    ROUND(SUM(bytes) / POWER(1024, 2), 2) AS allocated_mb,
    SUM(blocks) AS total_blocks,
    SUM(extents) AS total_extents
FROM user_segments
GROUP BY tablespace_name
ORDER BY tablespace_name;
```

Отдельно получите сведения о сегментах таблиц:

```
SELECT
    segment_name,
    tablespace_name,
    ROUND(bytes / 1024, 2) AS allocated_kb,
    blocks,
    extents
FROM user_segments
WHERE segment_type = 'TABLE'
ORDER BY allocated_kb DESC;
```

Получите сведения о сегментах индексов:

```
SELECT
    segment_name,
    tablespace_name,
    ROUND(bytes / 1024, 2) AS allocated_kb,
    blocks,
    extents
FROM user_segments
WHERE segment_type = 'INDEX'
ORDER BY allocated_kb DESC;
```

Заполните таблицу фактического распределения пространства.

| Объект              | Тип сегмента | Табличное пространство | Размер, КБ | Блоки | Экстенты |
| ------------------- | ------------ | ---------------------- | ---------- | ----- | -------- |
| CUSTOMERS           | TABLE        | TS_APP_DATA            |            |       |          |
| ORDERS              | TABLE        | TS_APP_DATA            |            |       |          |
| PK_CUSTOMERS        | INDEX        | TS_APP_INDEX           |            |       |          |
| PK_ORDERS           | INDEX        | TS_APP_INDEX           |            |       |          |
| IDX_ORDERS_CUSTOMER | INDEX        | TS_APP_INDEX           |            |       |          |

Фактический размер сегментов может отличаться в зависимости от версии Oracle, размера блока, параметров хранения и особенностей выделения экстентов.

### **Шаг 21. Изучение экстентов и блоков**

Получите подробную информацию об экстентах пользовательских объектов:

```
SELECT
    segment_name,
    segment_type,
    tablespace_name,
    extent_id,
    file_id,
    block_id,
    blocks,
    ROUND(bytes / 1024, 2) AS extent_size_kb
FROM user_extents
ORDER BY segment_name, extent_id;
```

Отдельно исследуйте экстенты таблицы `ORDERS`:

```
SELECT
    extent_id,
    file_id,
    block_id,
    blocks,
    ROUND(bytes / 1024, 2) AS extent_size_kb
FROM user_extents
WHERE segment_name = 'ORDERS'
  AND segment_type = 'TABLE'
ORDER BY extent_id;
```

Определите количество экстентов для каждого объекта:

```
SELECT
    segment_name,
    segment_type,
    COUNT(*) AS extent_count,
    SUM(blocks) AS total_blocks,
    ROUND(SUM(bytes) / 1024, 2) AS total_kb
FROM user_extents
GROUP BY segment_name, segment_type
ORDER BY total_kb DESC;
```

Изучите распределение экстентов по размерам:

```
SELECT
    segment_name,
    ROUND(bytes / 1024, 2) AS extent_size_kb,
    COUNT(*) AS extent_count
FROM user_extents
GROUP BY segment_name, bytes
ORDER BY segment_name, bytes;
```

Необходимо установить, имеют ли все экстенты одинаковый размер либо Oracle выделяет экстенты различных размеров.

При использовании `AUTOALLOCATE` размеры экстентов определяются Oracle автоматически.

Логическая взаимосвязь компонентов хранения:

```mermaid
flowchart TD
    TS[Табличное пространство]

    TS --> S1[Сегмент CUSTOMERS]
    TS --> S2[Сегмент ORDERS]

    S1 --> E1[Экстент 1]
    S1 --> E2[Экстент 2]

    S2 --> E3[Экстент 1]
    S2 --> E4[Экстент 2]
    S2 --> E5[Экстент N]

    E3 --> B1[Блок 1]
    E3 --> B2[Блок 2]
    E3 --> B3[Блок N]
```

На основании полученных результатов необходимо объяснить взаимосвязь между табличным пространством, сегментом, экстентом и блоком данных.

### **Шаг 22. Определение физического размещения записей**

Oracle предоставляет псевдостолбец `ROWID`, позволяющий определить физическое расположение строки обычной heap-организованной таблицы.

Получите информацию о размещении первых десяти заказов:

```
SELECT
    order_id,
    ROWID AS row_address,

    DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID)
        AS relative_file_number,

    DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID)
        AS block_number,

    DBMS_ROWID.ROWID_ROW_NUMBER(ROWID)
        AS row_number_in_block

FROM orders
WHERE order_id BETWEEN 1 AND 10
ORDER BY order_id;
```

Проанализируйте значения.

| Параметр               | Назначение                                         |
| ---------------------- | -------------------------------------------------- |
| `ROW_ADDRESS`          | Физический адрес строки в формате ROWID            |
| `RELATIVE_FILE_NUMBER` | Относительный номер файла в табличном пространстве |
| `BLOCK_NUMBER`         | Номер блока                                        |
| `ROW_NUMBER_IN_BLOCK`  | Номер позиции строки внутри блока                  |

Дополнительно определите, сколько строк размещается в каждом используемом блоке таблицы:

```
SELECT
    DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID)
        AS relative_file_number,

    DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID)
        AS block_number,

    COUNT(*) AS rows_in_block

FROM orders

GROUP BY
    DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID),
    DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID)

ORDER BY relative_file_number, block_number;
```

Определите количество блоков, в которых находятся строки таблицы `ORDERS`:

```
SELECT COUNT(*) AS occupied_row_blocks
FROM (
    SELECT DISTINCT
        DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID),
        DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID)
    FROM orders
);
```

Сравните результат с количеством блоков, выделенных сегменту таблицы:

```
SELECT
    segment_name,
    blocks,
    bytes
FROM user_segments
WHERE segment_name = 'ORDERS'
  AND segment_type = 'TABLE';
```

Количество блоков, содержащих пользовательские строки, необязательно совпадает с общим количеством выделенных сегменту блоков. Часть блоков используется для служебной информации и может оставаться свободной для последующего размещения данных.

### **Шаг 23. Анализ занятого и свободного пространства**

Вернитесь к административному подключению.

Получите сведения о суммарных размерах файлов данных:

```
SELECT
    tablespace_name,
    COUNT(*) AS file_count,
    ROUND(SUM(bytes) / POWER(1024, 2), 2) AS allocated_mb
FROM dba_data_files
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX'
)
GROUP BY tablespace_name;
```

Получите сведения о свободных экстентах:

```
SELECT
    tablespace_name,
    COUNT(*) AS free_extents,
    ROUND(SUM(bytes) / POWER(1024, 2), 2) AS free_mb
FROM dba_free_space
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX'
)
GROUP BY tablespace_name;
```

Объедините информацию об общем и свободном пространстве:

```
WITH files_info AS (
    SELECT
        tablespace_name,
        SUM(bytes) AS total_bytes
    FROM dba_data_files
    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX'
    )
    GROUP BY tablespace_name
),
free_info AS (
    SELECT
        tablespace_name,
        SUM(bytes) AS free_bytes
    FROM dba_free_space
    WHERE tablespace_name IN (
        'TS_APP_DATA',
        'TS_APP_INDEX'
    )
    GROUP BY tablespace_name
)
SELECT
    f.tablespace_name,

    ROUND(
        f.total_bytes / POWER(1024, 2), 2
    ) AS total_mb,

    ROUND(
        NVL(s.free_bytes, 0) / POWER(1024, 2), 2
    ) AS free_mb,

    ROUND(
        (f.total_bytes - NVL(s.free_bytes, 0))
        / POWER(1024, 2), 2
    ) AS used_mb,

    ROUND(
        (f.total_bytes - NVL(s.free_bytes, 0))
        / f.total_bytes * 100, 2
    ) AS used_percent

FROM files_info f
LEFT JOIN free_info s
    ON f.tablespace_name = s.tablespace_name

ORDER BY f.tablespace_name;
```

Проанализируйте полученные результаты.

| Показатель                 | TS_APP_DATA | TS_APP_INDEX |
| -------------------------- | ----------- | ------------ |
| Общий размер, МБ           |             |              |
| Занятое пространство, МБ   |             |              |
| Свободное пространство, МБ |             |              |
| Процент заполнения         |             |              |

Обратите внимание, что рассчитанное занятое пространство включает не только пользовательские сегменты, но и пространство, используемое для служебных структур файлов и управления экстентами.

Поэтому результаты расчёта не обязательно будут полностью совпадать с суммой размеров объектов из `DBA_SEGMENTS`.

### **Шаг 24. Анализ возможностей автоматического увеличения файлов**

Получите информацию о текущих и максимальных размерах файлов:

```
SELECT
    df.tablespace_name,
    df.file_name,
    df.autoextensible,

    ROUND(
        df.bytes / POWER(1024, 2), 2
    ) AS current_mb,

    ROUND(
        CASE
            WHEN df.autoextensible = 'YES'
                THEN df.maxbytes
            ELSE df.bytes
        END / POWER(1024, 2), 2
    ) AS max_mb,

    ROUND(
        df.increment_by * ts.block_size
        / POWER(1024, 2), 2
    ) AS increment_mb,

    ROUND(
        CASE
            WHEN df.autoextensible = 'YES'
                THEN df.maxbytes - df.bytes
            ELSE 0
        END / POWER(1024, 2), 2
    ) AS growth_reserve_mb

FROM dba_data_files df

JOIN dba_tablespaces ts
    ON df.tablespace_name = ts.tablespace_name

WHERE df.tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX'
)

ORDER BY df.tablespace_name;
```

Определите:

- Текущий размер каждого файла.
- Максимальный размер каждого файла.
- Шаг автоматического увеличения.
- Потенциальный резерв увеличения.
- Произошло ли автоматическое увеличение после загрузки данных.

На данном этапе специально заполнять пространство до достижения предельных размеров не требуется. Эксперименты с автоматическим расширением, ручным изменением размеров и исчерпанием квот будут выполняться в следующей практической работе.

Необходимо учитывать, что `MAXSIZE` определяет допустимый максимальный размер файла, но не гарантирует наличие соответствующего объёма свободного пространства на физическом накопителе.

### **Шаг 25. Анализ использования пользовательских квот**

Повторно получите сведения о квотах пользователя:

```
SELECT
    username,
    tablespace_name,

    ROUND(
        bytes / POWER(1024, 2), 2
    ) AS used_mb,

    ROUND(
        max_bytes / POWER(1024, 2), 2
    ) AS quota_mb,

    ROUND(
        (max_bytes - bytes)
        / POWER(1024, 2), 2
    ) AS quota_remaining_mb,

    ROUND(
        bytes / NULLIF(max_bytes, 0) * 100, 2
    ) AS quota_used_percent

FROM dba_ts_quotas

WHERE username = 'APP_STORAGE'
  AND max_bytes >= 0

ORDER BY tablespace_name;
```

Сравните результаты с состоянием пользователя до создания таблиц.

Определите, насколько увеличился объём пространства, используемого пользователем.

Составьте таблицу:

| Табличное пространство | Назначенная квота | Использовано | Остаток квоты | Процент использования |
| ---------------------- | ----------------- | ------------ | ------------- | --------------------- |
| TS_APP_DATA            | 100 МБ            |              |               |                       |
| TS_APP_INDEX           | 48 МБ             |              |               |                       |

Необходимо разграничивать:

- Свободное пространство внутри текущих файлов данных.
- Потенциальное увеличение файлов посредством AUTOEXTEND.
- Свободное пространство физического накопителя.
- Остаток квоты конкретного пользователя.

Даже при наличии свободного пространства в табличном пространстве пользователь может получить ошибку выделения нового экстента, если исчерпана его квота.

### **Шаг 26. Изучение временного табличного пространства**

Получите сведения о временном файле:

```
SELECT
    tablespace_name,
    file_name,
    ROUND(bytes / POWER(1024, 2), 2) AS size_mb,
    autoextensible,
    ROUND(maxbytes / POWER(1024, 2), 2) AS max_mb
FROM dba_temp_files
WHERE tablespace_name = 'TS_APP_TEMP';
```

Получите информацию об использовании временного пространства:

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

В отдельном подключении под пользователем `APP_STORAGE` выполните запрос, содержащий сортировку и группировку данных:

```
SELECT
    c.customer_id,
    c.full_name,
    COUNT(o.order_id) AS order_count,
    SUM(o.amount) AS total_amount

FROM customers c

JOIN orders o
    ON c.customer_id = o.customer_id

GROUP BY
    c.customer_id,
    c.full_name

ORDER BY total_amount DESC;
```

В административном подключении исследуйте текущие временные сегменты:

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

Необходимо учитывать, что выполнение запроса с `ORDER BY` или `GROUP BY` не гарантирует использование временного табличного пространства. Если для выполнения операции достаточно оперативной памяти, Oracle может не выделять временные сегменты.

Кроме того, временные сегменты могут быть освобождены до выполнения диагностического запроса.

Отсутствие записей в `V$TEMPSEG_USAGE` не является ошибкой и не означает, что временное пространство создано неправильно.

Изменять глобальные параметры PGA или искусственно создавать чрезмерную нагрузку на общий сервер для получения временных сегментов не требуется.

### **Шаг 27. Проверка работоспособности пользовательских объектов**

Подключитесь под пользователем `APP_STORAGE`.

Проверьте доступность таблиц:

```
SELECT COUNT(*) AS customer_count
FROM customers;
```

```
SELECT COUNT(*) AS order_count
FROM orders;
```

Проверьте возможность выполнения соединения:

```
SELECT
    c.customer_id,
    c.full_name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.full_name
HAVING COUNT(o.order_id) <> 10;
```

Ожидаемый результат — отсутствие записей, поскольку каждому клиенту соответствует ровно десять заказов.

Проверьте состояние индексов:

```
SELECT
    index_name,
    table_name,
    tablespace_name,
    status
FROM user_indexes
ORDER BY index_name;
```

Все созданные непартиционированные индексы должны иметь статус `VALID`.

Проверьте состояние ограничений:

```
SELECT
    constraint_name,
    table_name,
    constraint_type,
    status,
    validated
FROM user_constraints
WHERE table_name IN ('CUSTOMERS', 'ORDERS')
ORDER BY table_name, constraint_name;
```

Проверьте возможность выполнения новой транзакции:

```
INSERT INTO customers (
    customer_id,
    full_name,
    email,
    city
)
VALUES (
    1001,
    'Test Customer',
    'test@example.com',
    'Chelyabinsk'
);
```

Убедитесь, что запись доступна:

```
SELECT *
FROM customers
WHERE customer_id = 1001;
```

Отмените контрольную транзакцию:

```
ROLLBACK;
```

Повторно проверьте количество клиентов:

```
SELECT COUNT(*)
FROM customers;
```

Количество записей должно вернуться к исходному значению — 1000.

При этом выделенное сегментам пространство необязательно уменьшится после выполнения `ROLLBACK`.

### **Шаг 28. Фиксация исходного состояния для следующей практической работы**

Полученные результаты будут использоваться в заданиях № 2 и № 3.

Необходимо сохранить следующие сведения:

| Показатель                               | Фактический результат |
| ---------------------------------------- | --------------------- |
| Имя базы данных                          |                       |
| DBID                                     |                       |
| Версия Oracle Database                   |                       |
| Имя учебного пользователя                |                       |
| Размер блока базы данных                 |                       |
| Названия созданных табличных пространств |                       |
| Пути к файлам данных                     |                       |
| Пути к временным файлам                  |                       |
| Текущие размеры файлов                   |                       |
| Максимальные размеры файлов              |                       |
| Настройки AUTOEXTEND                     |                       |
| Количество таблиц                        |                       |
| Количество индексов                      |                       |
| Количество клиентов                      |                       |
| Количество заказов                       |                       |
| Общая сумма заказов                      |                       |
| Размер сегмента CUSTOMERS                |                       |
| Размер сегмента ORDERS                   |                       |
| Суммарный размер индексов                |                       |
| Количество экстентов                     |                       |
| Свободное пространство TS_APP_DATA       |                       |
| Свободное пространство TS_APP_INDEX      |                       |
| Использование квот                       |                       |

Дополнительно зафиксируйте дату и время завершения работы:

```
SELECT
    TO_CHAR(
        SYSDATE,
        'YYYY-MM-DD HH24:MI:SS'
    ) AS completion_time
FROM dual;
```

Данные показатели будут использоваться для сравнения исходного и изменённого состояния табличных пространств.

### **Шаг 29. Формирование итогового отчёта**

Подготовьте отчёт о выполненной практической работе.

Отчёт должен содержать:

1. Описание используемого рабочего окружения.
2. Информацию о версии и конфигурации Oracle Database.
3. Результаты исследования существующих табличных пространств.
4. Результаты исследования существующих файлов данных.
5. Обоснование выбранной архитектуры хранения.
6. SQL-команды создания постоянных табличных пространств.
7. SQL-команду создания временного табличного пространства.
8. Результаты проверки созданных физических файлов.
9. SQL-команды создания пользователя и назначения квот.
10. Результаты проверки полномочий пользователя.
11. SQL-команды создания таблиц и индексов.
12. Результаты загрузки тестовых данных.
13. Результаты анализа сегментов до и после загрузки данных.
14. Результаты анализа экстентов и блоков.
15. Результаты анализа физического размещения строк.
16. Результаты анализа свободного пространства.
17. Результаты анализа AUTOEXTEND.
18. Результаты анализа пользовательских квот.
19. Результаты исследования временного пространства.
20. Результаты проверки работоспособности пользовательских объектов.
21. Описание возникших ошибок и способов их устранения.
22. Итоговый вывод.

К отчёту необходимо приложить использованные SQL-скрипты и фактические результаты выполнения диагностических запросов.

Пароли пользователей не должны присутствовать в отправляемом отчёте и приложенных скриптах.

**После завершения работы запрещается удалять созданные таблицы, индексы, пользователя, табличные пространства и физические файлы. Все объекты потребуются для следующих двух практических заданий.**

## **4. Подсказки по ключевым частям**

### **4.1. Различие между табличным пространством и файлом данных**

Табличное пространство является логической единицей организации хранения Oracle Database. Файл данных представляет собой физический компонент, расположенный на устройстве хранения.

Пользователь при создании таблицы указывает табличное пространство, а не конкретный файл данных. Oracle самостоятельно определяет, в каком доступном файле данного пространства будет выделен очередной экстент.

```mermaid
flowchart TD
    TS[Табличное пространство]

    TS --> DF1[Datafile 1]
    TS --> DF2[Datafile 2]

    T[Сегмент таблицы]

    T --> E1[Экстент 1]
    T --> E2[Экстент 2]
    T --> E3[Экстент 3]

    E1 -. Размещён в .-> DF1
    E2 -. Размещён в .-> DF1
    E3 -. Размещён в .-> DF2
```

Сегмент может использовать экстенты из нескольких файлов одного табличного пространства. При этом отдельный экстент располагается внутри одного файла данных.

### **4.2. Основные типы табличных пространств**

В Oracle Database используются три основных типа табличных пространств.

| Характеристика                | PERMANENT                        | TEMPORARY                                      | UNDO                                     |
| ----------------------------- | -------------------------------- | ---------------------------------------------- | ---------------------------------------- |
| Основное назначение           | Хранение постоянных объектов     | Временные операции                             | Хранение информации для отмены изменений |
| Пользовательские таблицы      | Да                               | Нет, обычные постоянные таблицы не размещаются | Нет                                      |
| Пользовательские индексы      | Да                               | Нет, постоянные индексы не размещаются         | Нет                                      |
| Использование при сортировках | Не является основным назначением | Да                                             | Нет                                      |
| Использование при ROLLBACK    | Косвенно                         | Нет                                            | Да                                       |
| Тип физического файла         | DATAFILE                         | TEMPFILE                                       | DATAFILE                                 |
| Пользовательские квоты        | Да                               | Нет                                            | Не назначаются для обычных объектов      |

UNDO-табличное пространство используется Oracle для поддержки согласованного чтения, отмены транзакций и других внутренних механизмов работы СУБД.

Создавать новое UNDO-пространство и изменять активное UNDO-пространство в рамках первого задания не требуется.

### **4.3. Различие между Smallfile и Bigfile Tablespace**

Oracle поддерживает различные способы организации файлов табличных пространств.

| Характеристика          | Smallfile                                    | Bigfile                         |
| ----------------------- | -------------------------------------------- | ------------------------------- |
| Количество файлов       | Один или несколько                           | Один                            |
| Расширение              | Увеличение файла или добавление новых файлов | Увеличение единственного файла  |
| Администрирование       | Управление несколькими файлами               | Управление одним крупным файлом |
| Использование в задании | Да                                           | Нет                             |

Пример создания Smallfile Tablespace:

```
CREATE SMALLFILE TABLESPACE example_small
DATAFILE '/u02/oradata/example_small01.dbf'
SIZE 20M;
```

Пример создания Bigfile Tablespace:

```
CREATE BIGFILE TABLESPACE example_big
DATAFILE '/u02/oradata/example_big01.dbf'
SIZE 20M;
```

Приведённые команды предназначены для изучения синтаксиса. Создавать дополнительные пространства с этими именами необязательно.

В основной части задания используется `SMALLFILE`, поскольку в следующей практической работе потребуется добавление дополнительных файлов данных.

### **4.4. Использование Oracle Managed Files**

Если на сервере настроен параметр `DB_CREATE_FILE_DEST`, создание постоянного табличного пространства может выполняться без указания полного пути.

```
CREATE SMALLFILE TABLESPACE ts_app_data
DATAFILE SIZE 32M
AUTOEXTEND ON
NEXT 8M
MAXSIZE 128M
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;
```

Для временного пространства:

```
CREATE SMALLFILE TEMPORARY TABLESPACE ts_app_temp
TEMPFILE SIZE 16M
AUTOEXTEND ON
NEXT 4M
MAXSIZE 64M
EXTENT MANAGEMENT LOCAL UNIFORM SIZE 1M;
```

Данные команды являются альтернативой соответствующим командам основной части задания, а не дополнительными операциями.

Физические имена файлов при использовании OMF необходимо получать из представлений:

```
SELECT
    tablespace_name,
    file_name
FROM dba_data_files;
```

```
SELECT
    tablespace_name,
    file_name
FROM dba_temp_files;
```

Сохраните фактические имена файлов, поскольку они потребуются при дальнейшем администрировании.

### **4.5. Принцип работы AUTOEXTEND**

Параметр `AUTOEXTEND ON` позволяет Oracle увеличивать размер физического файла при необходимости выделения дополнительного пространства.

Рассмотрим файл со следующими параметрами:

```
SIZE 32M
AUTOEXTEND ON
NEXT 8M
MAXSIZE 128M
```

В упрощённом сценарии размер файла может увеличиваться следующим образом:

```mermaid
flowchart LR
    A[32 МБ] --> B[40 МБ]
    B --> C[48 МБ]
    C --> D[56 МБ]
    D --> E[Последующие увеличения]
    E --> F[128 МБ]
```

Oracle выполняет расширение при возникновении соответствующей потребности, а не через фиксированные интервалы времени. Для удовлетворения запроса на выделение пространства может потребоваться несколько шагов увеличения.

Параметры имеют следующие значения:

- `SIZE` — первоначальный размер физического файла.
- `NEXT` — шаг автоматического увеличения.
- `MAXSIZE` — максимальный размер файла, допускаемый настройкой.
- `AUTOEXTEND ON` — разрешение автоматического увеличения.
- `AUTOEXTEND OFF` — запрет автоматического увеличения.

Неограниченное автоматическое расширение файлов может привести к исчерпанию пространства на накопителе. Поэтому в учебных заданиях необходимо устанавливать максимальные размеры.

### **4.6. Локальное управление экстентами**

При создании постоянных табличных пространств использовалась конструкция:

```
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
```

`LOCAL` означает, что информация о свободных и занятых экстентах хранится посредством соответствующих структур внутри самого табличного пространства.

Oracle поддерживает два основных способа определения размера экстентов в локально управляемых табличных пространствах.

| Режим        | Назначение                                                    |
| ------------ | ------------------------------------------------------------- |
| AUTOALLOCATE | Oracle самостоятельно определяет размеры выделяемых экстентов |
| UNIFORM      | Все выделяемые экстенты имеют заданный одинаковый размер      |

Пример использования фиксированного размера:

```
EXTENT MANAGEMENT LOCAL UNIFORM SIZE 1M
```

Для временного пространства в данном задании используется `UNIFORM SIZE 1M`, а для постоянных пространств — `AUTOALLOCATE`.

### **4.7. Автоматическое управление пространством сегментов**

Конструкция:

```
SEGMENT SPACE MANAGEMENT AUTO
```

активирует Automatic Segment Space Management (ASSM).

Данный механизм используется для автоматического управления доступностью свободного пространства внутри сегментов.

Необходимо разграничивать следующие уровни управления:

| Механизм                 | Что контролирует                                    |
| ------------------------ | --------------------------------------------------- |
| AUTOEXTEND               | Увеличение физического файла                        |
| EXTENT MANAGEMENT        | Выделение и освобождение экстентов                  |
| SEGMENT SPACE MANAGEMENT | Управление свободным пространством внутри сегментов |
| QUOTA                    | Ограничение выделяемого пользователю пространства   |

Эти механизмы решают разные задачи и не заменяют друг друга.

### **4.8. Назначение квот пользователям**

При создании пользователя использовались команды:

```
QUOTA 100M ON ts_app_data
QUOTA 48M ON ts_app_index
```

Квота ограничивает пространство, которое может быть выделено объектам пользователя в соответствующем табличном пространстве.

Рассмотрим следующие условные параметры:

| Показатель                                     | Значение |
| ---------------------------------------------- | -------- |
| Текущий размер табличного пространства         | 128 МБ   |
| Свободное пространство                         | 80 МБ    |
| Квота пользователя                             | 50 МБ    |
| Пространство, выделенное объектам пользователя | 45 МБ    |
| Остаток квоты пользователя                     | 5 МБ     |

Несмотря на наличие 80 МБ свободного пространства, пользователь ограничен оставшимися 5 МБ квоты.

Если в дальнейшем потребуется выделить новый экстент размером более 5 МБ, операция может завершиться ошибкой.

Квота ограничивает выделение дополнительного пространства, а не количество записей. Если в существующих сегментах уже имеются свободные блоки, добавление некоторых новых записей может выполняться без увеличения использованной квоты.

Управление квотами и моделирование их исчерпания будут выполняться во втором практическом задании.

### **4.9. Табличное пространство по умолчанию**

При создании пользователя было указано:

```
DEFAULT TABLESPACE ts_app_data
```

После выполнения следующей команды:

```
CREATE TABLE example_table (
    id NUMBER
);
```

таблица будет размещена в постоянном пространстве пользователя по умолчанию.

Явное указание пространства позволяет переопределить стандартное размещение:

```
CREATE TABLE example_table (
    id NUMBER
)
TABLESPACE ts_app_data;
```

Однако назначение табличного пространства по умолчанию не предоставляет пользователю квоту автоматически.

Для полноценного создания и заполнения объектов необходимо наличие соответствующих привилегий и возможности выделения пространства.;

### **4.10. Особенности размещения индексов**

При создании таблицы с первичным ключом Oracle использует подходящий индекс либо создаёт индекс для обеспечения уникальности.

Например:

```
CREATE TABLE example_table (
    id NUMBER PRIMARY KEY
);
```

При отсутствии подходящего существующего индекса Oracle автоматически создаст соответствующий индекс.

Чтобы явно определить пространство создаваемого индекса, используется конструкция:

```
CREATE TABLE example_table (
    id NUMBER,

    CONSTRAINT pk_example
        PRIMARY KEY (id)
        USING INDEX TABLESPACE ts_app_index
)
TABLESPACE ts_app_data;
```

В данном случае таблица размещается в одном пространстве, а индекс — в другом.

Следует учитывать, что создание внешнего ключа в Oracle само по себе не приводит к автоматическому созданию индекса на соответствующий столбец.

По этой причине индекс `IDX_ORDERS_CUSTOMER` был создан отдельно.

### **4.11. Различие между размером таблицы и размером сегмента**

При выполнении запросов к `USER_SEGMENTS` необходимо учитывать, что столбец `BYTES` показывает объём выделенного сегменту пространства, а не точный размер пользовательских записей.

Например, возможна следующая ситуация:

| Показатель                       | Значение |
| -------------------------------- | -------- |
| Фактическое содержимое строк     | 800 КБ   |
| Выделенное пространство сегмента | 1024 КБ  |
| Разница                          | 224 КБ   |

Разница может включать служебные структуры блоков, свободное пространство внутри блоков и ещё не использованную часть выделенных экстентов.

После удаления записей посредством `DELETE` размер сегмента также необязательно уменьшается. Oracle может сохранять ранее выделенное пространство для последующего повторного использования.

Данные особенности будут исследоваться в последующих практических заданиях.

### **4.12. Основные представления словаря данных Oracle**

| Представление         | Назначение                                                |
| --------------------- | --------------------------------------------------------- |
| `DBA_TABLESPACES`     | Информация обо всех табличных пространствах               |
| `DBA_DATA_FILES`      | Информация о файлах данных                                |
| `DBA_TEMP_FILES`      | Информация о временных файлах                             |
| `DBA_FREE_SPACE`      | Информация о свободных экстентах                          |
| `DBA_USERS`           | Информация о пользователях                                |
| `DBA_TS_QUOTAS`       | Информация о пользовательских квотах                      |
| `DBA_SEGMENTS`        | Информация обо всех сегментах                             |
| `DBA_EXTENTS`         | Информация обо всех экстентах                             |
| `USER_TABLES`         | Таблицы текущего пользователя                             |
| `USER_INDEXES`        | Индексы текущего пользователя                             |
| `USER_SEGMENTS`       | Сегменты текущего пользователя                            |
| `USER_EXTENTS`        | Экстенты текущего пользователя                            |
| `USER_TS_QUOTAS`      | Квоты текущего пользователя                               |
| `USER_CONSTRAINTS`    | Ограничения текущего пользователя                         |
| `V$TEMPSEG_USAGE`     | Текущее использование временных сегментов                 |
| `V$TEMP_SPACE_HEADER` | Информация об использовании пространства временных файлов |

Представления с префиксом `DBA_` обычно требуют дополнительных административных полномочий.

Представления с префиксом `USER_` позволяют пользователю получать информацию о собственных объектах без предоставления административных ролей.

### **4.13. Распространённые ошибки при выполнении задания**

| Ошибка      | Возможная причина                                                   | Рекомендуемое действие                                       |
| ----------- | ------------------------------------------------------------------- | ------------------------------------------------------------ |
| `ORA-01031` | Недостаточно привилегий                                             | Проверить текущего пользователя и предоставленные полномочия |
| `ORA-00959` | Табличное пространство не существует                                | Проверить название пространства                              |
| `ORA-01537` | Файл уже является частью базы данных                                | Использовать уникальное имя файла                            |
| `ORA-01543` | Табличное пространство уже существует                               | Проверить существующие объекты                               |
| `ORA-01920` | Имя пользователя конфликтует с существующим пользователем или ролью | Выбрать уникальное имя                                       |
| `ORA-01950` | Отсутствует необходимая квота                                       | Проверить квоты пользователя                                 |
| `ORA-01536` | Исчерпана квота пользователя                                        | Проверить назначенную и использованную квоту                 |
| `ORA-01119` | Ошибка создания файла базы данных                                   | Проверить путь, права и состояние файловой системы           |
| `ORA-27040` | Ошибка создания файла на уровне ОС                                  | Проверить доступность каталога                               |
| `ORA-01653` | Невозможно расширить сегмент таблицы                                | Проверить свободное пространство и AUTOEXTEND                |
| `ORA-01654` | Невозможно расширить сегмент индекса                                | Проверить пространство индексов                              |
| `ORA-01652` | Невозможно выделить временный сегмент                               | Проверить пространство, указанное в сообщении                |
| `ORA-00955` | Объект с таким именем уже существует                                | Проверить ранее созданные объекты                            |
| `ORA-00001` | Нарушено ограничение уникальности                                   | Проверить повторную загрузку данных                          |
| `ORA-02291` | Не найдено соответствующее значение родительского ключа             | Проверить порядок загрузки связанных таблиц                  |

При возникновении ошибок необходимо фиксировать полный текст сообщения Oracle, выполненную команду, установленную причину и способ устранения.

Не следует удалять существующие табличные пространства или физические файлы исключительно для устранения ошибки конфликта имён.

### **4.14. Особенности выполнения на Oracle Database 12c и более поздних версиях**

При использовании многоконтейнерной архитектуры Oracle Database необходимо определить текущий контейнер:

```
SHOW CON_NAME;
```

Получить сведения о подключаемых базах данных:

```
SHOW PDBS;
```

При наличии соответствующих полномочий можно переключиться в собственную учебную PDB:

```
ALTER SESSION SET CONTAINER = PDB1;
```

Название `PDB1` необходимо заменить фактическим названием доступной подключаемой базы данных.

Все учебные табличные пространства, локальные пользователи, таблицы и индексы должны создаваться в соответствующей PDB.

При подключении в корневой контейнер `CDB$ROOT` команда создания обычного локального пользователя может завершаться ошибкой:

```
ORA-65096: invalid common user or role name
```

Для выполнения задания не следует изменять скрытые параметры Oracle или обходить ограничения создания пользователей. Необходимо подключиться к правильному контейнеру.

В Oracle Database 11g архитектура CDB/PDB отсутствует, поэтому данный этап не выполняется.

## **5. Что проверить перед отправкой (чек-лист)**

### **Подготовка рабочего окружения**

- Определена версия Oracle Database.
- Определено имя базы данных.
- Определён DBID.
- Определён размер блока базы данных.
- Получены необходимые административные полномочия.
- Проверено доступное дисковое пространство.
- Определено расположение файлов данных.
- Проверено отсутствие конфликтов имён.

### **Создание табличных пространств**

- Изучены существующие табличные пространства.
- Изучены файлы данных и временные файлы.
- Создано пространство `TS_APP_DATA`.
- Создано пространство `TS_APP_INDEX`.
- Создано пространство `TS_APP_TEMP`.
- Настроены первоначальные размеры файлов.
- Настроено автоматическое увеличение файлов.
- Установлены максимальные размеры файлов.
- Настроено локальное управление экстентами.
- Настроено автоматическое управление сегментами постоянных пространств.
- Проверено фактическое создание физических файлов.

### **Настройка пользователя**

- Создан пользователь `APP_STORAGE`.
- Назначено постоянное пространство по умолчанию.
- Назначено временное пространство.
- Настроена квота для данных.
- Настроена квота для индексов.
- Предоставлены минимально необходимые привилегии.
- Проверено подключение под учебным пользователем.

### **Создание и заполнение объектов**

- Создана таблица `CUSTOMERS`.
- Создана таблица `ORDERS`.
- Созданы первичные ключи.
- Создан внешний ключ.
- Создан дополнительный индекс.
- Таблицы размещены в `TS_APP_DATA`.
- Индексы размещены в `TS_APP_INDEX`.
- Добавлено 1000 клиентов.
- Добавлено 10 000 заказов.
- Выполнено подтверждение транзакций.
- Проверены контрольные показатели.

### **Анализ организации хранения**

- Изучены сегменты до загрузки данных.
- Изучены сегменты после загрузки данных.
- Определены размеры пользовательских сегментов.
- Определено количество выделенных экстентов.
- Определено количество выделенных блоков.
- Изучено физическое размещение записей посредством ROWID.
- Рассчитано занятое пространство.
- Рассчитано свободное пространство.
- Рассчитан процент заполнения.
- Определён резерв автоматического увеличения файлов.
- Проанализировано использование квот.
- Изучено временное табличное пространство.

### **Завершение работы**

- Проверена работоспособность таблиц.
- Проверено состояние индексов.
- Проверено состояние ограничений.
- Проверена возможность выполнения новых транзакций.
- Зафиксировано исходное состояние для следующего задания.
- Подготовлены SQL-скрипты.
- Подготовлены фактические результаты выполнения запросов.
- Описаны возникшие ошибки.
- Сформулирован итоговый вывод.
- Подготовлены ответы на вопросы для рефлексии.
- Все созданные объекты сохранены для последующих заданий.

## **6. Советы по улучшению работы**

### **6.1. Разделение SQL-скриптов по назначению**

Вместо размещения всех SQL-команд в одном файле рекомендуется разделить их по функциональному назначению.

Пример структуры проекта:

```
oracle_tablespaces_practice/
│
├── 01_environment.sql
├── 02_existing_tablespaces.sql
├── 03_create_tablespaces.sql
├── 04_create_user.sql
├── 05_create_tables.sql
├── 06_create_indexes.sql
├── 07_insert_data.sql
├── 08_analyze_segments.sql
├── 09_analyze_extents.sql
├── 10_analyze_storage.sql
├── 11_check_results.sql
├── 12_baseline.sql
│
├── results/
│   ├── environment.log
│   ├── tablespaces.log
│   ├── segments.log
│   └── baseline.log
│
└── report.md
```

Такой подход упрощает повторное выполнение отдельных этапов, поиск ошибок, сопровождение SQL-скриптов и последующее использование созданных объектов.

Не рекомендуется включать команды создания пользователя с фактическим паролем в передаваемые файлы.

### **6.2. Использование журналирования SQL\*Plus**

При выполнении задания через SQL\*Plus рекомендуется организовать сохранение результатов SQL-команд в отдельные файлы.

Пример:

```
SET LINESIZE 200
SET PAGESIZE 100
SET ECHO ON

SPOOL tablespaces_report.log

SELECT
    tablespace_name,
    contents,
    status
FROM dba_tablespaces
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX',
    'TS_APP_TEMP'
);

SELECT
    tablespace_name,
    file_name,
    bytes,
    maxbytes
FROM dba_data_files
WHERE tablespace_name IN (
    'TS_APP_DATA',
    'TS_APP_INDEX'
);

SPOOL OFF
```

Сформированный файл можно приложить к отчёту.

При этом необходимо исключить запись паролей и других конфиденциальных параметров в журнал.

### **6.3. Использование понятной системы именования**

Рекомендуется применять единую систему именования объектов.

| Префикс | Назначение               | Пример              |
| ------- | ------------------------ | ------------------- |
| `TS_`   | Табличное пространство   | TS_APP_DATA         |
| `PK_`   | Первичный ключ           | PK_CUSTOMERS        |
| `FK_`   | Внешний ключ             | FK_ORDERS_CUSTOMER  |
| `IDX_`  | Индекс                   | IDX_ORDERS_CUSTOMER |
| `CHK_`  | Проверочное ограничение  | CHK_ORDERS_AMOUNT   |
| `UQ_`   | Ограничение уникальности | UQ_CUSTOMERS_EMAIL  |

Использование понятных имён упрощает анализ словаря данных, сопровождение инфраструктуры и поиск объектов при администрировании.

### **6.4. Исследование распределения объектов по табличным пространствам**

Подготовьте универсальный диагностический запрос, позволяющий определять распределение объектов конкретного пользователя.

Пример:

```
SELECT
    owner,
    tablespace_name,
    segment_type,
    COUNT(*) AS segment_count,
    ROUND(SUM(bytes) / POWER(1024, 2), 2) AS total_mb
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

Данный запрос позволяет быстро установить, в каких пространствах находятся объекты пользователя, какие типы сегментов используются и какой объём пространства выделен каждой категории объектов.

Сохраните запрос для выполнения следующей практической работы.

### **6.5. Исследование размещения таблиц и индексов**

Подготовьте запрос, выявляющий индексы, размещённые не в предназначенном для них табличном пространстве:

```
SELECT
    owner,
    index_name,
    table_name,
    tablespace_name
FROM dba_indexes
WHERE owner = 'APP_STORAGE'
  AND tablespace_name <> 'TS_APP_INDEX';
```

Подготовьте аналогичный запрос для таблиц:

```
SELECT
    owner,
    table_name,
    tablespace_name
FROM dba_tables
WHERE owner = 'APP_STORAGE'
  AND tablespace_name <> 'TS_APP_DATA';
```

При соблюдении архитектуры первого задания оба запроса должны возвращать пустой результат.

В дальнейшем такие запросы могут использоваться для автоматизированного контроля соблюдения требований к размещению объектов.

### **6.6. Оценка возможностей дальнейшего роста базы данных**

На основании фактических размеров созданных сегментов оцените, сколько пространства потребуется при увеличении количества заказов.

Рассмотрите следующие сценарии:

| Количество заказов | Относительное увеличение |
| ------------------ | ------------------------ |
| 10 000             | Исходное состояние       |
| 50 000             | В 5 раз                  |
| 100 000            | В 10 раз                 |
| 500 000            | В 50 раз                 |
| 1 000 000          | В 100 раз                |

Для приблизительной оценки можно использовать формулу:

![alt text](image-15.png)

Такой расчёт является приближённым. Реальный рост сегмента зависит от размера строк, количества свободного пространства внутри блоков, выделения новых экстентов и структуры индексов.

Определите, при каком количестве записей потребуется увеличивать квоты или изменять параметры файлов данных.

Фактически загружать указанные объёмы данных в рамках первого задания не требуется.

### **6.7. Подготовка исходных показателей для последующего администрирования**

Рекомендуется сохранить отдельный файл `baseline.md`, содержащий состояние созданной инфраструктуры после завершения первого задания.

Пример:

```
# Исходное состояние Oracle Database

## Табличные пространства

| Tablespace | Current MB | Maximum MB | Autoextend |
|------------|------------|------------|------------|
| TS_APP_DATA | | | |
| TS_APP_INDEX | | | |
| TS_APP_TEMP | | | |

## Пользователь

Username: APP_STORAGE

## Данные

Customers: 1000
Orders: 10000
Total amount: 500050000

## Сегменты

| Segment | Tablespace | Bytes | Blocks | Extents |
|---------|------------|-------|--------|---------|
| CUSTOMERS | | | | |
| ORDERS | | | | |
| PK_CUSTOMERS | | | | |
| PK_ORDERS | | | | |
| IDX_ORDERS_CUSTOMER | | | | |

## Квоты

| Tablespace | Quota MB | Used MB |
|------------|----------|---------|
| TS_APP_DATA | | |
| TS_APP_INDEX | | |
```

Данный файл позволит в рамках следующего задания сравнить параметры до и после изменения конфигурации.

В третьем задании он будет использоваться как исходный документ для подтверждения фактического выполнения операций администрирования.

### **6.8. Проектирование системы мониторинга табличных пространств**

В качестве дополнительного исследования предложите критерии мониторинга созданных табличных пространств.

| Показатель                        | Нормальное состояние | Предупреждение        | Критическое состояние              |
| --------------------------------- | -------------------- | --------------------- | ---------------------------------- |
| Заполнение текущего пространства  | До 70%               | 70–90%                | От 90%                             |
| Использование квоты               | До 70%               | 70–90%                | От 90%                             |
| Свободное пространство накопителя | Более 20%            | 10–20%                | До 10%                             |
| Состояние пространства            | ONLINE               | Неожиданное изменение | Недоступность необходимых объектов |
| Состояние индексов                | VALID                | —                     | UNUSABLE                           |

Представленные пороговые значения являются учебным примером, а не обязательными рекомендациями Oracle.

Для реальной системы необходимо учитывать скорость роста данных, наличие AUTOEXTEND, максимальные размеры файлов, доступность накопителей и требования к работоспособности приложений.

В рамках первого задания реализовывать автоматизированную систему мониторинга не требуется.

## **7. Вопросы для рефлексии (на подумать)**

**1. Почему Oracle Database использует табличные пространства как промежуточный логический уровень между пользовательскими объектами и физическими файлами данных?**

Рассмотрите преимущества логического управления хранением, возможность использования нескольких файлов, независимость структуры приложения от физического размещения данных и особенности дальнейшего администрирования.

**2. Почему в рамках практического задания таблицы и индексы были размещены в разных табличных пространствах? Всегда ли такое разделение необходимо в реальной инфраструктуре?**

Рассмотрите возможности независимого управления пространством, изменения размеров файлов, резервного копирования, перемещения объектов, мониторинга и производительности дисковой подсистемы. Объясните, почему разделение объектов на уровне табличных пространств не всегда означает физическое разделение нагрузки между накопителями.

**3. Представьте, что табличное пространство имеет 100 МБ свободного пространства, но пользователь не может добавить новые записи из-за ошибки выделения экстента. Какие причины могут привести к такой ситуации?**

Рассмотрите пользовательские квоты, размеры выделяемых экстентов, настройки AUTOEXTEND, доступность физических файлов и возможности дальнейшего увеличения пространства.

**4. Почему количество блоков, содержащих пользовательские записи, может отличаться от общего количества блоков, выделенных сегменту таблицы?**

Рассмотрите структуру блока Oracle, служебные области, свободное пространство внутри блоков, экстенты, особенности предварительного выделения пространства и повторного использования ранее выделенных блоков.

**5. Представьте, что созданная информационная система начинает активно развиваться и количество заказов увеличивается с 10 000 до нескольких миллионов. Какие изменения потребуется внести в текущую организацию хранения?**

Рассмотрите изменение размеров файлов данных, добавление новых файлов, настройку AUTOEXTEND, увеличение пользовательских квот, изменение архитектуры размещения таблиц и индексов, мониторинг свободного пространства, прогнозирование роста данных и необходимость обеспечения доступности базы данных при выполнении административных операций.

## **8. Официальная документация для самостоятельного изучения**

| Документация                                                                                                                                | Содержание                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [CREATE TABLESPACE — Oracle Database 11g Release 2](https://docs.oracle.com/html/E10592_02/statements_7003.htm)                             | Создание постоянных, временных и UNDO-пространств                      |
| [Logical Storage Structures — Oracle Database 11g](https://docs.oracle.com/cd/E36909_01/server.1111/e25789/logical.htm)                     | Табличные пространства, сегменты, экстенты и блоки                     |
| [Altering and Maintaining Tablespaces — Oracle Database 11g](https://docs.oracle.com/html/E25494_01/tspaces007.htm)                         | Администрирование табличных пространств                                |
| [Managing Security for Oracle Database Users — Oracle Database 11g](https://docs.oracle.com/cd/E36909_01/network.1111/e16543/users.htm)     | Создание пользователей и назначение квот                               |
| [Tablespace Data Dictionary Views — Oracle Database 11g](https://docs.oracle.com/html/E25494_01/tspaces014.htm)                             | Системные представления табличных пространств                          |
| [Creating Tables — Oracle Database 11g](https://docs.oracle.com/html/E25494_01/tables003.htm)                                               | Создание таблиц и выделение пространства                               |
| [DBA_SEGMENTS — Oracle Database 11g](https://docs.oracle.com/cd/E24693_01/server.11203/e24448/statviews_4265.htm)                           | Информация о сегментах                                                 |
| [Managing Tablespaces — Oracle Database 21c](https://docs.oracle.com/en/database/oracle/oracle-database/21/admin/managing-tablespaces.html) | Администрирование табличных пространств в более поздних версиях Oracle |

## **9. Ожидаемый результат практической работы**

В результате выполнения практического задания должна быть подготовлена самостоятельная учебная инфраструктура Oracle Database со следующими объектами:

| Компонент                                 | Ожидаемый результат |
| ----------------------------------------- | ------------------- |
| Постоянные табличные пространства         | 2                   |
| Временные табличные пространства          | 1                   |
| Файлы данных                              | 2                   |
| Временные файлы                           | 1                   |
| Пользовательские схемы                    | 1                   |
| Пользовательские таблицы                  | 2                   |
| Индексы                                   | 3                   |
| Записи в CUSTOMERS                        | 1 000               |
| Записи в ORDERS                           | 10 000              |
| Общее количество пользовательских записей | 11 000              |
| Общая сумма заказов                       | 500 050 000         |
| Первоначальный суммарный размер файлов    | 64 МБ               |
| Максимальный суммарный размер файлов      | 256 МБ              |
| Квота для данных                          | 100 МБ              |
| Квота для индексов                        | 48 МБ               |

Должны быть получены фактические сведения о размещении пользовательских объектов, выделенных сегментах, экстентах, блоках, размерах файлов, свободном пространстве и использованных квотах.

Созданная инфраструктура должна оставаться работоспособной и доступной для выполнения следующего практического задания.

**Примечание:** параметры хранения, количество записей, имена объектов и размеры файлов выбраны специально для организации связанного учебного блока из трёх заданий. Синтаксис ориентирован на Oracle Database 11g Release 2 и сверён с официальной документацией. Команды не выполнялись на конкретном учебном сервере, поэтому фактические пути, параметры подключения и доступные ресурсы необходимо учитывать при выполнении работы.
