# Extera
Браузер для iOS в стиле Windows Phone: плитки, адблок, перевод страниц, пароли и профили. SwiftUI + WKWebView.
<p align="center">
  <img src="App/Assets.xcassets/AppIcon.appiconset/icon-1024.png" width="120" alt="Extera">
</p>

<h1 align="center">Extera</h1>

<p align="center">
  Браузер для iPhone и iPad в стиле Windows Phone.<br>
  SwiftUI + WKWebView · iOS 17+ · версия 1.0.0
</p>

<!-- Положи скриншоты в папку screenshots/ и убери эти комментарии
<p align="center">
  <img src="screenshots/home.png" width="240" alt="Главная">
  <img src="screenshots/browser.png" width="240" alt="Браузер">
  <img src="screenshots/settings.png" width="240" alt="Настройки">
</p>
-->

## Возможности

**Интерфейс**
- Главная с плитками трёх размеров: сайты, папки, фото, быстрые команды и ссылки на приложения
- Виджеты: часы, календарь, батарея, поиск
- Перетаскивание плиток, прозрачность, 109 значков, акцентные цвета Windows Phone
- Фон из своей фотографии или узоров, в том числе «только внутри плиток»
- Своя клавиатура в стиле Windows Phone (русская и английская раскладки)
- Звуки интерфейса с настройкой громкости
- Русский и английский язык

**Браузер**
- Вкладки, приватные вкладки, профили с отдельными куки
- Закладки, история, загрузки, список чтения с офлайн-копиями
- Режим чтения, поиск по странице, версия для компьютера
- Перевод страниц (на устройстве на iOS 18+ или онлайн)
- Userscripts с основными функциями `GM_*`
- Менеджер паролей в связке ключей с Face ID и генератором

**Защита**
- Блокировка рекламы и трекеров (EasyList, EasyPrivacy, RU AdList), пропуск рекламы на YouTube
- Только HTTPS, очистка ссылок от меток отслеживания, защита WebRTC, DNS-over-HTTPS
- Режим без следов, замок приложения и приватных вкладок

## Установка

1. Скачай `Extera.ipa` из раздела [Releases](../../releases).
2. Установи через AltStore, SideStore, Sideloadly, TrollStore или LiveContainer.

IPA не подписан Apple. При установке без специальной подписи iOS может не дать сделать Extera браузером по умолчанию, а расширение для Safari может не работать.

## Сборка

**GitHub Actions.** Открой вкладку Actions, запусти **Build Extera IPA**. Готовый файл появится в Releases под тегом `extera-ipa-latest`.

**На Mac.** Нужен Xcode 16 или новее:

```sh
brew install xcodegen
xcodegen generate
open Extera.xcodeproj
```

## Структура

| Папка | Что внутри |
| --- | --- |
| `App/` | точка входа, ресурсы, локализация |
| `Packages/ExteraCore` | вкладки, веб-движок, данные |
| `Packages/ExteraUI` | интерфейс |
| `Packages/ExteraSecurity` | блокировщик и защита |
| `Packages/ExteraExtensions` | userscripts и расширения |
| `Packages/ExteraSettingsPlus` | настройки |
| `ExteraSafariExtension/` | расширение для Safari |

## Приватность

В проекте нет аналитики. В сеть уходит то, что нужно для работы функций:
- поисковые подсказки отправляются поисковой системе;
- значки сайтов загружаются с самих сайтов;
- списки фильтров скачиваются с их серверов;
- при онлайн-переводе текст страницы отправляется в Google Translate (неофициальный доступ, может перестать работать).

## English

Extera is a Windows Phone styled web browser for iOS 17+, built with SwiftUI and WKWebView: tile start page, ad blocking, page translation, password manager, profiles and userscripts. The app is available in Russian and English. Download the unsigned IPA from Releases and sideload it.

## Лицензия

[MIT](LICENSE)

Проект не связан с Microsoft, Google или Apple. Windows и Windows Phone — товарные знаки Microsoft.
