<p align="center">
  <img src="docs/assets/logo.svg" alt="Toyless" width="360">
</p>

<p align="center">
  <a href="https://github.com/ChargeChallenger/toyless/releases"><img src="https://img.shields.io/badge/Release-v0.1.0-brightgreen.svg" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License: GPL v3"></a>
  <img src="https://img.shields.io/badge/Platform-RP2040_%7C_Pico_W-lightgrey.svg" alt="Platform">
</p>

**Toyless** - открытый аппаратный эмулятор базы *Disney Infinity* для Xbox 360 на базе микроконтроллера Raspberry Pi Pico W. Проект решает проблему недоступности и дороговизны оригинальной физической базы и фигурок, позволяя играть и управлять фигурками через встроенный веб-интерфейс без использования настоящих NFC-игрушек.

> [!WARNING]
> **Проект находится в стадии активной разработки**
> **Прошивка v0.1.0 протестирована и подтверждена на реальном оборудовании Xbox 360**
> Реализован полный программный стек эмулятора: точные USB-дескрипторы Xbox 360, аутентификация XSM3, протокол команд Disney Infinity, синтезатор дампов фигурок, файловая система LittleFS и веб-интерфейс управления базой через Wi-Fi Captive Portal. Проект далее будет развиваться функционально и улучшать Quality of Life.

## Архитектура

Проект использует двухъядерный асиметричную архитектуру RP2040:
- **Core 0**: 
  - USB-стэк TinyUSB c 4-я XInput интерфейсами.
  - Аппаратная криптографическая аутентификация по XSM3
  - Движок протокола команд Disney Infinity: эмуляция 9 слотов на 3 физических зонах
  - Неблокирующее кольцевое логирование в UART
- **Core 1**: 
  - Сетевой стэк в режиме SoftAP
  - DNS Captive Portal: автоматическое открытие панели управления при подключении к Wi-Fi 
  - HTTP веб сервер с API
  - Файловая система LittleFS для хранения созданных фигурок и их прогресса
  - Синтез валидных дампов фигурок или жетонов


## Основные возможности

### Уже реализовано

- Аутентификация по XSM3 на основе libxsm3
- Точная калибровка дескрипторов устройства на основе реальной базы Disney Infinity от PDP (VID 0x24C6, PID 0xFA00, 4 интерфейса XInput)
- Изоляция ядер, чтобы сетевой и файловый функционал не прерывали обработку USB-трафика.
- Неблокирующее кольцевое логирование в UART
- Парсер команд из оригинальной базы 
- Встроенная база фигурок и жетонов
- Синтезатор дампов фигурок 
- Хранилище LittleFS для хранения синтезированных дампов
- Веб-интерфейс в базовом состоянии

### В разработке

- Доработка визуальной составляющей веб-интерфейса
- Загрузка и бэкапы дампов через веб-интерфейс
- Обработка команд для включения LED подсветки оригинальной базы в веб-интерфейсе

### В планах 

- Добавить поддержку обычной HID базы

## Установка и сборка

### Быстрый старт

- Загрузить готовую прошивку со страницы Releases https://github.com/ChargeChallenger/toyless/releases.
- Зажать кнопку BOOTSEL на Pico W, подключить к ПК и скопировать файл на диск RPI-RP2.
- Вставить в консоль и подключиться к Wi-Fi сети toyless-portal (http://192.168.4.1).

### Требования к окружению

Для кросс-компиляции под RP2040 требуются:
- arm-none-eabi-gcc (версия 12+) и newlib
- cmake (версия 3.20+)
- ninja или make
- git

### Сборка прошивки

1. Клонируйте репозиторий вместе с необходимыми сабмодулями (Pico SDK):

```bash
git clone --recurse-submodules https://github.com/ChargeChallenger/toyless.git
cd toyless
```

2. Сконфигурируйте проект при помощи CMake:

```bash
cmake -B build -G Ninja
```

3. Запустите сборку:

```bash
ninja -C build
```

После сборки в папке `build` должен появится `toyless.uf2`

## Использование и прошивка

### Прошивка микроконтроллера
1. Зажмите кнопку BOOTSEL на плате Raspberry Pi Pico W и подключите её к ПК кабелем Micro-USB.
2. Плата определится как съемный накопитель RPI-RP2.
3. Скопируйте файл build/toyless.uf2 в корень накопителя. Плата автоматически перезагрузится и запустит прошивку.
### Отладка по UART (опционально)
Для наблюдения за логами в реальном времени подключите любой USB-UART переходник к выводам платы:
- GP0 (TX) Pico W -> RX переходника
- GP1 (RX) Pico W -> TX переходника
- GND Pico W -> GND переходника

Параметры терминала: `115200 baud, 8N1`:
```
minicom -D /dev/ttyACM0 -b 115200
```

## Разработка и вклад в проект

1. Создайте форк репозитория и создайте ветку для новой функциональности (git checkout -b feature/feature-name).
2. Убедитесь, что код компилируется без предупреждений (ninja -C build) и тесты проходят успешно.
3. Откройте Pull Request с подробным описанием предложенных изменений.
4. О багах и несовместимостях с версиями игр сообщайте через GitHub Issues

## Лицензия

Проект распространяется под лицензией GNU General Public License v3.0.

## Зависимости и благодарности

### Использованные библиотеки

* **[Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk)** (BSD 3-Clause) - официальный SDK для RP2040, включая встроенный USB-стек
[TinyUSB](https://github.com/hathach/tinyusb) (MIT).
* **[littlefs](https://github.com/littlefs-project/littlefs)** (BSD 3-Clause) - файловая система для flash-памяти микроконтроллеров (хранение дампов и сохранений).
* **[libxsm3](https://github.com/InvoxiPlayGames/libxsm3)** (LGPL-2.1+) от **InvoxiPlayGames**:
    * Включает криптографические примитивы [ExCrypt](https://github.com/emoose/ExCrypt) от **emoose** (BSD 3-Clause).
    * Базируется на исследованиях архитектуры XSM3 от **[oct0xor](https://github.com/oct0xor)** и **[sanjay900](https://github.com/sanjay900)**.

### Исследования и референсные проекты
    
* **[Dolphin Emulator](https://github.com/dolphin-emu/dolphin)** (GPLv2+) - эталонная документация и реализация протокола команд базы Disney Infinity.
* **[Santroller](https://github.com/santroller/santroller)** (GPLv3) от **sanjay900** - референсная реализация интеграции XSM3 и XInput под микроконтроллер RP2040.
* **[portal_of_flipper](https://github.com/sanjay900/portal_of_flipper)** (GPLv3) - пример организации 4 интерфейсов XInput и обёртки USB-пакетов под Xbox 360.
* **[RPCS3](https://github.com/RPCS3/rpcs3)** (GPLv2) - каноническая база данных фигурок Disney Infinity и алгоритмы генерации дампов Mifare Classic.