---
layout: page
title: "UTMka — бесплатный конструктор UTM-меток с проверкой ошибок"
description: "UTMka собирает ссылки с UTM-метками для рекламы и сразу показывает, какая ошибка в метке исказит отчёт в аналитике."
lang: ru
last_modified_at: "2026-12-16"
permalink: /utmka/
---

![Окно UTMka: генератор ссылки с проверками](https://github.com/user-attachments/assets/077befc9-e2e9-4f2a-9844-8e6eed962563)

UTMka собирает ссылки с UTM-метками для рекламы и сразу показывает, какая ошибка в метке исказит отчёт в аналитике. Сервис работает в браузере и как приложение для Windows и macOS. Он бесплатный, регистрация не нужна, код открыт (лицензия MIT). Последний релиз приложения: 3.1.1. Попробовать: [utmka.alex-pronin.ru](https://utmka.alex-pronin.ru/?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions).

## Что умеет

- **Генератор ссылок.** Два режима: пошаговый с плитками площадок и быстрый на пять полей.
- **Проверки при вводе.** Ловят смешанный регистр, пробелы, кириллицу, `vk` в поле типа трафика и закодированные подстановки вроде `%7Bkeyword%7D`, которые площадка не распознает. К каждой ошибке есть пояснение. Пример: `Yandex` и `yandex` попадут в отчёт как два разных источника.
- **Пакетный режим.** Превращает таблицу или CSV со списком адресов в готовые ссылки. Заголовки столбцов можно писать по-русски.
- **Разбор чужих ссылок.** Показывает параметры таблицей, находит дубли и посторонние метки (например, `yclid`), проверяет редиректы и показывает, какие метки по пути потерялись.
- **Справочник и шаблоны.** Хранит значения и объединяет одно и то же, написанное по-разному. Шаблоны помечаются тегами и цветами. История ищется по тексту и периоду.
- **QR-коды и сокращение ссылок.** QR — в векторном и растровом виде; сокращение через clck.ru.
- **Импорт и экспорт.** JSON и CSV, есть перенос данных из версии 2.2.

## Страницы сервиса

Генератор и разделы: [Конструктор UTM-меток](https://utmka.alex-pronin.ru/?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [Пакетный режим](https://utmka.alex-pronin.ru/batch?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [Разбор ссылки](https://utmka.alex-pronin.ru/parse?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [Помощь](https://utmka.alex-pronin.ru/help?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions).

Памятки по площадкам (Яндекс Директ, Tilda, VK, Telegram, рассылки, Дзен, QR, офлайн): [UTM-метки для Яндекс.Директа](https://utmka.alex-pronin.ru/yandex-direct?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [UTM-метки для Тильды: генератор и передача в заявку](https://utmka.alex-pronin.ru/tilda?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [UTM-метки для ВКонтакте](https://utmka.alex-pronin.ru/vk?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [UTM-метки для Telegram](https://utmka.alex-pronin.ru/telegram?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [UTM-метки для email-рассылки](https://utmka.alex-pronin.ru/email?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [UTM-метки для Дзена](https://utmka.alex-pronin.ru/dzen?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions), [UTM-метки для QR-кода и офлайн-рекламы](https://utmka.alex-pronin.ru/qr?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions).

## Как начать

1. Откройте [веб-версию](https://utmka.alex-pronin.ru/?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions).
2. Вставьте адрес страницы и выберите площадку.
3. Исправьте то, на что указали проверки, и скопируйте ссылку.
4. Для работы офлайн скачайте приложение со [страницы релизов](https://github.com/Goryuchnick/UTMka-official-service/releases/latest). Оно не подписано, поэтому Windows SmartScreen и macOS Gatekeeper покажут предупреждение. Инструкция для macOS — в файле `INSTALL_MACOS.md` репозитория.

## Частые вопросы

**Чем отличаются `utm_source` и `utm_medium`?**
`utm_source` называет площадку, например `vk`. `utm_medium` называет тип трафика, например `social`.

**Нужна ли регистрация?**
Нет. Кодовая фраза нужна только для синхронизации шаблонов и истории между устройствами. Логина, почты и пароля нет.

**Где хранятся адреса кампаний?**
По данным сайта, адреса кампаний сервис не сохраняет, запись сессий отключена. В приложении данные лежат локально.

**Как запустить у себя?**
Нужен Node.js. Команды: `npm ci`, `npm test`; веб-версия — `npm run dev --workspace @utmka/web`, приложение — `npx tauri dev` в папке `apps/desktop`.

## История

Первая версия была десктопным приложением 2024 года на Python. В августе 2026 года автор переписал её на TypeScript и запустил веб-версию.

## Кто сделал

Автор — Александр Пронин: маркетолог и инженер по образованию, с 2025 года строит ИИ-решения и собственные сервисы. Подробнее — [alex-pronin.ru](https://alex-pronin.ru/?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions).

## Ссылки

- Сервис: [utmka.alex-pronin.ru](https://utmka.alex-pronin.ru/?utm_source=github-pages&utm_medium=git&utm_campaign=text-versions)
- Исходный код: [github.com/Goryuchnick/UTMka-official-service](https://github.com/Goryuchnick/UTMka-official-service)
- Релизы: [скачать приложение](https://github.com/Goryuchnick/UTMka-official-service/releases/latest)

Текстовая версия для GitHub Pages · обновлено 16.12.2026 · текст под лицензией CC BY 4.0
