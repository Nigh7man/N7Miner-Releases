# Quantus (QTC)

**[Русский](QUANTUS.md) · [English](QUANTUS.en.md)**

В версии 0.1.143 добавлен алгоритм Quantus. Используйте `--algo quantus` и кошелёк QTC. Не используйте PRL-кошелёк для QTC.

## Пулы

| Pool | TCP endpoint |
| --- | --- |
| Kryptex | `qtc.kryptex.network:7049` |
| HeroMiners | `de.quantus.herominers.com:1155` |
| LuckyPool | `eu.lproute.com:5660` |

## Windows и Linux

Выберите соответствующий файл `start-quantus-*` для вашего пула и замените адрес кошелька. Пример для Windows:

~~~bat
n7miner.exe --algo quantus --pool qtc.kryptex.network:7049 --wallet YOUR_QTC_WALLET --worker rig01 --pass x --devices auto
~~~

На Linux используйте `./n7miner` вместо `n7miner.exe`. Для AMD без NVIDIA задайте `--devices off --amd-devices auto`; для смешанных ригов — `--devices auto --amd-devices auto`. Поддержка конкретной GPU зависит от драйвера и сборки.

## HiveOS

Выберите Custom Miner, кошелёк QTC, пул и алгоритм `quantus`. Готовые конфигурации всех трёх пулов: [инструкция HiveOS](HIVEOS.ru.md).

## SimpleMining

Выберите CUSTOM и используйте ZIP SimpleMining версии 0.1.143. В QUICKSTART.txt указаны строки Miner OPTIONS для обоих алгоритмов. Выберите Quantus и подставьте URL архива, свой кошелёк QTC и worker.

Хэшрейт Quantus отображается в MH/s. AutoOC для Quantus использует отдельный профиль от PearlHash.
