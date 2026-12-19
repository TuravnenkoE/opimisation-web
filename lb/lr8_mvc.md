# Лабораторная работа №8. Паттерн MVC

**Дисциплина:** Оптимизация веб-приложений
**Выполнил(а):** Туравненко Е.Е.
**Группа:** 4ИСИП923
**Дата:** ____

## Цель

Разобраться с паттерном MVC (Model-View-Controller) и написать на PHP без фреймворков небольшое приложение, в котором код разделён на модель, представления и контроллер.

## Задачи

1. Изучить назначение трёх частей MVC и роль роутера.
2. Сделать приложение «Заявки на ремонт»: список, добавление, смена статуса, удаление.
3. Хранить данные в SQLite через PDO.
4. Запустить встроенным сервером PHP и проверить маршруты через `curl`.

## Ход работы

### 1. Теория кратко

MVC делит приложение на три слоя:

- **Model** хранит данные и правила работы с ними. У меня это класс `Request`, который общается с базой через PDO.
- **View** отвечает только за вывод: HTML-шаблоны, в них нет запросов к базе.
- **Controller** принимает запрос, просит данные у модели и выбирает, какое представление показать или куда сделать редирект.

Перед контроллером стоит **роутер**: он сопоставляет метод и путь (`GET /`, `POST /requests`) с нужным методом контроллера. Все запросы идут через один файл `public/index.php` (фронт-контроллер). Плюс такого разделения: шаблон можно поменять, не трогая SQL, а базу заменить, не трогая HTML.

### 2. Структура проекта

```
mvc_project/
├── public/
│   └── index.php            точка входа, маршруты
├── app/
│   ├── Core/
│   │   ├── Database.php     подключение PDO, создание таблицы
│   │   └── Router.php       простой роутер
│   ├── Models/Request.php
│   ├── Controllers/RequestController.php
│   └── Views/
│       ├── layout/main.php  общий каркас страницы
│       └── requests/
│           ├── index.php    список
│           └── create.php   форма
└── data/                    сюда ляжет app.sqlite
```

Папка `public` единственная, которую должен видеть веб-сервер. Код и база лежат уровнем выше и по URL недоступны.

### 3. Ключевой код

**Точка входа и маршруты** (`public/index.php`):

```php
$router = new Router();
$router->add('GET', '/', 'RequestController@index');
$router->add('GET', '/requests/create', 'RequestController@create');
$router->add('POST', '/requests', 'RequestController@store');
$router->add('POST', '/requests/{id}/status', 'RequestController@status');
$router->add('POST', '/requests/{id}/delete', 'RequestController@delete');

$router->dispatch($_SERVER['REQUEST_METHOD'], parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH));
```

Изменение данных идёт только через POST, чтобы удаление нельзя было вызвать случайной ссылкой.

**Роутер** (`app/Core/Router.php`). Шаблон пути превращается в регулярное выражение, `{id}` становится именованной группой:

```php
public function add(string $method, string $path, string $handler): void
{
    $regex = '#^' . preg_replace('#\{(\w+)\}#', '(?P<$1>[^/]+)', $path) . '$#';
    $this->routes[] = [$method, $regex, $handler];
}

public function dispatch(string $method, string $uri): void
{
    $uri = rtrim($uri, '/') ?: '/';
    foreach ($this->routes as [$m, $regex, $handler]) {
        if ($m === $method && preg_match($regex, $uri, $matches)) {
            [$class, $action] = explode('@', $handler);
            $params = array_filter($matches, 'is_string', ARRAY_FILTER_USE_KEY);
            (new $class())->$action(...array_values($params));
            return;
        }
    }
    http_response_code(404);
    echo '404: страница не найдена';
}
```

`array_filter` с `ARRAY_FILTER_USE_KEY` оставляет только именованные группы, числовые индексы `preg_match` отбрасываются.

**Подключение к базе** (`app/Core/Database.php`): один объект PDO на запрос, режим ошибок `ERRMODE_EXCEPTION`, таблица создаётся при первом обращении:

```php
self::$pdo = new PDO('sqlite:' . $dir . '/app.sqlite');
self::$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
self::$pdo->exec('CREATE TABLE IF NOT EXISTS requests (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    client TEXT NOT NULL,
    device TEXT NOT NULL,
    problem TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT "new",
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
)');
```

**Модель** (`app/Models/Request.php`). Все запросы с подготовленными выражениями, значения подставляются через `?`, поэтому SQL-инъекция через форму не пройдёт:

```php
public static function create(string $client, string $device, string $problem): int
{
    $st = Database::get()->prepare('INSERT INTO requests (client, device, problem) VALUES (?, ?, ?)');
    $st->execute([$client, $device, $problem]);
    return (int) Database::get()->lastInsertId();
}

public static function setStatus(int $id, string $status): void
{
    if (!isset(self::STATUSES[$status])) {
        return;
    }
    $st = Database::get()->prepare('UPDATE requests SET status = ? WHERE id = ?');
    $st->execute([$status, $id]);
}
```

Допустимые статусы лежат в константе `STATUSES` (`new`, `work`, `done`), левое значение модель молча игнорирует.

