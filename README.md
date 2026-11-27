# Bubble Messenger

## Назначение

Микросервис для обмена сообщениями между пользователями в проекте [Bubble](https://github.com/customerchik/Bubble-Messenger-Server).

Через сообщения пользователей также передаются специальные служебные команды для инициализации аудиодиалога и передачи файлов.

## Функционал

- Обмен текстовыми и служебными сообщениями между пользователями (отправка, проверка чатов, удаление сообщений).

## RPC запросы

```protobuf
service MessengerService {
  rpc SendMessage(SendMessageRequest) returns (SendMessageResponse);
  rpc CheckChats(CheckChatsRequest) returns (CheckChatsResponse);
  rpc DelMessage(DelMessageRequest) returns (DelMessageResponse);
}
```

Подробнее в файле `proto/messenger.proto`.

## Переменные окружения

Для корректной работы необходимы следующие переменные окружения:

- `DB_HOST` — адрес БД
- `DB_PORT` — порт БД
- `DB_USER` — пользователь БД
- `DB_PASSWORD` — пароль пользователя БД
- `DB_NAME` — название БД

## Порты

Для корректной работы необходимо открыть порт `8086` для взаимодействия сервисов через gRPC.
