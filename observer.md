
# Паттерн Observer (Наблюдатель)

## 1. Имя

**Observer (Наблюдатель)**

## Суть

* Есть Subject (издатель) — объект, за которым наблюдают
* Есть Observers (наблюдатели) — подписчики
* При изменении состояния Subject уведомляет всех Observers

---

## 2. Задача (симптомы и контекст)

### Когда возникает проблема:

* Нужно, чтобы изменение одного объекта автоматически отражалось в других
* Есть множество объектов, зависящих от состояния одного
* Нельзя жестко связывать объекты (иначе будет сильная зависимость)

### Симптомы:

* Нужно обновлять несколько компонентов при одном событии
* Появляются постоянные проверки "изменилось ли что-то"
* Код начинает зависеть от конкретных классов

### Контекст:

* Системы уведомлений
* UI (кнопки, события)
* Подписки (email, push, Telegram)
* Реакция на изменения данных

---

## 3. Решение (абстрактный шаблон)

### Идея:

1. **Subject:**

   * хранит список наблюдателей
   * позволяет подписываться и отписываться
   * уведомляет всех при изменении

2. **Observer:**

   * определяет интерфейс обновления (`update()`)

3. **Конкретные наблюдатели:**

   * реализуют реакцию на изменения

---

### Общая схема:

* Observer подписывается на Subject
* Subject хранит список подписчиков
* При событии Subject вызывает `update()` у всех подписчиков

---

## 4. Результаты (компромиссы)

### Плюсы:

* Слабая связанность
* Легко добавлять новых наблюдателей
* Гибкость (подписка/отписка в runtime)
* Соответствует принципу открытости/закрытости

### Минусы:

* Сложно отлаживать цепочки уведомлений
* Возможны неожиданные обновления
* Потенциальные проблемы с производительностью
* Риск утечек памяти при неправильной отписке

---

# Объяснение простыми словами

Паттерн Observer позволяет объектам подписываться на события другого объекта.

Когда что-то меняется — все подписчики автоматически получают уведомление.

![](observer.jpg)

---

# Практический пример: Telegram-бот библиотеки

## Сценарий

Пользователь:

1. Нашёл книгу
2. Попытался забронировать
3. Книги нет в наличии
4. Добавил книгу в избранное (подписался)
5. Когда книга появилась — получил уведомление
6. После этого смог забронировать

Это классический Observer:

* Книга = Subject
* Пользователи = Observers

---

# Реализация

## 1. Интерфейс Observer

```python
from abc import ABC, abstractmethod


class Observer(ABC):
    """Абстрактный наблюдатель."""

    @abstractmethod
    async def update(self, book_title: str) -> None:
        """
        Метод вызывается при изменении состояния книги.

        :param book_title: Название книги
        """
        pass
```

---

## 2. Subject (книга в библиотеке)

```python
class Book:
    """Класс книги — Subject."""

    def __init__(self, title: str, available: bool = True) -> None:
        """
        Инициализация книги.

        :param title: Название книги
        :param available: Доступность книги
        """
        self.title = title
        self.available = available
        self._observers = []

    def subscribe(self, observer: Observer) -> None:
        """
        Подписка наблюдателя на книгу.

        :param observer: Наблюдатель
        """
        self._observers.append(observer)

    def unsubscribe(self, observer: Observer) -> None:
        """
        Отписка наблюдателя.

        :param observer: Наблюдатель
        """
        self._observers.remove(observer)

    async def notify(self) -> None:
        """Уведомляет всех наблюдателей о поступлении книги."""
        for observer in self._observers:
            await observer.update(self.title)

    async def return_book(self) -> None:
        """
        Возврат книги в библиотеку.

        Меняет статус и уведомляет подписчиков.
        """
        self.available = True
        await self.notify()

    def take_book(self) -> bool:
        """
        Попытка взять книгу.

        :return: True, если успешно
        """
        if self.available:
            self.available = False
            return True
        return False
```

---

## 3. Observer (пользователь Telegram)

```python
from aiogram import Bot


class LibraryUser(Observer):
    """Пользователь библиотеки (наблюдатель)."""

    def __init__(self, bot: Bot, chat_id: int) -> None:
        """
        Инициализация пользователя.

        :param bot: Экземпляр бота
        :param chat_id: ID чата пользователя
        """
        self.bot = bot
        self.chat_id = chat_id

    async def update(self, book_title: str) -> None:
        """
        Получение уведомления о поступлении книги.

        :param book_title: Название книги
        """
        await self.bot.send_message(
            self.chat_id,
            f'Книга "{book_title}" снова доступна. '
            f'Вы можете её забронировать.'
        )
```

---

## 4. Telegram-бот (aiogram)

```python
from aiogram import Bot, Dispatcher, types
from aiogram.utils import executor

API_TOKEN = "YOUR_TOKEN"

bot = Bot(token=API_TOKEN)
dp = Dispatcher(bot)

# Имитация базы данных
book = Book("Clean Code", available=False)
users = {}  # chat_id -> LibraryUser
```

---

## 5. Команда: взять книгу

```python
@dp.message_handler(commands=["take"])
async def take_book_handler(message: types.Message) -> None:
    """
    Обработчик попытки взять книгу.

    Если книга недоступна — предлагаем подписку.
    """
    success = book.take_book()

    if success:
        await message.answer("Вы успешно забронировали книгу.")
    else:
        await message.answer(
            "Книга сейчас недоступна.\n"
            "Вы можете подписаться: /follow"
        )
```

---

## 6. Подписка на книгу

```python
@dp.message_handler(commands=["follow"])
async def follow_book_handler(message: types.Message) -> None:
    """
    Подписка пользователя на книгу.
    """
    chat_id = message.chat.id

    if chat_id not in users:
        user = LibraryUser(bot, chat_id)
        users[chat_id] = user
        book.subscribe(user)

    await message.answer(
        "Вы подписались на уведомление о поступлении книги."
    )
```

---

## 7. Возврат книги (админ или система)

```python
@dp.message_handler(commands=["return"])
async def return_book_handler(message: types.Message) -> None:
    """
    Обработчик возврата книги.

    Уведомляет всех подписчиков.
    """
    await book.return_book()

    await message.answer("Книга возвращена в библиотеку.")
```

---

## 8. Запуск

```python
if __name__ == "__main__":
    executor.start_polling(dp, skip_updates=True)
```

---

# Как здесь реализован Observer

* `Book` — Subject
* `LibraryUser` — Observer
* `subscribe()` — подписка
* `notify()` — рассылка событий

Сценарий:

1. Пользователь вызывает `/take`
2. Книга недоступна
3. Пользователь вызывает `/follow`
4. Книга возвращается (`/return`)
5. Вызывается `notify()`
6. Всем подписчикам приходит сообщение
