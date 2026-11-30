# 🐳 Backend Setup

Для работы приложения
используется [SimpleECommerceForTraining](https://github.com/matanist/SimpleECommerceForTraining).

### Требования

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Запуск

1. Запустите Docker Desktop.

2. Откройте терминал в корне проекта.

3. Выполните команду:

```docker compose -f backend/docker-compose.yml up -d```

Backend будет запущен в Docker-контейнере.

Для остановки выполните:

```docker compose -f backend/docker-compose.yml down```

### Подключение Android Emulator

Для настройки сетевого взаимодействия с Android Emulator выполните шаги из отдельной инструкции:

📱 [Android Emulator Connection](https://github.com/valtherys/Furniture-store/blob/dont-merge/docker-emulator-connection/docker%20emulator%20connection.md)
