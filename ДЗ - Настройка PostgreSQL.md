<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ДЗ - Настройка PostgreSQL</title>
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__html"><h2 id="используйте-существующую-вмстенд-с-postgresql"><strong>Используйте существующую ВМ/стенд с PostgreSQL;</strong></h2>
<p>Буду работать на ранее созданной <strong>ВМ pg-vm</strong>, на которой стоит ванильный PostgreSQL!<br>
Проверю, что на моей ВМ с RAM, свободным местом, сколько ядер:</p>
<p><strong>Свободное место</strong> на диске 40% только:<br>
di@pg-vm:~$ <strong>df -ha /</strong><br>
Filesystem                         Size  Used <strong>Avail</strong> Use% Mounted on<br>
/dev/mapper/ubuntu–vg-ubuntu–lv   12G  6.5G  <strong>4.3G</strong>  61% /<br>
2 <strong>ядра</strong> (задавала при создании ВМ, вывожу для наглядности):<br>
di@pg-vm:~$ <strong>nproc<br>
2</strong><br>
Информация по RAM:  3,3 Гб ,доступно 2,8 Гб:<br>
di@pg-vm:~$ <strong>free -h</strong><br>
<strong>total</strong>        used        free      shared  buff/cache   <strong>available</strong><br>
<strong>Mem</strong>:           <strong>3.3Gi</strong>       521Mi       2.4Gi        17Mi       673Mi       <strong>2.8Gi</strong><br>
Swap:          2.0Gi          0B       2.0Gi</p>
<h2 id="подготовьте-pgbench-инициализируйте-тестовую-базу-scale-выбрать-10">Подготовьте pgbench: инициализируйте тестовую базу (scale выбрать 10);</h2>
<ol>
<li>pgbench у меня установлен, сам кластер поднят:</li>
</ol>
<p>di@pg-vm:~$ <strong>pgbench --version</strong><br>
pgbench (PostgreSQL) <strong>18.6</strong> (Ubuntu 18.6-0ubuntu0.26.04.1)<br>
di@pg-vm:~$ <strong>pg_lsclusters</strong><br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 <strong>online</strong> postgres <strong>/var/lib/postgresql/18/main</strong> /var/log/postgresql/postgresql-18-main.log</p>
<p><strong>Запись команд с терминала</strong> будет сохранена:<br>
di@pg-vm:~$ script -a /tmp/postgresBoostUP_commands_for_approval.log<br>
Script started, output log file is '/tmp/<strong>postgresBoostUP_commands_for_approval.log’</strong>.</p>
<ol start="2">
<li><strong>Создаю БД</strong> тестовую:<br>
root@pg-vm:/home/di# <strong>sudo -u postgres psql -c "create database pgbench;"</strong><br>
CREATE DATABASE</li>
</ol>
<p>(себе на заметку: pgbench — встроенный в постгре генератор для нагрузочного тестирования, который имитирует фактически прогон коротких транзакций на селект и апдейт, навроде OLTP системы)</p>
<ol start="3">
<li>Далее <strong>создаю служебные таблицы с масштабированием 10</strong>:</li>
</ol>
<p>root@pg-vm:/home/di# <strong>sudo -u postgres pgbench -i -s 10 pgbench</strong><br>
dropping old tables…<br>
NOTICE:  table “pgbench_accounts” does not exist, skipping<br>
NOTICE:  table “pgbench_branches” does not exist, skipping<br>
NOTICE:  table “pgbench_history” does not exist, skipping<br>
NOTICE:  table “pgbench_tellers” does not exist, skipping<br>
creating tables…<br>
generating data (client-side)…<br>
vacuuming…<br>
creating primary keys…<br>
done in 4.38 s (drop tables 0.00 s, create tables 0.02 s, client-side generate 2.85 s, vacuum 0.41 s, primary keys 1.10 s).</p>
<ol start="4">
<li><strong>Снимаю слепок параметров “ДО”</strong> того, как потом начну их подкручивать:<br>
(логируюсь по командам в БД в файлик для апрувов <strong>parameters_of_Data_Base_BEFORE.txt</strong>)</li>
</ol>
<p>pgbench=# \o /tmp/<strong>parameters_of_Data_Base_BEFORE.txt</strong><br>
pgbench=# select * from pg_settings;<br>
pgbench=# <strong>select name, setting, unit, source, context from pg_settings where name in (‘shared_buffers’,‘effective_cache_size’,‘work_mem’,‘maintenance_work_mem’,‘max_wal_size’,‘checkpoint_timeout’, ‘checkpoint_completion_target’,‘synchronous_commit’, ‘wal_compression’, ‘random_page_cost’);</strong><br>
<a href="https://disk.yandex.ru/i/9aM8mYKntSXbkw">https://disk.yandex.ru/i/9aM8mYKntSXbkw</a><br>
name             | setting | unit |       source       |  context<br>
------------------------------±--------±-----±-------------------±-----------<br>
checkpoint_completion_target | 0.9     |      | default            | sighup<br>
checkpoint_timeout           | 300     | s    | default            | sighup<br>
effective_cache_size         | 524288  | 8kB  | default            | user<br>
maintenance_work_mem         | 65536   | kB   | default            | user<br>
max_wal_size                 | 1024    | MB   | configuration file | sighup<br>
random_page_cost             | 4       |      | default            | user<br>
shared_buffers               | 16384   | 8kB  | configuration file | postmaster<br>
synchronous_commit           | on      |      | default            | user<br>
wal_compression              | off     |      | default            | superuser<br>
work_mem                     | 4096    | kB   | default            | user<br>
(10 rows)<br>
root@pg-vm:/tmp# <strong>tail -100 parameters_of_Data_Base_BEFORE.txt</strong><br>
(командой выше вынесла настройки ДО изменений из файлика логирования, + вынесла для наглядности на картинку по ссылке выше)</p>
<h2 id="выполните-baseline-прогон-pgbench-с-фиксированными-настройками-например-60-секунд-10-клиентов-4-потока">Выполните baseline-прогон pgbench с фиксированными настройками (например, 60 секунд, 10 клиентов, 4 потока);</h2>
<p>Начинаю прогон:<br>
pgbench=# \q<br>
could not save history to file “/var/lib/postgresql/.psql_history”: No such file or directory<br>
root@pg-vm:/home/di# <strong>sudo -u postgres pgbench -c 10 -j 4 -T 60 -P 10 pgbench</strong><br>
pgbench (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))<br>
starting vacuum…end.<br>
progress: 10.0 s, 373.6 tps, lat 26.568 ms stddev 15.475, 0 failed<br>
progress: 20.0 s, 400.1 tps, lat 24.960 ms stddev 14.579, 0 failed<br>
progress: 30.0 s, 397.7 tps, lat 25.131 ms stddev 14.827, 0 failed<br>
progress: 40.0 s, 437.7 tps, lat 22.835 ms stddev 13.999, 0 failed<br>
progress: 50.0 s, 390.9 tps, lat 25.543 ms stddev 15.745, 0 failed<br>
progress: 60.0 s, 391.3 tps, lat 25.552 ms stddev 14.812, 0 failed<br>
transaction type: &lt;builtin: TPC-B (sort of)&gt;<br>
<strong>scaling factor: 10</strong><br>
query mode: simple<br>
number of <strong>clients: 10</strong><br>
number of <strong>threads: 4</strong><br>
maximum number of tries: 1<br>
duration: 60 s<br>
number of <em>transactions actually processed: 23923</em><br>
number of <strong>failed</strong> transactions: <strong>0</strong> (0.000%)<br>
<strong>latency average = 25.050 ms</strong><br>
latency stddev = 14.944 ms<br>
initial connection time = 54.047 ms<br>
<strong>tps = 398.7</strong>64086 (without initial connection time)<br>
root@pg-vm:/home/di#<br>
картинка с терминала<br>
<a href="https://disk.yandex.ru/i/OyVHVXTnxHWqyQ">https://disk.yandex.ru/i/OyVHVXTnxHWqyQ</a></p>
<h2 id="зафиксируйте-tps-baseline-и-условия-теста-scale-время-клиентыпотоки">Зафиксируйте tps baseline и условия теста (scale, время, клиенты/потоки);</h2>
<p>Готово (выше сделала)<br>
<a href="https://disk.yandex.ru/i/OyVHVXTnxHWqyQ">https://disk.yandex.ru/i/OyVHVXTnxHWqyQ</a><br>
<strong>scaling factor: 10</strong><br>
number of <strong>clients: 10</strong><br>
number of <strong>threads: 4</strong><br>
<strong>latency average = 25.050 ms</strong><br>
<strong>tps = 398.7</strong>64086 (without initial connection time)</p>
<h2 id="измените-параметры-postgresql-для-получения-максимальной-производительности">Измените параметры PostgreSQL для получения максимальной производительности</h2>
<p>Что и почему буду подкручивать:</p>
<ol>
<li><strong>shared_buffers</strong> было <strong>128 Мв</strong> будет <strong>1 Гб</strong>— буферы разделяемой памяти постгре - так как у меня всего 3,3 Гб ОЗУ буду брать 30%. Рестарт потом - т.к. контекст - postmaster</li>
<li><strong>effective_cache_size</strong> было <strong>4 Гб</strong> будет <strong>2 Гб</strong> — оценка объёма кэша для планировщика сперва завышено (дефолт 4 ГБ на машине с 3,3 ГБ ОЗУ), + проверяю правило shared_buffers (1 Гб) + effective_cache_size (2 Гб) &lt; = озу (3 Гб)</li>
<li><strong>work_mem</strong> было <strong>4 Мб</strong> делаю <strong>16 Мб</strong> — память на сортировки; в pgbench-профиле сортировок почти нет, так что эффект наверно будет небольшой в принципе</li>
<li><strong>maintenance_work_mem</strong> было <strong>64 Мб</strong> делаю  <strong>256 Мб</strong> — служебные операции (вакуум, индексы), на tps не зааффектит, но сделаем.</li>
<li><strong>max_wal_size</strong> было <strong>1 гиг</strong> будет <strong>2 гига</strong></li>
<li><strong>checkpoint_timeout</strong> было <strong>5 минут</strong> будет <strong>15 минут</strong> — чем реже чекпойнты, тем меньше всплесков записи.</li>
<li><strong>checkpoint_completion_target</strong> 0.9 -  не меняю, пусть останется по дефолту.</li>
<li><strong>wal_compression off - on</strong> — корректировка на уменьшение записи на диск</li>
<li><strong>random_page_cost с 4 на 1.1</strong> — по конспекту рекомендация для SSD - диск виртуальный, лежит на SSD хоста.</li>
<li><strong>synchronous_commit с on на off</strong> — чтобы коммит не ждал fsync WAL на диск. Это пробустит tps, правда ,за счёт durability: <strong>если бд ляжет, последние транзакции потеряю</strong>… <strong>эта открутка не для боевой бд - опасная</strong> в общем)</li>
</ol>
<p>Приступаю к <strong>alter system</strong>:<br>
pgbench=# alter system set shared_buffers = ‘1GB’;<br>
alter system set effective_cache_size = ‘2GB’;<br>
alter system set work_mem = ‘16MB’;<br>
alter system set maintenance_work_mem = ‘256MB’;<br>
alter system set max_wal_size = ‘2GB’;<br>
alter system set checkpoint_timeout = ‘15min’;<br>
alter system set checkpoint_completion_target = ‘0.9’;<br>
alter system set wal_compression = ‘on’;<br>
alter system set random_page_cost = ‘1.1’;<br>
alter system set synchronous_commit = ‘off’;<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
ALTER SYSTEM<br>
pgbench=#</p>
<p>Чек, что всё сделала корректно: тут ОК: (лучше картинку смотреть)<br>
<a href="https://disk.yandex.ru/i/3BJ68a6bKczULw">https://disk.yandex.ru/i/3BJ68a6bKczULw</a><br>
pgbench=# <strong>select name, setting, applied, sourcefile from pg_file_settings where sourcefile like ‘%auto.conf%’</strong>;<br>
name             | setting | applied |                    sourcefile<br>
------------------------------±--------±--------±-------------------------------------------------<br>
shared_buffers               | 1GB     | f       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
effective_cache_size         | 2GB     | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
work_mem                     | 16MB    | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
maintenance_work_mem         | 256MB   | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
max_wal_size                 | 2GB     | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
checkpoint_timeout           | 15min   | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
checkpoint_completion_target | 0.9     | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
wal_compression              | on      | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
random_page_cost             | 1.1     | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
synchronous_commit           | off     | t       | /var/lib/postgresql/18/main/postgresql.auto.conf<br>
Всё красиво, пошла дальше!</p>
<p>+СРАВНЕНИЕ параметров До - После на скрине:<br>
<a href="https://disk.yandex.ru/i/KHCDRdpXw271Ow">https://disk.yandex.ru/i/KHCDRdpXw271Ow</a></p>
<h2 id="перезапустите-кластер-если-требуется-и-повторите-pgbench-с-теми-же-настройками">Перезапустите кластер (если требуется) и повторите pgbench с теми же настройками;</h2>
<p>RКластер рестартовала, проверила, что поднялся:<br>
root@pg-vm:/home/di# <strong>pg_ctlcluster 18 main restart</strong><br>
root@pg-vm:/home/di# pg_lsclusters<br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 <strong>online</strong> postgres <strong>/var/lib/postgresql/18/main</strong> /var/log/postgresql/postgresql-18-main.log</p>
<p>Прогоняю pgbench повторный (3 раза, результаты возьму не с первого и второго прогона, которые “прогревочные”, а с 3-го, вообще на первом прогоне tps обвалился до 63.9 на 50-й секунде,а latency подскочила, потому что после рестарта WAL накопился до максимально заданного мной и получается запустился чекпоинт, диск виртуальный, медленный, и транзакции встали в очередь на обработку, вот tps и упал, а во втором прогоне WAL стартанул по-чистому, потому что чекпоинт остался позади на первом прогоне. Но даже на 1-м прогоне tps уже был 800, и если бы не чекпоинт - было бы уже неплохо):<br>
<strong>root@pg-vm:/home/di# sudo -u postgres pgbench -c 10 -j 4 -T 60 -P 10 pgbench</strong><br>
pgbench (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))<br>
starting vacuum…end.<br>
progress: 10.0 s, 1201.7 tps, lat 8.288 ms stddev 6.978, 0 failed<br>
progress: 20.0 s, 1422.5 tps, lat 7.020 ms stddev 5.892, 0 failed<br>
progress: 30.0 s, 1328.7 tps, lat 7.524 ms stddev 6.377, 0 failed<br>
progress: 40.0 s, 1308.6 tps, lat 7.642 ms stddev 6.574, 0 failed<br>
progress: 50.0 s, 1598.6 tps, lat 6.254 ms stddev 5.271, 0 failed<br>
progress: 60.0 s, 1345.5 tps, lat 7.423 ms stddev 6.184, 0 failed<br>
transaction type: &lt;builtin: TPC-B (sort of)&gt;<br>
scaling factor: 10<br>
query mode: simple<br>
number of clients: 10<br>
number of threads: 4<br>
maximum number of tries: 1<br>
duration: 60 s<br>
number of transactions actually processed: <strong>82063</strong><br>
number of failed transactions: 0 (0.000%)<br>
<strong>latency average = 7.306 ms</strong><br>
latency stddev = 6.230 ms<br>
initial connection time = 33.497 ms<br>
<strong>tps = 1367.187428 (without initial connection time)</strong></p>
<h2 id="сравните-tps-допосле-и-сделайте-вывод-какие-изменения-дали-эффект">Сравните tps до/после и сделайте вывод, какие изменения дали эффект;</h2>
<p>Красивая и наглядная картинка) <a href="https://disk.yandex.ru/i/D84m0vrI81Niaw">https://disk.yandex.ru/i/D84m0vrI81Niaw</a><br>
TPS подскочил пости в 3,5 раза после alter! Как и latency)<br>
Эффект конечно, дал synchronous_commit - off, но повторюсь - это не для боевой БД, опасное изменение. Но для тестовой статистики - красиво.<br>
Ну и конечно эффект от shared_buffers = 1 Гб.<br>
Свою роль сыграл max_wal_size + checkpoint_timeout, на “прогревочном” первом прогоне мне чекпоинт вообще уронил TPS на “свежем” WAL на 50-й секунде, зато после прогрева (на втором прогоне после изменений) уже не было провалов)<br>
Разница между дефолтными параметрами, и тем, что получили в результате последнего прогона после изменений - существенная.</p>
<h2 id="кратко-обоснуйте-изменение-каких-параметров-больше-всего-влияет-на-повышение-производительности">Кратко обоснуйте изменение каких параметров больше всего влияет на повышение производительности;</h2>
<p>Учитывая, что бд небольшая (140 мб примерно) и целиком помещается и в shared_buffers, и в кэш ОС (3,3 гига ram моей машинки), что мало клиентов, то в тут узкое место - даже не чтение данных и не планирование запросов, а ожидание сброса WAL на диск при каждом коммите…<br>
Что добавить к ответу в предыдущем шаге - synchronous_commit = off как говорила - угрожает durability - при падении бд потеряются последние транзакции, за что на проде откусят голову. На проде можно компенсировать невозможность выключить синк - ускорить fsync, выделить WAL на быстрый отдельный носитель, использовать диски с защищённым кэшем. В целом всё остальное из списка (shared_buffers, чекпойнт-группа, random_page_cost, memory-параметры) - нормально и безопасно для прода, можно применять.<br>
И про shared_buffers = 1GB - это изменение с эффектом, который на этой ВМ и с этими параметрами прогона даёт не такой сильный эффект - данные и так почти целиком жили в кэше ФС оси, и baseline это подтверждает - на прогоне до тюнинга у меня были вполне себе ровные 373–437 tps без дисковых провалов, а после тюнинга прирост дал скорее не сам объём буферов, а увеличение max_wal_size - чем реже чекпойнты, тем меньше конкуренция за запись с WAL.</p>
<p>(P.S. запись логирования с терминала у меня оборвалась 2 часа назад, не заметила((( Но все команды и выводы я прикопала сюда на эту страницу отчёта со скринами самых нужных моментов, по-этому прикладываю допом просто history команд)</p>
<p>parameters_of_Data_Base_BEFORE <a href="https://disk.yandex.ru/i/F7a0Nc-_tQ8mEw">https://disk.yandex.ru/i/F7a0Nc-_tQ8mEw</a><br>
parameters_of_Data_Base_AFTER <a href="https://disk.yandex.ru/i/VE6l96SiFmyBIA">https://disk.yandex.ru/i/VE6l96SiFmyBIA</a><br>
postgresBoostUP_commands_for_approval <a href="https://disk.yandex.ru/i/yqOlPgGHTi6i8A">https://disk.yandex.ru/i/yqOlPgGHTi6i8A</a><br>
terminal_history_09122026_0216 <a href="https://disk.yandex.ru/i/TdchPhqJuXkfkA">https://disk.yandex.ru/i/TdchPhqJuXkfkA</a></p>
</div>
</body>

</html>
