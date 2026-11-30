# 🛍️ Arvo — MarketSimApp

**Arvo** — Android-приложение интернет-магазина мебели. Проект направлен на реализацию основных пользовательских сценариев e-commerce с использованием современного Android-стека и модульной архитектуры.

---
## 📍 Текущий этап разработки

**Разработка стартового пользовательского сценария: Splash Screen, авторизация и регистрация.** ⏳

🔨 [Текущие задачи](https://github.com/aza1rat/MarketSimApp/issues?q=is%3Aissue+state%3Aopen+label%3Aauthorization)

### Реализовано

- ✅ [Добавлена навигация Auth](https://github.com/aza1rat/MarketSimApp/pull/32)
- ✅ [Реализовано хранение сессии и шифрование токена авторизации](https://github.com/aza1rat/MarketSimApp/pull/33)
- ✅ [Добавлен Ktor Client](https://github.com/aza1rat/MarketSimApp/pull/35)
- ✅ [Добавлены переиспользуемые Compose-компоненты экранов авторизации](https://github.com/aza1rat/MarketSimApp/pull/39)

---

## 🚀 Roadmap

- 🔐 Авторизация
- 📝 Регистрация
- 🌅 Splash Screen
- 🏠 Главная
  - Список товаров по категории
  - Список товаров последней просмотренной категории
  - Поиск
    - История поиска
- 🗂️ Категории
- 🛒 Список товаров
- 📦 Карточка товара
- 🧺 Корзина
  - Оформление заказа (ввод адреса)
  - Отслеживание заказа
- ❤️ Избранное (Wishlist)
- 👤 Профиль
  - Редактирование профиля
  - История заказов
  - Выход из аккаунта

---

## 🏗️ Архитектура и технологии

### Архитектура
| Компонент | Технология |
|---|---|
| Архитектурный паттерн | MVI |
| Dependency Injection | Hilt |
| Архитектура модулей | Multi-module (Feature + Core) |

### 🎨 Навигация и UI
| Компонент | Технология |
|---|---|
| Навигация | Navigation Compose |
| UI | Jetpack Compose |

### ⚡ Асинхронность
- Kotlin Coroutines
- Kotlin Flow

### 🌐 Работа с REST API
| Компонент | Технология |
|---|---|
| Сетевые запросы | Ktor Client |
| Сериализация JSON | Kotlin Serialization |

### 🔒 Хранение пользовательской сессии
| Компонент | Технология |
|---|---|
| Шифрование токена | Java Cryptography Architecture (`javax.crypto`) + Android Keystore |
| Хранение данных | DataStore Preferences |

### 🔄 CI / Code Quality
- **Проверки веток при слиянии:**
    - [branch_rules](https://github.com/aza1rat/MarketSimApp/actions/workflows/branch_rules.yml)
    - [block-branch-merge](https://github.com/aza1rat/MarketSimApp/actions/workflows/block-branch-merge.yml)
- **Статический анализ кода:** [detekt-check](https://github.com/aza1rat/MarketSimApp/actions/workflows/detekt-check.yml)

### 🛠️ Сборка
- [Convention Plugins](https://github.com/aza1rat/MarketSimApp/tree/main/build-logic/convention)

---


## 📂 Структура проекта

Проект построен по принципу многомодульной архитектуры с разделением на `core` и `feature`.

```text
market-sim-app-root
│
├── app                         # Точка входа приложения
│
├── core                        # Общие компоненты и инфраструктура
│   ├── database                # Работа с локальной базой данных
│   ├── datastore               # Зашифрованное хранение сессий
│   ├── di                      # Общие DI-компоненты
│   ├── domain                  # Общие доменные компоненты
│   ├── mvi                     # Базовые MVI-компоненты
│   ├── navigation              # Общая инфраструктура навигации
│   ├── network                 # Сетевая инфраструктура
│   ├── session-api             # API управления пользовательской сессией
│   └── ui                      # Переиспользуемые UI-компоненты
│
├── feature                     # Функциональные модули
│   ├── auth                    # Авторизация и регистрация
│   ├── cart                    # Корзина и оформление заказа
│   ├── category                # Категории товаров
│   ├── main                    # Главный экран
│   ├── product                 # Товары и карточка товара
│   ├── profile                 # Профиль пользователя
│   └── tracking                # Отслеживание заказов
│
└── build-logic
    └── convention              # Convention Plugins
```

---

## 🚀 Запуск проекта

1. Клонируйте репозиторий и откройте проект в Android Studio.
2. Запустите backend, используя конфигурацию из репозитория: [Инструкция по запуску Backend](./docs/Backend%20Setup.md).
3. Настройте сетевое взаимодействие Android Emulator с backend: [Настройка сети для Android Emulator](https://github.com/valtherys/Furniture-store/blob/dont-merge/docker-emulator-connection/docker%20emulator%20connection.md).
4. Запустите приложение через Android Studio на Android Emulator.

> **Важно:** на текущем этапе приложение доступно для работы только в Android Emulator. Поддержка физических устройств пока не реализована.

## 📚 Документация

- 🌿 [Правила работы с Git-ветками](https://github.com/aza1rat/MarketSimApp/blob/main/docs/Branching.md)
- 🧭 [Архитектура навигации](https://github.com/aza1rat/MarketSimApp/blob/main/docs/Navigation%20Architecture.md)
- ⚙️ [Требования к Gradle-структуре](https://github.com/aza1rat/MarketSimApp/blob/main/docs/specs/%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F%20%D0%BA%20Gradle%20%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B5.md)
- 🌐 [Взаимодействие с REST API](https://github.com/aza1rat/MarketSimApp/blob/develop/docs/Data%20layer%20description.md)

---

**📱 MarketSimApp / Arvo**
