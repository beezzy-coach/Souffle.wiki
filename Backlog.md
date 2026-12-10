# Backlog initial — Souffle

> Chaque ticket existe aussi en **issue GitHub** et sur le **kanban** du projet (onglet *Projects* du dépôt).
> Dans le code, `grep -rn "SOU-0XX" .` montre les endroits où intervenir.

| Niveau | Pour qui | Tickets |
|---|---|---|
| 🟢 Débutant | Premiers pas : une seule couche, peu de fichiers | SOU-001, SOU-002, SOU-003, SOU-004, SOU-005, SOU-006, SOU-007, SOU-025, SOU-026, SOU-027, SOU-028, SOU-029, SOU-030, SOU-032, SOU-033, SOU-051 |
| 🟡 Intermédiaire | Une fonctionnalité complète, souvent sur plusieurs couches | SOU-008, SOU-009, SOU-010, SOU-011, SOU-012, SOU-013, SOU-014, SOU-015, SOU-016, SOU-031, SOU-034, SOU-035, SOU-036, SOU-037, SOU-038, SOU-039, SOU-040, SOU-041, SOU-042, SOU-044, SOU-046, SOU-048 |
| 🔴 Avancé | Performance, sécurité, intégrations, DevOps | SOU-017, SOU-018, SOU-019, SOU-020, SOU-021, SOU-022, SOU-023, SOU-024, SOU-043, SOU-045, SOU-047, SOU-049, SOU-050 |

**Ordre conseillé :** SOU-001 → SOU-016, SOU-012 → SOU-013 → SOU-036, SOU-006 → SOU-019 → SOU-024. Le reste peut se faire en parallèle.

### Dépendances principales

```
SOU-001 (PM10) ──▶ SOU-016 (indice 24 h)
SOU-012 (API historique) ──▶ SOU-013 (courbe) ──▶ SOU-036 (comparer)
      └──▶ SOU-034 (export CSV)
SOU-006 (resynchro trame) ──▶ SOU-019 (ESP32) ──▶ SOU-020 (OTA), SOU-024 (deep sleep), SOU-049 (Wi-Fi)
SOU-037 (driver CO₂) ──▶ SOU-038 (CO₂ sur la carte)
SOU-017 (CI) ──▶ SOU-048 (analyse statique), SOU-045 (images Docker)
SOU-039 (config) ──▶ SOU-035 (webhooks), SOU-047 (Sensor.Community)
```

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

---

## 🟢 Débutant

### [SOU-001] Calculer le sous-indice ATMO des PM10

**Compétences :** `embarqué` `tests & qualité`

**User Story**
> En tant que **habitant**, je veux que l'indice tienne compte des grosses particules (PM10), afin de ne pas sous-estimer la pollution les jours de chantier ou de poussières.

**Critères d'acceptation**
- [ ] `atmo_from_pm10` renvoie la bonne classe pour les seuils 20, 40, 50, 100 et 150 µg/m³ (bornes incluses).
- [ ] Une valeur négative renvoie `ATMO_UNKNOWN`.
- [ ] `atmo_index(5, 60)` renvoie `ATMO_POOR` (le plus mauvais des deux sous-indices).
- [ ] Le test `atmo_pm10_thresholds` n'est plus ignoré (`SKIP`) et passe.

**Fichiers concernés :** `firmware/src/atmo.c`, `firmware/tests/test_firmware.c`
**💡 Indices :** réutilisez `level_from_thresholds`, déjà écrite pour les PM2.5.

---

### [SOU-002] Page « Comprendre l'indice »

**Compétences :** `frontend` `documentation`

**User Story**
> En tant que **habitant**, je veux comprendre ce que signifie chaque couleur et ce que je peux faire, afin d'adapter mes activités (sport, aération).

**Critères d'acceptation**
- [ ] Une page `indice.html` explique les 6 classes, les seuils PM2.5 / PM10 et des conseils simples par classe.
- [ ] La page précise que l'indice Souffle est **indicatif** et renvoie vers l'indice officiel de l'AASQA locale.
- [ ] Un lien « Comprendre l'indice » est présent dans l'en-tête de la carte.
- [ ] Texte relu : phrases courtes, aucun jargon non expliqué.

**Fichiers concernés :** `gateway/web/indice.html` (à créer), `gateway/web/index.html`
**💡 Indices :** maquette : page Maquettes du wiki, écran 3.

---

### [SOU-003] Décoder les paramètres encodés dans l'URL

**Compétences :** `backend`

**User Story**
> En tant que **développeur de l'API**, je veux que `?nom=Saint-Martin-d%27H%C3%A8res` soit compris comme « Saint-Martin-d'Hères », afin que les filtres fonctionnent avec les accents.

**Critères d'acceptation**
- [ ] `%XX` est décodé en octet, `+` en espace, dans les clés et les valeurs.
- [ ] Une séquence invalide (`%G1`, `%` final) est laissée telle quelle, sans planter.
- [ ] Le test `decodes_percent_encoded_query_strings` n'est plus ignoré et passe.

