# ChargingScreen v2.0.1 — Екран при зареждане / Full-Screen Offline Charging Indicator

[![GitHub Downloads](https://img.shields.io/github/downloads/bobiminchev-ops/ChargingScreen/total?style=for-the-badge&logo=github&logoColor=white&label=DOWNLOADS&color=2ea44f)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)



> **В помощ на възрастните хора, борещи се със затруднено зрение, неработещи кабели и зарядни.**
> *Helping elderly people who struggle with impaired vision, faulty charging cables, and unreliable chargers.*

[![Изтегли за телефон APK](https://img.shields.io/badge/ИЗТЕГЛИ_ЗА_ТЕЛЕФОН-ChargingScreen.apk-2ea44f?style=for-the-badge&logo=android&logoColor=white&labelColor=238636)](https://github.com/bobiminchev-ops/ChargingScreen/raw/main/ChargingScreen.apk)

-----------------------------------
[![Download APK for Phone](https://img.shields.io/badge/DIRECT_DOWNLOAD_PHONE-ChargingScreen.apk-2ea44f?style=for-the-badge&logo=android&logoColor=white&labelColor=238636)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest/download/ChargingScreen.apk)

-----------------------------------
[![Всички версии и код](https://img.shields.io/badge/RELEASES_%26_SOURCE-v2.0.1_ZIP-0969da?style=for-the-badge&logo=github&logoColor=white&labelColor=24292f)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)

[![Download Latest APK](https://img.shields.io/badge/DOWNLOAD_LATEST-v2.0.1_ANDROID_APK-2ea44f?style=for-the-badge&logo=android&logoColor=white&labelColor=238636)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25128351.svg)](https://doi.org/10.5281/zenodo.25128351)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84)
![Mode](https://img.shields.io/badge/Mode-100%25_Offline-brightgreen)
![Privacy](https://img.shields.io/badge/Ads_%26_Root-None-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**Български:** Създадено в помощ на възрастните хора, които трудно виждат дребната иконка за батерията или често попадат на хлабави кабели и дефектни зарядни. **ChargingScreen** е 100% офлайн Android приложение без реклами и без нужда от root права, което се включва автоматично при подаване на ток и показва огромен, кристално ясен индикатор за зареждането (с вградена защита срещу прегряване). Така с един поглед веднага става ясно дали телефонът наистина се зарежда.

**English:** Built to assist elderly users who struggle with impaired vision and faulty cables or chargers. **ChargingScreen** is a 100% offline, ad-free, no-root Android utility that automatically launches the moment power is connected, displaying an unmistakable, high-contrast full-screen battery charging percentage indicator with overheating protection — confirming at a single glance that the phone is actually charging.

---

## Бърза инсталация на телефон / Quick APK Installation

1. **Изтегляне / Download:** Натиснете зеления бутон горе или отворете секция **[Releases (Latest)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)** и изтеглете **`ChargingScreen.apk`** директно на телефона.
2. **Инсталиране / Install:** Отворете изтегления `.apk` файл и потвърдете инсталацията.
   > **Важно / Note:** Тъй като пакетът е подписан със сертификат *Android Debug* и се разпространява извън Google Play, при инсталиране Android / Play Protect ще поиска еднократно разрешение за **„Инсталиране на приложения от неизвестни източници“** (*Install unknown apps*).
3. **Настройка за автоматично стартиране (Huawei / Android):** При първо пускане разрешете работата във фонов режим и изключете автоматичното заспиване на приложението в настройките на батерията, за да се появява екранът безотказно при всяко включване на кабела.

---

## Основни компоненти на проекта / Project Structure

| Компонент / Component | Описание / Description |
| :--- | :--- |
| `MonitorService.java` / `RestartReceiver.java` | Фоново следене за включване на зарядното и автоматично възстановяване след рестарт. |
| `ChargeActivity.java` / `ChargeDream.java` | Пълноекранен режим при зареждане и поддръжка на Android Screen Saver (Daydream). |
| `BatteryView.java` / `BatteryState.java` | Голяма визуализация на процента, графика (`charging_art.png`) и контрол на температурата на батерията. |
| `BUILD.bat` / `BUILD.ps1` | Автоматично компилиране на `.apk` пакета с един клик под Windows. |
| `TEST.bat` / `TEST.ps1` | Бързо инсталиране и тестване на свързан Android телефон. |

---

## Компилиране от изходния код (по желание) / One-Click Build from Source

Изтеглете **`ChargingScreen_v2.0.1_OneClick.zip`** от секция **[Releases (Latest)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)**, разархивирайте папката `ChargingScreen_OneClick` и стартирайте **`BUILD.bat`** (или **`TEST.bat`** при свързан телефон през USB).

---

## Автор и лиценз / Author & License

* **Author:** Boris G. Minchev (`GTBM Labs`) | ORCID: `0009-0006-5773-6651`
* **License:** MIT License