**Контроллер** (`app/Controllers/RequestController.php`). Метод `store` проверяет поля, при ошибке возвращает форму с кодом 422 и введёнными значениями, при успехе сохраняет и делает редирект 303 (паттерн Post/Redirect/Get, чтобы при обновлении страницы форма не отправлялась повторно):

```php
public function store(): void
{
    $client = trim($_POST['client'] ?? '');
    $device = trim($_POST['device'] ?? '');
    $problem = trim($_POST['problem'] ?? '');

    $errors = [];
    if ($client === '') $errors[] = 'Укажите имя клиента';
    if ($device === '') $errors[] = 'Укажите устройство';
    if (mb_strlen($problem) < 5) $errors[] = 'Опишите проблему (минимум 5 символов)';

    if ($errors) {
        http_response_code(422);
        $this->create($errors, $_POST);
        return;
    }
    Request::create($client, $device, $problem);
    $this->redirect('/');
}
```

Метод `render` подключает шаблон в буфер вывода и вставляет результат в общий каркас:

```php
private function render(string $view, array $data = []): void
{
    extract($data);
    ob_start();
    require __DIR__ . '/../Views/' . $view . '.php';
    $content = ob_get_clean();
    require __DIR__ . '/../Views/layout/main.php';
}
```

**Представления.** В шаблонах только цикл и вывод. Любые данные пользователя идут через функцию `e()`, обёртку над `htmlspecialchars`, чтобы тег из заявки не превратился в разметку:

```php
<td><?= e($r['problem']) ?></td>
```

Смена статуса сделана выпадающим списком с `onchange="this.form.submit()"` внутри маленькой формы на каждую строку.

### 4. Запуск и проверка

```bash
cd mvc_project
php -S localhost:8080 -t public
```

Проверка в соседнем терминале. Результаты ниже получены реальным запуском (PHP 8.6.0 CLI, расширение `pdo_sqlite` включено).

Пустой список:

```
$ curl -s localhost:8080/ | grep "<p>"
    <p><a href="/requests/create">Новая заявка</a></p>
        <p>Заявок пока нет.</p>
```

Отправка пустой формы:

```
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/requests -d "client=&device=&problem=ab"
422
$ curl -s -X POST localhost:8080/requests -d "client=&device=&problem=ab" | grep 'class="err"'
    <p class="err">Укажите имя клиента</p>
    <p class="err">Укажите устройство</p>
    <p class="err">Опишите проблему (минимум 5 символов)</p>
```

Добавление двух заявок (вторая содержит HTML-тег):

```
$ curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" -X POST localhost:8080/requests \
    --data-urlencode "client=Иван Петров" --data-urlencode "device=Ноутбук Lenovo" \
    --data-urlencode "problem=Не включается, нет зарядки"
303 http://localhost:8080/
$ curl ... --data-urlencode "client=Анна" --data-urlencode "device=iPhone 12" \
    --data-urlencode "problem=<b>Разбит экран</b>"
303 http://localhost:8080/
```

Список после добавления, тег экранирован:

```
        <td>2</td>
        <td>Анна</td>
        <td>iPhone 12</td>
        <td>&lt;b&gt;Разбит экран&lt;/b&gt;</td>
        <td>1</td>
        <td>Иван Петров</td>
        <td>Ноутбук Lenovo</td>
        <td>Не включается, нет зарядки</td>
```

Смена статуса, затем попытка передать недопустимый:

```
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/requests/1/status -d status=work
303
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/requests/1/status -d status=hack
303
$ curl -s localhost:8080/ | grep selected
                                            <option value="new" selected>Новая</option>
                                            <option value="work" selected>В работе</option>
```

Первая строка это заявка 2 (статус `new`), вторая заявка 1 (статус `work`): после `status=hack` значение не изменилось. Удаление и несуществующий маршрут:

```
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/requests/2/delete
303
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/nope
404
```

Проверка базы после удаления: `sqlite3 data/app.sqlite "select id,client,status from requests"` вернула одну строку `1|Иван Петров|work`.

### 5. Скриншоты

![Рисунок 1 - Структура проекта в редакторе](../photo/lab8_1.png)

![Рисунок 2 - Запуск php -S localhost:8080 -t public](../photo/lab8_2.png)

![Рисунок 3 - Список заявок в браузере](../photo/lab8_3.png)

![Рисунок 4 - Форма с ошибками валидации](../photo/lab8_4.png)

![Рисунок 5 - Вывод curl при проверке маршрутов](../photo/lab8_5.png)

## Результаты

Приложение запускается встроенным сервером PHP без Composer и фреймворков. Работают пять маршрутов плюс 404. Каждая часть MVC отвечает за своё: SQL только в модели, HTML только в шаблонах, проверка ввода и редиректы только в контроллере. Данные хранятся в `data/app.sqlite`, который создаётся сам при первом запросе.

## Выводы

Разделение на слои заметно упрощает дописывание функций: чтобы добавить статус «Отменена», я правлю константу в модели, а шаблон подхватывает его сам. Роутер на регулярных выражениях занимает 25 строк, и после него понятнее, что делают фреймворки внутри. Из ограничений проекта: нет CSRF-токенов, авторизации и пагинации, а `Request::all()` читает всю таблицу сразу. Для учебного примера этого хватает, для реального сервиса я бы добавил токены в формы и ограничение выборки.
