# Recette sur une instance de test

Utiliser des entités simulées, avec un délai de 1 minute. Partir d’un état inactif. Effacer l’alerte et réinitialiser les entités entre deux essais. Vérifier la trace de chaque automatisation.

| Essai | Résultat attendu |
|---|---|
| Portail ouvert 30 s puis fermé | Aucune alerte à 70 s |
| Portail ouvert 70 s | Une alerte horodatée |
| Fenêtre ouverte, puis mode froid après 40 s | Alerte environ 100 s après l’ouverture |
| Mode dry, puis ouverture 70 s | Une alerte |
| Fenêtre ouverte avec mode heat | Aucune alerte |
| Filtration active 40 s, arrêt 5 s, marche 40 s | Aucune alerte à 85 s |
| Filtration active 70 s | Une alerte |
| Contact indisponible au milieu du délai | Délai interrompu |
| Deux cycles complets sans effacer le premier rappel | Une seule carte actualisée par automatisation |
| Rechargement pendant le délai | Vérifier la perte du délai et tester un nouveau cycle |

À consigner pour chaque essai — date, version Core, modèle, résultat obtenu, trace expurgée et anomalie éventuelle. Aucun de ces essais en instance n’est encore validé.
