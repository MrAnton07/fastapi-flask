# FastAPI и Flask на примере каталога книг

[Открыть ноутбук с кодом и результатами](fastapi.ipynb)

В ноутбуке реализован HTTP API каталога книг. Клиент создаёт книгу, ищет её по названию, меняет название и удаляет запись. На каждом этапе проверяются коды ответа и содержимое JSON. Операция создания книги реализована также во Flask с той же моделью Pydantic.

| Разделы | Что проверяют примеры |
| --- | --- |
| 1–5 | Маршрутизация, параметры пути и запроса, модели Pydantic v2, валидация входных данных и фильтрация ответа |
| 6–7 | Частичное обновление через PATCH, внедрение зависимостей, подмена хранилища и освобождение ресурсов |
| 8–10 | Асинхронные обработчики, блокирующие вызовы, загрузка файлов и фоновые задачи |
| 11–12 | Генерация OpenAPI, Swagger UI и HTTP-запросы к серверу Uvicorn |
| 13–14 | Сравнение FastAPI и Flask, удаление книги и повторный запрос |

## Запуск

Для просмотра кода и сохранённых результатов достаточно открыть [fastapi.ipynb](fastapi.ipynb). Для выполнения примеров понадобятся Python 3.12 и Jupyter. Данные хранятся в памяти. Внешняя база данных и отдельный сервер не нужны.

### 1. Создать окружение

Откройте терминал в папке с ноутбуком. Если используете Conda, выполните команды ниже.

```shell
conda create -n fastapi-books python=3.12 pip -y
conda activate fastapi-books
```

В Windows вместо Conda можно создать окружение через Python Launcher и активировать его в PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Установить зависимости

В активном окружении выполните команду.

```shell
python -m pip install fastapi==0.121.3 pydantic==2.12.4 starlette==0.50.0 httpx==0.28.1 uvicorn==0.38.0 python-multipart==0.0.37 Flask==3.1.3 ipykernel==7.4.0 jupyterlab==4.7.0
```

### 3. Выполнить ноутбук

**В VS Code** установите расширения [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) и [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter). Откройте `fastapi.ipynb`, нажмите **Select Kernel** и выберите созданное окружение. Запустите **Run All**.

**В JupyterLab** запустите ноутбук из терминала в том же окружении.

```shell
python -m jupyter lab fastapi.ipynb
```

В меню **Kernel** выберите **Restart Kernel and Run All Cells**. Перед повторным полным запуском перезапускайте ядро, чтобы очистить каталог и заново зарегистрировать маршруты.

## Как проверить результат

- При создании книги сервер возвращает `201` и присваивает идентификатор. Служебное поле `internal_note` остаётся в хранилище.
- Запросы с ошибками намеренно вызывают статусы `403`, `404`, `413` и `422`. Отдельный пример показывает `500`, когда обработчик нарушает модель ответа.
- В разделе 12 Uvicorn временно занимает свободный порт на `127.0.0.1`. Запросы к `/health`, `/openapi.json` и `/docs` возвращают `200`, после чего сервер останавливается.
- Последняя ячейка выводит **«Все проверки пройдены.»**

## Источники

1. FastAPI. [Параметры пути и порядок маршрутов](https://fastapi.tiangolo.com/tutorial/path-params/), [параметры запроса](https://fastapi.tiangolo.com/tutorial/query-params/), [APIRouter](https://fastapi.tiangolo.com/tutorial/bigger-applications/).
2. FastAPI. [Тело запроса](https://fastapi.tiangolo.com/tutorial/body/), [модель ответа](https://fastapi.tiangolo.com/tutorial/response-model/), [частичные обновления](https://fastapi.tiangolo.com/tutorial/body-updates/).
3. Pydantic v2. [Модели данных](https://docs.pydantic.dev/latest/concepts/models/), [валидаторы](https://docs.pydantic.dev/latest/concepts/validators/), [строгий режим](https://docs.pydantic.dev/latest/concepts/strict_mode/).
4. FastAPI. [Внедрение зависимостей](https://fastapi.tiangolo.com/tutorial/dependencies/), [зависимости с yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/), [жизненный цикл приложения](https://fastapi.tiangolo.com/advanced/events/).
5. FastAPI. [Конкурентность и async/await](https://fastapi.tiangolo.com/async/), [загрузка файлов](https://fastapi.tiangolo.com/tutorial/request-files/), [фоновые задачи](https://fastapi.tiangolo.com/tutorial/background-tasks/).
6. FastAPI и HTTPX. [Тестирование приложений](https://fastapi.tiangolo.com/tutorial/testing/), [транспорт ASGI](https://www.python-httpx.org/advanced/transports/#asgi-transport).
7. OpenAPI Initiative и Swagger. [Спецификация OpenAPI 3.1.0](https://spec.openapis.org/oas/v3.1.0.html), [Swagger UI](https://swagger.io/tools/swagger-ui/).
8. Uvicorn. [Запуск сервера из Python](https://uvicorn.dev/), [параметры сервера](https://uvicorn.dev/settings/).
9. Flask. [Маршрутизация и обработка запросов](https://flask.palletsprojects.com/en/stable/quickstart/), [тестовый клиент](https://flask.palletsprojects.com/en/stable/testing/), [поддержка async/await](https://flask.palletsprojects.com/en/stable/async-await/).
10. IETF. [RFC 9110. HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html).
