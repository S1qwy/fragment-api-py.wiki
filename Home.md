# FragmentAPI Python Client - Полная документация

## Оглавление

1. [Введение](#введение)

1. [Установка](#установка)

1. [Быстрый старт](#быстрый-старт)

1. [Классы и методы](#классы-и-методы)

    * [FragmentAPI](#fragmentapi-основной-класс)
  
    * [FragmentAuth](#fragmentauth-аутентификация)

    * [FragmentGeneral](#fragmentgeneral-общие-методы)

    * [FragmentPremium](#fragmentpremium-премиум-подписки)

    * [FragmentStars](#fragmentstars-телеграм-stars)

    * [FragmentTON](#fragmentton-ton-переводы)

1. [Примеры использования](#примеры-использования)

1. [Обработка ошибок](#обработка-ошибок)

1. [FAQ](#faq)

## Введение

FragmentAPI - это неофициальный python клиент для работы с [Fragment API](https://fragment-api.net/), позволяющий:

* Покупать Telegram Premium

* Покупать Telegram Stars

* Совершать переводы в TON

* Получать информацию о пользователях

* Управлять балансом кошелька

## Установка

```bash
pip install fragment-api-py
```

## Быстрый старт

```python
from FragmentAPI import FragmentAPI, FragmentAuth

# Инициализация API
api = FragmentAPI()

# Аутентификация
auth = FragmentAuth(api)
session = auth.create_auth_key("your_fragment_cookies", "your_seed_phrase")

# Сохранение сессии
api.save_session()

# Получение баланса
balance = api.general().get_balance()
print(f"Баланс: {balance['balance']} TON")
```

## Классы и методы

### FragmentAPI (Основной класс)

```python
api = FragmentAPI(api_url="https://fragment-api.net")
```

Методы:

* `auth() → FragmentAuth` - возвращает экземпляр для аутентификации

* `general() → FragmentGeneral` - общие методы API

* `premium() → FragmentPremium` - работа с Premium

* `stars() → FragmentStars` - работа с Stars

* `ton() → FragmentTON` - работа с TON

* `premium_nokyc() → FragmentPremiumNoKYC` - работа с Premium No-KYC

* `stars_nokyc() → FragmentStarsNoKYC` - работа с Stars No-KYC

* `ton_nokyc() → FragmentTONNoKYC` - работа с TON No-KYC

* `save_session(filename="fragment_session.json")` - сохраняет текущую сессию

* `load_session(filename="fragment_session.json")` - загружает сессию

### FragmentAuth (Аутентификация)

```python
auth = api.auth()
```

Методы:

* `create_auth_key(fragment_cookies: str, seed: str) → FragmentSession` - создает ключ авторизации

### FragmentGeneral (Общие методы)

```python
general = api.general()
```

Методы:

* `ping() → dict` - проверка доступности сервера

* `get_balance(auth_key: str = None) → dict` - получение баланса

* `get_user_info(username: str, auth_key: str = None) → dict` - информация о пользователе

* `get_orders(auth_key: str = None, limit: int = 10, offset: int = 0) → dict` - список заказов

### FragmentPremium (Премиум подписки)

```python
premium = api.premium()
```

Методы:

* `create_premium_order(username: str, duration: int, auth_key: str = None, show_sender: bool = False) → dict`

* `pay_premium_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None) → dict`

* `check_premium_order(uuid: str) → dict`

### FragmentStars (Телеграм Stars)

```python
stars = api.stars()
```

Методы:

* `create_stars_order(username: str, amount: int, auth_key: str = None, show_sender: bool = True) → dict`

* `pay_stars_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None) → dict`

* `check_stars_order(uuid: str) → dict`

### FragmentTON (TON переводы)

```python
ton = api.ton()
```

Методы:

* `create_ton_order(username: str, amount: int, auth_key: str = None, show_sender: bool = True) → dict`

* `pay_ton_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None) → dict`

* `check_ton_order(uuid: str) → dict`

### FragmentPremiumNoKYC (Премиум без KYC)

```python
premium_nokyc = api.premium_nokyc()
```

Методы:

* `create_premium_order(username: str, duration: int) → dict`

* `pay_premium_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None) → dict`

* `check_premium_order(uuid: str) → dict`

### FragmentStarsNoKYC (Stars без KYC)

```python
stars_nokyc = api.stars_nokyc()
```
Методы:

* `create_stars_order(username: str, amount: int) → dict`

* `pay_stars_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None) → dict`

* `check_stars_order(uuid: str) → dict`

### FragmentTONNoKYC (TON переводы без KYC)

```python
ton_nokyc = api.ton_nokyc()
```

Методы:

* `create_ton_order(username: str, amount: int) → dict`

* `pay_ton_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None) → dict`

* `check_ton_order(uuid: str) → dict`

## Примеры использования

### Покупка Telegram Premium

```python
premium = api.premium()
order = premium.create_premium_order("@username", 12)  # 12 месяцев
payment = premium.pay_premium_order(order["order_id"], order["cost"])
print(f"Premium активирован: {payment['success']}")
```

### Покупка Telegram Stars

```python
stars = api.stars()
order = stars.create_stars_order("@username", 100)  # 100 Stars
payment = stars.pay_stars_order(order["order_id"], order["cost"])
print(f"Stars отправлены: {payment['success']}")
```

### Перевод TON

```python
ton = api.ton()
order = ton.create_ton_order("@username", 5)  # 5 TON
payment = ton.pay_ton_order(order["order_id"], order["cost"])
print(f"TON отправлены: {payment['success']}")
```

## No-KYC

```python
# Premium без KYC
order = api.premium_nokyc().create_premium_order("@durov", 12)
status = api.premium_nokyc().check_premium_order(order["order_id"])

# Stars без KYC
order = api.stars_nokyc().create_stars_order("@telegram", 100)
payment = api.stars_nokyc().pay_stars_order(order["order_id"], order["cost"])

# TON без KYC
order = api.ton_nokyc().create_ton_order("@username", 5)
status = api.ton_nokyc().check_ton_order(order["order_id"])
```

## Обработка ошибок

Библиотека использует систему исключений:

```python
try:
    balance = api.general().get_balance()
except FragmentAPIError as e:
    print(f"Ошибка API: {e}")
    if e.error_type == FragmentErrorType.AUTH_KEY_EXPIRED:
        print("Сессия истекла, требуется новая аутентификация")
```

Основные типы ошибок:

* `FragmentAuthError` - ошибки аутентификации

* `FragmentOrderError` - ошибки заказов

* `FragmentPaymentError` - ошибки оплаты

* `FragmentNetworkError` - сетевые ошибки

## FAQ

### Как получить куки для Fragment?

1. Откройте fragment.com в браузере

1. Используйте расширение (например, Cookie Editor)

1. Экспортируйте куки в формате Header String

### Как часто нужно обновлять сессию?

Сессия остается активной до тех пор, пока действительны куки Fragment. Обычно несколько дней.

### Где хранится сессия?

По умолчанию в файле fragment_session.json в текущей директории.

### Как обрабатывать недостаток баланса?

```python
try:
    payment = premium.pay_premium_order(order_id, cost)
except FragmentPaymentError as e:
    if e.error_type == FragmentErrorType.INSUFFICIENT_BALANCE:
        print("Недостаточно средств на балансе")
```

### Можно ли использовать без сохранения сессии?

Да, передавайте auth_key явно в каждый метод:

```python
balance = api.general().get_balance(auth_key="your_auth_key")
```