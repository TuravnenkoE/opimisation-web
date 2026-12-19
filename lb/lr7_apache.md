# Лабораторная работа №7. Настройка Apache + PHP-FPM в VirtualBox

**Дисциплина:** Оптимизация веб-приложений
**Выполнил(а):** Туравненко Е.Е.
**Группа:** 4ИСИП923
**Дата:** ____

## Цель

Развернуть в виртуальной машине VirtualBox веб-сервер Apache, подключить к нему PHP через PHP-FPM по FastCGI, настроить отдельный пул процессов и виртуальный хост и проверить работу из браузера и через `curl`.

## Задачи

1. Создать виртуальную машину с Ubuntu Server 24.04 и настроить сеть.
2. Установить `apache2` и `php8.3-fpm`, включить модули `proxy` и `proxy_fcgi`.
3. Создать пул PHP-FPM и виртуальный хост.
4. Проверить `phpinfo()`, права, логи и разобрать типичные ошибки.

## Ход работы

### 1. Виртуальная машина и сеть

В VirtualBox создал машину: тип Linux, версия Ubuntu (64-bit), 2 ГБ ОЗУ, 2 процессора, диск 20 ГБ. В хранилище подключил образ `ubuntu-24.04-live-server-amd64.iso`. При установке выбрал минимальный вариант, поставил **OpenSSH server**, пользователь `student`.

Для сети нужно два адаптера:

- **Адаптер 1: NAT.** Даёт ВМ выход в интернет для `apt`.
- **Адаптер 2: Виртуальный адаптер хоста (Host-Only).** Даёт хосту доступ к ВМ по фиксированной сети (по умолчанию `192.168.56.0/24`).

Альтернатива одному адаптеру: тип «Сетевой мост», тогда ВМ получит адрес из домашней сети. Я выбрал NAT + Host-Only, он не зависит от роутера.

После установки проверил интерфейсы:

```bash
ip -br a
```

Первый интерфейс (обычно `enp0s3`) получил адрес по DHCP от NAT (`10.0.2.15`), второй (`enp0s8`) получил адрес из Host-Only сети. Если второй интерфейс остался без адреса, в Ubuntu Server он настраивается через netplan:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: true
```

```bash
sudo netplan apply
ip -br a
```

Имена интерфейсов у меня могут отличаться от ваших, смотрите вывод `ip -br a`. Дальше я использую адрес Host-Only интерфейса, в отчёте он обозначен как `192.168.56.101`.

![Рисунок 1 - Настройка сетевых адаптеров ВМ в VirtualBox](../photo/lab7_1.png)

![Рисунок 2 - Вывод ip -br a в гостевой системе](../photo/lab7_2.png)

Подключение с хоста по SSH, чтобы копировать команды:

```bash
ssh student@192.168.56.101
```

### 2. Установка Apache

```bash
sudo apt update
sudo apt install -y apache2
sudo systemctl status apache2 --no-pager
apache2 -v
```

После установки сервис запускается сам. С хоста проверил:

```bash
curl -I http://192.168.56.101/
```

Ожидаемый ответ: `HTTP/1.1 200 OK` и `Server: Apache/2.4.xx (Ubuntu)`. В браузере открывается стандартная страница «Apache2 Ubuntu Default Page».

![Рисунок 3 - Стандартная страница Apache в браузере хоста](../photo/lab7_3.png)

Если страница не открывается, проверить, слушает ли сервер порт 80, и файрвол:

```bash
sudo ss -tlnp | grep :80
sudo ufw status
```

В свежей Ubuntu Server `ufw` по умолчанию выключен. Если включён, нужно `sudo ufw allow 80/tcp` (и `22/tcp`, иначе потеряется SSH).

### 3. Установка PHP-FPM

```bash
sudo apt install -y php8.3-fpm
sudo systemctl status php8.3-fpm --no-pager
php-fpm8.3 -v
```

В репозиториях Ubuntu 24.04 версия PHP по умолчанию как раз 8.3. Пакет `php8.3-fpm` ставит демон FPM, но не ставит модуль `libapache2-mod-php`: PHP будет работать как отдельный сервис, а не внутри Apache. Это важно, потому что Apache по умолчанию работает в режиме `mpm_event`, а `mod_php` с ним не дружит.

Сокет FPM по умолчанию:

```bash
ls -l /run/php/
```

Видим `php8.3-fpm.sock` и `php8.3-fpm.pid`. Владелец сокета `www-data`.

### 4. Модули Apache

```bash
sudo a2enmod proxy proxy_fcgi setenvif
apache2ctl -M | grep -E "proxy|mpm|setenvif"
```

- `proxy` и `proxy_fcgi` позволяют Apache передавать запросы на FastCGI-бэкенд;
- `setenvif` нужен стандартной конфигурации `php8.3-fpm.conf`;
- в списке должен остаться `mpm_event_module`.

Убедиться, что `mod_php` не включён и не мешает:

```bash
apache2ctl -M | grep php
```

Пустой вывод значит всё в порядке. Если там есть `php_module`, его нужно отключить:

```bash
sudo a2dismod php8.3
sudo a2dismod mpm_prefork
sudo a2enmod mpm_event
```

### 5. Свой пул PHP-FPM

Пул это набор рабочих процессов со своими настройками. Создал отдельный пул `lab7`, чтобы не править общий `www.conf`:

```bash
sudo nano /etc/php/8.3/fpm/pool.d/lab7.conf
```

```ini
[lab7]
user = www-data
group = www-data

