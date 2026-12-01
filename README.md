<p align="center">
  <a href="https://purpleswtr.github.io/asu-schedule/">
    <img src="assets/favicon.svg" width="96" alt="AsuSchedule">
  </a>
</p>

<h1 align="center">AsuSchedule</h1>

<p align="center">
  <b>Расписание занятий МАДИ в удобном веб-приложении</b>
</p>

<p align="center">
  <img alt="Nuxt 4" src="https://img.shields.io/badge/Nuxt-4-00DC82?style=flat&logo=nuxt&logoColor=white">
  <img alt="Nuxt UI" src="https://img.shields.io/badge/Nuxt%20UI-00DC82?style=flat&logo=nuxt&logoColor=white">
<img alt="Motion" src="https://img.shields.io/badge/Motion-fff312?style=flat&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMTAzIDM4NiI+PHBhdGggZmlsbD0iIzAwMDAwMCIgZD0iTTQxNi40NzMgMCAxOTguNTQgMzg1LjY2SDBMMTcwLjE3IDg0LjUyMkMxOTYuNTQ5IDM3Ljg0MiAyNjIuMzc3IDAgMzE3LjIwMyAwWm00ODYuODc1IDk2LjQxNWMwLTUzLjI0OSA0NC40NDQtOTYuNDE1IDk5LjI3LTk2LjQxNSA1NC44MjYgMCA5OS4yNyA0My4xNjYgOTkuMjcgOTYuNDE1IDAgNTMuMjQ4LTQ0LjQ0NCA5Ni40MTUtOTkuMjcgOTYuNDE1LTU0LjgyNiAwLTk5LjI3LTQzLjE2Ny05OS4yNy05Ni40MTVaTTQ1My42OTkgMGgxOTguNTRMNDM0LjMwNiAzODUuNjZoLTE5OC41NFptMjM0LjQ5MiAwaDE5OC41NDJMNzE2LjU2IDMwMS4xMzhjLTI2LjM3OCA0Ni42OC05Mi4yMDcgODQuNTIyLTE0Ny4wMzIgODQuNTIyaC05OS4yN1oiLz48L3N2Zz4=">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white">
</p>

<p align="center">
  <a href="https://purpleswtr.github.io/asu-schedule/"><img src="assets/preview.gif" alt="Превью AsuSchedule" width="860"></a>
</p>

<p align="center">
  <a href="https://purpleswtr.github.io/asu-schedule/"><b>Открыть сайт</b></a>
</p>

## Зачем?

У нас никогда не было удобного расписания, и я не придумал ничего лучше, чем сделать своё.

Расписание на официальном сайте:

<p align="center">
  <a href="https://raspisanie.madi.ru/tplan/r/?task=7"><img src="assets/madi.webp" alt="Расписание МАДИ" width="860"></a>
</p>

## Состояние проекта

Расписанием активно пользуются два потока студентов (5 групп), а также есть задел на размещение этого расписания внутри кафедры и для её нужд. Возможно, когда-нибудь и как основное расписание на сайте МАДИ.

## Возможности

- Расписание парсится прямо с сайта с помощью Python-скриптов
- Пары «1 раз в месяц» с ручным расписанием дат, единственное приложение в котором это реализовано (ВУЗ не предоставляет информацию об этом)
- Адаптивный мобильный интерфейс
- Просмотр по произвольной дате с корректным определением недели
- Парсинг полных ФИО преподавателей
- Заметки к занятиям с привязкой к дате и паре
- Календарь заметок по месяцам
- Заметки по предметам
- Свайп для переключения дней недели
- Персонализация: светлая/тёмная тема, 11 вариантов тёмной темы, масштаб текста, и другие
- Акцентный цвет: 12 пресетов + свой цвет через пикер
- Экспорт/импорт всех данных в файл для переноса между устройствами
- История изменений, туториалы при обновлениях и обратная связь внутри приложения

## Не нашли своё расписание?

Если вашей группы нет в приложении или пары «1 раз в месяц» показываются неверно, [заполните форму](https://github.com/PurpleSwtr/asu-schedule/issues/new?template=monthly-schedule.yml). Укажите группу, предмет, день, время и реальные даты пар; можно приложить скриншот если есть. Этого достаточно, чтобы добавить расписание. Другие способы помочь проекту описаны в [CONTRIBUTING.md](CONTRIBUTING.md).

## Локальный запуск

```bash
npm install
npm run dev   # http://localhost:3000
npm run dev -- --host   # доступ с телефона по Wi-Fi
```

Статическая сборка:

```bash
npm run generate     # результат в .output/public (baseURL = /)
npm run generate:gh  # для GitHub Pages (baseURL = /asu-schedule/)
```

## Сборка данных

Расписание выгружается с сайта МАДИ скриптами из `/utils`:

```bash
python utils/parser_groups.py   # список групп
python utils/parser_sched.py    # расписание группы
```

Полученные JSON-файлы кладутся в `/public`.
