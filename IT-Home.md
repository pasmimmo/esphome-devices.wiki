# Monorepo ESPHome Devices

> **[English](Home)** | **Italiano** | **[Wiki](https://github.com/pasmimmo/esphome-devices/wiki)**

Monorepo unificata **ESPHome** contenente firmware modulari e standalone per dispositivi smart home integrati con **Home Assistant**, con pacchetti condivisi per rete e diagnostica, generazione automatica dei file standalone, ADR ingegneristici e documentazione bilingue (EN + IT).

---

## Catalogo Dispositivi

| Dispositivo | Hardware | Funzionalità Principali | Documentazione |
| :--- | :--- | :--- | :--- |
| **Pellet Level Monitor**<br>(`pellet-level`) | Wemos D1 Mini (`ESP8266`) + `VL53L0X` ToF | Filtro anti-polvere a doppio stadio (`median` + `SMA`), taratura live su Flash, stima kg residui, isteresi riserva, rilevamento guasto ottico | [Italiano](IT-Pellet-Level) · [English](Pellet-Level) · [Standalone](https://github.com/pasmimmo/esphome-devices/blob/main/devices/pellet-level/pellet-level-standalone.yaml) |
| **Smart Display**<br>(`smart-display`) | `SP-ESP32-S3-1.28-BOX` (`ESP32-S3` + `GC9A01A` + `CST816D` + `ES8311`) | UI circolare LVGL 9 @ 80 MHz SPI, caroselli circolari notifiche e widget (8 slot), voce `okay_nabu` Assist/Gemini, speaker TTS, meteo live, Bluetooth Proxy passivo | [Italiano](IT-Smart-Display) · [English](Smart-Display) · [Standalone](https://github.com/pasmimmo/esphome-devices/blob/main/devices/smart-display/smart-display-standalone.yaml) |

---

## Struttura del Repository

* `common/packages/`: configurazioni ESPHome condivise (`base-network.yaml`, `diagnostics.yaml`).
* `devices/<dispositivo>/`: configurazione modulare, versione standalone auto-generata, esempi Home Assistant, asset e documentazione.
* `docs/it/` e `docs/en/`: guide per sviluppo locale e onboarding nuovi dispositivi.
* `.dev-tools/`: generatore `sync_standalone.py`, script di verifica locale `check.ps1` e test `pytest`.

---

## Approfondimenti in Italiano

* [Guida Sviluppo Locale (`uv`, Python 3.12, ESPHome, `check.ps1`)](IT-Development-Setup)
