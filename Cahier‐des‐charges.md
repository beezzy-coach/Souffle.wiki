# Cahier des charges fonctionnel — Souffle

## 1. Contexte

La pollution aux particules fines provoque en France environ 40 000 décès prématurés par an (Santé publique France). Les stations officielles de mesure sont précises mais rares : une agglomération comme Grenoble en compte quelques-unes. Entre deux stations, personne ne sait si sa rue, la cour de l'école ou le parc où l'on court sont plus ou moins exposés.

Des capteurs optiques à quelques dizaines d'euros permettent aujourd'hui à des habitants de mesurer eux-mêmes. Souffle fournit **tout le nécessaire, en open source** : le firmware du capteur, la passerelle qui collecte les mesures d'un quartier, et une carte publique.

### Objectifs

- Mesurer en continu PM1, PM2.5, PM10, température et humidité, avec un matériel bon marché.
- Afficher sur une carte, quartier par quartier, un **indice indicatif** aux couleurs de l'indice ATMO.
- Être **honnête sur les limites** : un capteur citoyen n'est pas une station de référence (règle R-03).
- Fonctionner sans cloud : une association peut héberger la passerelle sur un Raspberry Pi.

## 2. Personas

| Persona | Profil | Besoin principal |
|---|---|---|
| **Nadia, 38 ans, mère de deux enfants** | Habite près d'un grand axe, enfant asthmatique | Savoir quand aérer et quand éviter le parc |
| **Paul, 64 ans, retraité bricoleur** | A monté un capteur sur son balcon | Que son capteur marche sans y toucher, voir ses mesures sur la carte |
| **L'association « Air de quartier »** | Coordonne 30 capteurs bénévoles | Savoir quels capteurs sont en panne, alerter les habitants lors des pics |
| **Mme Leroy, enseignante** | Salle de classe mal ventilée | Mesurer le CO₂ pour savoir quand ouvrir (évolution SOU-037/038) |
| **Contributeur** | Développeur, du débutant au confirmé | Un ticket clair, un environnement qui démarre en une commande, une revue de code bienveillante |

## 3. Périmètre

### Inclus dans le MVP

- Firmware ESP32 : lecture PMS5003 + SHT31, corrections, envoi à la passerelle, file d'attente hors connexion.
- Simulateur de capteurs exécutant le même code que le firmware.
- Passerelle : réception, validation, stockage, API REST, carte web.
- Carte : stations colorées selon l'indice, fiche détaillée, courbe 24 h.

### Hors MVP (évolutions)

- Capteur CO₂ pour l'intérieur (SOU-037, SOU-038).
- Transmission LoRaWAN pour les zones sans Wi-Fi (préparée par SOU-043).
- Application mobile, notifications push.
- Toute **prévision** de pollution : Souffle mesure, il ne prédit pas.

## 4. Exigences fonctionnelles

Les identifiants `F-xx` sont référencés dans le [Backlog](Backlog).

### 4.1 Capteur

| Id | Exigence |
|---|---|
| F-01 | Le capteur mesure toutes les 60 s : PM1, PM2.5, PM10 (µg/m³), température (°C), humidité (%). |
| F-02 | Une lecture dont la somme de contrôle est fausse est ignorée, jamais envoyée. |
| F-03 | Sans réseau, les mesures sont gardées (24 h minimum) puis envoyées dans l'ordre au retour du réseau. |
| F-04 | Le capteur indique son niveau de batterie à chaque mesure. |

### 4.2 Passerelle

| Id | Exigence |
|---|---|
| F-10 | La passerelle accepte uniquement les stations déclarées dans `common/stations.csv` (R-08). |
| F-11 | Toute mesure implausible est rejetée et comptée (R-07). |
| F-12 | L'API expose la liste des stations, leur dernière mesure, leur indice et leur historique 24 h. |

### 4.3 Carte

| Id | Exigence |
|---|---|
| F-20 | Chaque station est un point coloré selon l'indice ; un clic ouvre sa fiche. |
| F-21 | La fiche montre les dernières valeurs, l'heure de mesure et la courbe 24 h. |
| F-22 | Un capteur silencieux depuis plus de 15 min est affiché « hors ligne » (R-09). |
| F-23 | La carte rappelle que l'indice est indicatif et renvoie vers l'indice officiel. |

## 5. Règles métier

| Id | Règle |
|---|---|
| **R-01** | Les seuils de l'indice sont ceux de l'indice ATMO 2021 : PM2.5 → 10 / 20 / 25 / 50 / 75 µg/m³ ; PM10 → 20 / 40 / 50 / 100 / 150 µg/m³. L'indice est la **pire** des deux classes. |
| **R-02** | Couleurs officielles : Bon `#50F0E6`, Moyen `#50CCAA`, Dégradé `#F0E641`, Mauvais `#FF5050`, Très mauvais `#960032`, Extrêmement mauvais `#872181`. |
| **R-03** | L'indice Souffle est **indicatif** : l'indice officiel combine 5 polluants sur une moyenne journalière. Cette mention apparaît sur la carte. |
| **R-04** | Correction d'humidité (au-dessus de 70 % HR) : `PM_corrigé = PM / (1 + (κ / 1,65) / (−1 + 1 / (HR / 100)))`, avec κ = 0,62 (Crilley et al., 2018). HR est bornée à 99 %. |
| **R-05** | Pas d'allocation dynamique dans le cœur du firmware (`firmware/src`) : mémoire prévisible sur microcontrôleur. |
| **R-06** | Batterie < 20 % : intervalle de mesure × 3. Batterie < 5 % : plus d'envoi, le capteur se met en veille. |
| **R-07** | Plages plausibles : particules 0 – 1 000 µg/m³, température −40 – 85 °C, humidité 0 – 100 %, batterie 0 – 100 %, horodatage au plus 5 min dans le futur ; PM1 ≤ PM2.5 ≤ PM10 (± 1 µg/m³). |
| **R-08** | Une mesure d'une station inconnue est ignorée et comptée comme rejet. |
| **R-09** | Une station sans mesure depuis 15 minutes est considérée hors ligne. |
| **R-10** | Vie privée des bénévoles : la position publiée d'un capteur chez un particulier est arrondie à ~100 m ; jamais de nom ni d'adresse dans le dépôt ou l'API. |

## 6. Exigences non fonctionnelles

- **Sobriété** : la passerelle tourne sur un Raspberry Pi ; la carte pèse moins de 200 Ko hors fond de carte.
- **Accessibilité** : RGAA, l'information n'est jamais portée par la couleur seule.
- **Robustesse** : aucune donnée reçue, même malformée, ne doit faire planter le capteur ou la passerelle (SOU-023).
- **Données ouvertes** : les mesures sont publiées sous Licence Ouverte Etalab 2.0.

## 7. Glossaire

| Terme | Définition |
|---|---|
| **PM2.5 / PM10** | Particules de diamètre inférieur à 2,5 / 10 micromètres, en µg/m³. |
| **Indice ATMO** | Indice français de la qualité de l'air, en 6 classes, publié chaque jour par les AASQA. |
| **AASQA** | Association agréée de surveillance de la qualité de l'air (une par région). |
| **PMS5003** | Capteur optique de particules Plantower, liaison série. |
| **SHT31** | Capteur de température et d'humidité Sensirion, bus I2C. |
| **Passerelle** | Programme qui reçoit les mesures des capteurs d'un quartier et sert la carte. |
| **Build hôte** | Compilation du firmware pour un PC, pour le simulateur et les tests. |
