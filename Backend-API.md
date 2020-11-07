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
            "username": "<usernnrame>",
        }
    ],
    "total": "<list size>",
}
```
### GET /providers/
| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| identifier | string | да        | email или username |
| password   | string | да        | пароль юзера       |
### GET /providers/{provider_id}
| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| identifier | string | да        | email или username |
| password   | string | да        | пароль юзера       |
### GET /providers/actions
| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| identifier | string | да        | email или username |
| password   | string | да        | пароль юзера       |
### POST /providers/
| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| identifier | string | да        | email или username |
| password   | string | да        | пароль юзера       |
### PATCH /providers/{provider_id:int}

| Название   | Тип    | Требуется | Описание           |
| ---------- | ------ | --------- | ------------------ |
| identifier | string | да        | email или username |
| password   | string | да        | пароль юзера       |
