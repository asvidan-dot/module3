# Модульний контроль 2. Flutter Advanced

Свидан Андрій Андрійович

## Запуск на macOS

Потрібні Flutter SDK і Xcode.

Розпакуйте архів, відкрийте папку mobile_module_2 у VS Code та виконайте у терміналі:

```bash
flutter create --empty --project-name mobile_module_2 --platforms=macos .
flutter pub get
/usr/libexec/PlistBuddy -c 'Add :com.apple.security.network.client bool true' macos/Runner/DebugProfile.entitlements
/usr/libexec/PlistBuddy -c 'Add :com.apple.security.network.client bool true' macos/Runner/Release.entitlements
flutter run -d macos
```

Якщо ключ network.client вже встановлений, повідомлення PlistBuddy про його наявність можна пропустити. Наявні вихідні файли слід зберегти. Не використовуйте --overwrite.

Для Android можна окремо виконати flutter create --empty --platforms=android . та додати дозвіл android.permission.INTERNET до AndroidManifest.xml.

Завдання 2 працює з локальним файлом через dart:io та path_provider, тому для всіх трьох екранів потрібно запускати застосунок на macOS або мобільному пристрої, а не в Chrome.

## Завдання

1. lib/task1_search_history.dart. Історія пошуку зберігається у SharedPreferences. Порожні запити ігноруються, повторний запит переміщується на початок, максимум 10 записів.
2. lib/task2_notes.dart. NotesRepository зберігає нотатки у notes.json в директорії документів. Натисніть на нотатку для редагування. Пошкодження файлу відображається як помилка.
3. lib/task3_users.dart. Користувачі з JSONPlaceholder, завантаження, помилки, повторна спроба, таймаут 5 секунд, кеш для офлайн-режиму.
4. test/task4_test.dart. Чотири unit-тести Cart, widget-тест історії пошуку та три тести UsersRepository на MockClient.

## Запуск тестів

```bash
flutter test test/task4_test.dart
```

## Демонстрація

1. Додайте пошукові запити, повторіть один, видаліть запис і перезапустіть застосунок.
2. Додайте нотатку, натисніть на неї, змініть текст і натисніть «Оновити». Перезапустіть застосунок.
3. Відкрийте користувачів з інтернетом. Вимкніть інтернет і натисніть кнопку оновлення. Перевірте кеш.
4. Запустіть тести у терміналі.

## Використання ШІ
Під час виконання модульної роботи використовувався ChatGPT для допомоги з реалізацією програмного коду, налаштуванням Flutter та підготовкою автоматизованих тестів.