**Fichiers concernés :** `gateway/src/http.cpp`, `gateway/tests/test_gateway.cpp`

---

### [SOU-004] Rejeter les mesures horodatées dans le futur

**Compétences :** `backend` `tests & qualité`

**User Story**
> En tant que **exploitant de la passerelle**, je veux que les mesures d'un capteur à l'horloge déréglée soient refusées, afin de ne pas fausser l'historique.

**Critères d'acceptation**
- [ ] Une mesure dont `ts` dépasse l'heure de la passerelle de plus de 300 s est rejetée avec le motif « horodatage dans le futur ».
- [ ] À 299 s, la mesure est acceptée.
- [ ] Le test `rejects_measurements_from_the_future` n'est plus ignoré et passe.

**Fichiers concernés :** `gateway/src/validation.cpp`
**💡 Indices :** la constante `limits::kMaxClockSkewS` existe déjà.

---

### [SOU-005] Légende des couleurs de l'indice

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **habitant**, je veux une légende des couleurs à côté de la carte, afin de lire la carte sans connaître l'indice par cœur.

**Critères d'acceptation**
- [ ] La légende affiche les 6 classes (pastille de couleur + libellé) et la classe « pas de mesure » en gris.
- [ ] Les couleurs viennent de la constante `ATMO_COLORS` (aucune duplication).
- [ ] Sur mobile, la légende reste lisible sans masquer la carte.

**Fichiers concernés :** `gateway/web/index.html`, `gateway/web/app.js`, `gateway/web/style.css`

---

### [SOU-006] Retrouver une trame PMS5003 dans un flux d'octets

**Compétences :** `embarqué`

**User Story**
> En tant que **développeur firmware**, je veux retrouver le début d'une trame dans les octets reçus de la liaison série, afin de me resynchroniser après une perte d'octets.

**Critères d'acceptation**
- [ ] `pms5003_find_frame` renvoie l'index du premier `0x42` immédiatement suivi de `0x4D`.
- [ ] Elle renvoie -1 si aucun en-tête complet n'est présent (y compris un `0x42` en dernière position).
- [ ] Le test `pms5003_finds_a_frame_in_a_noisy_stream` n'est plus ignoré et passe.

**Fichiers concernés :** `firmware/src/pms5003.c`
**💡 Indices :** pas d'allocation, pas de lecture hors du buffer : testez avec `-DSOUFFLE_SANITIZERS=ON`.

---

### [SOU-007] Rendre la carte utilisable sur mobile

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **habitant sur son téléphone**, je veux consulter la carte sur mon téléphone, afin de vérifier l'air avant de sortir courir.

**Critères d'acceptation**
- [ ] Sous 720 px : la carte occupe le haut de l'écran, la liste passe dessous.
- [ ] La fiche d'une station s'ouvre au-dessus de la liste et se ferme avec un bouton.
- [ ] Aucun défilement horizontal à 360 px.

**Fichiers concernés :** `gateway/web/style.css`, `gateway/web/index.html`
**💡 Indices :** maquette : page Maquettes du wiki, écran 2.

---

### [SOU-025] Afficher l'âge de la dernière mesure

**Compétences :** `frontend`

**User Story**
> En tant que **habitant**, je veux lire « il y a 3 min » plutôt qu'une heure, afin de savoir d'un coup d'œil si la donnée est fraîche.

**Critères d'acceptation**
- [ ] Fonction `formatAge(timestamp, now)` : « à l'instant » (< 1 min), « il y a 5 min », « il y a 2 h », « il y a 3 j ».
- [ ] Utilisée dans la fiche et dans la liste.
- [ ] Tests unitaires de la fonction (cas limites 59 s, 60 s, 59 min, 24 h).

**Fichiers concernés :** `gateway/web/app.js`

---

### [SOU-026] Rechercher un capteur par nom

**Compétences :** `frontend`

**User Story**
> En tant que **habitant**, je veux filtrer la liste des capteurs en tapant un nom de quartier, afin de trouver vite celui de ma rue.

**Critères d'acceptation**
- [ ] Champ de recherche au-dessus de la liste ; filtrage sans tenir compte des accents ni de la casse.
- [ ] Message « Aucun capteur ne correspond » si la liste est vide.
- [ ] La carte n'est pas filtrée (seulement la liste).

**Fichiers concernés :** `gateway/web/index.html`, `gateway/web/app.js`
**💡 Indices :** `String.prototype.normalize("NFD")` pour ignorer les accents.

---

### [SOU-027] Exposer la version de la passerelle

**Compétences :** `backend` `devops`

**User Story**
> En tant que **exploitant de la passerelle**, je veux savoir quelle version tourne, afin de diagnostiquer un problème signalé par un habitant.

**Critères d'acceptation**
- [ ] `GET /health` renvoie aussi `version` (celle de `project()` dans CMake) et `git_sha` quand il est connu.
- [ ] La version vient d'un en-tête généré par CMake (`configure_file`), pas d'une chaîne recopiée à la main.

