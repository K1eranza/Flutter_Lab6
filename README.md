# Лабораторная работа №6
## Flutter: StatefulWidget и управление состоянием

### Выполнили:
- Березкин Роман
- Зубрева Эля

**Группа:** ИСП-233
**Дата сдачи:** 30.05.2026

### Что изучили в ходе работы:

1. StatefulWidget - научились создавать виджеты с изменяемым состоянием, поняли разницу между StatefulWidget и StatelessWidget, освоили метод setState() для обновления UI.

2. Управление ассетами - зарегистрировали изображения в pubspec.yaml, научились подключать и использовать локальные картинки в приложении.

3. Асинхронное программирование - реализовали анимацию вращения барабанов с помощью Future, async/await и задержек (Future.delayed), создали эффект замедления с тремя фазами скорости.

4. Анимированные виджеты Flutter - применили AnimatedOpacity для мигания барабанов во время вращения и AnimatedSwitcher для плавной смены текста сообщений.

5. Декомпозиция UI - вынесли повторяющиеся элементы (ряд слотов) в отдельный виджет SlotRow, научились передавать обязательные параметры через required.

### Скриншот финального приложения

![Скриншот слот-машины](img/step3_БерезкинЗубрева.png)

*Рисунок 1 - Работающая слот-машина с анимацией вращения*

### Инструкция по запуску

1. Клонирование репозитория:

git clone <https://github.com/pomarulit007-cyber/Flutter_Lab6.git>

cd Flutter_Lab6

2. Установка зависимостей:

flutter pub get

3. Запуск приложения:

В Chrome (Web):
flutter run -d chrome

На Android/iOS:
flutter run

4. Системные требования:

- Flutter SDK: ^3.12.0 или выше
- Dart SDK: ^3.12.0
- Поддерживаемые платформы: Web, Android, iOS, Windows, macOS, Linux

5. Структура проекта:

lib/
├── main.dart                 # Точка входа
├── slot_machine.dart         # Основной виджет SlotMachine
└── slot_row.dart             # Виджет для отображения трёх барабанов

assets/
└── images/
    ├── cherry.png            # Символ "Вишня"
    ├── lemon.png             # Символ "Лимон"
    └── seven.png             # Символ "Семёрка"

6. Правила игры:

- Стартовый баланс: 10 монет
- Стоимость одного вращения: 1 монета
- Выигрыш (три одинаковых символа): +3 монеты
- Джекпот (три семёрки): +10 монет
- При проигрыше: -1 монета

### Дополнительная информация

Используемые технологии:
- Flutter Framework
- Material Design 3
- Dart async/await
- GitHub (система контроля версий)

Коммиты по ходу работы:

git commit -m "Initial commit: create Flutter project with assets"
git commit -m "Add SlotMachine with StatefulWidget, random symbols and coin counter"
git commit -m "Add coin protection, disabled button state and reset button"
git commit -m "Extract SlotRow into a separate widget"
git commit -m "Bonus: realistic slot animation with easing and AnimatedOpacity"

### Результаты эксперимента (изменение параметров)

| Параметр | Значение по умолчанию | Эксперимент | Эффект |
|----------|----------------------|-------------|---------|
| Скорость фаз | 40 / 100 / 200 | 20 / 60 / 300 | Более плавное замедление |
| Тикеты барабанов | 10 / 13 / 16 | 15 / 15 / 15 | Синхронная остановка |
| Пауза перед результатом | 300 ms | 800 ms | Усиление интриги |
| Границы фаз | 0.5 / 0.8 | 0.3 / 0.6 | Дольше быстрая фаза |

**Ссылка на репозиторий:** [GitHub - Flutter_Lab6](https://github.com/pomarulit007-cyber/Flutter_Lab6.git)