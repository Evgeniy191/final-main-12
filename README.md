# Parcel Tracker 📦

Приложение для отслеживания посылок, написанное на языке Go с полным CI/CD pipeline через GitHub Actions.

## 🚀 Особенности

- ✅ Автоматическое тестирование кода при каждом push
- ✅ Статический анализ с помощью `go vet`
- ✅ Автоматическая публикация Docker образов в DockerHub
- ✅ Поддержка SQLite для хранения данных о посылках
- ✅ Мультиверсионные теги Docker (версия, latest, pr-N)

## 📦 Быстрый старт через Docker

Скачай и запусти последнюю версию приложения:


docker pull eugen125/parcel:latest
docker run --rm eugen125/parcel:latest


Или конкретную версию:

docker run --rm eugen125/parcel:1.0.0


## 🛠️ Локальная разработка

### Требования

- Go 1.22 или выше
- SQLite3

### Установка зависимостей

go mod download


### Запуск тестов

go test -v ./...


### Запуск приложения

go build -o parcel-app .
./parcel-app


## 📊 CI/CD Pipeline

Проект использует GitHub Actions для автоматизации:

### Job 1: Test
- Запускается в контейнере `golang:1.22`
- Выполняет unit-тесты
- Проводит статический анализ (`go vet`)

### Job 2: Deploy
- Запускается для тегов и Pull Requests
- Собирает Docker образ
- Публикует образ в DockerHub с автоматическими тегами

## 🏷️ Создание нового релиза

Создай тег версии
git tag v1.0.0

Отправь тег в GitHub (запустится автоматическая публикация)
git push origin v1.0.0


## 📁 Структура проекта

.
├── .github/
│ └── workflows/
│ └── golang-pipeline.yml # CI/CD конфигурация
├── Dockerfile # Одноступенчатая сборка образа
├── go.mod # Go модуль (parcel)
├── go.sum # Зависимости
├── main.go # Основная логика приложения
├── parcel.go # Работа с посылками
├── parcel_test.go # Unit-тесты
└── tracker.db # SQLite база данных


## 🗄️ База данных

Приложение использует SQLite с таблицей `parcel`:

| Поле | Тип | Описание |
|------|-----|----------|
| number | INTEGER | Уникальный номер посылки (PRIMARY KEY) |
| client | INTEGER | ID клиента |
| status | TEXT | Статус (registered, sent, delivered) |
| address | TEXT | Адрес доставки |
| created_at | TEXT | Дата создания (RFC3339) |

## 👤 Автор

- **GitHub:** [@Evgeniy191](https://github.com/Evgeniy191)
- **DockerHub:** [eugen125](https://hub.docker.com/u/eugen125)

## 📝 Лицензия

Учебный проект для изучения Go и CI/CD практик.