**Fichiers concernés :** `CMakeLists.txt`, `gateway/src/api.cpp`

---

### [SOU-028] Documenter le protocole ligne v1

**Compétences :** `documentation`

**User Story**
> En tant que **contributeur**, je veux une spécification complète du protocole capteur → passerelle, afin d'écrire un nouveau capteur sans lire le code.

**Critères d'acceptation**
- [ ] La section « Protocole » de la page Architecture du wiki décrit chaque champ (type, unité, plage, obligatoire ou non).
- [ ] Au moins 5 exemples de lignes refusées, avec le motif de rejet attendu.
- [ ] Les exemples sont vérifiés par un test de la passerelle.

**Fichiers concernés :** wiki, page Architecture ; `gateway/tests/test_gateway.cpp`

---

### [SOU-029] Commandes de développement sans Docker

**Compétences :** `devops`

**User Story**
> En tant que **contributeur**, je veux lancer le simulateur, la passerelle et les tests avec une commande courte, afin de démarrer en 5 minutes.

**Critères d'acceptation**
- [ ] Un `Makefile` à la racine avec les cibles `build`, `test`, `run` (passerelle + simulateur), `clean`.
- [ ] `make run` arrête proprement les deux processus avec Ctrl+C.
- [ ] README mis à jour.

**Fichiers concernés :** `Makefile` (à créer), `README.md`

---

### [SOU-030] Formater le code automatiquement

**Compétences :** `tests & qualité`
**Dépend de :** SOU-029

**User Story**
> En tant que **contributeur**, je veux un style de code appliqué automatiquement, afin que les revues portent sur le fond.

**Critères d'acceptation**
- [ ] Fichier `.clang-format` (C et C++) ; tout le code existant est reformaté dans une PR dédiée.
- [ ] Cible `make format` et `make format-check` ; le style est décrit dans CONTRIBUTING.md.

**Fichiers concernés :** `.clang-format` (à créer), `Makefile`
**💡 Indices :** basez-vous sur le style déjà présent : 4 espaces, accolade de fonction à la ligne en C.

---

### [SOU-032] Animer le kanban et la définition de « terminé »

**Compétences :** `gestion de projet`

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définitions de « prêt » et de « terminé » rédigées dans le wiki.
- [ ] Revue du backlog : priorités, dépendances et colonne Backlog à jour.
- [ ] Premier point hebdo publié dans Discussions.

**Fichiers concernés :** wiki, kanban

---

### [SOU-033] Guide de montage du capteur

**Compétences :** `documentation` `embarqué`

**User Story**
> En tant que **bénévole bricoleur**, je veux un guide pas à pas pour assembler un capteur Souffle, afin d'en installer un sur mon balcon.

**Critères d'acceptation**
- [ ] Page « Matériel » du wiki complétée : liste des composants avec prix indicatifs, schéma de câblage, photos ou dessins.
- [ ] Conseils d'installation (hauteur, abri ventilé, loin d'une cheminée ou d'une bouche d'aération).
- [ ] Section « Problèmes fréquents ».

**Fichiers concernés :** wiki, page Matériel

---

### [SOU-051] Cahier de recette de la carte

**Compétences :** `tests & qualité` `analyse fonctionnelle`

**User Story**
> En tant que **équipe**, je veux une liste de vérifications manuelles avant chaque version, afin de ne pas casser l'expérience des habitants.

**Critères d'acceptation**
- [ ] Page wiki « Recette » : 15 scénarios minimum (carte, liste, fiche, passerelle injoignable, mobile…).
- [ ] Chaque scénario : étapes, résultat attendu, navigateur testé.

**Fichiers concernés :** wiki, page Recette (à créer)

---

## 🟡 Intermédiaire

### [SOU-008] Corriger les particules quand l'air est humide

**Compétences :** `embarqué` `data`

**User Story**
> En tant que **habitant**, je veux des valeurs fiables les jours de brouillard, afin de ne pas recevoir de fausses alertes.

**Critères d'acceptation**
- [ ] `souffle_correct_humidity` applique la formule de la règle R-04 au-dessus de 70 % d'humidité.
- [ ] Sous le seuil, la valeur est inchangée ; à 100 % d'humidité, la fonction ne divise pas par zéro (humidité bornée à 99 %).
- [ ] Le test `humidity_correction_lowers_values_in_humid_air` n'est plus ignoré et passe.
- [ ] La règle et ses références sont rappelées dans le commentaire de la fonction.

**Fichiers concernés :** `firmware/src/correction.c`, `firmware/tests/test_firmware.c`
**💡 Indices :** Cahier des charges, règle R-04 (κ-Köhler).

---

### [SOU-009] Signaler les capteurs hors ligne

**Compétences :** `frontend`
**Dépend de :** SOU-025

**User Story**
> En tant que **habitant**, je veux savoir qu'un capteur ne mesure plus, afin de ne pas me fier à une valeur ancienne.

