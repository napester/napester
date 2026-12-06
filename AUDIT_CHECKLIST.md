# AUDIT_CHECKLIST.md — Grille d'audit d'un module de trading

Gravité : 🔴 bloquant (résultat invalide) · 🟠 important · 🟡 à surveiller

## 1. Fuite du futur (lookahead)
- 🔴 Un indicateur utilise-t-il la bougie en cours avant sa clôture (`close[0]` au lieu de `close[1]`) ?
- 🔴 `shift(-n)`, `rolling(center=True)`, `.bfill()`, interpolation : présents dans le calcul du signal ?
- 🔴 Les timeframes supérieurs (H4, D1) sont-ils alignés sur la dernière bougie **clôturée** et pas celle en cours ?
- 🔴 Normalisation ou standardisation calculée sur toute la série (au lieu d'une fenêtre passée) ?
- Test : tronquer les données à la date t, recalculer, comparer le signal à t avec le calcul sur la série complète. Ils doivent être identiques.

## 2. Repainting
- 🔴 Pivots, swings, BOS, zones S/R : confirmés avec N bougies de retard, ou connus trop tôt ?
- 🔴 Le profil de volume (VAH/VAL/POC) est-il calculé sur des bougies passées uniquement ?
- 🟠 Une zone peut-elle être redessinée après coup ?

## 3. Simulation des ordres
- 🔴 Entrée au prix de clôture de la bougie du signal (impossible) au lieu de l'ouverture suivante ?
- 🔴 Ordre limite rempli et TP atteint dans la même bougie, compté comme gagnant ?
- 🔴 SL et TP touchés dans la même bougie : lequel est compté en premier ?
- 🟠 Gaps d'ouverture : le SL est-il exécuté au prix du gap ou au prix du SL ?
- 🟠 Le trailing stop utilise-t-il le plus haut de la bougie courante avant l'entrée du stop ?

## 4. Coûts et exécution
- 🔴 Spread, frais, slippage inclus ? Résultat testé avec coûts x2 ?
- 🟠 Les coûts sont-ils réalistes pour MT5 (spread réel du symbole, swap si positions longues) ?
- 🟡 Taille de lot minimale et arrondis respectés ?

## 5. Données
- 🔴 Une seule source de référence ? Les données live viennent-elles de la même source que le backtest ?
- 🟠 Trous, doublons, bougies à volume nul, fuseau horaire (UTC partout) ?
- 🟠 Volume, delta, footprint : calculés à partir de trades réels ou approximés avec des bougies ?
- 🟡 Données figées dans `data/`, avec empreinte (hash) ?

## 6. Statistiques
- 🔴 Paramètres choisis sur la même période que celle qui donne le résultat final ?
- 🔴 Nombre de configurations testées noté ? Correction des essais multiples (Sharpe déflaté, test de permutation) ?
- 🟠 Nombre de trades suffisant (ordre de grandeur : plusieurs centaines pour un avantage faible) ?
- 🟠 Intervalle de confiance de l'espérance : contient-il zéro ?
- 🟠 Résultat dominé par une seule période ou quelques trades ?
- 🟡 Walk-forward : proportion de fenêtres positives, pas seulement la moyenne.

## 7. Parité live / backtest
- 🔴 La fonction de signal est-elle la même dans les deux cas ?
- 🟠 Test de parité : mêmes données en entrée, mêmes signaux en sortie ?
- 🟠 Que se passe-t-il si l'exécution horaire est en retard, manque une bougie ou redémarre ?
- 🟠 Les ordres en attente (Sell Limit) sont-ils annulés quand le signal disparaît ?

## 8. Robustesse
- 🟠 Petite variation des paramètres (±10 à 20 %) : le résultat reste-t-il proche ?
- 🟠 Autres périodes, autres régimes (hausse, baisse, range) : comportement ?
- 🟡 Sensibilité aux coûts et à la latence.

## 9. Sécurité du dépôt
- 🔴 Clés API, tokens, identifiants dans le code ou l'historique git ?
- 🟠 `.env` dans `.gitignore` ? Dépôt privé ?
- 🟠 Outils tiers (routeurs de modèles, API gratuites) : quelles données leur sont envoyées ?

## Format du rapport d'audit (un par module)
1. Verdict : valide / invalide / douteux
2. Liste des problèmes : gravité, fichier:ligne, explication courte, correction proposée
3. Tests à ajouter
4. Ce qui ne peut pas être vérifié avec les données actuelles
