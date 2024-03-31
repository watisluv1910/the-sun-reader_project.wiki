# Архитектура проекта

## Верхний уровень

```mermaid
graph TB

subgraph INTERNET
    USERS[Пользователи]
end

subgraph FRONTEND_SERVER[Frontend веб-сервер]
    FRONT_APP[Приложение]
end

subgraph BACKEND_SERVER[Backend веб-сервер]
    BACKEND_APP[Приложение]
end

subgraph DATABASE[База Данных]
    USER_DATA[Данные пользователей]
    BLOG_DATA[Данные блогов]
    POST_DATA[Данные постов]
    COMMENT_DATA[Данные комментариев]
    LIKED_DATA[Данные отметок «понравилось»]
    STATISTICS[Статистика]
end

USERS -->|HTTP Запрос| FRONT_APP
FRONT_APP --> BACKEND_APP
BACKEND_APP -->|CRUD операции| USER_DATA
BACKEND_APP -->|CRUD операции| BLOG_DATA
BACKEND_APP -->|CRUD операции| POST_DATA
BACKEND_APP -->|CRUD операции| COMMENT_DATA
BACKEND_APP -->|CRUD операции| LIKED_DATA
BACKEND_APP -->|CRUD операции| STATISTICS
```

## Уровень Backend

```mermaid
graph LR
    subgraph SERVER[Backend-Сервер]
        subgraph "Модули - мониторинг"
            LOG["Логирование"]
            MON["Мониторинг (метрики)"]
        end
        subgraph "Модули - БД"
	        DB["Доступ К БД"]
        end
		subgraph "Модули - представление"
			SER["Сериализация"]
		end
        subgraph "Модули - обработка"
		    USER["Обработка запросов: данные пользователей"]
            BLOG["Обработка запросов: данные блогов"]
            POST["Обработка запросов: данные постов"]
            STAT["Обработка запросов: статистика"]
        end
   end
```

## MVC в Backend

```mermaid
graph LR
	USER[Пользователь]
    CONTROLLER[Controller]
    MODEL[Model]
    VIEW["View (JSON)"]
    REPOSITORY[Repository]

	USER --> CONTROLLER
	USER --> VIEW
	MODEL -->|Сериализация| VIEW
    CONTROLLER <-->|Передает и обрабатывает данные| MODEL
    MODEL <-->|CRUD операции| REPOSITORY
    CONTROLLER <-->|Конвертация данных в JSON| VIEW
```