**Critères d'acceptation**
- [ ] Un capteur sans mesure depuis plus de 15 minutes (règle R-09) apparaît en gris sur la carte et dans la liste.
- [ ] Sa fiche affiche « Hors ligne depuis … » et la dernière valeur connue, grisée.
- [ ] Le seuil est une constante nommée.

**Fichiers concernés :** `gateway/web/app.js`, `gateway/web/style.css`

---

### [SOU-010] Détecter les mesures physiquement incohérentes

**Compétences :** `backend` `data`

**User Story**
> En tant que **exploitant de la passerelle**, je veux que les mesures impossibles soient écartées, afin de repérer un capteur en panne.

**Critères d'acceptation**
- [ ] Rejet si PM1 > PM2.5 + 1 ou PM2.5 > PM10 + 1 (µg/m³), avec un motif explicite.
- [ ] Le test `rejects_inconsistent_particle_sizes` n'est plus ignoré et passe.
- [ ] Les rejets sont comptés par station et exposés dans `/api/stations/{id}` (`rejected`).

**Fichiers concernés :** `gateway/src/validation.cpp`, `gateway/src/store.cpp`, `gateway/src/api.cpp`

---

### [SOU-011] Simuler la batterie et le mode économie

**Compétences :** `embarqué`

**User Story**
> En tant que **développeur firmware**, je veux que le simulateur reproduise la décharge de la batterie, afin de tester le mode économie sans matériel.

**Critères d'acceptation**
- [ ] La batterie baisse à chaque mesure (consommation paramétrable) et remonte le jour (panneau solaire simulé, optionnel).
- [ ] Sous 20 %, l'intervalle d'envoi est multiplié par 3 ; sous 5 %, le capteur n'envoie plus (règle R-06).
- [ ] La logique de décision est une fonction pure du cœur firmware, testée unitairement.

**Fichiers concernés :** `firmware/platform/host/main.c`, `firmware/src/power.c` (à créer)

---

### [SOU-012] API : historique d'une station

**Compétences :** `backend` `api & intégration`

**User Story**
> En tant que **développeur front**, je veux récupérer les mesures des dernières heures d'une station, afin d'afficher sa courbe.

**Critères d'acceptation**
- [ ] `GET /api/stations/{id}/history?hours=6` renvoie `{"station": …, "measurements": […]}` triées par date.
- [ ] `hours` entre 1 et 24 (24 par défaut) ; sinon 400. Station inconnue : 404.
- [ ] Le test `api_returns_station_history` n'est plus ignoré et passe.

**Fichiers concernés :** `gateway/src/api.cpp`
**💡 Indices :** `Store::history` existe déjà.

---

### [SOU-013] Courbe PM2.5 des dernières 24 h

**Compétences :** `frontend` `data`
**Dépend de :** SOU-012

**User Story**
> En tant que **habitant**, je veux voir l'évolution de la pollution dans la journée, afin de choisir le meilleur moment pour aérer.

**Critères d'acceptation**
- [ ] La fiche d'une station affiche une courbe PM2.5 sur 24 h, avec les bandes de couleur de l'indice en fond.
- [ ] Infobulle au survol : heure et valeur.
- [ ] Graphique dessiné en SVG ou `<canvas>`, sans bibliothèque lourde (< 30 Ko).

**Fichiers concernés :** `gateway/web/app.js`, `gateway/web/chart.js` (à créer)

---

### [SOU-014] Simuler les coupures Wi-Fi sans perdre de mesures

**Compétences :** `embarqué` `tests & qualité`

**User Story**
> En tant que **développeur firmware**, je veux vérifier qu'aucune mesure n'est perdue quand la connexion tombe, afin de garantir la continuité des données.

**Critères d'acceptation**
- [ ] Variable `SOUFFLE_OUTAGE_RATE` : probabilité qu'un envoi échoue (coupure simulée de durée aléatoire).
- [ ] Les mesures en attente sont renvoyées **dans l'ordre** au retour de la connexion (aujourd'hui, une mesure qui échoue est remise en fin de file : à corriger).
- [ ] Test : 1 h de coupure simulée → 0 mesure perdue tant que la file n'est pas pleine ; ensuite, `dropped` est exact.

**Fichiers concernés :** `firmware/platform/host/main.c`, `firmware/src/ringbuf.c`
**💡 Indices :** ajoutez `souffle_ringbuf_peek` pour n'enlever une mesure qu'après un envoi réussi.

---

### [SOU-015] Conserver les mesures dans SQLite

**Compétences :** `backend` `base de données`

**User Story**
> En tant que **exploitant de la passerelle**, je veux que l'historique survive à un redémarrage de la passerelle, afin de ne pas perdre les données de la journée.

**Critères d'acceptation**
- [ ] Les mesures acceptées sont écrites dans un fichier SQLite (`SOUFFLE_DB_PATH`), en transactions groupées.
- [ ] Au démarrage, l'historique des dernières 24 h est rechargé en mémoire.
- [ ] Purge automatique des mesures de plus de 30 jours (paramètre).
- [ ] Le schéma est documenté dans la page Architecture.

