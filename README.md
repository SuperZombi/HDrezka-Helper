<img src="github/images/main_logo.png" align="right" width="148">

# HDrezka Helper

Скачивает фильмы и субтитры. Поддерживает зеркала.

<p>
    <img src="https://shields.io/badge/версия-v8.1.1-blue">
    <a href="#донат"><img src="https://shields.io/badge/💲-Поддержать-2ea043"></a>
</p>

</br>

<p align="center">
   <img src="github/images/main.png">
</p>

### <img src="https://www.stevenskelton.ca/flag-icon/png/36/country-4x3/ua.png" width="20px"> У зв'язку з блокуванням Hdrezka в Україні, рекомендується використовувати VPN!

## Установка:

### <img width="18px" src="https://www.svgrepo.com/show/452180/chrome.svg"> [Магазин Chrome](https://chrome.google.com/webstore/detail/hdrezka-helper/dccbdaopjpaemaleakdlahglfbhkdldj)
### <img width="18px" src="https://www.svgrepo.com/show/452204/firefox.svg"> [Магазин Firefox](https://addons.mozilla.org/firefox/addon/hdrezka-helper/)

<hr>

### Chrome:
  1. Скачайте последний **[Релиз](https://github.com/SuperZombi/HDrezka-downloader/releases)**.
  2. Извлеките папку ```src``` в место для установки.
  3. ```⋮``` > "Дополнительные инструменты" > "Расширения".
  4. Включите "Режим разработчика".
  5. Нажмите "Загрузить распакованое расширение".
  6. Выберите путь к папке ```src```.

## Сборка из исходников

Для сборки нужен [Node.js](https://nodejs.org/) 22+.

```bash
npm ci                # установка зависимостей (один раз, по package-lock.json)
npm run build         # собрать Chrome и Firefox
npm run build:chrome  # только Chrome
npm run build:firefox # только Firefox
npm run clean         # очистить папку dist
```

Результат сборки находится в папке `dist`:
* `dist/chrome` и `dist/firefox` — распакованные расширения для загрузки в режиме разработчика;
* `dist/hdrezka-helper-chrome-v<версия>.zip` и `dist/hdrezka-helper-firefox-v<версия>.zip` — архивы для публикации в магазинах.

Версия берётся из `chrome/manifest.json` и `firefox/manifest.json`. Если версии в манифестах
различаются, сборка завершится ошибкой — обновите оба манифеста перед сборкой.

## Настройки
<details><summary></summary>
<p align="center">
   <img src="github/images/settings.png">
</p>
</details>

## Как добавить своё зеркало
<details><summary></summary>
  
  1. Откройте страницу зеркала.
  2. В верхнем правом меню, где нарисован пазл, выберите иконку плагина.
  3. В открывшемся окне нажмите "Добавить сайт"
<p align="center">
   <img src="github/images/settings_websites_adding.png">
</p>
</details>

## Функции:
* Скачивание субтитров
* <details><summary>Downloader 2.0</summary>
   (Шаблон имени скачанного файла + быстрая загрузка внутри страницы)
   <img src="github/images/downloader2.png">
   <img src="github/images/fileNamePattern.png">
  </details>

* Мобильный режим
* Скрытие блока с группой ВК
* <details><summary>Информация про фильм в шторке</summary><img src="github/images/metadata.jpg"></details> 
* <details><summary><s>Импорт и Экспорт закладок</s> (устарело)</summary><img src="github/images/favorites.png"></details>
<hr>

#### 💲Донат
<table>
  <tr>
    <td>
       <img width="18px" src="https://www.google.com/s2/favicons?domain=https://donatello.to&sz=256">
    </td>
    <td>
      <a href="https://donatello.to/super_zombi">Donatello</a>
    </td>
  </tr>
  <tr>
    <td>
       <img width="18px" src="https://www.google.com/s2/favicons?domain=https://www.donationalerts.com&sz=256">
    </td>
    <td>
      <a href="https://www.donationalerts.com/r/super_zombi">Donation Alerts</a>
    </td>
  </tr>
</table>
