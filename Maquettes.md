# Maquettes — Souffle

> Maquettes texte, à transformer en vraies maquettes par l'équipe (ticket de votre choix ou SOU-031 pour l'accessibilité).

## 1. Carte (bureau)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ 🌬️ Souffle   La qualité de l'air de mon quartier…      [Comprendre l'indice] │
│ Mis à jour à 14:05                                                           │
├──────────────────────────────────────────────────┬───────────────────────────┤
│                                                  │ ┌───────────────────────┐ │
│        ●(vert)            ●(jaune)               │ │ Grenoble — Gare       │ │
│                 ●(rouge)                         │ │ [ Dégradé ]           │ │
│                                                  │ │ PM2.5 23  │ PM10 38   │ │
│      carte OpenStreetMap                ●        │ │ 8,4 °C    │ 71 %      │ │
│                                                  │ │ ~~~ courbe 24 h ~~~   │ │
│           ●(gris = hors ligne)                   │ └───────────────────────┘ │
│                                                  │ Capteurs   [rechercher…]  │
│                                                  │ ● Place Victor Hugo   4   │
│                                                  │ ● Gare               23   │
│                                                  │ ● Grand Place        31   │
│                                                  │ Légende : ● Bon ● Moyen … │
├──────────────────────────────────────────────────┴───────────────────────────┤
│ Indice indicatif… consultez l'indice officiel de votre AASQA.                │
└──────────────────────────────────────────────────────────────────────────────┘
```

## 2. Carte (mobile, 360 px)

```
┌──────────────────────┐
│ 🌬️ Souffle      [?]  │
├──────────────────────┤
│                      │
│   carte (50 % haut)  │
│      ●    ●          │
├──────────────────────┤
│ [rechercher…]        │
│ ● Place V. Hugo   4  │
│ ● Gare           23  │
└──────────────────────┘
Clic sur un capteur → fiche en panneau glissant depuis le bas, bouton [Fermer].
```

## 3. Comprendre l'indice (SOU-002)

```
┌──────────────────────────────────────────────┐
│ ← Carte          Comprendre l'indice          │
│                                              │
│ ● Bon            PM2.5 ≤ 10    Profitez !    │
│ ● Moyen          ≤ 20          …             │
│ ● Dégradé        ≤ 25          Personnes     │
│                                sensibles :   │
│                                limitez…      │
│ ● Mauvais        ≤ 50          …             │
│ ● Très mauvais   ≤ 75          …             │
│ ● Extr. mauvais  > 75          …             │
│                                              │
│ Pourquoi l'indice Souffle est « indicatif » ?│
└──────────────────────────────────────────────┘
```

## 4. État du réseau (SOU-041)

```
Station              Reçues 24 h   Rejets   Plus long trou   Batterie
GRE-001 Victor Hugo    1 438 / 1 440   0        2 min          92 %
GRE-004 Campus           612 / 1 440  14        9 h ⚠️          18 % ⚠️
```

## Arbre de composants (carte)

```
index.html
├── header (titre, mise à jour, lien indice)
├── #mock-notice
├── #map (Leaflet : circleMarker par station)
└── aside.panel
    ├── #detail (fiche : badge, tuiles, courbe)
    ├── recherche (SOU-026)
    ├── #station-list
    └── légende (SOU-005)
```
