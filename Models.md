# Models Documentation

## `TypeContent`
**Описание:** Модель для хранения типов контента  
**Поля:**
- `title_type` (CharField): Название типа контента (макс. 50 символов)

## `Creator`
**Описание:** Модель создателей/авторов контента  
**Поля:**
- `name` (CharField): Имя создателя (макс. 100 символов)
- `summery` (TextField): Описание создателя (макс. 2000 символов)

## `ReasonsToBuy`
**Описание:** Причины для выбора контента  
**Поля:**
- `summery` (TextField): Описание причины (макс. 2000 символов)

## `Content`
**Описание:** Основная модель контента  
**Поля:**
- `image` (ImageField): Изображение контента
- `title` (CharField): Название (макс. 200 символов)
- `summery` (TextField): Описание (макс. 1000 символов)
- `creator` (ManyToManyField): Связь с создателями
- `evaluation` (FloatField): Оценка (1.0-10.0)
- `created_at` (DateTimeField): Дата создания (автоматически)
- `reasons_to_buy` (ManyToManyField): Причины выбора
- `type_content` (ForeignKey): Тип контента

## `User`
**Описание:** Кастомная модель пользователя (наследуется от AbstractUser)  
**Дополнительные поля:**
- `content_like` (ManyToManyField): Контент, который лайкнул пользователь
- Методы:
  - `clear_sessions()`: Очищает все сессии пользователя
  - `logout_all_sessions()`: Выход из всех сессий

## `UserInteraction`
**Описание:** История взаимодействий пользователя с контентом  
**Поля:**
- `user` (ForeignKey): Пользователь
- `content` (ForeignKey): Контент
- `rating` (FloatField): Оценка (0.0-10.0)
- `viewed` (BooleanField): Флаг просмотра
- `liked` (BooleanField): Флаг лайка
- `timestamp` (DateTimeField): Время взаимодействия
- `time_spent` (FloatField): Время, проведенное с контентом
