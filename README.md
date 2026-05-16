# Music Store Manager

## Description  
Консольное приложение для управления музыкальным салоном. Позволяет вести учёт компакт‑дисков, треков, операций поступления и продажи, а также формировать отчёты:

- остатки дисков  
- продажи за период  
- популярный исполнитель  
- самый продаваемый компакт  
- статистика по авторам  
- отчёты для покупателей (*)  

Реализованы роли:  
- **Администратор** — полный доступ  
- **Покупатель** — только отчёты (*)

## Technologies

| Компонент | Технология |
|----------|------------|
| Язык | C++ |
| База данных | SQLite3 |
| Сборка | Make |
| CI/CD | GitHub Actions |
| Тестирование | Собственный тест‑раннер (C++) |


## Installation

```bash
git clone https://github.com/Vikille/tpmp-gr12a-lab4-music.git
cd tpmp-gr12a-lab4-music
sudo apt-get install sqlite3 libsqlite3-dev
make clean
make
```

База данных находится в:

```
data/music_store.db
```


## Usage

Запуск приложения:

```bash
./bin/music_salon
```

**Пароль администратора по умолчанию:**  
```
admin
```


## Testing

```bash
make test
```

Тесты запускаются автоматически в GitHub Actions.


## Project Structure

```
project/
├── includes/
│   ├── auth.h
│   ├── database.h
│   ├── menu.h
│   └── utils.h
│
├── src/
│   ├── auth.cpp
│   ├── database.cpp
│   ├── main.cpp
│   ├── menu.cpp
│   └── utils.cpp
│
├── test/
│   ├── test_auth.cpp
│   ├── test_database.cpp
│   ├── test_menu.cpp
│   ├── test_utils.cpp
│   └── test_runner.cpp
│
├── data/
│   └── music_store.db
│
├── Makefile
└── README.md
```

## Authors

| Студент | Роль | Выполненные задачи |
|--------|------|--------------------|
| **Алексахина Вероника** | Тимлид | Создание диаграмм базы данных и проектирование БД; разработка диаграмм вариантов использования, классов, компонентов, размещения; оформление Wiki; создание GitHub Pages; создание Kanban‑проекта; совместное распределение задач |
| **Соколовская Амалия** | Разработчик | Реализация всей логики работы с кодом (меню, аутентификация, операции, CRUD); создание диаграммы деятельности и диаграммы последовательности; интеграция функционала; участие в оформлении Wiki |


## Repositories

- **Документация, UML, Kanban:**  
  `https://github.com/Vikille/tpmp-gr12a-lab4-music-wiki` [(github.com in Bing)](https://www.bing.com/search?q="https%3A%2F%2Fgithub.com%2FVikille%2Ftpmp-gr12a-lab4-music-wiki")

- **Исходный код и CI/CD:**  
  [https://github.com/Vikille/tpmp-gr12a-lab4-music](https://github.com/Vikille/tpmp-gr12a-lab4-music)