**Fichiers concernés :** `gateway/src/store.cpp`, `gateway/src/database.cpp` (à créer), `gateway/CMakeLists.txt`
**💡 Indices :** dépendance système `libsqlite3-dev` ; ajoutez-la au Dockerfile.

---

### [SOU-016] Indice journalier officiel (moyenne sur 24 h)

**Compétences :** `data` `backend`
**Dépend de :** SOU-001

**User Story**
> En tant que **habitant**, je veux un indice calculé comme l'indice officiel, sur la moyenne de la journée, afin de le comparer à celui de ma région.

**Critères d'acceptation**
- [ ] Moyenne glissante 24 h des PM2.5 et PM10 par station.
- [ ] `/api/stations` renvoie `atmo` (instantané) **et** `atmo_daily` (moyenne 24 h, null si moins de 18 h de données).
- [ ] La carte propose un sélecteur « Maintenant / Sur 24 h ».

**Fichiers concernés :** `gateway/src/api.cpp`, `gateway/src/store.cpp`, `gateway/web/app.js`

---

### [SOU-031] Accessibilité de la carte (RGAA)

**Compétences :** `ux/ui` `frontend`

**User Story**
> En tant que **habitant malvoyant**, je veux utiliser Souffle au clavier et avec un lecteur d'écran, afin d'accéder à la même information que tout le monde.

**Critères d'acceptation**
- [ ] La liste permet d'atteindre toutes les stations au clavier ; le focus est visible.
- [ ] L'information n'est jamais portée par la couleur seule (libellé de classe toujours présent).
- [ ] Contrastes conformes (4,5:1) pour le texte des badges ; audit Lighthouse accessibilité ≥ 95.

**Fichiers concernés :** `gateway/web/*`

---

### [SOU-034] Export CSV de l'historique

**Compétences :** `backend` `data`
**Dépend de :** SOU-012

**User Story**
> En tant que **chercheur ou association**, je veux télécharger les mesures d'une station, afin de les analyser dans un tableur.

**Critères d'acceptation**
- [ ] `GET /api/stations/{id}/history.csv?hours=24` renvoie un CSV (séparateur `;`, décimale `,` pour Excel FR, en-tête).
- [ ] Bouton « Télécharger les données » dans la fiche.
- [ ] Licence ouverte des données rappelée en commentaire du fichier.

**Fichiers concernés :** `gateway/src/api.cpp`, `gateway/web/app.js`

---

### [SOU-035] Alertes par webhook

**Compétences :** `backend` `api & intégration`
**Dépend de :** SOU-039

**User Story**
> En tant que **association de quartier**, je veux être prévenue quand un capteur passe en « Mauvais », afin d'informer les habitants.

**Critères d'acceptation**
- [ ] Liste de webhooks configurable (URL + seuil) ; appel HTTP POST JSON quand une station franchit le seuil à la hausse.
- [ ] Pas plus d'une alerte par station et par heure (anti-rafale).
- [ ] Les échecs d'appel sont journalisés, sans bloquer la réception UDP.

**Fichiers concernés :** `gateway/src/alerts.cpp` (à créer)
**💡 Indices :** faites les appels dans un thread dédié avec une file d'attente.

---

### [SOU-036] Comparer deux stations

**Compétences :** `frontend` `data`
**Dépend de :** SOU-013

**User Story**
> En tant que **habitant**, je veux superposer les courbes de deux stations, afin de voir si ma rue est plus polluée que le parc voisin.

**Critères d'acceptation**
- [ ] Bouton « Comparer avec… » dans la fiche ; deux courbes de couleurs différentes, avec légende.
- [ ] Fonctionne aussi avec le clavier.

**Fichiers concernés :** `gateway/web/app.js`, `gateway/web/chart.js`

---

### [SOU-037] Driver du capteur CO₂ SCD40

**Compétences :** `embarqué`

**User Story**
> En tant que **développeur firmware**, je veux lire un capteur de CO₂ Sensirion SCD40, afin de proposer une version « intérieur » du capteur (écoles, salles).

**Critères d'acceptation**
- [ ] Module `scd40.c` : décodage de la lecture (CO₂, température, humidité) avec vérification des 3 CRC.
- [ ] Fabrication de fausses lectures dans `sim_sensors.c` et tests unitaires (dont un CRC faux).
- [ ] Documentation des commandes I2C utiles dans la page Matériel.

**Fichiers concernés :** `firmware/src/scd40.c` (à créer), `firmware/include/souffle/scd40.h` (à créer)
**💡 Indices :** même CRC-8 que le SHT31 : factorisez `sht31_crc8` dans un module `crc.c`.

---

### [SOU-038] Transporter le CO₂ jusqu'à la carte

**Compétences :** `backend` `embarqué` `frontend`
**Dépend de :** SOU-037