listen = /run/php/lab7.sock
listen.owner = www-data
listen.group = www-data
listen.mode = 0660

pm = dynamic
pm.max_children = 8
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
pm.max_requests = 500

php_admin_value[error_log] = /var/log/php8.3-fpm-lab7.log
php_admin_flag[log_errors] = on
php_admin_value[memory_limit] = 128M
```

Пояснения:

- `listen` с путём к сокету быстрее TCP на одной машине и не открывает порт наружу;
- права на сокет `www-data`, потому что Apache работает от этого пользователя и должен уметь писать в сокет;
- `pm = dynamic` держит несколько процессов в запасе и добавляет по нагрузке, `max_children = 8` ограничивает потребление памяти на ВМ с 2 ГБ;
- `pm.max_requests` перезапускает процесс после 500 запросов, на случай утечек памяти в скриптах.

Проверить синтаксис и перезапустить:

```bash
sudo php-fpm8.3 -t
sudo systemctl restart php8.3-fpm
ls -l /run/php/
ps aux | grep "php-fpm: pool lab7"
```

Появился сокет `/run/php/lab7.sock`, в списке процессов видны рабочие процессы пула `lab7`.

![Рисунок 4 - Файл пула lab7.conf и вывод php-fpm8.3 -t](../photo/lab7_4.png)

### 6. Виртуальный хост

Каталог сайта:

```bash
sudo mkdir -p /var/www/lab7/public
sudo chown -R www-data:www-data /var/www/lab7
sudo find /var/www/lab7 -type d -exec chmod 755 {} \;
```

Тестовые страницы:

```bash
echo '<?php phpinfo();' | sudo tee /var/www/lab7/public/info.php
echo '<h1>Lab 7 works</h1>' | sudo tee /var/www/lab7/public/index.html
```

Конфигурация хоста:

```bash
sudo nano /etc/apache2/sites-available/lab7.conf
```

```apache
<VirtualHost *:80>
    ServerName lab7.local
    DocumentRoot /var/www/lab7/public

    <Directory /var/www/lab7/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
        DirectoryIndex index.php index.html
    </Directory>

    <FilesMatch "\.php$">
        SetHandler "proxy:unix:/run/php/lab7.sock|fcgi://localhost"
    </FilesMatch>

    ErrorLog ${APACHE_LOG_DIR}/lab7_error.log
    CustomLog ${APACHE_LOG_DIR}/lab7_access.log combined
