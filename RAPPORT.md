# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations confirmé sur 50 clients pour 10 unités. pour la table large on a 18 colonnes d'attributs avec 82,1 de cases vide avec  6,797 ms en table large contre 10,549 ms pour EAV qui utilise 3 jointures| postgreSQL garantie l'intégrité du stock grace au transactions mais la table large contient beacoup de valeur NULL et EAV rend la recherche plus complexe avec les jointures | MongoDB permet de stocker des equipement aux attributs différents dans des documents flexibles sans avoir les colonnes vides ni des jointures |
| 2 | MongoDB | Pour 10 unités disponibles et 50 clients simultanés, la méthode naïve confirme 38 locations alors que la méthode atomique en confirme seulement 10. Le P95 passe de 2,51 ms avec 1 client à 12,434 ms avec 16 clients. | MongoDB permet de gérer facilement les différents attributs des équipements et d'éviter la surréservation avec une opération atomique. Cependant, le temps de réponse augmente lorsque plusieurs clients consultent les mêmes fiches. | Redis permet de garder les fiches les plus consultées en mémoire afin de réduire le nombre de lectures dans MongoDB et d'améliorer le temps de réponse. |
| 3 | Redis | | | |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :
Ubuntu sous WSL2, Docker Desktop, 8 processeurs logiques et 7,64 Gio de mémoire disponible pour Docker. Les mesures initialement effectuées sous Windows ont été réexécutées sous WSL2. Les recherches PostgreSQL sont mesurées sur 50 exécutions par configuration.

## Expérience personnelle — Étape 1 : PostgreSQL
Les temps médians obtenus pour 1, 2, 3 et 4 critères en EAV sont respectivement de 7,928 ms, 6,405 ms, 7,928 ms et 4,189 ms. Le temps de recherche n'augmente donc pas systématiquement avec le nombre de critères. Malgré l'ajout de jointures, la sélectivité des conditions et l'optimisation des requêtes peuvent réduire le nombre de lignes à traiter. La principale limite constatée reste la complexité croissante des requêtes EAV.

## Expérience personnelle — Étape 2 : MongoDB

J'ai testé la lecture des fiches avec 1, 2, 4, 8, 16 et 32 clients simultanés. Avec un seul client, le P95 est de 3,182 ms, donc le seuil de doublement est de 6,364 ms. Ce seuil est dépassé à partir de 8 clients, avec un P95 de 13,373 ms.

J'ai également remarqué qu'à 8 clients, le débit diminue de 2 342 à 1 842 lectures par seconde. Avec 32 clients, le débit atteint 4 465 lectures par seconde, mais le P95 augmente jusqu'à 18,871 ms. Cela montre que le système commence à avoir du mal à traiter toutes les demandes simultanées. L'utilisation d'un cache Redis permettrait de réduire cette charge en évitant les lectures répétitives dans MongoDB.

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
