# Effective Mobile Test Task
Тестовое задание для Effective Mobile на позицию DevOps
## Запуск

```bash
docker-compose up --build
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ: `Hello, World!`

## Как работает

```
Client → nginx:80 → backend:8080
```

nginx принимает запросы на порту 80 и проксирует их на контейнер `backend` (Python HTTP сервер на порту 8080).  
Адрес бэкенда задаётся через переменные окружения `BACKEND_HOST` и `BACKEND_PORT` в `docker-compose.yml`.
