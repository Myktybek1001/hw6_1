# Новый проект Django DRF - hw6_new

## Структура проекта

Этот проект содержит точно такую же структуру, как и оригинальный проект `hw6`.

### Основные компоненты:

- **shop_api/** - основной конфиг проекта Django
  - `settings.py` - основные настройки
  - `urls.py` - маршруты проекта
  - `wsgi.py` - WSGI приложение
  - `asgi.py` - ASGI приложение
  
- **users/** - приложение для управления пользователями
  - Кастомная модель пользователя с использованием `AbstractBaseUser` и `PermissionsMixin`
  - Email используется как основное поле для входа
  - Обязательное поле `phone_number` для суперпользователей
  
- **product/** - приложение для управления продуктами
  
- **common/** - общие утилиты и валидаторы

## Установка и запуск

### 1. Активировать виртуальное окружение:

```bash
source venv/bin/activate
```

### 2. Уже установленные зависимости:

```bash
pip install -r requirements.txt
```

### 3. Миграции уже применены, база данных создана

### 4. Суперпользователь создан:
- Email: `admin@gmail.com`
- Phone: `+996702186689`
- Password: (скрыт, используйте установленный)

### 5. Запустить сервер:

```bash
python3 manage.py runserver 8001
```

Сервер будет доступен на: http://127.0.0.1:8001/

### 6. Доступ к админ-панели:

- Адрес: http://127.0.0.1:8001/admin/
- Email: admin@gmail.com
- Password: используйте установленный пароль

### 7. Доступ к API документации (Swagger):

- Адрес: http://127.0.0.1:8001/swagger/
- Адрес: http://127.0.0.1:8001/redoc/

## Основные команды Django

```bash
# Создать новый суперпользователь
python3 manage.py createsuperuser

# Создать миграции
python3 manage.py makemigrations

# Применить миграции
python3 manage.py migrate

# Запустить shell
python3 manage.py shell

# Проверить статус проекта
python3 manage.py check
```

## Важные примечания

1. **Кастомная модель пользователя** - используется `CustomUser` вместо стандартного Django User
2. **EMAIL как USERNAME_FIELD** - вход осуществляется по email, а не по username
3. **phone_number обязателен для суперпользователя** - при создании суперпользователя требуется указать телефон
4. **JWT аутентификация включена** - используются токены JWT для REST API

## Переменные окружения

Переменные загружаются из файла `.env`:

```
SECRET='ваш-секретный-ключ'
DEBUG=on
```

## Структура приложений

### users/
- `models.py` - CustomUser, ConfirmationCode
- `views.py` - API views для регистрации и логина
- `serializers.py` - сериализаторы для пользователей
- `managers.py` - кастомный менеджер пользователей

### product/
- `models.py` - Product, Category, Review
- `views.py` - API views для продуктов
- `serializers.py` - сериализаторы для продуктов

## Контакты

Проект создан для обучения Django Rest Framework с использованием:
- Django 5.2
- Django Rest Framework 3.16.0
- Django JWT Authentication
- drf-yasg для документации API
