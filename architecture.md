# Архитектура системы

Сервис SmartDelivery построен на микросервисной архитектуре и использует событийно-ориентированный подход для обработки заказов.

## Диаграмма взаимодействия компонентов

```mermaid
graph TD
    Client[Мобильное приложение / Web] -->|REST API + JWT| Gateway[API Gateway]
    Gateway -->|gRPC| OrderService[Сервис заказов]
    Gateway -->|gRPC| DeliveryService[Сервис доставки]
    OrderService -->|Events| Broker[RabbitMQ / Kafka]
    Broker --> DeliveryService
    OrderService -->|Data| DB[(PostgreSQL)]
```

## Ключевые компоненты
- **API Gateway:** Единая точка входа, отвечает за аутентификацию (JWT) и маршрутизацию.
- **Order Service:** Управляет жизненным циклом заказов и их статусами.
- **Delivery Service:** Рассчитывает геопозицию курьеров и распределяет задачи.