**User Story**
> En tant que **enseignant**, je veux voir le CO₂ de ma salle de classe, afin de savoir quand ouvrir les fenêtres.

**Critères d'acceptation**
- [ ] Champ optionnel `co2=` dans le protocole v1 (les capteurs sans CO₂ ne l'envoient pas).
- [ ] La passerelle le valide (400 – 10 000 ppm) et l'API le renvoie (`null` sinon).
- [ ] La fiche affiche le CO₂ avec un code couleur (< 800 vert, 800–1 500 orange, > 1 500 rouge).

**Fichiers concernés :** `firmware/src/payload.c`, `gateway/src/measurement.cpp`, `gateway/src/validation.cpp`, `gateway/web/app.js`

---

### [SOU-039] Fichier de configuration de la passerelle

**Compétences :** `backend`

**User Story**
> En tant que **exploitant de la passerelle**, je veux configurer la passerelle dans un fichier commenté, afin de ne pas gérer dix variables d'environnement.

**Critères d'acceptation**
- [ ] Fichier INI (`souffle.ini`) : ports, chemins, seuils ; les variables d'environnement restent prioritaires.
- [ ] Valeurs invalides → message clair et arrêt au démarrage.
- [ ] Fichier d'exemple commenté dans le dépôt.

**Fichiers concernés :** `gateway/src/config.cpp` (à créer), `gateway/src/main.cpp`

---

### [SOU-040] Journalisation structurée

**Compétences :** `backend` `devops`

**User Story**
> En tant que **exploitant de la passerelle**, je veux des journaux lisibles et filtrables, afin de diagnostiquer un capteur qui envoie des données fausses.

**Critères d'acceptation**
- [ ] Niveaux `debug`, `info`, `warn`, `error` ; niveau choisi par configuration.
- [ ] Format JSON optionnel (une ligne par événement) pour les outils de supervision.
- [ ] Les `std::cout` / `std::cerr` actuels passent tous par le logger.

**Fichiers concernés :** `gateway/src/log.cpp` (à créer), tout `gateway/src/`

---

### [SOU-041] Qualité des données par station

**Compétences :** `data` `backend`
**Dépend de :** SOU-010

**User Story**
> En tant que **coordinateur du réseau**, je veux connaître la fiabilité de chaque capteur, afin de savoir lequel réparer en priorité.

**Critères d'acceptation**
- [ ] Par station : taux de mesures reçues sur 24 h (attendu : 1 / min), nombre de rejets par motif, plus long trou.
- [ ] Route `GET /api/stations/{id}/quality` ; page « État du réseau » listant les stations à surveiller.

**Fichiers concernés :** `gateway/src/quality.cpp` (à créer), `gateway/web/reseau.html` (à créer)

---

### [SOU-042] Regrouper les capteurs à faible zoom

**Compétences :** `géomatique` `frontend`

**User Story**
> En tant que **habitant**, je veux une carte lisible quand il y a beaucoup de capteurs, afin de ne pas voir une bouillie de points.

**Critères d'acceptation**
- [ ] Sous le zoom 12, les capteurs proches sont regroupés ; le groupe prend la couleur de la pire classe.
- [ ] Le nombre de capteurs du groupe est affiché ; un clic zoome sur le groupe.
- [ ] Testé avec 300 stations fictives.

**Fichiers concernés :** `gateway/web/app.js`
**💡 Indices :** Leaflet.markercluster, ou un regroupement par grille fait maison.

---

### [SOU-044] Test de bout en bout simulateur → API

**Compétences :** `tests & qualité`

**User Story**
> En tant que **équipe**, je veux un test automatique qui lance la passerelle et le simulateur, afin de détecter une régression du protocole.

**Critères d'acceptation**
- [ ] Script lancé par `ctest` : démarre la passerelle sur des ports libres, envoie une salve avec `SOUFFLE_ONCE=1`, interroge `/api/stations`.
- [ ] Vérifie que les 6 stations ont une mesure et un indice ; arrête proprement la passerelle.

**Fichiers concernés :** `tests/e2e.sh` (à créer), `CMakeLists.txt`

---

### [SOU-046] Installer la passerelle sur un Raspberry Pi

**Compétences :** `devops` `documentation`

**User Story**
> En tant que **association de quartier**, je veux un guide pour faire tourner la passerelle sur un Raspberry Pi, afin d'héberger le réseau du quartier nous-mêmes.

**Critères d'acceptation**
- [ ] Service systemd fourni (redémarrage automatique, utilisateur dédié sans droits root).
- [ ] Page wiki « Installer la passerelle » : installation, mise à jour, sauvegarde des données.

**Fichiers concernés :** `deploy/souffle-gateway.service` (à créer), wiki

---

### [SOU-048] Analyse statique sans avertissement

**Compétences :** `tests & qualité`
**Dépend de :** SOU-017

**User Story**
> En tant que **équipe**, je veux que les erreurs courantes du C et du C++ soient détectées avant la revue, afin de gagner du temps en relecture.

**Critères d'acceptation**
- [ ] `clang-tidy` (configuration `.clang-tidy`) et `cppcheck` passent sans avertissement sur tout le code.
- [ ] Les règles désactivées sont justifiées en commentaire.
- [ ] Intégré à la CI.

**Fichiers concernés :** `.clang-tidy` (à créer), `.github/workflows/ci.yml`

---

## 🔴 Avancé

### [SOU-017] Intégration continue GitHub Actions

**Compétences :** `devops` `tests & qualité`

**User Story**
> En tant que **équipe**, je veux que chaque Pull Request soit compilée et testée automatiquement, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] Workflow `ci.yml` : build CMake + `ctest` sous GCC **et** Clang, avec et sans sanitizers (matrice).
- [ ] Le build échoue au moindre avertissement (`-Werror` en CI uniquement).
- [ ] Le statut est requis pour fusionner une PR (règle de protection de `main`, à demander aux mainteneurs).

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)

