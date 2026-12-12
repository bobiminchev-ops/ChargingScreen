# ChargingScreen v2.0.1 — Full-Screen Offline Charging Indicator

[![Download Latest APK](https://img.shields.io/badge/DOWNLOAD_LATEST-v2.0.1_ANDROID_APK-2ea44f?style=for-the-badge&logo=android&logoColor=white&labelColor=238636)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84)
![Mode](https://img.shields.io/badge/Mode-100%25_Offline-brightgreen)
![Privacy](https://img.shields.io/badge/Ads_%26_Root-None-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**Български:** 100% офлайн Android приложение без реклами и без нужда от root права, което се стартира автоматично при включване на кабела за зареждане и показва голям, ясен пълноекранен индикатор за процента на батерията със защита срещу прегряване. Проектирано е да бъде максимално четливо (включително за възрастни хора) и работи надеждно на Huawei и стандартни Android смартфони.

**English:** 100% offline, ad-free, no-root Android utility that automatically launches when a charging cable is plugged in, displaying a large, high-visibility full-screen battery charging percentage indicator with overheating protection. Designed for effortless readability (ideal for elderly users) and reliable operation on Huawei and standard Android smartphones.

---

## Бърза инсталация на телефон / Quick APK Installation

1. **Изтегляне / Download:** Натиснете зеления бутон горе или отворете секция **[Releases (Latest)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)** и изтеглете **`ChargingScreen.apk`** директно на телефона.
2. **Инсталиране / Install:** Отворете изтегления `.apk` файл и потвърдете инсталацията.
   > **Важно / Note:** Тъй като пакетът е подписан със сертификат *Android Debug* и се разпространява извън Google Play, при инсталиране Android / Play Protect ще поиска еднократно разрешение за **„Инсталиране на приложения от неизвестни източници“** (*Install unknown apps*).
3. **Настройка на батерията (Huawei / Android):** При първо стартиране разрешете работата във фонов режим (и изключете автоматичното заспиване на приложението в настройките за батерията на Huawei), за да се включва екранът автоматично при всяко поставяне на зарядното.

---

## Основни компоненти на проекта / Project Structure

| Компонент / Component | Описание / Description |
| :--- | :--- |
| `MonitorService.java` / `RestartReceiver.java` | Фоново следене за включване на зарядното и автоматично възстановяване след рестарт. |
| `ChargeActivity.java` / `ChargeDream.java` | Пълноекранен режим при зареждане и поддръжка на Android Screen Saver (Daydream). |
| `BatteryView.java` / `BatteryState.java` | Визуализация на процента, графиката (`charging_art.png`) и контрол на състоянието/температурата на батерията. |
| `BUILD.bat` / `BUILD.ps1` | Автоматично компилиране на `.apk` пакета с един клик под Windows. |
| `TEST.bat` / `TEST.ps1` | Бързо инсталиране и тестване на свързан Android телефон. |

---

## Компилиране от изходния код (по желание) / One-Click Build from Source

Изтеглете **`ChargingScreen_v2.0.1_OneClick.zip`** от секция **[Releases (Latest)](https://github.com/bobiminchev-ops/ChargingScreen/releases/latest)**, разархивирайте папката `ChargingScreen_OneClick` и стартирайте **`BUILD.bat`** (или **`TEST.bat`** при свързан телефон през USB).

---

## Автор и лиценз / Author & License

* **Author:** Boris G. Minchev (`GTBM Labs`) | ORCID: `0009-0006-5773-6651`
* **License:** MIT License
