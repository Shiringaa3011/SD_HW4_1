# GozonServices

Система для интернет магазина, осуществляющая работу с платежами и заказми.

## Состав системы
- **ApiGateway** (порт 5002) - основной API
- **OrderService** (порт 5000) - сервис обработки заказов
- **PaymentsService** (порт 5001) - создание/пополнение счетов и оплата заказов

## Запуск
```bash
docker-compose up
```

## Основные endpoints
- `POST /api/orders` - создать заказ
- И ещё много-много других...

Также Swagger работает и для микросервисов - при желании можно обособленно проверить работу каждого из них

## Swagger
- ApiGateway: [http://localhost:5002/swagger](http://localhost:5002/swagger/index.html)
- OrderService: [http://localhost:5000/swagger](http://localhost:5000/index.html)
- PaymentsService: [http://localhost:5001/swagger](http://localhost:5000/index.html)

## Дополнительно!!!
- По ссылке http://localhost:3000/ находится реализация фронтенд части приложения
- Также все микросервисы упакованы в Docker-контейнеры и для сервисов используются паттерны Transactional Inbox и Outbox

## С наступающим Новым Годом!
