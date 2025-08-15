# FragmentAPI Python Client - Полная документация

## Оглавление

1. [Введение](https:/github.com/S1qwy/fragment-api-py/wiki)

1. [Установка](https:/github.com/S1qwy/fragment-api-py/wiki)

1. [Быстрый старт](https:/github.com/S1qwy/fragment-api-py/wiki)

1. [Классы и методы](https:/github.com/S1qwy/fragment-api-py/wiki)

    * [FragmentAPI](https:/github.com/S1qwy/fragment-api-py/wiki)
  
    * [FragmentAuth](https:/github.com/S1qwy/fragment-api-py/wiki)

    * [FragmentGeneral](https:/github.com/S1qwy/fragment-api-py/wiki)

    * [FragmentPremium](https:/github.com/S1qwy/fragment-api-py/wiki)

    * [FragmentStars](https:/github.com/S1qwy/fragment-api-py/wiki)

    * [FragmentTON](https:/github.com/S1qwy/fragment-api-py/wiki)

1. [Примеры использования](https:/github.com/S1qwy/fragment-api-py/wiki)

1. [Обработка ошибок](https:/github.com/S1qwy/fragment-api-py/wiki)

1. [FAQ](https:/github.com/S1qwy/fragment-api-py/wiki)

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

* **auth()** → FragmentAuth - возвращает экземпляр для аутентификации

* **general()** → FragmentGeneral - общие методы API

* **premium()** → FragmentPremium - работа с Premium

* **stars()** → FragmentStars - работа с Stars

* **ton()** → FragmentTON - работа с TON

* **save_session(filename="fragment_session.json")** - сохраняет текущую сессию

* **load_session(filename="fragment_session.json")** - загружает сессию

### FragmentAuth (Аутентификация)

```python
auth = api.auth()
```

Методы:

* **create_auth_key(fragment_cookies: str, seed: str) → FragmentSession** - создает ключ авторизации

### FragmentGeneral (Общие методы)

```python
general = api.general()
```

Методы:

* **ping()** → dict - проверка доступности сервера

* **get_balance(auth_key: str = None)** → dict - получение баланса

* **get_user_info(username: str, auth_key: str = None)** → dict - информация о пользователе

* **get_orders(auth_key: str = None, limit: int = 10, offset: int = 0)** → dict - список заказов

### FragmentPremium (Премиум подписки)

```python
premium = api.premium()
```

Методы:

* **create_premium_order(username: str, duration: int, auth_key: str = None, show_sender: bool = False)** → dict

* **pay_premium_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None)** → dict

* **check_premium_order(uuid: str)** → dict

### FragmentStars (Телеграм Stars)

```python
stars = api.stars()
```

Методы:

* **create_stars_order(username: str, amount: int, auth_key: str = None, show_sender: bool = True)** → dict

* **pay_stars_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None)** → dict

* **check_stars_order(uuid: str)** → dict

### FragmentTON (TON переводы)

```python
ton = api.ton()
```

Методы:

* **create_ton_order(username: str, amount: int, auth_key: str = None, show_sender: bool = True)** → dict

* **pay_ton_order(order_uuid: str, cost: float, auth_key: str = None, wallet_type: str = None)** → dict

* **check_ton_order(uuid: str)** → dict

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

* **FragmentAuthError** - ошибки аутентификации

* **FragmentOrderError** - ошибки заказов

* **FragmentPaymentError** - ошибки оплаты

* **FragmentNetworkError** - сетевые ошибки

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