# Лабораторная работа № 5. Знакомство с CI/CD

В этой работе я настроил автоматический запуск модульных тестов в GitHub Actions. После каждого `git push` тесты запускаются на Ubuntu и Windows. Код и тесты взяты из [лабораторной работы № 4](https://github.com/Sava78/LAB4-ISRPO).

## Настройка GitHub Actions

Я добавил сценарий запуска в [`.github/workflows/main.yml`](.github/workflows/main.yml). Параметр `on: [push]` запускает проверку при отправке изменений на GitHub. Матрица `matrix.os` задаёт два раннера — `ubuntu-latest` и `windows-latest`. Параметр `fail-fast: false` позволяет второй проверке завершиться, даже если первая завершилась ошибкой.

На каждом раннере `actions/checkout` загружает код отправленного коммита, а `actions/setup-python` настраивает Python 3.14. Затем выполняется команда:

```bash
python -m unittest -v test_rectangle
```

В файле `test_rectangle.py` восемь тестов для функций площади и периметра прямоугольника. Например, один из тестов проверяет, что `area(3, 5)` возвращает `15`. Флаг `-v` выводит результат каждого теста.

## Результаты

После отправки коммита `ee7ba0c` GitHub Actions запустил две проверки. На обеих системах использовался Python 3.14.11.

| Система | Результат |
| --- | --- |
| `ubuntu-latest` | [8 из 8 тестов прошли](https://github.com/Sava78/LAB5-ISRPO/actions/runs/50318477631/job/155214733449) |
| `windows-latest` | [8 из 8 тестов прошли](https://github.com/Sava78/LAB5-ISRPO/actions/runs/50318477631/job/155214732888) |

Итоговый статус — **Success**. В журнале шага **Run unit tests** на обеих системах есть строки `Ran 8 tests` и `OK`. [Результаты запуска в GitHub Actions](https://github.com/Sava78/LAB5-ISRPO/actions/runs/50318477631)

## Локальный запуск

Для запуска на macOS понадобятся Git и Python 3.

```bash
git clone https://github.com/Sava78/LAB5-ISRPO.git
cd LAB5-ISRPO
python3 -m unittest -v test_rectangle
```
