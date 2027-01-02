<a name="арман-тахмазян--разработка-приложений"></a>

# Арман Тахмазян

[English](https://github.com/armanfightman) · **Русский**

Разрабатываю приложения для macOS, Windows и веба. Также развиваю инструменты с открытым исходным кодом для анализа многопользовательских симуляций и проверки правил сетевой маршрутизации без подключения к сети.

[Портфолио](https://arman-takhmazyan.vercel.app/) · [KSP Co-op Lab](https://github.com/armanfightman/ksp-coop-lab) · [XT12 Enhanced](https://github.com/armanfightman/xt12-enhanced) · [Atelier](https://github.com/armanfightman/Atelier-Showcase/blob/main/README.ru.md) · [SG Quiet Sentinel](https://github.com/armanfightman/SGQuietSentinel-Showcase/blob/main/README.ru.md) · [VORS](https://github.com/armanfightman/VORS-Showcase/blob/main/README.ru.md)

## Проекты с открытым исходным кодом

### [KSP Co-op Lab](https://github.com/armanfightman/ksp-coop-lab) · Python и C#

Когда два космических аппарата стыкуются, какой из клиентов берёт на себя расчёт физики? Я разработал инструменты для изучения передачи управления физикой в Kerbal Space Program 1. Можно воспроизвести результаты десяти попыток, включая пять неудачных, и сравнить данные каждого клиента. Проверки на Python запускаются без установки игры. Отдельные регрессионные тесты охватывают две проблемы Luna Multiplayer.

[Воспроизведение измерений](https://github.com/armanfightman/ksp-coop-lab/blob/main/docs/reproduce.md) · [Результаты исследования](https://github.com/armanfightman/ksp-coop-lab/blob/main/docs/research.md) · [Проверки на Linux и Windows](https://github.com/armanfightman/ksp-coop-lab/actions)

### [XT12 Enhanced](https://github.com/armanfightman/xt12-enhanced) · Go и JavaScript

Экспериментальное расширение маршрутизации для Asuswrt-Merlin на ASUS ZenWiFi Pro XT12. Офлайн-редактор показывает, какое правило будет применено, если устройство и домен одновременно соответствуют нескольким правилам. Примеры можно проверить в браузере без роутера. Расширение ещё предстоит испытать на физическом оборудовании XT12.

[Попробовать офлайн-пример](https://github.com/armanfightman/xt12-enhanced#quick-start) · [Лабораторные проверки](https://github.com/armanfightman/xt12-enhanced/actions)

Документация KSP Co-op Lab и XT12 Enhanced доступна на английском языке.

## Избранные проекты

<a name="проекты"></a>

<a name="atelier--локальный-редактор-визуальных-публикаций-для-macos"></a>

### [Atelier](https://github.com/armanfightman/Atelier-Showcase/blob/main/README.ru.md) · macOS

Визуальный редактор серий публикаций. Можно изменить оформление сразу всей серии, сохранить индивидуальные правки отдельных карточек и экспортировать выбранные карточки. Я разработал общий движок рендеринга для Mac-приложения и CLI, чтобы оба инструмента могли получать одинаковые изображения из одного документа `.atelier`.

**SwiftUI · AppKit · WebKit · TypeScript · React · Konva · MCP**  
[Демонстрация за 34 секунды](https://github.com/armanfightman/Atelier-Showcase/blob/main/assets/light/README.md#recording) · [Как устроено сохранение](https://github.com/armanfightman/Atelier-Showcase/blob/main/docs/architecture.md#saving-an-atelier-package)

<a name="sgquietsentinel-sgqs"></a>

### [SG Quiet Sentinel](https://github.com/armanfightman/SGQuietSentinel-Showcase/blob/main/README.ru.md) · Windows

Локальное приложение для диагностики замедлений работы компьютера. Оно сопоставляет общесистемную активность процессора, видеокарты, памяти и дисков с наблюдениями за отдельными процессами. Модель измерений различает отсутствие данных и измеренное нулевое значение.

**C# · .NET · WinUI 3 · DXGI · PDH · MSTest**  
[Интерфейс](https://github.com/armanfightman/SGQuietSentinel-Showcase/blob/main/README.ru.md#интерфейс) · [Результаты тестирования](https://github.com/armanfightman/SGQuietSentinel-Showcase/blob/main/verification-2026-10-15.md)

### [VORS](https://github.com/armanfightman/VORS-Showcase/blob/main/README.ru.md) · Telegram Mini App

Приложение для заказа ковров в тафтинговой студии. Клиенты выбирают дизайн, прикрепляют референс и отслеживают свою заявку. Telegram-бот привязывает каждое обсуждение к конкретному заказу. Если подтверждение не дошло, повторная отправка той же формы возвращает исходный номер заказа.

**Next.js · React · TypeScript · PostgreSQL · Supabase · Telegram Bot API**  
[Открыть каталог](https://vors-miniapp-live.vercel.app/) · [Путь заявки](https://github.com/armanfightman/VORS-Showcase/blob/main/README.ru.md#от-идеи-до-заявки)

<a name="earth2150remake--технический-прототип-rts"></a>

### Earth2150Remake · Unity и C#

Закрытый прототип стратегии в реальном времени. Работаю над взаимодействием энергоснабжения, очередей производства и перемещения юнитов в действующей симуляции.

<a name="технологии-и-инструменты"></a>

## Технологии и инструменты

Использую Python для исследовательских инструментов, Go для сетевых задач, Swift и AppKit для macOS, C# и WinUI для Windows, TypeScript и React для веба. В трёх проектах-портфолио выше доступны скриншоты, описание архитектуры и результаты тестирования. Исходный код приложений закрыт.

<a name="подход-к-работе"></a>

## Как я тестирую

Фиксирую проверенные сборки и сценарии, в том числе неудачные проверки и ограничения результатов. Например, в Atelier я [побайтово сравнил](https://github.com/armanfightman/Atelier-Showcase/blob/main/docs/verification.md) файлы, экспортированные тремя разными способами.
