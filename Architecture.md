# Architecture technique — Souffle

## 1. Vue d'ensemble

```
 ┌──────────────── capteur (ESP32) ────────────────┐
 │ PMS5003 ─UART─┐                                  │
 │ SHT31 ──I2C───┼─▶ drivers ─▶ corrections ─▶ file ─┼──UDP──┐
 └───────────────┴──────────────────────────────────┘       │
 ┌──────────── simulateur (build hôte) ─────────────┐       │   ┌──────── passerelle C++ ────────┐
 │ faux capteurs ─▶ MÊMES drivers, corrections, file ┼──UDP──┼─▶ │ réception ─▶ validation ─▶ Store │
 └───────────────────────────────────────────────────┘       │   │                            │     │
                                                                 │  API HTTP ◀────────────────┘     │
                                                                 └─────┬──────────────────────────┘
                                                                       │ GET /api/stations
                                                                 carte web (Leaflet)
```

Principe clé : **le code du firmware est le même partout.** `firmware/src` est du C portable, sans accès au matériel ; seul `firmware/platform/<cible>` change (ESP32 ou PC). Tout ce qui est dans `firmware/src` est donc testable sur un ordinateur.

## 2. Arborescence

```
common/stations.csv            stations déclarées (id, nom, latitude, longitude)
firmware/
  include/souffle/*.h          API publique du cœur firmware
  src/                         C portable : pms5003, sht31, atmo, correction, ringbuf, payload
  platform/host/               simulateur (main.c) et faux capteurs (sim_sensors.c)
  platform/esp32/              projet ESP-IDF (SOU-019)
  tests/                       minitest.h + tests unitaires du cœur
gateway/
  src/measurement.*            décodage du protocole ligne
  src/validation.*             règles R-07
  src/store.*                  stockage en mémoire, thread-safe
  src/http.*, server.*         serveur HTTP minimal et écoute UDP
  src/api.*                    routes REST
  web/                         carte (HTML, CSS, JS) + mock-data.json
  tests/                       tests unitaires de la passerelle
```

## 3. Protocole capteur → passerelle (v1)

Une mesure = un datagramme UDP (port 7070) contenant une ligne ASCII :

```
SOUFFLE/1 id=GRE-001 ts=1765360800 pm1=4.0 pm25=7.5 pm10=12.0 t=8.4 rh=71.0 bat=92
```

| Champ | Type | Unité | Plage (R-07) |
|---|---|---|---|
| `id` | texte, 31 car. max | — | station déclarée |
| `ts` | entier | secondes Unix UTC | ≤ maintenant + 300 s |
| `pm1`, `pm25`, `pm10` | décimal (point) | µg/m³ | 0 – 1 000 |
| `t` | décimal | °C | −40 – 85 |
| `rh` | décimal | % | 0 – 100 |
| `bat` | entier | % | 0 – 100 |

Une ligne mal formée ou implausible est rejetée et comptée (`/health` → `rejected`). Spécification complète : SOU-028.

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | état, uptime, mesures acceptées / rejetées |
| GET | `/api/stations` | toutes les stations, dernière mesure et indice |
| GET | `/api/stations/{id}` | une station |
| GET | `/api/stations/{id}/history?hours=24` | historique (SOU-012) |
| GET | `/` et fichiers | la carte (`gateway/web`) |

Exemple de réponse `/api/stations` :

```json
[{"id": "GRE-001", "name": "Grenoble — Place Victor Hugo", "latitude": 45.1885, "longitude": 5.7245,
  "received": 42,
  "latest": {"timestamp": 1765360800, "pm1": 4.0, "pm25": 7.5, "pm10": 12.0,
             "temperature": 8.4, "humidity": 71.0, "battery": 92},
  "atmo": {"level": 1, "label": "Bon"}}]
```

## 5. Threads de la passerelle

- **Thread UDP** : reçoit, décode, valide, écrit dans le `Store`.
- **Thread principal** : serveur HTTP, lit le `Store`.
- Le `Store` protège ses données par un `std::mutex` ; les compteurs de `/health` sont des `std::atomic`.
- Arrêt propre sur `SIGINT` / `SIGTERM` (attente max 500 ms).

## 6. Configuration

| Variable | Défaut | Rôle |
|---|---|---|
| `SOUFFLE_UDP_PORT` | 7070 | port de réception des capteurs |
| `SOUFFLE_HTTP_PORT` | 8080 | carte et API |
| `SOUFFLE_STATIONS_FILE` | `common/stations.csv` | stations déclarées |
| `SOUFFLE_WEB_DIR` | `gateway/web` | fichiers de la carte |
| `SOUFFLE_GATEWAY_HOST` / `_PORT` | 127.0.0.1 / 7070 | (simulateur) adresse de la passerelle |
| `SOUFFLE_INTERVAL_S` | 5 | (simulateur) secondes entre deux salves |
| `SOUFFLE_TIME_FACTOR` | 60 | (simulateur) accélération de la journée simulée |
| `SOUFFLE_ONCE` | — | (simulateur) une seule salve puis arrêt |

## 7. Tests

- `firmware/tests/test_firmware.c` et `gateway/tests/test_gateway.cpp`, lancés par `ctest`.
- `minitest.h` : micro-framework sans dépendance. `SKIP("SOU-0XX")` marque le test d'un ticket pas encore fait.
- Option `-DSOUFFLE_SANITIZERS=ON` : AddressSanitizer + UndefinedBehaviorSanitizer.
