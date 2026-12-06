<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ДЗ - Физический уровень PostgreSQL</title>
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__html"><p>ВМ у меня уже есть, буду продолжать на той же машинке pg-vm, переиспользую её получается.</p>
<p><strong>Останавливаю контейнер</strong> , который создала на прошлом ДЗ (потому что он порт 5432 занял) :<br>
<code>docker stop pg-server</code></p>
<p><strong>Устанавливаю постгресс:</strong><br>
di@pg-vm:~$ pg_lsclusters<br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 online postgres /var/lib/postgresql/18/main<br>
/var/log/postgresql/postgresql-18-main.log</p>
<p><strong>Создаю тестовую таблицу, наполняю её, вывожу селектом содержимое:</strong><br>
<a href="https://disk.yandex.ru/i/tsK4cVeopBoXHg">https://disk.yandex.ru/i/tsK4cVeopBoXHg</a> (ссылка на картинку с терминала)<br>
di@pg-vm:~$ sudo -u postgres psql -c "<br>
CREATE TABLE test (id serial PRIMARY KEY, note text);<br>
INSERT INTO test (note) VALUES (‘пирожки с котятами’), (‘пирожки с повидлом’);<br>
SELECT * FROM test;"<br>
CREATE TABLE<br>
INSERT 0 2<br>
id |        note<br>
----±-------------------<br>
1 | пирожки с котятами<br>
2 | пирожки с повидлом<br>
(2 rows)</p>
<p><strong>Останавливаю кластер:</strong><br>
di@pg-vm:~$ sudo pg_ctlcluster 18 main stop<br>
di@pg-vm:~$ pg_lsclusters<br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 <strong>down</strong>   postgres /var/lib/postgresql/18/main /var/log/postgresql/postgresql-18-main.log</p>
<p><strong>Создаю 2-й диск в VirtualBox</strong>!</p>
<p>Выключать ВМ <code>poweroff</code> только после остановки контейнера, чтобы данные не накрылись (себе).</p>
<p><strong>Создаю новый диск (динамический) на 10 Гб</strong> <a href="https://disk.yandex.ru/i/OSeUt6AMtB07JQ">https://disk.yandex.ru/i/OSeUt6AMtB07JQ</a><br>
Запускаю ВМ, видно, что диск присустсвует:<br>
<a href="https://disk.yandex.ru/i/8p_kFtXnAxBydw">https://disk.yandex.ru/i/8p_kFtXnAxBydw</a></p>
<p><strong>Разметьте диск, создайте файловую систему</strong> и примонтируйте, например, в /mnt/data - выполнение:</p>
<ol>
<li>sudo <strong>mkfs.ext4 /dev/sdb</strong><br>
[sudo: authenticate] Password:<br>
sudo: Authentication failed, try again.<br>
[sudo: authenticate] Password:<br>
mke2fs 1.47.2 (1-Jan-2025)<br>
Creating filesystem with 2621440 4k blocks and 655360 inodes<br>
Filesystem UUID: 602315d9-0782-4dac-8599-bfce18d71dda<br>
Superblock backups stored on blocks:<br>
32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632<br>
Allocating group tables: done<br>
Writing inode tables: done<br>
Creating journal (16384 blocks): done<br>
Writing superblocks and filesystem accounting information: done</li>
<li>создаю ФС: di@pg-vm:~$ sudo <strong>mkdir -p /mnt/data</strong></li>
<li>монтирую ФС: sudo <strong>mount /dev/sdb /mnt/data</strong><br>
<strong>Проверяю</strong>:<br>
di@pg-vm:~$ <strong>df -h /mnt/data</strong><br>
Filesystem      Size  Used Avail Use% Mounted on<br>
/dev/sdb        9.8G  2.1M  9.3G   1% /mnt/data<br>
И <strong>сохраняю рез-т вывода в файлик</strong> в своей дир-ии, чтобы дёрнуть потом через Far на локальную машинку:<br>
di@pg-vm:~$ <strong>df -h /mnt/data &gt; /home/di/mount_file_system_check.txt &amp;&amp; chmod 777 /home/di/mount_file_system_check.txt</strong></li>
</ol>
<p>Настройте <strong>автомонтирование после перезагрузки (через fstab) и проверьте, что диск остаётся примонтированным</strong> - выполняю:<br>
(себе момент - fstab — список дел системы при загрузке - какие диски куда монтировать,если диск прикручиваем вручную, то после перезагрузки система об этом не вспомнит без нужной прописанной строчки)</p>
<ol>
<li>делаю<br>
di@pg-vm:~$ <strong>sudo blkid /dev/sdb</strong><br>
/dev/sdb: UUID=“602315d9-0782-4dac-8599-bfce18d71dda” BLOCK_SIZE=“4096” TYPE=“ext4”<br>
В конце файла через <strong>nano /etc/fstab дописываю с этим UUID строчку</strong>:<br>
<a href="https://disk.yandex.ru/i/afhCaUFwmurcjg">https://disk.yandex.ru/i/afhCaUFwmurcjg</a></li>
<li>проверяю, что fstab работает:<br>
di@pg-vm:~$ sudo <strong>umount /mnt/data 2&gt;/dev/null</strong><br>
di@pg-vm:~$ sudo <strong>mount -a</strong><br>
mount: (hint) your fstab has been modified, but systemd still uses<br>
the old version; use ‘systemctl daemon-reload’ to reload.<br>
di@pg-vm:~$ <strong>df -h /mnt/data</strong><br>
<strong>Filesystem      Size  Used Avail Use% Mounted on<br>
/dev/sdb        9.8G  2.1M  9.3G   1% /mnt/data #новый диск прикручен как надо:))</strong>)<br>
вывод команды в файлик вынесла<br>
<strong>df -h /mnt/data &gt; /home/di/mount_file_system_check_one_more.txt</strong></li>
<li>ребутаюсь <strong>sudo reboot</strong></li>
<li>снова вхожу по <strong>ssh</strong> после того,как сервер поднимется<br>
di@pg-vm:~$ sudo <strong>reboot</strong><br>
di@pg-vm:~$ Connection to localhost closed by remote host.<br>
Connection to localhost closed.<br>
PS C:\Users\79055&gt; ssh di@localhost -p 2222<br>
di@localhost’s password:<br>
Welcome to Ubuntu 26.04.1 LTS</li>
<li>И после ребута <strong>смотрю, на месте ли диск</strong>:<br>
di@pg-vm:~$ <strong>df -h /mnt/data</strong><br>
Filesystem      Size  Used Avail Use% Mounted on<br>
/dev/sdb        9.8G  2.1M  9.3G   1% /mnt/data<br>
всё ОК! То есть после ребута <strong>автомонтирование через fstab отработало успешно. Аппрув</strong> - <a href="https://disk.yandex.ru/d/09egJT7qNF2hkg">https://disk.yandex.ru/d/09egJT7qNF2hkg</a> + сохраняю в файлик снова: di@pg-vm:~$ <strong>df -h /mnt/data &gt; /home/di/mount_after_reboot_yeeees.txt</strong><br>
Идём дальше.</li>
</ol>
<p>Назначьте <strong>владельцем каталога /mnt/data пользователя postgres - выполняю</strong>:<br>
кластер стартовал после ребута:<br>
di@pg-vm:~$ <strong>pg_lsclusters</strong><br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 online postgres /var/lib/postgresql/18/main /var/log/postgresql/postgresql-18-main.log<br>
Данные пока ещё на старом месте в /var/lib/postgresql/18/main<br>
Проверю табличку: она на месте<br>
di@pg-vm:~$ <strong>sudo -u postgres psql -c "\dt"</strong><br>
[sudo: authenticate] Password:<br>
List of tables<br>
Schema | Name | Type  |  Owner<br>
--------±-----±------±---------<br>
public | test | table | postgres<br>
(1 row)<br>
<strong>Фиксирую этот момент ДО переноса</strong>:<br>
di@pg-vm:~$ <strong>sudo -u postgres psql -c “SELECT pg_relation_filepath(‘test’);” &gt; /home/di/before_transplantation_table_path<br>
.txt &amp;&amp; cat /home/di/before_transplantation_table_path.txt</strong><br>
pg_relation_filepath<br>
base/5/16389<br>
(1 row)<br>
(себе на заметку: <strong>5 — OID базы postgres</strong>, а <strong>16389 — filenode таблицы</strong><br>
<strong>Останавливаю кластер и проверяю, что он лежит</strong> (так и есть):<br>
di@pg-vm:~$ <strong>sudo pg_ctlcluster 18 main stop</strong><br>
di@pg-vm:~$ pg_lsclusters<br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 <strong>down</strong>   postgres /var/lib/postgresql/18/main /var/log/postgresql/postgresql-18-main.log<br>
<strong>Назначаю владельца и переношу</strong>:<br>
di@pg-vm:~$ sudo <strong>chown -R postgres:postgres /mnt/data</strong><br>
di@pg-vm:~$ sudo <strong>rsync -av /var/lib/postgresql/ /mnt/data/</strong><br>
sending incremental file list…<br>
<a href="https://disk.yandex.ru/i/WvQwSFJn39cbMA">https://disk.yandex.ru/i/WvQwSFJn39cbMA</a><br>
di@pg-vm:~$ <strong>sudo mv /var/lib/postgresql /var/lib/postgresql.bak</strong><br>
di@pg-vm:~$ <strong>sudo ls -la /mnt/data/</strong><br>
total 28<br>
drwxr-xr-x 4 postgres postgres  4096 Dec  6 04:41 .<br>
drwxr-xr-x 3 root     root      4096 Dec  6 17:24 …<br>
drwxr-xr-x 4 root     root      4096 Dec  6 05:55 18<br>
drwx------ 2 postgres postgres 16384 Dec  6 06:18 lost+found<br>
di@pg-vm:~$ sudo <strong>ls -la /mnt/data/18/main | head &gt; /home/di/after_rsync_listing.txt &amp;&amp; cat /home/di/after_rsync_listing.txt</strong><br>
total 88<br>
drwx------ 19 postgres postgres 4096 Dec  6 18:10 .<br>
drwxr-xr-x  4 root     root     4096 Dec  6 05:55 …<br>
-rw-------  1 postgres postgres    3 Dec  6 05:55 PG_VERSION<br>
drwx------  5 postgres postgres 4096 Dec  6 05:55 base<br>
drwx------  2 postgres postgres 4096 Dec  6 17:50 global<br>
drwx------  2 postgres postgres 4096 Dec  6 05:55 pg_commit_ts<br>
drwx------  2 postgres postgres 4096 Dec  6 05:55 pg_dynshmem<br>
drwx------  4 postgres postgres 4096 Dec  6 18:10 pg_logical<br>
drwx------  4 postgres postgres 4096 Dec  6 05:55 pg_multixact<br>
То есть <strong>перенос прошёл успешно, rsync скопировал весь кластер, старый каталог я переименовала, и на новом владелец+группа - postgress</strong>:<br>
sudo chown postgres:postgres /mnt/data/18<br>
Этим закрыла п.9-10 из ДЗ.</p>
<p>Попробуйте <strong>запустить кластер; зафиксируйте результат и причину (если не стартовал)</strong> - делаю.<br>
<strong>Старт провалился, кластер как прилёг, так и лежит</strong>:<br>
di@pg-vm:~$ <strong>sudo pg_ctlcluster 18 main start</strong><br>
Error: /var/lib/postgresql/18/main is not accessible or does not exist<br>
di@pg-vm:~$ <strong>pg_lsclusters</strong><br>
Ver Cluster Port Status Owner     Data directory              Log file<br>
18  main    5432 <strong>down</strong>    /var/lib/postgresql/18/main /var/log/postgresql/postgresql-18-main.log<br>
Логично, потому что я же раньше <strong>путь старый перенесла в /var/lib/postgresql.bak</strong></p>
<p>То есть, <strong>пора править конфиги</strong>, в которых надо прописать новый путь. А ошибку из журнала прикапываю в текстовый файлик для отчёта:<br>
di@pg-vm:~$ <strong>journalctl -u postgresql@18-main --no-pager | tail -15 &gt; /home/di/first_start_failed_painfully.txt &amp;&amp; cat /h<br>
ome/di/first_start_failed_painfully.txt</strong></p>
<p><strong>Правлю файлик postgresql.conf с указанием новой data_directory</strong>:<br>
<a href="https://disk.yandex.ru/i/AvrS6YWY_4G8Fw">https://disk.yandex.ru/i/AvrS6YWY_4G8Fw</a><br>
di@pg-vm:~$ <strong>sudo nano /etc/postgresql/18/main/postgresql.conf</strong><br>
di@pg-vm:~$ <strong>grep -n “data_directory” /etc/postgresql/18/main/postgresql.conf &gt; /home/di/after_changing_data_directory.tx<br>
t &amp;&amp; cat /home/di/after_changing_data_directory.txt<br>
42:data_directory = '/mnt/data/18/main’</strong></p>
<p><strong>Ещё раз запускаемся и перепроверяемся,прикапывая всё в after_table_path.txt - всё красиво!!</strong> <a href="https://disk.yandex.ru/i/p1PS7cRkCGDFXg">https://disk.yandex.ru/i/p1PS7cRkCGDFXg</a><br>
di@pg-vm:~$ <strong>sudo pg_ctlcluster 18 main start</strong><br>
di@psudo -u postgres psql -c "SHOW data_directory;“ectory;”<br>
data_directory<br>
/mnt/data/18/main<br>
(1 row)<br>
di@pg-vm:~$ <strong>sudo -u postgres psql -c "SELECT * FROM test;"</strong><br>
id |        note<br>
1 | пирожки с котятами<br>
2 | пирожки с повидлом<br>
(2 rows)<br>
di@pg-vm:~$ <strong>sudo -u postgres psql -c “SELECT pg_relation_filepath(‘test’);” &gt; /home/di/after_table_path.txt &amp;&amp; cat /home/di/after_table_path.txt</strong><br>
pg_relation_filepath<br>
base/5/16389<br>
(1 row)</p>
<p>ИТОГО: Успех!</p>
<p>То есть у меня теперь новый путь, т.к. скорректировала конфиг:<br>
postgresql.conf: data_directory = ‘/mnt/data/18/main’<br>
(SHOW data_directory - показывает /mnt/data/18/main)<br>
Пирожки с котятами на месте, не потеряны<br>
И красивый момент в том, что относительный путь не изменился:<br>
pg_relation_filepath(‘test’) - base/5/16389. То есть физически файл теперь лежит в новом месте /mnt/data/18/main/base/5/16389, но постгрес отдаёт тот же относительный путь, что и был раньше, и это потому, что сменилась точка отсчёта - data_directory - корень физики данных…</p>
<p><strong>Задание со звёздочкой</strong> перенесите внешний диск на новую ВМ и запустите PostgreSQL на новой ВМ, используя данные на этом диске; опишите шаги и итоговый результат<br>
Выполняю:</p>
<ul>
<li>в VBox создаю новую машинку: <a href="https://disk.yandex.ru/i/dKpxTBhlHY2YSQ">https://disk.yandex.ru/i/dKpxTBhlHY2YSQ</a></li>
<li>порт хоста для ssh беру новый, потому что 2222 уже занимала в предыдущем ДЗ для коннекта к первой ВМ: <a href="https://disk.yandex.ru/i/YWreVzDyxXrNVQ">https://disk.yandex.ru/i/YWreVzDyxXrNVQ</a></li>
<li>ставлю убунту на 2-ю ВМ</li>
<li>подключаюсь по ssh - проверяю, что живая, и что ssh канал пробросился по порту 2223</li>
<li>теперь у меня 2 ВМ, на первой (pg-vm) гашу кластер и останавливаю саму ВМ:<br>
di@pg-vm:~$ sudo pg_ctlcluster 18 main stop<br>
[sudo: authenticate] Password:<br>
sudo: Authentication failed, try again.<br>
[sudo: authenticate] Password:<br>
di@pg-vm:~$ sudo poweroff<br>
di@pg-vm:~$ Connection to localhost closed by remote host.<br>
Connection to localhost closed.</li>
<li>вторую ВМ тоже гашу.</li>
</ul>
<p>Трансплантация диска на VBox (обе машины погашены!!):</p>
<ul>
<li>на первой ВМ pg_vm_1.vdi - отсоединяю диск <a href="https://disk.yandex.ru/i/vHWlIyRbzVOu5w">https://disk.yandex.ru/i/vHWlIyRbzVOu5w</a></li>
<li>на второй ВМ этот диск присоединяю: pg_vm_1.vdi <a href="https://disk.yandex.ru/i/Y4MtDeEBokg3jw">https://disk.yandex.ru/i/Y4MtDeEBokg3jw</a></li>
<li>включаю 2-ю ВМ: pg-vm2</li>
<li>проверка на второй машине: всё ОК, диск присоединён!<br>
di@pg-vm2:~$ <strong>lsblk</strong><br>
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS<br>
loop0                       7:0    0 66.8M  1 loop /snap/core24/1643<br>
loop1                       7:1    0 50.1M  1 loop /snap/snapd/27710<br>
loop2                       7:2    0  1.5M  1 loop /snap/hwctl/123<br>
sda                         8:0    0   25G  0 disk<br>
├─sda1                      8:1    0    1M  0 part<br>
├─sda2                      8:2    0    2G  0 part /boot<br>
└─sda3                      8:3    0   23G  0 part<br>
└─ubuntu–vg-ubuntu–lv 252:0    0 11.5G  0 lvm  /<br>
sdb                         8:16   0   10G  0 disk<br>
sr0                        11:0    1 1024M  1 rom</li>
<li>командой lsblk -f /dev/sdb смотрю, что UUID нужный мне (т.е. что этот тот же самый диск, 602315d9-0782-4dac-8599-bfce18d71dda - проверка!!): di@pg-vm2:~$ <strong>lsblk -f /dev/sdb</strong><br>
NAME FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS<br>
sdb  ext4   1.0         602315d9-0782-4dac-8599-bfce18d71dda<br>
UUID тот же - то есть это диск с кластером.</li>
</ul>
<p>Cтавлю <strong>постгре на 2-й ВМ: sudo apt update &amp;&amp; sudo apt install -y postgresql</strong><br>
<strong>Гашу кластер после автостарта + монтирую диск + проверяюсь, что данные на второй ВМ вижу</strong>:<br>
di@pg-vm2:~$ <strong>psql --version</strong><br>
psql (PostgreSQL) 18.6 (Ubuntu 18.6-0ubuntu0.26.04.1)<br>
di@pg-vm2:~$ <strong>sudo pg_ctlcluster 18 main stop</strong><br>
di@pg-vm2:~$ <strong>sudo mkdir -p /mnt/data</strong><br>
di@pg-vm2:~$ <strong>sudo mount /dev/sdb /mnt/data</strong><br>
di@pg-vm2:~$ ll /mnt/data/18/main | head<br>
ls: cannot open directory ‘/mnt/data/18/main’: Permission denied<br>
di@pg-vm2:~$ sudo ll /mnt/data/18/main | head<br>
sudo: ‘ll’: command not found<br>
di@pg-vm2:~$ <strong>sudo ls -lah /mnt/data/18/main | head</strong><br>
total 88K<br>
drwx------ 19 postgres postgres 4.0K Dec  6 19:42 .<br>
drwxr-xr-x  4 postgres postgres 4.0K Dec  6 05:55 …<br>
-rw-------  1 postgres postgres    3 Dec  6 05:55 PG_VERSION<br>
drwx------  5 postgres postgres 4.0K Dec  6 05:55 base<br>
drwx------  2 postgres postgres 4.0K Dec  6 18:30 global<br>
drwx------  2 postgres postgres 4.0K Dec  6 05:55 pg_commit_ts<br>
drwx------  2 postgres postgres 4.0K Dec  6 05:55 pg_dynshmem<br>
drwx------  4 postgres postgres 4.0K Dec  6 19:42 pg_logical<br>
drwx------  4 postgres postgres 4.0K Dec  6 05:55 pg_multixact</p>
<p><strong>Настраиваю автоматическое монтирование (fstab)</strong>, на второй ВМ, как и на первой ВМ:<br>
(+ себе - получается, что файловая система переехала вместе со своим UUID после ручного переноса диска pg_vm_1.vdi, и надо указать конкретный ID файловой системы (UUID), т.е. мне важно скормить постгресу на новой ВМ файлики из /mnt/data/18/main)<br>
di@pg-vm2:/mnt/data/18$ <strong>sudo nano /etc/fstab</strong><br>
di@pg-vm2:/mnt/data/18$ <strong>sudo umount /mnt/data</strong><br>
umount: /mnt/data: target is busy.<br>
di@pg-vm2:/mnt/data/18$ <strong>sudo mount -a</strong><br>
di@pg-vm2:/mnt/data/18$ <strong>df -h /mnt/data</strong><br>
Filesystem      Size  Used Avail Use% Mounted on<br>
/dev/sdb        9.8G   81M  9.2G   1% /mnt/data<br>
di@pg-vm2:/mnt/data/18$ <strong>cat /etc/fstab</strong><br>
#/etc/fstab: static file system information.<br>
#Use ‘blkid’ to print the universally unique identifier for a<br>
#device; this may be used with UUID= as a more robust way to name devices<br>
#that works even if disks are added and removed. See fstab(5).<br>
#               <br>
#/ was on /dev/ubuntu-vg/ubuntu-lv during curtin installation<br>
/dev/disk/by-id/dm-uuid-LVM-euCLdqQyXcarrjUebmH3RHy6Xg3eLrhXQ2zcoq7FzuUqkYJfwbc210M5hKD3A3my / ext4 defaults 0 1<br>
#/boot was on /dev/sda2 during curtin installation<br>
/dev/disk/by-uuid/2861a163-2f3f-4b75-98f3-95832a6cfcb6 /boot ext4 defaults 0 1<br>
/swap.img       none    swap    sw      0       0<br>
<strong>UUID=602315d9-0782-4dac-8599-bfce18d71dda  /mnt/data  ext4  defaults  0  2</strong><br>
Ребутаюсь: <strong>sudo reboot</strong> и после ребута снова df -h /mnt/data чтобы проверить, что <strong>fstab на второй ВМ работает: OK!</strong><br>
24  sudo reboot<br>
25  df -h /mnt/data<br>
26  history<br>
di@pg-vm2:~$ <strong>df -h /mnt/data</strong><br>
Filesystem      Size  Used Avail Use% Mounted on<br>
/dev/sdb        9.8G   81M  9.2G   1% /mnt/data</p>
<p>Так как после ребута кластер стартовал сам, то на 5432 будут не мои “пирожки с котятами”, а пустой кластер? Проверюсь:<br>
да, так и есть, пустой кластер<br>
di@pg-vm2:~$ pg_lsclusters<br>
Ver Cluster Port Status Owner    Data directory              Log file<br>
18  main    5432 online postgres /var/lib/postgresql/18/main /var/log/postgresql/postgresql-18-main.log<br>
di@pg-vm2:~$ <strong>sudo -u postgres psql -c "\dt"</strong><br>
[sudo: authenticate] Password:<br>
<strong>Did not find any tables.</strong></p>
<p><strong>Стопаю кластер и скармливаю ему</strong> /etc/postgresql/18/main/<strong>postgresql.conf</strong> <strong>со значением НУЖНОГО</strong> <strong>data_directory</strong> = ‘/mnt/data/18/main’<br>
<a href="https://disk.yandex.ru/d/OHy6wr-syKsQig">https://disk.yandex.ru/d/OHy6wr-syKsQig</a><br>
di@pg-vm2:~$ <strong>sudo cat /etc/postgresql/18/main/postgresql.conf | grep -i data_dir</strong><br>
data_directory = ‘/mnt/data/18/main’</p>
<p>Стартую кластер и проверяю, на месте ли пирожки с котятами (теперь всё ОК!):<br>
di@pg-vm2:~$ <strong>sudo pg_ctlcluster 18 main start</strong><br>
di@pg-vm2:~$ <strong>pg_lsclusters</strong><br>
Ver Cluster Port Status Owner    Data directory    Log file<br>
18  main    <strong>5432</strong> <strong>online</strong> postgres <strong>/mnt/data/18/main</strong> /var/log/postgresql/postgresql-18-main.log<br>
di@pg-vm2:~$ <strong>sudo -u postgres psql -c “SHOW data_directory;” &amp;&amp; sudo -u postgres psql -c "SELECT * FROM test;"</strong><br>
data_directory<br>
/mnt/data/18/main<br>
(1 row)</p>
<p>id |        note<br>
1 | пирожки с котятами<br>
2 | пирожки с повидлом<br>
(2 rows)</p>
<p><strong>Успех - “пирожки” пережили переезд на новую вм через трансплантированный диск) То есть физически ВМ другая, а данные - те же.</strong></p>
<p>Прикопанные файлики с аппрувом :<br>
final_pg_lsclusters_NEW_VM.txt<br>
check_data_NEW_VM_pirozki_s_kotyatami.txt</p>
<p>di@pg-vm2:~$ <strong>pg_lsclusters &gt; /home/di/final_pg_lsclusters_NEW_VM.txt &amp;&amp; sudo -u postgres psql -c “SHOW data_directory; S<br>
ELECT * FROM test;” &gt; /home/di/check_data_NEW_VM_pirozki_s_kotyatami.txt &amp;&amp; cat check_data_NEW_VM_pirozki_s_kotyatami.txt</strong><br>
data_directory</p>
<p>/mnt/data/18/main<br>
(1 row)</p>
<p>id |        note<br>
----±-------------------<br>
1 | пирожки с котятами<br>
2 | пирожки с повидлом<br>
(2 rows)</p>
<p>Done!   <strong>=&lt;^ : ^&gt;=</strong></p>
<p>…так, радость отменяется, потому что я до того, как провела трепанацию первой ВМ - отсоединила диск, чтобы пересадить его на новую ВМ - забыла, блин, через far стащить свои файлики txt с аппрувами из своей домашней директории. И при повторном запуске первой ВМ - я иду в сад, потому что система пытается автоматически смонтировать тот диск, который я у неё забрала. В следующий раз - памятка - переносить всё нужное до того, как соберусь что-то ломать.<br>
Через nano /etc/fstab забендила строчку с UUID, ребутнула ВМ.<br>
(причем ещё и не уходила в ребут, пришлось форсить systemctl reboot --force). Сервер поднялся без emergency mode, смогла по ssh подключиться и забрать свои файлики - теперь можно радоваться и сдавать ДЗ!)</p>
</div>
</body>

</html>
