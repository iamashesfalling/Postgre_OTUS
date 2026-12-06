<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ДЗ - Логический уровень PostgreSQL</title>
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__html"><p>Буду работать на первой ВМ, которую делала для 1-го ДЗ - <strong>pg-vm</strong></p>
<h2 id="создайте-кластер-postgresql-17-и-базу-testdb">1. Создайте кластер PostgreSQL 17 и базу testdb;</h2>
<p>Выполнение.<br>
<strong>Сношу прошлый поломанный кластер и начинаю с чистого</strong>.<br>
Проверяю, что начинаю с “чистого листа” (только 3 системные бд)<br>
<a href="https://disk.yandex.ru/i/ZDZayT1-pRYCSw">https://disk.yandex.ru/i/ZDZayT1-pRYCSw</a><br>
105  sudo pg_dropcluster 18 main --stop<br>
106  sudo pg_createcluster 18 main --start<br>
107  pg_lsclusters<br>
108  sudo -u postgres psql -c “\l”<br>
List of databases<br>
Name    |  Owner   | Encoding | Locale Provider |   Collate   |    Ctype    | Locale | ICU Rules |   Access privileges<br>
-----------±---------±---------±----------------±------------±------------±-------±----------±----------------------<br>
postgres  | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           |<br>
template0 | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           | =c/postgres          +<br>
|          |          |                 |             |             |        |           | postgres=CTc/postgres<br>
template1 | postgres | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |        |           | =c/postgres          +<br>
|          |          |                 |             |             |        |           | postgres=CTc/postgres<br>
(3 rows)</p>
<h2 id="создайте-схему-testnm-таблицу-t1c1-int-и-вставьте-строку">2. Создайте схему testnm, таблицу t1(c1 int) и вставьте строку;</h2>
<p><strong>Создаю БД:</strong><br>
di@pg-vm:~$ sudo -u postgres psql -c “CREATE DATABASE testdb;”<br>
CREATE DATABASE</p>
<p>Коннекчусь к БД (c логированием сессии):<br>
di@pg-vm:~$ <strong>sudo -u postgres psql -d testdb</strong><br>
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))<br>
Type “help” for help.<br>
<strong>testdb=# \o /tmp/access_session1.log</strong></p>
<p>И в БД уже - создаю и наполняю таблицу:<br>
testdb=# <strong>create schema testnm</strong>;<br>
testdb=# <strong>create table t1(c1 int);</strong><br>
testdb=# <strong>insert into t1 values (1)</strong>;<br>
testdb=# <strong>select * from t1;</strong><br>
testdb=# <strong>select schemaname from pg_tables where tablename =‘t1’</strong>;</p>
<p>По логу аудита вижу, что <strong>таблица легла ни разу не в схему testnm, а легла в public</strong> (последний селект).<br>
Надо было  <strong>CREATE TABLE t1(c1 int) делать с указанием схемы, без этого автоматом таблица создалась в public</strong></p>
<h2 id="создайте-роль-readonly-выдайте-ей-connect-к-testdb-usage-на-testnm-select-на-таблицы-схемы-testnm">3. Создайте роль readonly, выдайте ей CONNECT к testdb, USAGE на testnm, SELECT на таблицы схемы testnm;</h2>
<p>Выполняю на БД:<br>
testdb=# create role readonly;<br>
testdb=# grant connect on database testdb to readonly;<br>
testdb=# grant usage on schema testnm to readonly;<br>
testdb=# grant select on all tables in schema testnm to readonly;</p>
<h2 id="создайте-пользователя-testreadtest123-назначьте-роль-readonly-выполните-select--from-t1-и-зафиксируйте-результат">4. Создайте пользователя testread/test123, назначьте роль readonly, выполните select * from t1; и зафиксируйте результат;</h2>
<p>Выполняю:<br>
testdb=# <strong>create user testread with password ‘test123’;</strong><br>
testdb=# <strong>grant readonly to testread;</strong></p>
<p>Учитывая, что <strong>таблица лежит в public, то выдача прав к ней сейчас - холостой выстрел</strong>…<br>
Так что <strong>когда я подключаюсь под юзером testread и делаю селект, я получаю обоснованный отлуп (который даже не залогировался - тут я затупила, потому что ошибки перенаправляются в stderr)</strong>:</p>
<p>testdb=&gt; <strong>\o /tmp/access_session_testdb_1.log</strong><br>
testdb=&gt; <strong>select * from t1;</strong><br>
<strong>ERROR:  permission denied for table t1</strong><br>
testdb=&gt; <strong>select * from testnm.t1;</strong><br>
<strong>ERROR:  relation “testnm.t1” does not exist</strong></p>
<p>хочу записывать и stderr всё-таки:<br>
di@pg-vm:~$ <strong>script -a /tmp/access_session3.log</strong><br>
Script started, output log file is ‘/tmp/<strong>access_session3.log</strong>’.<br>
Захожу в БД под юзером testread - <strong>повторяю те же селекты, выхожу, ошибочки записались в access_session3.log успешно</strong>)<br>
Идём дальше и дропаем нашу криво созданную табличку (потому что права выданы, но некорректно, и соответственно - доступа нет):</p>
<h2 id="пересоздайте-таблицу-как-testnm.t1-проверьте-select--from-testnm.t1-и-настройте-поведение-чтобы-обращение-к-t1-было-предсказуемым">5. Пересоздайте таблицу как testnm.t1, проверьте select * from testnm.t1; и настройте поведение, чтобы обращение к t1 было предсказуемым;</h2>
<p>Запущу ещё одну запись всего,что делаю в терминале:<br>
di@pg-vm:~$ <strong>script -a /tmp/access_session4.log</strong><br>
Script started, output log file is ‘/tmp/<strong>access_session4.log</strong>’.</p>
<p><strong>Залезаю в БД под postgres</strong>, дропаю табличку и заново создаю правильно уже + ALTER для роли:</p>
<p>testdb=# <strong>drop table public.t1</strong>;<br>
DROP TABLE<br>
testdb=# <strong>create table testnm.t1(c1 int);</strong><br>
CREATE TABLE<br>
testdb=# <strong>insert into testnm.t1 values (1);</strong><br>
INSERT 0 1<br>
testdb=# <strong>alter role testread set search_path = testnm, public;</strong><br>
ALTER ROLE<br>
testdb=# <strong>alter default privileges in schema testnm grant select on tables to readonly;</strong><br>
ALTER DEFAULT PRIVILEGES<br>
testdb=# <strong>grant select on all tables in schema testnm to readonly;</strong><br>
GRANT</p>
<p>Теперь <strong>залезаю в БД под юзером testread и прогоняю селекты</strong>: <strong>SUCCESS!!</strong><br>
di@pg-vm:~$ <strong>psql -h 127.0.0.1 -U testread -d testdb</strong><br>
Password for user testread:<br>
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))<br>
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off, ALPN: postgresql)<br>
Type “help” for help.<br>
testdb=&gt; <strong>select * from t1;</strong><br>
c1<br>
1<br>
<strong>(1 row)</strong><br>
testdb=&gt; <strong>select * from testnm.t1;</strong><br>
c1<br>
1<br>
<strong>(1 row)</strong><br>
testdb=&gt;</p>
<p><strong>6.  Под testread проверьте попытку create table и insert; при необходимости запретите и подтвердите запрет повторной проверкой.</strong><br>
Проверяю, получаю правомерный отлуп:</p>
<p><strong>testdb=&gt; create table t2(c1 int);</strong><br>
ERROR:  permission denied for schema testnm<br>
LINE 1: create table t2(c1 int);<br>
^<br>
<strong>testdb=&gt; create table testnm.t2(c1 int);</strong><br>
ERROR:  permission denied for schema testnm<br>
LINE 1: create table testnm.t2(c1 int);<br>
^<br>
<strong>testdb=&gt; insert into testnm.t1 values (2);</strong><br>
ERROR:  permission denied for table t1<br>
testdb=&gt;</p>
<p>То есть, запрет на create/insert достигается не за счёт запрещающих команд, а за счёт того, что права не выдавала вообще)</p>
<p>DONE!</p>
</div>
</body>

</html>
