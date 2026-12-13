# N7Miner

**[Русский](README.md) · [English](README.en.md)**

**Официальный сайт:** [nigh7man.ru](https://nigh7man.ru/ru/?utm_source=github&utm_medium=referral&utm_campaign=official_site&utm_content=readme_ru_home) · [Хешрейты GPU](https://nigh7man.ru/ru/benchmarks/?utm_source=github&utm_medium=referral&utm_campaign=official_site&utm_content=readme_ru_benchmarks) · [Скачать](https://nigh7man.ru/ru/download/?utm_source=github&utm_medium=referral&utm_campaign=official_site&utm_content=readme_ru_download)

N7Miner — майнер PearlHash и Quantus (QTC) для видеокарт NVIDIA и AMD. Работает на Windows, Linux и HiveOS. Можно запустить одну карту, целую ферму или вместе использовать NVIDIA и AMD.

**Windows x64 · Linux x64 · HiveOS · SimpleMining · Комиссия разработчика 1%**

## Что изменилось в 0.1.143

- Добавлен алгоритм **Quantus (QTC)**.
- Небольшие оптимизации PearlHash.
- Исправления ошибок.

## Скачать

| Система | Архив |
| --- | --- |
| Windows x64 | [N7Miner 0.1.143 для Windows](https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/N7Miner-v0.1.143-universal-windows-x64.zip) |
| Linux x64 | [N7Miner 0.1.143 для Linux](https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/N7Miner-v0.1.143-universal-linux-x64.tar.gz) |
| HiveOS | [N7Miner 0.1.143 для HiveOS](https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz) |
| SimpleMining | [N7Miner 0.1.143](https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/N7Miner-v0.1.143-simplemining-x64.zip) |

[Все релизы](https://github.com/Nigh7man/N7Miner-Releases/releases) · [Последний опубликованный релиз](https://github.com/Nigh7man/N7Miner-Releases/releases/latest)

**Новости и обновления:** [Telegram-канал N7Miner](https://t.me/N7Miner).

Проверяйте архивы по файлу [SHA256SUMS.txt](https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/SHA256SUMS.txt).

# Что умеет N7Miner

- **Честный, проверяемый хэшрейт:** эффективную скорость можно сопоставить со статистикой пула за длительный интервал. На коротких промежутках показатели пула колеблются.
- **Прозрачная комиссия 1%:** никаких дополнительных скрытых удержаний майнера; возможная комиссия пула учитывается отдельно.
- **Оптимизированная хостовая часть:** быстрая обработка и отправка шар помогает уменьшать rejected и stale. На их количество также влияют сеть и пул.
- **NVIDIA и AMD:** работа с одной картой, несколькими GPU или смешанной фермой.
- **Power Save для NVIDIA:** уровни `--ps 0`–`--ps 3` для снижения энергопотребления. **По нашим тестам наибольший эффект — на RTX 50-й серии**, например RTX 5080. [Инструкция](docs/POWER-SAVE.md).
- **AutoOC:** автоматический подбор Core Clock Offset для NVIDIA с сохранением результата отдельно для каждой карты. [Инструкция](docs/AUTOOC.md).
- **Управление частотами и мощностью:** фиксация частот ядра и памяти, смещения и Power Limit в ваттах или процентах из командной строки; восстановление настроек при корректном завершении.
- **Защищённый Stratum TLS:** шифрованное соединение с пулом и проверка сертификата по умолчанию; резервные пулы с автоматическим переключением.
- **Мониторинг:** TUI и консоль с хэшрейтом, температурами, потреблением, эффективностью и статистикой шар по GPU; столбцы `A`, `OFFSET` и `PS`. Доступен локальный read-only API.
- **Стабильность и диагностика:** watchdog, проверка запуска и соединения, журнал событий.
- **CMP unlock для HiveOS:** экспериментальная проверка совместимости, разблокировка поддерживаемых CMP и возврат драйвера в исходное состояние. [Инструкция](docs/CMP-HIVEOS.md).

## Web UI и N7 Connect

**Локальная панель:** добавьте `--webui` к обычной команде запуска. Откройте [http://127.0.0.1:21550/ui/](http://127.0.0.1:21550/ui/) на компьютере с майнером. Для доступа из доверенной локальной сети предусмотрен отдельный флаг `--webui-lan`. [Инструкция Web UI](docs/WEBUI.md).

**Удалённый мониторинг:** добавьте `--remote`, откройте окно привязки клавишей **L** в TUI и отсканируйте QR. В [@N7MinerConnectBot](https://t.me/N7MinerConnectBot) можно просматривать общую сводку My Farm и отдельные риги. Доступ только на чтение; открывать входящие порты в интернете не нужно. [Инструкция N7 Connect](docs/N7-CONNECT.md).

### Web UI — панель майнера

![Встроенная веб-панель N7Miner](docs/images/n7miner-webui-demo.png)

*Демонстрационные данные: графики, статистика шар, активный пул и телеметрия GPU.*

### N7 Connect — My Farm в Telegram

![Мобильная сводка N7 Connect My Farm](docs/images/n7-connect-my-farm-demo.png)

*Демонстрация My Farm.*

## Power Save

Режим NVIDIA Power Save доступен на Windows, Linux и HiveOS. Включается параметром `--ps 1` (уровни `0`–`3`). **Наиболее заметный эффект в наших тестах — на RTX 50-й серии.** На Linux/HiveOS нужны права `root`. [Гайд Power Save](docs/POWER-SAVE.md).

**Power Save протестирован на драйверах NVIDIA:** HiveOS — `610.43.03`, `615.71.10`; Windows — `596.49`, `621.24`. Тестирование на этих версиях не гарантирует совместимость с каждой моделью видеокарты.

## AutoOC

Режим `--autooc` сам подбирает offset ядра NVIDIA при залоченной частоте. Карты настраиваются по отдельности: майнер повышает offset небольшими шагами, откатывает его при ошибках и сохраняет найденные значения. В 0.1.139 переработаны учёт неверных вычислений и восстановление отдельной GPU.

Для запуска в HiveOS укажите **Lock Core Clock** и стартовый **Core Clock**, затем добавьте `--autooc` в `Extra config arguments`. В Windows используйте `--cclock`, `--coffset` и `--autooc`.

**Для PRL рекомендуем фиксировать память: предпочтительно 405 МГц, если карта и драйвер поддерживают этот режим; иначе — 810 МГц.**

**[Инструкция AutoOC на русском: настройка, этапы подбора, значки, ошибки и сброс](docs/AUTOOC.md)**

## Как выглядит

### Режим TUI

![N7Miner 0.1.138 — TUI на RTX 5080](docs/images/n7miner-rtx5080-tui-0.1.138.png)

Для корректного значения `Eff HR` дайте майнеру поработать хотя бы 10–15 минут.

### Консольный режим

![N7Miner 0.1.138 — консольный режим на трёх RTX 3080](docs/images/n7miner-3x3080-console-0.1.138.png)

Если нужен обычный вывод в консоль вместо TUI:

~~~bash
n7miner --notui --log-interval 180
~~~

## Как запустить

### Windows

В архиве Windows есть готовые BAT-файлы для Kryptex, HeroMiners и LuckyPool: start-kryptex.bat, start-herominers.bat и start-luckypool.bat. Для запуска замените адрес кошелька.

Для Quantus используйте отдельные BAT-файлы `start-quantus-kryptex.bat`, `start-quantus-herominers.bat` или `start-quantus-luckypool.bat` и укажите кошелёк QTC.

Распакуйте архив, откройте BAT-файл своего пула и укажите адрес кошелька. Можно запустить и вручную:

~~~bat
n7miner.exe -a pearlhash -o prl-ru.kryptex.network:7048 -u YOUR_WALLET -w rig01 -p x -d auto
~~~

Вместо `YOUR_WALLET` вставьте адрес кошелька Pearl. `rig01` — имя воркера, его можно поменять.

Если в ферме есть и NVIDIA, и AMD:

~~~bat
n7miner.exe -a pearlhash -o prl-ru.kryptex.network:7048 -u YOUR_WALLET -w rig01 --devices all --amd-devices all
~~~

### Quantus (QTC)

Выберите алгоритм `--algo quantus` и используйте кошелёк QTC. Для запуска через Kryptex:

~~~bat
n7miner.exe -a quantus -o qtc.kryptex.network:7049 -u YOUR_QTC_WALLET -w rig01 -p x -d auto
~~~

[Инструкция Quantus: пулы, Windows, Linux, HiveOS и SimpleMining](docs/QUANTUS.md).

### HiveOS

В HiveOS майнер добавляется как Custom Miner. Готовые настройки для нескольких пулов есть в [инструкции по HiveOS](docs/HIVEOS.ru.md).

Все параметры запуска, настройки частот и диагностические команды собраны в [справке по командной строке](docs/CLI.md).

## Хэшрейт на проверенных картах

PearlHash — замеры v0.1.138 от 15.11.2026. Quantus — хэшрейт отдельных GPU по скриншотам v0.1.143 от 08.12.2026; ориентировочные значения.

| Видеокарта | PearlHash | Quantus | Потребление GPU (PearlHash) |
| --- | ---: | ---: | ---: |
| NVIDIA GeForce RTX 5080 | ~263 TH/s | — | ~266 Вт |
| NVIDIA GeForce RTX 3080 Ti | ~151–160,1 TH/s | — | ~253–323 Вт |
| NVIDIA GeForce RTX 3080 | ~133–135 TH/s | ~494,70 MH/s | ~247–263 Вт |
| NVIDIA CMP 90HX | ~106,9 TH/s | — | ~246 Вт |
| NVIDIA GeForce RTX 3070 | ~89 TH/s | ~378,45 MH/s | ~161 Вт |
| NVIDIA GeForce RTX 3070 Ti Laptop GPU | ~82 TH/s | ~348,33 MH/s | ~75 Вт |
| NVIDIA GeForce RTX 3070 Laptop GPU | ~72–75 TH/s | ~321 MH/s | ~82–115 Вт |
| NVIDIA RTX A3000 Laptop GPU | ~55,3 TH/s | — | ~119 Вт |
| AMD Radeon RX 6600 XT | ~11,5 TH/s | ~107,61 MH/s | ~60 Вт |
| AMD Radeon RX 6600M | ~9,5 TH/s | ~76,65 MH/s | ~50 Вт |
| AMD Radeon RX 5700 XT | ~3,9 TH/s | ~104,15 MH/s | ~105 Вт |

## Проверка скачанных файлов

Сверьте SHA-256 скачанного архива с `SHA256SUMS.txt` из релиза. Команды для проверки (подставьте имя скачанного файла):

**Windows:** `Get-FileHash .\N7Miner-v0.1.143-universal-windows-x64.zip -Algorithm SHA256`

**Linux:** `sha256sum N7Miner-v0.1.143-universal-linux-x64.tar.gz`

Если майнер работает неправильно, [создайте Issue на GitHub](https://github.com/Nigh7man/N7Miner-Releases/issues) или напишите в комментариях [Telegram-канала N7Miner](https://t.me/N7Miner). Укажите версию майнера, модель GPU, драйвер, пул и приложите нужный фрагмент лога. Не публикуйте пароли и приватные ключи.

N7Miner распространяется «как есть», без каких-либо гарантий.

## Лицензия и ограничения обратного проектирования

N7Miner — проприетарное программное обеспечение. Условия использования конкретной выпущенной версии приведены в LICENSE.txt внутри её архива.

**Обновлённые условия для последующих сборок.** Без предварительного письменного разрешения соответствующего правообладателя запрещается модифицировать, патчить, декомпилировать, дизассемблировать, подвергать обратному проектированию, извлекать, расшифровывать, реконструировать, распространять или повторно использовать проприетарное программное обеспечение N7Miner, его GPU-ядра и защищённые вычислительные ресурсы, за исключением случаев, прямо разрешённых применимым законодательством.

Эти ограничения в равной мере относятся к ручному анализу, автоматизированным инструментам и системам с использованием искусственного интеллекта.

Настоящее уведомление не ограничивает права, предоставленные применимыми лицензиями сторонних компонентов. Разрешённые исследования безопасности, анализ совместимости и законное тестирование совместимости допускаются в пределах полученного разрешения или применимого законодательства.
