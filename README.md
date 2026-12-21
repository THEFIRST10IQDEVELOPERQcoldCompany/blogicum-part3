# Блогикум. Часть 3. Формы в Django

Учебный проект Яндекс Практикума. Пользователи ведут блоги, добавляют
фотографии к постам, планируют публикации и оставляют комментарии.

## Запуск

В корне проекта создайте и активируйте виртуальное окружение на Python 3.12.

- Windows (PowerShell) — `py -3.12 -m venv venv`, затем `.\venv\Scripts\Activate.ps1`.
- Linux и macOS — `python3.12 -m venv venv`, затем `source venv/bin/activate`.

```sh
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Откройте [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

## Проверка

```sh
python -m pytest
python -m flake8
```