---

### [SOU-018] Serveur HTTP concurrent

**Compétences :** `backend` `architecture`

**User Story**
> En tant que **exploitant de la passerelle**, je veux que la carte reste rapide quand des centaines d'habitants la consultent en même temps, afin de tenir un pic de pollution médiatisé.

**Critères d'acceptation**
- [ ] Pool de threads de taille configurable ; une requête lente ne bloque plus les autres.
- [ ] Garde-fous : délai maximal de lecture, taille maximale de requête, nombre maximal de connexions.
- [ ] Test de charge documenté (`wrk` ou `hey`) : objectif 500 requêtes/s sur `/api/stations` sur un Raspberry Pi 4.

**Fichiers concernés :** `gateway/src/server.cpp`

---

### [SOU-019] Porter le firmware sur ESP32

**Compétences :** `embarqué`
**Dépend de :** SOU-006

**User Story**
> En tant que **bénévole qui monte un capteur**, je veux que le capteur réel envoie ses mesures comme le simulateur, afin d'installer le premier capteur sur un balcon.

**Critères d'acceptation**
- [ ] Lecture du PMS5003 (UART) et du SHT31 (I2C) avec les drivers existants du cœur firmware.
- [ ] Connexion Wi-Fi et envoi UDP vers la passerelle (adresse configurable par `menuconfig`).
- [ ] Mesure toutes les 60 s ; LED d'état ; le code spécifique ESP32 reste dans `platform/esp32`.
- [ ] Procédure de compilation et de flashage dans la page Matériel.

**Fichiers concernés :** `firmware/platform/esp32/main/main.c`
**💡 Indices :** ESP-IDF v5 ; voir la page Matériel pour le câblage.

---

### [SOU-020] Mises à jour à distance signées (OTA)

**Compétences :** `embarqué` `cybersécurité`
**Dépend de :** SOU-019

**User Story**
> En tant que **coordinateur du réseau**, je veux mettre à jour tous les capteurs sans aller sur chaque balcon, afin de corriger un bug rapidement.

**Critères d'acceptation**
- [ ] Le capteur vérifie régulièrement une URL de version ; télécharge et installe la nouvelle image sur la partition OTA.
- [ ] Image signée : un firmware non signé ou altéré est refusé.
- [ ] Retour automatique à l'ancienne version si la nouvelle ne démarre pas (rollback).

**Fichiers concernés :** `firmware/platform/esp32/main/ota.c` (à créer)

---

### [SOU-021] Authentifier les capteurs (HMAC)

**Compétences :** `cybersécurité` `embarqué` `backend`

**User Story**
> En tant que **coordinateur du réseau**, je veux que personne ne puisse envoyer de fausses mesures au nom d'un capteur, afin que la carte reste digne de confiance.

**Critères d'acceptation**
- [ ] Chaque station a une clé secrète ; la ligne porte un champ `sig=` (HMAC-SHA256 tronqué) calculé sur le reste de la ligne.
- [ ] La passerelle rejette les signatures absentes ou fausses, et les rejeux (horodatage déjà vu).
- [ ] Clés hors du dépôt ; procédure de rotation documentée.

**Fichiers concernés :** `firmware/src/payload.c`, `gateway/src/server.cpp`, `gateway/src/validation.cpp`

---

### [SOU-022] Passer au protocole MQTT

**Compétences :** `api & intégration` `embarqué` `architecture`

**User Story**
> En tant que **coordinateur du réseau**, je veux que les capteurs publient en MQTT, afin de brancher facilement d'autres outils (Home Assistant, Node-RED).

**Critères d'acceptation**
- [ ] Un broker Mosquitto dans `docker-compose.yml` ; topic `souffle/<station>/measurement`, QoS 1.
- [ ] La passerelle s'abonne en plus de l'UDP (les deux transports coexistent pendant la migration).
- [ ] Choix et compromis consignés dans une page wiki « Décisions d'architecture ».

**Fichiers concernés :** `gateway/src/mqtt.cpp` (à créer), `docker-compose.yml`

---

### [SOU-023] Fuzzer les décodeurs