</VirtualHost>
```

Ключевая строка `SetHandler "proxy:unix:...|fcgi://localhost"`: Apache отправляет все запросы на `.php` через сокет в пул `lab7`. Часть `fcgi://localhost` служебная, хост там не используется.

Включить хост, отключить дефолтный, проверить конфиг:

```bash
sudo a2ensite lab7.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

`configtest` должен ответить `Syntax OK`. На некоторых системах при этом выходит предупреждение «Could not reliably determine the server's fully qualified domain name», лечится одной строкой:

```bash
echo "ServerName localhost" | sudo tee /etc/apache2/conf-available/servername.conf
sudo a2enconf servername
```

Чтобы обращаться к сайту по имени, на **хостовой** машине добавляем запись в hosts:

- Linux и macOS: `/etc/hosts`
- Windows: `C:\Windows\System32\drivers\etc\hosts` (от администратора)

```
192.168.56.101  lab7.local
```

![Рисунок 5 - Файл lab7.conf и результат apache2ctl configtest](../photo/lab7_5.png)

### 7. Проверка

Из ВМ или с хоста:

```bash
curl -I http://lab7.local/
curl -s http://lab7.local/ 
curl -s http://lab7.local/info.php | head -n 20
curl -s http://lab7.local/info.php | grep -o "Server API[^<]*<[^>]*>[^<]*<[^>]*>[^<]*"
```

В `phpinfo()` нужно найти:

- **Server API: FPM/FastCGI**. Это главное доказательство, что код выполняет FPM, а не `mod_php`;
- версия PHP 8.3.x;
- в разделе PHP Variables значение `$_SERVER["SERVER_NAME"]` равно `lab7.local`, значит запрос пришёл через наш виртуальный хост;

Простой скрипт, который показывает пользователя процесса:

```bash
echo '<?php echo php_sapi_name(), " ", get_current_user(), " ", PHP_VERSION, "\n";' \
  | sudo tee /var/www/lab7/public/who.php
