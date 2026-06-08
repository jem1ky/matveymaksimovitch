# API Reference

Базовый URL для всех запросов: `https://smartdelivery.ru`

## Авторизация
Все запросы должны содержать заголовок `Authorization: Bearer <JWT_TOKEN>`.

## Создание заказа

`POST /orders`

### Тело запроса (JSON)
```json
{
  "customer_id": "usr_98765",
  "items": [
    {
      "product_id": "prod_1122",
      "quantity": 2
    }
  ],
  "delivery_address": "г. Москва, ул. Ленина, д. 1"
}
```

### Ответ (201 Created)
```json
{
  "order_id": "ord_550e8400",
  "status": "NEW",
  "total_price": 1500.00,
  "created_at": "2026-06-08T14:30:00Z"
}
```
