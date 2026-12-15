# Paradox Weather Unit (ver. 2.3) for IX-Ray Platform

## Overview

This modification is designed to subtly yet effectively transform the atmosphere of the S.T.A.L.K.E.R. trilogy through a comprehensive overhaul of its graphics and sound. The visual experience is enhanced with completely new sky textures, assembled from real-world panoramas and supplemented with several sources from `Metro: Exodus.` The mod features several distinct weather cycles, each with a unique frequency of occurrence that varies across different locations, ensuring a dynamic and unpredictable environment

The lighting system has been thoughtfully refined. Interior lighting has received localized adjustments, while light sources such as campfires and anomalies now cast more realistic and immersive glows. The auditory landscape is enriched with new ambient sounds, including a custom-made ambient score that was composed specifically for outdoor locations in Call of Pripyat. Together, these improvements create a more profound and engaging experience, deepening the immersion within the familiar yet revitalized world of the Zone

Alternative link: https://ap-pro.ru/forums/topic/13710-paradox-weather-unit-ix-ray/

## Remarks

> [!WARNING]
>
> Supported only on __IX-Ray Platform__!
> Only DirectX 11

## Requirements

1. Install Shadow of Chernobyl, Clear Sky, or Call of Pripyat.
2. Install an IX-Ray build for that game with platform-aware addons and CoP-format weather support.
3. Extract the archive into the game folder, keeping all four modules in `ixr_addons/ixray-paradox-weather-unit/`. When updating an existing installation, replace the old addon folder to remove obsolete overrides.

## Modules

| Directory | Game | Contents |
| --- | --- | --- |
| `ixray-pwu-base` | All three | Shared weather cycles, sky textures, ambient sound, and renderer settings |
| `ixray-pwu-soc` | Shadow of Chernobyl | Dynamic outdoor weather and a save-compatible weather manager |
| `ixray-pwu-cs` | Clear Sky | Regional weather, Marsh introduction, and level ambient overrides |
| `ixray-pwu-cop` | Call of Pripyat | Regional weather, level music, and Paradox emission effects and profile |

IX-Ray loads the base module and automatically selects the matching game module. Shadow of Chernobyl and Clear Sky retain their native emissions. Disable other weather addons, including SWTC, before using Paradox.

## Contributors

- `OSWALD-bit`
- `Drombeys`

## License

Сontents of this repository are licensed under terms of the __CC BY-NC-SA 4.0__ license unless otherwise specified. See [this](./LICENSE.txt) file for details

## Обзор

Данная модификация призвана мягко преобразить атмосферу трилогии S.T.A.L.K.E.R., обновляя его графическую и звуковую составляющую. Визуальная часть включает полностью переработанные текстуры неба, созданные на основе реальных панорам и нескольких материалов из игры «Метро: Исход». В аддоне представлено несколько погодных циклов, причём периодичность каждого цикла варьируется в зависимости от локации, что обеспечивает разнообразие и естественность смены атмосферных условий.

Освещение также было доработано: в помещениях внесены локальные изменения, а такие источники света, как костры и аномалии, теперь отбрасывают более выразительное и динамичное свечение. Звуковое пространство дополнено новыми амбиент-треками, включая уникальный эмбиент, написанный для наземных локаций «Зова Припяти». Эти изменения в совокупности усиливают погружение, делая знакомые локации более живыми и атмосферными.

Альтернативная ссылка: https://ap-pro.ru/forums/topic/13710-paradox-weather-unit-ix-ray/

## Примечаниe

> [!WARNING]
>
> Поддерживается только на __IX-Ray Platform__!
> Только для DirectX 11

## Рекомендации

1. Установите «Тень Чернобыля», «Чистое небо» или «Зов Припяти».
2. Установите сборку IX-Ray для выбранной игры с поддержкой платформенных аддонов и погоды формата ЗП.
3. Распакуйте архив в папку игры, сохранив все четыре модуля в `ixr_addons/ixray-paradox-weather-unit/`. При обновлении замените старую папку аддона целиком, чтобы убрать устаревшие переопределения.

## Модули

| Папка | Игра | Содержимое |
| --- | --- | --- |
| `ixray-pwu-base` | Все три | Общие погодные циклы, текстуры неба, звуки окружения и настройки рендера |
| `ixray-pwu-soc` | Тень Чернобыля | Динамическая погода на наземных локациях и менеджер со штатным форматом сохранений |
| `ixray-pwu-cs` | Чистое небо | Региональная погода, вступление на Болотах и местные звуки окружения |
| `ixray-pwu-cop` | Зов Припяти | Региональная погода, музыка локаций, эффекты и профиль выброса Paradox |

IX-Ray загружает общий модуль и автоматически выбирает модуль для нужной игры. В ТЧ и ЧН сохраняются штатные выбросы. Перед использованием Paradox отключите другие погодные аддоны, включая SWTC.

## Контрибьюторы

- `OSWALD-bit`
- `Drombeys`

## Лицензия

Содержимое этого репозитория лицензировано в соответствии с условиями лицензии __CC BY-NC-SA 4.0__, если не указано иное. Подробности см. в файле [здесь](./LICENSE.txt)