curl -s http://lab7.local/who.php
```

Ожидаемо: `fpm-fcgi www-data 8.3.x`.

Проверка, что чужие файлы не отдаются:

```bash
curl -I http://lab7.local/nope.php
```

Ответ `404`, в теле `File not found.`: так отвечает FPM, когда запрошенного `.php`-файла нет.

![Рисунок 6 - Страница phpinfo() с Server API FPM/FastCGI](../photo/lab7_6.png)

![Рисунок 7 - Вывод curl для index.html и who.php](../photo/lab7_7.png)

### 8. Права и безопасность

- Владелец файлов сайта `www-data`, каталоги `755`, файлы `644`. Папки с записью (загрузки) выдавать отдельно, не делать `777`.
- Файл `info.php` нужен только для проверки, после лабораторной его нужно удалить: он раскрывает версии и пути.
- Снаружи доступен только порт 80, сокет FPM наружу не открыт.
- В `Options` убран `Indexes`, чтобы Apache не показывал список файлов каталога.

```bash
sudo rm /var/www/lab7/public/info.php
ls -l /var/www/lab7/public
```

### 9. Логи

```bash
sudo tail -n 20 /var/log/apache2/lab7_access.log
sudo tail -n 20 /var/log/apache2/lab7_error.log
sudo tail -n 20 /var/log/php8.3-fpm-lab7.log
sudo journalctl -u php8.3-fpm --no-pager -n 20
```

- `lab7_access.log`: каждый запрос с кодом ответа;
- `lab7_error.log`: ошибки Apache, в том числе «Unable to connect to socket»;
- `/var/log/php8.3-fpm-lab7.log`: ошибки PHP из пула `lab7` (в `php_admin_value[error_log]`). Если файл не создаётся, проверить права каталога `/var/log`: файл создаёт процесс FPM, мастер-процесс работает от root, обычно это проходит;
- `journalctl`: старт, остановка и падения сервиса.

Чтобы убедиться, что PHP-ошибки попадают в лог, создал скрипт с ошибкой:

```bash
echo '<?php nofunction();' | sudo tee /var/www/lab7/public/err.php
curl -I http://lab7.local/err.php
sudo tail -n 3 /var/log/php8.3-fpm-lab7.log
```

В ответе будет `500`, в логе строка `PHP Fatal error: Uncaught Error: Call to undefined function nofunction()`.

![Рисунок 8 - Фрагменты логов access, error и php-fpm](../photo/lab7_8.png)

### 10. Типичные ошибки

| Симптом | Причина | Решение |
|---|---|---|
| Браузер скачивает `info.php` или показывает исходник | не включён `proxy_fcgi` или нет `SetHandler` | `a2enmod proxy_fcgi`, проверить блок `FilesMatch`, `systemctl reload apache2` |
| `503 Service Unavailable`, в `error.log` «Unable to connect to socket» | FPM не запущен или в vhost указан неверный путь к сокету | `systemctl status php8.3-fpm`, сверить путь с `ls /run/php/` |
| `502 Bad Gateway` или «Permission denied» в сокете | у сокета не те владелец и права | `listen.owner`, `listen.group`, `listen.mode` в пуле |
| `File not found.` вместо страницы | неверный `DocumentRoot` или файла нет | проверить путь, права на каталог |
| `Forbidden` (403) | в `Directory` нет `Require all granted` или нет прав на чтение | поправить конфиг, `chmod 755` на каталоги |
| Страница не открывается с хоста | нет адреса у Host-Only интерфейса или включён ufw | `ip -br a`, `netplan apply`, `ufw allow 80/tcp` |
| `apache2ctl configtest` ругается на `php_module` | одновременно стоят `mod_php` и `mpm_event` | `a2dismod php8.3`, `a2enmod mpm_event` |
| Изменения конфига не применились | не перезагрузили сервис | `systemctl reload apache2` для Apache, `restart php8.3-fpm` для FPM |

## Результаты

Развёрнута ВМ на Ubuntu Server 24.04 с двумя сетевыми адаптерами. Apache 2.4 работает с `mpm_event` и передаёт PHP на отдельный пул `lab7` через Unix-сокет. Виртуальный хост `lab7.local` отдаёт статические файлы напрямую, а `.php` через FPM. `phpinfo()` показывает Server API `FPM/FastCGI`, скрипт `who.php` возвращает `fpm-fcgi www-data`. Логи Apache и PHP пишутся отдельно, ошибки легко найти.

Числовые результаты замеров (если нужны) оставляю для заполнения после запуска в своей ВМ: версия Apache ___, версия PHP ___, адрес ВМ ___, время ответа `curl -w "%{time_total}"` ___ с.

## Выводы

Схема Apache + PHP-FPM лучше старого `mod_php` тем, что PHP-процессами управляет отдельный демон: можно задать своё число процессов, свой лимит памяти и пользователя для каждого сайта, а Apache при этом остаётся лёгким. Самое неочевидное при настройке оказалось не `SetHandler`, а права на сокет: если `listen.owner` не совпадает с пользователем Apache, сайт отвечает 503 и 502. Второй вывод: после любой правки сначала `configtest` и `php-fpm8.3 -t`, потом `reload`, тогда сервер не падает на ошибке в конфиге. В конце работы я удалил `info.php`, чтобы не оставлять на сервере страницу с подробностями окружения.

## Список скриншотов

1. `lab7_1.png`: настройка сетевых адаптеров ВМ (NAT и Host-Only).
2. `lab7_2.png`: вывод `ip -br a`.
3. `lab7_3.png`: стандартная страница Apache.
4. `lab7_4.png`: `lab7.conf` пула и `php-fpm8.3 -t`.
5. `lab7_5.png`: `lab7.conf` виртуального хоста и `apache2ctl configtest`.
6. `lab7_6.png`: `phpinfo()` с Server API `FPM/FastCGI`.
7. `lab7_7.png`: вывод `curl` для `index.html` и `who.php`.
8. `lab7_8.png`: логи Apache и PHP-FPM.
