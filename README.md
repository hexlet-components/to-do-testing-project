<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=to-do-testing-project">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# to-do-testing-project

[![CI](https://github.com/hexlet-components/to-do-testing-project/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/to-do-testing-project/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/to-do-testing-project/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/to-do-testing-project/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=to-do-testing-project), образовательного проекта.

Небольшое приложение со списком задач. Служит подопытным для курсов по тестированию: на нём пишут автотесты, а не изучают его код.

## Зачем это нужно

Тестировщику нужен стенд, который ведёт себя как настоящее приложение: ходит в сеть, показывает состояние загрузки, падает и восстанавливается. Здесь всё это есть на маленьком объёме.

Что можно проверять:

- **загрузку данных** из внешнего API (`rest-api-example.hexlet.app/tasks`);
- **поведение при отказе сети**: если API недоступен, приложение показывает ошибку и подставляет запасной список задач, то есть продолжает работать;
- **добавление задачи** и **переключение статуса** в интерфейсе.

Приложение развёрнуто на GitHub Pages, так что для написания тестов его не обязательно поднимать локально.

## Запуск

```bash
make install
make build      # сборка
pnpm run dev    # дев-сервер на http://localhost:5173
pnpm run preview # отдать собранное
```

Деплой на Pages происходит сам при пуше в `main`.
