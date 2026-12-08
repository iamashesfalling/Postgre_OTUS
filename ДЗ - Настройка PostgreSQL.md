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
(логируюсь по командам в БД в файлик для апрувов <strong>parameters_of_Data_Base_BEFORE.txt</strong>)<br>
<a href="https://disk.yandex.ru/i/9aM8mYKntSXbkw">https://disk.yandex.ru/i/9aM8mYKntSXbkw</a></li>
</ol>
<h2 id="выполните-baseline-прогон-pgbench-с-фиксированными-настройками-например-60-секунд-10-клиентов-4-потока">Выполните baseline-прогон pgbench с фиксированными настройками (например, 60 секунд, 10 клиентов, 4 потока);</h2>
<h2 id="зафиксируйте-tps-baseline-и-условия-теста-scale-время-клиентыпотоки">Зафиксируйте tps baseline и условия теста (scale, время, клиенты/потоки);</h2>
<h2 id="измените-параметры-postgresql-для-получения-максимальной-производительности">Измените параметры PostgreSQL для получения максимальной производительности</h2>
<h2 id="перезапустите-кластер-если-требуется-и-повторите-pgbench-с-теми-же-настройками">Перезапустите кластер (если требуется) и повторите pgbench с теми же настройками;</h2>
<h2 id="сравните-tps-допосле-и-сделайте-вывод-какие-изменения-дали-эффект">Сравните tps до/после и сделайте вывод, какие изменения дали эффект;</h2>
<h2 id="кратко-обоснуйте-изменение-каких-параметров-больше-всего-влияет-на-повышение-производительности">Кратко обоснуйте изменение каких параметров больше всего влияет на повышение производительности;</h2>
</div>
</body>

</html>
