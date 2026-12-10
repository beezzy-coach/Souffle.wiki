# Matériel — Souffle

## 1. Composants (≈ 40 €)

| Composant | Rôle | Prix indicatif |
|---|---|---|
| ESP32 DevKitC (ou équivalent) | microcontrôleur Wi-Fi | 8 € |
| Plantower PMS5003 + câble | particules PM1 / PM2.5 / PM10 | 18 € |
| Sensirion SHT31 (module) | température, humidité | 5 € |
| Alimentation USB 5 V 1 A | énergie (le PMS5003 a besoin de 5 V) | 5 € |
| Boîtier ventilé, abri en coupelles | protection pluie / soleil | 5 € |

## 2. Câblage

| Capteur | Broche capteur | Broche ESP32 |
|---|---|---|
| PMS5003 | VCC | 5V (VIN) |
| PMS5003 | GND | GND |
| PMS5003 | TX | GPIO 16 (RX2) |
| PMS5003 | RX | GPIO 17 (TX2) |
| SHT31 | VIN | 3V3 |
| SHT31 | GND | GND |
| SHT31 | SDA | GPIO 21 |
| SHT31 | SCL | GPIO 22 |

PMS5003 : liaison série 9600 bauds, 8N1, une trame de 32 octets par seconde en mode actif. SHT31 : adresse I2C 0x44, commande de mesure 0x2400 (haute répétabilité), lecture de 6 octets.

## 3. Compiler et flasher (SOU-019)

```bash
# ESP-IDF v5 installé : https://docs.espressif.com/projects/esp-idf/
cd firmware/platform/esp32
idf.py set-target esp32
idf.py menuconfig        # adresse de la passerelle, Wi-Fi (en attendant SOU-049)
idf.py build flash monitor
```

## 4. Installation

- À 1,5 – 3 m du sol, à l'abri de la pluie mais **ventilé** (jamais dans une boîte fermée).
- Loin d'une cheminée, d'une hotte, d'un barbecue ou d'une bouche de VMC.
- Le PMS5003 est sensible au brouillard : la correction R-04 limite le biais, sans l'annuler.

> Guide détaillé avec schémas et photos : SOU-033.
