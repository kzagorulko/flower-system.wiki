## Как осуществить доступ

Взаимодействие клиента и сервера происходит в соответствии с протоколом `REST`.

В заголовке метода сначала стоит тип запроса (POST, GET, PATCH, DELETE, ...),
затем указан путь, по которому нужно совершить запрос.

Например, если указан заголовок **GET /users/**, то необходимо выполнить
`GET` запрос по адресу `/users/`

Если первой строкой после заголовка указано `TOKEN REQUIRED`, то при запросе необходимо отправлять заголовок
`Authorization: Bearer <access-token>`

Если указано `REFRESH TOKEN REQUIRED`, то в `Authorization` необходимо класть `refresh-token` соответственно:
`Authorization: Bearer <refresh-token>`

## Шаблон ответа

После заголовка ответа первой строкой указывается для успешного ответа его тип и код
Например, Если в ответе указано `JSON \ 200`, значит в ответе будет указан заголовок `Content-type: application/json`, код
ответа будет 200, а тело ответа будет оформлено в соответствии с `JSON`

### Общий шаблон ответа с ошибкой

Если на сервере произошла ошибка, то будем возвращен ответ в соответствии со
следующим шаблоном:

`JSON \ <status_code>`

```json
{
    "description": "<детальный текст ошибки>"
}
```

Переменная `status_code` равна коду ошибки в соответствии с [кодами ответов HTTP](https://developer.mozilla.org/ru/docs/Web/HTTP/Status)

## Методы

### Users

#### Авторизация JWT

- POST [/users/access-tokens](#post-usersaccess-tokens) - получить `access-token`
- POST [/users/refresh-tokens](#post-usersrefresh-tokens) - получить `refresh-token`

#### Работа с пользователями

- GET [/users/](#get-users) - получить список пользователей

### Providers

#### Работа с поставщиками
- GET [/providers/](#get-providers) - получить список поставщиков
- GET [/providers/{provider_id}](#get-providersprovider_id) - получить подробную информацию о поставщике
- GET [/providers/actions](#get-providersactions) - получить полномочия пользователя для работы с поставщиками
- POST [/providers/](#post-providers) - создать нового поставщика
- PATCH [/providers/{provider_id:int}](#patch-providersprovider_id) - обновить данные о поставщике

### Branches

#### Работа с филиалами
- GET [/branches/](#get-branches) - получить список филиалов
- GET [/branches/{branch_id:int}](#get-branchesbranch_id) - получить информацию о филиале
- POST [/branches/](#post-branches) - создать новый филиал
- PATCH [/branches/{branch_id:int}](#patch-branchesbranch_id) - обновить данные о филиале


####

## Детальная информация о методах

### POST /users/refresh-tokens

Метод для получения `refresh-token` (действует 30 дней) и `access-token` (действует 15 минут).

#### Параметры

`JSON`


| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| identifier | string | да        | email или username |
| password   | string | да        | пароль юзера       |

#### Ответ

`JSON \ 200`

```json
{
    "id": "<user.id>",
    "username": "<user.username>",
    "refresh_token": "<refresh-token>",
    "access_token": "<access-token>",
}
```


### POST /users/access-tokens

`REFRESH TOKEN REQUIRED`

Метод для получения  `access-token` (действует 15 минут).

#### Ответ

`JSON \ 200`

```json
{
    "access_token": "<access-token>",
}
```

### GET /users/

`TOKEN REQUIRED`

Метод для получения пользователей [TODO: с возможностью фильтрации] и пагинации

#### Параметры

`form-data`

| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| page       | string | нет       | номер страницы     |
| pageSize   | string | нет       | размер страницы    |

#### Ответ

`JSON \ 200`

```json
{
    "items": [
        {
            "id": "<id>",
            "username": "<username>",
        }
    ],
    "total": "<list size>",
}
```
### GET /providers/
`TOKEN REQUIRED`

Возвращает список всех поставщиков с заданными параметрами сортировки

#### Параметры
| Название   | Тип    | Требуется | Описание            |
| ---------- | ------ | --------- | ------------------- |
| field      | string | нет       | поле для сортировки |
| order      | string | нет       | ASC или DESC        |
| page       | int    | нет       | номер страницы      |
| perPage    | int    | нет       | размер страницы     |
| search     | string | нет       | имя для поиска      |

#### Ответ
`JSON/200`
```json
{
   "items":[
      {
         "id":"<id>",
         "name":"<name>",
         "status":"<status>"
      },
   ],
   "total":"<int>"
}
```
### GET /providers/{provider_id}
`TOKEN REQUIRED`

Возвращает полные данные о поставщике

#### Ответ
`JSON/200"
```json
{
   "id":"<id>",
   "name":"<name>",
   "status":"<status>",
   "email":"<email>",
   "phone":"<phone>",
   "data":"<data>"
}
```
### GET /providers/actions
`TOKEN REQUIRED`
Возвращает список доступных действий с поставщиками для текущего пользователя

#### Ответ
`JSON/200`
```json
{
   "actions":[
      "get",
      "create",
      "update",
      "update_status"
   ]
}
```
### POST /providers/
`TOKEN REQUIRED`

Метод для создания поставщиков

#### Параметры
`JSON`
| Наименование | Тип    | Требуется | Описание                     |
|--------------|--------|-----------|------------------------------|
| name         | string | да        | наименование поставщика      |
| phone        | string | да        | телефон поставщика           |
| email        | string | да        | почта поставщика             |
| data         | string | да        | подробный текст о поставщике |
| address      | string | да        | адрес поставщика             |

#### Ответ
`JSON/200`
```json
{ "id": "<id>" }
```

### PATCH /providers/{provider_id}
`TOKEN REQUIRED`

Метод для обновления данных о поставщике и/или его статуса.
#### Параметры
`JSON` - те же, что и в методе POST /providers/ + `status`

#### Ответ
`No content 204`

### GET /branches/
`TOKEN REQUIRED`

Возвращает список всех филиалов с заданными параметрами сортировки

#### Параметры
| Название   | Тип    | Требуется | Описание            |
| ---------- | ------ | --------- | ------------------- |
| field      | string | нет       | поле для сортировки |
| order      | string | нет       | ASC или DESC        |
| address    | string | нет       | поле для сортировки |
| page       | int    | нет       | номер страницы      |
| perPage    | int    | нет       | размер страницы     |
| search     | string | нет       | имя для поиска      |

#### Ответ
`JSON/200`
```json

{
   "items":[
      {
         "id":"<id>",
         "address":"<address>",
      },
   ],
   "total":"<int>"
}
```

### GET /branches/{branch_id}
`TOKEN REQUIRED`

Возвращает полные данные о филиале

#### Ответ
`JSON/200`
```json
{
   "id":"<id>",
   "address":"<address>",
   "users":[
       {
          "id":"<id>",
          "username": "<username>", 
       }
   ]
}
```

### POST /branches/
`TOKEN REQUIRED`

Метод для создания филиалов

#### Параметры
`JSON`
| Наименование | Тип    | Требуется | Описание                     |
|--------------|--------|-----------|------------------------------|
| address      | string | да        | адрес филиала                |

#### Ответ
`JSON/200`

```json
{ "id": "<id>" }
```


### PATCH /branches/{branch_id}
`TOKEN REQUIRED`

Метод для обновления данных о филиале.
#### Параметры
`JSON` - те же, что и в методе POST

#### Ответ
`No content 204`