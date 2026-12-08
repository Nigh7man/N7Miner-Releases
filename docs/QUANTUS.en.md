# Quantus (QTC)

**[Русский](QUANTUS.md) · [English](QUANTUS.en.md)**

N7Miner v0.1.143 adds Quantus mining. Use `--algo quantus` with a QTC wallet. Do not reuse a PRL wallet for QTC.

## Pools

| Pool | TCP endpoint |
| --- | --- |
| Kryptex | `qtc.kryptex.network:7049` |
| HeroMiners | `de.quantus.herominers.com:1155` |
| LuckyPool | `eu.lproute.com:5660` |

## Windows and Linux

Select the `start-quantus-*` starter for your pool and replace the wallet placeholder. Windows example:

~~~bat
n7miner.exe --algo quantus --pool qtc.kryptex.network:7049 --wallet YOUR_QTC_WALLET --worker rig01 --pass x --devices auto
~~~

On Linux use `./n7miner` instead of `n7miner.exe`. For AMD-only mining use `--devices off --amd-devices auto`; for mixed rigs use `--devices auto --amd-devices auto`. GPU support depends on the driver and build.

## HiveOS

Choose Custom Miner, a QTC wallet and pool, and set the algorithm to `quantus`. Ready-to-import settings for all three pools are in the [HiveOS guide](HIVEOS.md).

## SimpleMining

Choose CUSTOM and use the v0.1.143 SimpleMining ZIP. QUICKSTART.txt includes Miner OPTIONS for both algorithms. Choose Quantus and supply the archive URL, your QTC wallet and worker name.

Quantus hashrate is displayed in MH/s. Quantus AutoOC uses a separate tuning profile from PearlHash.
