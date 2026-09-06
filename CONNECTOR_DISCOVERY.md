# Toast POS Connector — Discovery

**Vendor:** Toast POS (https://toasttab.com)  
**API Base URL:** `https://api.toasttab.com/orders/v2`  
**Authentication:** OAuth 2.0 Client Credentials Grant

## Архитектура API
- **Ключевые сущности:** рестораны (/restaurants), заказы и чеки (/orders), платежи (/checks/payments), ресторанное меню (/menus)
- **Формат обмена данными:** JSON / HTTPS REST.
- **Обработка ошибок:** Стандартные HTTP-коды (400, 401, 403, 404, 429, 500) с типизацией ответа.
- **Тестовая точка проверки подключения:** `GET /restaurants/v1/restaurants`.