**Compétences :** `tests & qualité` `cybersécurité`

**User Story**
> En tant que **équipe**, je veux que des données reçues malformées ne fassent jamais planter la passerelle ni le capteur, afin d'éviter une faille.

**Critères d'acceptation**
- [ ] Cibles libFuzzer pour `pms5003_parse`, `sht31_parse`, `parse_line` et `http::parse_request`.
- [ ] Corpus initial dans le dépôt ; 10 minutes de fuzzing sans plantage sous ASan/UBSan.
- [ ] Chaque bug trouvé devient un test unitaire.

**Fichiers concernés :** `fuzz/` (à créer)

---

### [SOU-024] Économiser la batterie (deep sleep)

**Compétences :** `embarqué`
**Dépend de :** SOU-019

**User Story**
> En tant que **bénévole qui monte un capteur**, je veux un capteur qui tient des semaines sur batterie, afin de l'installer là où il n'y a pas de prise.

**Critères d'acceptation**
- [ ] Cycle : réveil, préchauffage du PMS5003 (30 s), mesure, envoi, deep sleep.
- [ ] Budget énergétique mesuré et documenté (mAh par jour) ; objectif ≥ 3 semaines sur 2 × 18650.
- [ ] La file de mesures non envoyées survit au deep sleep (mémoire RTC).

**Fichiers concernés :** `firmware/platform/esp32/main/`

---

### [SOU-043] Protocole binaire compact (v2)

**Compétences :** `embarqué` `architecture`

**User Story**
> En tant que **coordinateur du réseau**, je veux des messages plus courts, afin de passer un jour en LoRaWAN où chaque octet compte.

**Critères d'acceptation**
- [ ] Encodage CBOR (ou format binaire documenté) ≤ 24 octets par mesure.
- [ ] La passerelle accepte v1 et v2 ; tests de compatibilité.
- [ ] Comparatif taille / lisibilité dans le wiki.

**Fichiers concernés :** `firmware/src/payload.c`, `gateway/src/measurement.cpp`

---

### [SOU-045] Images Docker multi-architecture

**Compétences :** `devops` `cloud`
**Dépend de :** SOU-017

**User Story**
> En tant que **association de quartier**, je veux une image prête à l'emploi pour Raspberry Pi comme pour un serveur, afin d'installer la passerelle en une commande.

**Critères d'acceptation**
- [ ] Build `linux/amd64` et `linux/arm64` (buildx) publié sur GitHub Container Registry à chaque tag.
- [ ] Image finale minimale (< 50 Mo), utilisateur non root, `HEALTHCHECK` sur `/health`.

**Fichiers concernés :** `Dockerfile`, `.github/workflows/release.yml` (à créer)

---

### [SOU-047] Partager les mesures avec Sensor.Community

**Compétences :** `api & intégration`
**Dépend de :** SOU-039

**User Story**
> En tant que **habitant**, je veux que mes mesures alimentent aussi la carte européenne Sensor.Community, afin de contribuer à la science citoyenne.

**Critères d'acceptation**
- [ ] Envoi optionnel, par station, au format de l'API de Sensor.Community (avec l'accord explicite du propriétaire du capteur).
- [ ] File d'attente et nouvel essai en cas d'échec ; jamais de blocage de la réception.
- [ ] Conditions d'utilisation résumées dans le wiki.

**Fichiers concernés :** `gateway/src/export_sensor_community.cpp` (à créer)

---

### [SOU-049] Configuration Wi-Fi sans recompiler

**Compétences :** `embarqué` `cybersécurité`
**Dépend de :** SOU-019

**User Story**
> En tant que **bénévole qui monte un capteur**, je veux saisir le Wi-Fi de ma box depuis mon téléphone, afin de mettre le capteur en service sans ordinateur.

**Critères d'acceptation**
- [ ] Au premier démarrage, le capteur crée un point d'accès avec une page de configuration (réseau, mot de passe, passerelle).
- [ ] Les identifiants sont stockés chiffrés (NVS) ; bouton de réinitialisation.
- [ ] Le point d'accès se coupe après configuration.

**Fichiers concernés :** `firmware/platform/esp32/main/provisioning.c` (à créer)

---

### [SOU-050] Étalonner Souffle face à une station officielle

**Compétences :** `data` `analyse fonctionnelle`
**Dépend de :** SOU-008

**User Story**
> En tant que **coordinateur du réseau**, je veux comparer nos capteurs à une station de référence, afin de publier une correction scientifique et honnête.

**Critères d'acceptation**
- [ ] Protocole d'étude rédigé : capteur placé près d'une station officielle pendant 4 semaines.
- [ ] Notebook ou script : régression entre les deux séries, erreur avant / après correction.
- [ ] Conclusions et limites publiées dans le wiki ; coefficients proposés pour R-04.

**Fichiers concernés :** `analysis/` (à créer), wiki
**💡 Indices :** données officielles en open data auprès des AASQA (ex. Atmo Auvergne-Rhône-Alpes).

---
