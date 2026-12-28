# 🧠 PolyBot — journal d'apprentissage

Règle d'or : **un seul changement à la fois**, testé sur au moins 200 paris avant de conclure.
Le bot ajoute ici un bilan chiffré chaque lundi. Toi, tu écris la leçon en une phrase.

## Règles actuelles

- Entrée entre 10 et 2 min avant la fin d'une fenêtre de 15 min.
- Pari seulement si l'avantage du modèle dépasse 6 points, frais compris.
- Pas de pari ±30 min autour des annonces de `calendar.txt`.
- Pause du jour à -3 $, arrêt définitif sous 1 $.

## Ce qui marche

- _(à remplir)_

## Résultats du 1er backtest (19/11/2026, 7 jours, 1 344 marchés BTC/ETH)

- **Règle de résolution** : moyenne de la dernière minute ≥ moyenne de la minute avant le début
  (95,8 % de concordance avec Coinbase). La moyenne des 15 min ne colle qu'à 84 %. → modèle `close`.
- **Frais réels** : parts × 0,07 × p × (1-p), soit ~3,5 % du montant misé à 50 ¢.
- **Piège évité** : l'historique de prix Polymarket a ~45 s de retard. Sans correction, le backtest affichait
  +40 à +99 % de rendement, un gain fictif.
- **À information égale** : résultats instables selon le moment d'entrée (de −20 % à +40 %),
  sur 50 à 150 paris seulement. **Aucun avantage prouvé.** Le seul vrai test : la simulation en direct
  (le bot lit le carnet d'ordres réel), sur 200+ paris.

## 2e backtest (24/11/2026, 14 jours, 2 688 marchés) — `data/backtest-2026-11-24.md`

- Règle de résolution confirmée (96 % de concordance).
- Réglage actuel (entrée 5 min, avantage ≥ 0,06) : +3,5 % sur 616 paris, bat le hasard 91 % du temps → **non significatif**.
- Le modèle est trop optimiste (annonce 35 %, réalité 19 %). Piste : réduire sa confiance avant de tester autre chose.
- Avec 10 $ et 5 parts minimum : seulement 6 paris possibles, capital final 3,47 $.
- Le verdict automatique du backtest était trop indulgent (meilleur de 16 essais) → corrigé.

## Ce qui ne marche pas

- _(à remplir)_

## Tests en cours

| Date | Changement testé | Paris | Résultat | Décision |
|---|---|---|---|---|

## Bilans hebdomadaires

## Simulation 100 $ (24/11/2026, 14 jours, règles du bot : 2 $/pari, min 5 parts, pause à −10 $/jour)

- PolyBot actuel : 100 $ → 245,83 $ (252 paris, 36 % gagnés, pire creux −35,56 $). L'essentiel du gain vient de 2 jours (15–16/11).
- Paris au hasard aux mêmes moments : médiane 106 $, mais de 19 $ à 204 $ selon la chance → énorme variabilité.
- Toujours le favori : 100 $ → 56,59 $.
- Lecture : résultat encourageant mais fragile (porté par quelques paris « longshot » gagnants). À confirmer en simulation en direct.

### Semaine 2026-W49 (bilan automatique)

- Paris réglés : 61 — réussite 33 %
- Gain net : -18.82 $ — ROI -13.5 % par dollar misé
- Capital : 81.18 $
  - BTC : 28 paris, -8.86 $
  - ETH : 33 paris, -9.96 $
  - Côté Up : 30 paris, réussite 37 %
  - Côté Down : 31 paris, réussite 29 %
- Leçon de la semaine : _à compléter (une seule règle, un seul changement testé)_

### Semaine 2026-W50 (bilan automatique)

- Paris réglés : 100 — réussite 36 %
- Gain net : -2.93 $ — ROI -1.3 % par dollar misé
- Capital : 78.25 $
  - BTC : 48 paris, +12.53 $
  - ETH : 52 paris, -15.46 $
  - Côté Up : 54 paris, réussite 39 %
  - Côté Down : 46 paris, réussite 33 %
- Leçon de la semaine : _à compléter (une seule règle, un seul changement testé)_

### Semaine 2026-W51 (bilan automatique)

- Paris réglés : 104 — réussite 38 %
- Gain net : -12.88 $ — ROI -5.4 % par dollar misé
- Capital : 65.38 $
  - BTC : 52 paris, +4.93 $
  - ETH : 52 paris, -17.81 $
  - Côté Up : 55 paris, réussite 44 %
  - Côté Down : 49 paris, réussite 33 %
- Leçon de la semaine : _à compléter (une seule règle, un seul changement testé)_

### Semaine 2026-W52 (bilan automatique)

- Paris réglés : 99 — réussite 33 %
- Gain net : -29.30 $ — ROI -13.7 % par dollar misé
- Capital : 36.08 $
  - BTC : 45 paris, -9.06 $
  - ETH : 54 paris, -20.24 $
  - Côté Up : 46 paris, réussite 37 %
  - Côté Down : 53 paris, réussite 30 %
- Leçon de la semaine : _à compléter (une seule règle, un seul changement testé)_

### Semaine 2026-W53 (bilan automatique)

- Paris réglés : 108 — réussite 34 %
- Gain net : -16.69 $ — ROI -7.3 % par dollar misé
- Capital : 19.39 $
  - BTC : 57 paris, +12.75 $
  - ETH : 51 paris, -29.44 $
  - Côté Up : 65 paris, réussite 26 %
  - Côté Down : 43 paris, réussite 47 %
- Leçon de la semaine : _à compléter (une seule règle, un seul changement testé)_
