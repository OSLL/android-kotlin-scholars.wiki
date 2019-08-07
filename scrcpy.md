##scrcpy
Приложение позволяет расшарить экран устройства на ПК используя USB подключение или TCP/IP протокол. Не требует root прав на устройстве и работает под Windows, Linux, macOS.

### Что надо для запуска
1. Устройство с ОС Android с 21+ API (5.0.0 Lollipop)
2. На устройстве должны быть включены настройки usb-debugging и иже с ними.
3. Интернет
4. Немножко терпения

### Как поставить?

#### Для Windows

Достаточно скачать и распаковать архив [для 32bit](https://github.com/Genymobile/scrcpy/releases/download/v1.10/scrcpy-win32-v1.10.zip) или [для 64bit](https://github.com/Genymobile/scrcpy/releases/download/v1.10/scrcpy-win64-v1.10.zip)

#### Для macOS

scrcpy доступен через Homebrew командой

`brew install scrcpy`

Если не установлен adb в PATH доступе, надо это исправить

`brew cask install android-platform-tools`

#### Для Linux

Плохие новости, под Linux придется [собирать приложение вручную](https://github.com/Genymobile/scrcpy/blob/master/BUILD.md)

### Хорошо, что дальше?

Запускаем приложение через командную строку

`scrcpy`

Готово, вы восхитительны! Можно добавить немножко базилика:

- Показать прикосновения - `scrcpy -t` или `scrcpy --show-touches`
- Фулскрин - `scrcpy -f` или `scrcpy --fullscreen`
- Всегда быть поверх других окон - `scrcpy -T` или `scrcpy --always-on-top`
- Записывать экран - `scrcpy --record outputFilename.mp4`

Дополнительно можно почитать [здесь](https://github.com/Genymobile/scrcpy "здесь")