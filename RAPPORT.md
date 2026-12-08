# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations confirmé sur 50 clients pour 10 unités. pour la table large on a 18 colonnes d'attributs avec 82,1 de cases vide avec  6,797 ms en table large contre 10,549 ms pour EAV qui utilise 3 jointures| postgreSQL garantie l'intégrité du stock grace au transactions mais la table large contient beacoup de valeur NULL et EAV rend la recherche plus complexe avec les jointures | MongoDB permet de stocker des equipement aux attributs différents dans des documents flexibles sans avoir les colonnes vides ni des jointures |
| 2 | MongoDB | Pour 10 unités disponibles et 50 clients simultanés, la méthode naïve confirme 38 locations alors que la méthode atomique en confirme seulement 10. Le P95 passe de 2,51 ms avec 1 client à 12,434 ms avec 16 clients. | MongoDB permet de gérer facilement les différents attributs des équipements et d'éviter la surréservation avec une opération atomique. Cependant, le temps de réponse augmente lorsque plusieurs clients consultent les mêmes fiches. | Redis permet de garder les fiches les plus consultées en mémoire afin de réduire le nombre de lectures dans MongoDB et d'améliorer le temps de réponse. |
| 3 | Redis | Avec 16 clients, le P95 passe de 23,387 ms avec MongoDB à 11,68 ms avec Redis. Le débit augmente de 1 884 à 4 206 lectures/s. Un événement occupe environ 38 octets, ce qui représente 413 Go pour un an d'historique. | Redis améliore le temps de réponse grâce au cache, mais les données peuvent rester périmées jusqu'à l'expiration du TTL. De plus, la mémoire disponible ne permet pas de conserver un historique aussi volumineux. | Cassandra permet de stocker un grand nombre d'événements sur disque et de répartir les données sur plusieurs machines. |
| 4 | Cassandra | L'insertion de 100 000 événements donne un débit de 1 310 événements/s. La lecture des dernières consultations d'un client prend 5,926 ms, contre 258,564 ms pour une recherche hors clé avec ALLOW FILTERING. | Cassandra permet de stocker un grand volume de données et de rester disponible malgré la panne d'un nœud avec QUORUM. Cependant, les tables doivent être adaptées aux requêtes et les relations entre différentes entités sont difficiles à exploiter. | Neo4j permet de représenter les relations entre les clients et les équipements afin de faciliter les recommandations. |
| 5 | Neo4j | À deux sauts, le temps médian est de 13,645 ms en Cypher contre 75,774 ms en SQL. À trois sauts, il est de 42,260 ms contre 2 213,135 ms, soit une accélération d'environ 52 fois. | Neo4j facilite les recommandations en parcourant directement les relations. Cependant, la recherche par nom ne comprend pas le sens de la demande : seulement 21 équipements sur 50 sont adaptés à la terrasse et 337 équipements pertinents ne sont pas trouvés par le nom. | La recherche vectorielle permet de rechercher des équipements selon le sens de la demande du client, même si leur nom ne contient pas les mots recherchés. |
| 6 | pgvector | Le réglage ef_search = 320 donne un rappel@10 de 0,758. Pour les requêtes d'intention, le MRR passe de 0,62 avec les mots à 0,77 avec le sens et à 0,88 avec la fusion. Pour les références exactes, le MRR est de 1 avec les mots contre 0 avec le sens. | La recherche vectorielle permet de comprendre le sens des requêtes, mais elle peut perdre les références exactes. La fusion permet de combiner les avantages des deux approches. | Chaque base répond à un besoin différent. Il faut maintenant assembler les différentes bases pour garantir le bon fonctionnement de LocaPro et maintenir la cohérence des données. |
| 7 | Assemblage | Le temps médian d'une location directe est de 51,894 ms contre 45,7 ms pour une location fiable. Pendant la panne du graphe, la location directe provoque 7 erreurs sur 20 et laisse 7 incohérences. La location fiable ne provoque aucune erreur pour le client et élimine les 36 incohérences après le rattrapage des 7 événements en 271,8 ms. | Aucune transaction unique ne couvre les quatre bases. Une panne peut donc provoquer des désaccords temporaires entre elles. | L'architecture finale doit conserver PostgreSQL comme source de vérité et utiliser une boîte d'envoi avec une propagation idempotente pour garantir la cohérence à terme. |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :
Ubuntu sous WSL2, Docker Desktop, 8 processeurs logiques et 7,64 Gio de mémoire disponible pour Docker. Les mesures initialement effectuées sous Windows ont été réexécutées sous WSL2. Les recherches PostgreSQL sont mesurées sur 50 exécutions par configuration.

## Expérience personnelle — Étape 1 : PostgreSQL
Les temps médians obtenus pour 1, 2, 3 et 4 critères en EAV sont respectivement de 7,928 ms, 6,405 ms, 7,928 ms et 4,189 ms. Le temps de recherche n'augmente donc pas systématiquement avec le nombre de critères. Malgré l'ajout de jointures, la sélectivité des conditions et l'optimisation des requêtes peuvent réduire le nombre de lignes à traiter. La principale limite constatée reste la complexité croissante des requêtes EAV.

## Expérience personnelle — Étape 2 : MongoDB

J'ai testé la lecture des fiches avec 1, 2, 4, 8, 16 et 32 clients simultanés. Avec un seul client, le P95 est de 3,182 ms, donc le seuil de doublement est de 6,364 ms. Ce seuil est dépassé à partir de 8 clients, avec un P95 de 13,373 ms.

J'ai également remarqué qu'à 8 clients, le débit diminue de 2 342 à 1 842 lectures par seconde. Avec 32 clients, le débit atteint 4 465 lectures par seconde, mais le P95 augmente jusqu'à 18,871 ms. Cela montre que le système commence à avoir du mal à traiter toutes les demandes simultanées. L'utilisation d'un cache Redis permettrait de réduire cette charge en évitant les lectures répétitives dans MongoDB.

## Expérience personnelle — Étape 3 : Redis

J'ai testé quatre durées de cache : 2, 5, 10 et 30 secondes. Les durées d'affichage du tarif périmé obtenues sont respectivement de 2, 5, 10,1 et 30,1 secondes. Je remarque que plus le TTL est élevé, plus l'ancien tarif reste affiché longtemps.

Pour LocaPro, je choisirais un TTL de 5 secondes pour les fiches contenant les tarifs. Cela permet de limiter la durée d'affichage d'un ancien prix tout en évitant certaines lectures répétitives dans MongoDB. Un TTL de 2 secondes serait plus précis, mais entraînerait davantage de lectures dans MongoDB, tandis qu'un TTL de 30 secondes laisserait les tarifs périmés trop longtemps.

## Expérience personnelle — Étape 4 : Cassandra

J'ai créé une seconde table en utilisant l'identifiant de l'équipement comme clé de partition pour savoir quels clients ont consulté l'équipement 7. Avec ALLOW FILTERING, le temps médian de la requête est de 205,822 ms, alors qu'avec la seconde table, il est de 3,503 ms. La recherche est donc environ 58,76 fois plus rapide, car Cassandra accède directement à la partition de l'équipement.

Cependant, cette solution nécessite de stocker les mêmes données dans deux tables, ce qui augmente l'espace de stockage nécessaire. Chaque nouvelle consultation nécessite également deux écritures au lieu d'une seule.

## Questions de l'étape 4

- Avec N = 3, il faut respecter la condition R + W > 3. Les couples possibles sont donc (1,3), (2,2), (2,3), (3,1), (3,2) et (3,3). Cette condition garantit qu'au moins une copie interrogée en lecture a participé à la dernière écriture confirmée. Le couple (2,2), correspondant à QUORUM en lecture et en écriture, représente un bon compromis entre cohérence et disponibilité.
- Avec trois nœuds, QUORUM nécessite seulement deux réponses, alors que ALL nécessite une réponse des trois nœuds. Lorsqu'un nœud tombe en panne, les deux autres permettent encore de répondre avec QUORUM. En revanche, ALL échoue, car il manque une réponse. J'ai constaté ce comportement lors de mon expérience : ONE et QUORUM continuent de fonctionner, tandis que ALL échoue avec NoHostAvailable.

## Expérience personnelle — Étape 5 : Neo4j

J'ai comparé les performances de Cypher et SQL pour un équipement très loué par 27 clients et un équipement peu loué par un seul client. Pour l'équipement très loué, le temps médian est de 8,754 ms en Cypher contre 75,864 ms en SQL, soit une accélération de 8,67 fois. Pour l'équipement peu loué, il est de 4,708 ms contre 79,409 ms, soit une accélération de 16,87 fois.

Je constate que l'écart entre les deux bases dépend de la popularité dans mon expérience. Neo4j est plus rapide dans les deux cas, mais son avantage est plus important pour l'équipement peu loué, car il a moins de relations à parcourir. De son côté, SQL doit toujours effectuer des jointures, ce qui peut expliquer pourquoi son temps de réponse reste relativement stable.

## Expérience personnelle — Étape 6 : pgvector

J'ai comparé les cinq premiers résultats des trois méthodes de recherche pour trois requêtes personnelles.

Pour la requête « perceuse à percussion », les trois méthodes retournent des perceuses. La recherche par mots donne par exemple la Perceuse Pragon KD-724, tandis que la recherche par le sens propose la Perceuse Selvo EP-829. Les résultats semblent pertinents dans les trois cas, mais les noms seuls ne permettent pas de vérifier lesquelles possèdent réellement la fonction percussion.

Pour la requête d'intention « nettoyer une terrasse encrassée », la recherche par mots ne retourne aucun résultat, alors que le sens et la fusion proposent cinq ponceuses, notamment la Ponceuse Gardi BN-427. Ces deux méthodes permettent donc de trouver des équipements sans correspondance exacte des mots, même si les résultats ne répondent pas forcément parfaitement au besoin de nettoyage.

Enfin, pour la référence exacte « NF-508 », la recherche par mots retrouve directement la Ponceuse Brivio NF-508, tandis que la recherche vectorielle ne la retrouve pas parmi les cinq premiers résultats. La fusion conserve le bon équipement en première position.

Je constate que la recherche par mots est préférable pour les références exactes, tandis que la recherche vectorielle est intéressante pour les intentions. La fusion représente un compromis entre les deux approches.

## Expérience personnelle — Étape 7 : Assemblage

J'ai simulé une panne du graphe pendant 3, 7 puis 15 locations. J'obtiens respectivement 3, 7 et 15 événements en attente dans la boîte d'envoi. Le temps de rattrapage est de 84,1 ms pour 3 événements, 275,5 ms pour 7 événements et 475,6 ms pour 15 événements.

Je constate que plus la panne dure en nombre de locations, plus le nombre d'événements en attente augmente et plus le rattrapage prend du temps. La boîte d'envoi permet de conserver les événements pendant la panne et de les propager lorsque le graphe redevient disponible, sans perdre les réservations validées.

## Questions de l'étape 7

## Questions de l'étape 7

- **Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?**

PostgreSQL est la source de vérité pour les réservations et le stock. Il doit passer en premier pour vérifier que la réservation est possible avant de modifier les autres bases. L'événement est écrit dans la même transaction que la réservation pour garantir que les deux opérations réussissent ou échouent ensemble. Cela évite d'avoir une réservation validée sans événement à propager.

- **Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?**

Avec la location directe, 7 clients sur 20 voient une erreur alors que leurs réservations sont validées dans PostgreSQL. Il reste 7 incohérences. Avec la location fiable, aucun client ne voit d'erreur. Il existe temporairement 36 incohérences et 7 événements en attente, mais après le rattrapage en 271,8 ms, il ne reste aucune incohérence.

- **Qu'est-ce qui rend chaque effet de propager() rejouable ? Que se passerait-il sans cela ?**

Dans Redis, la suppression du cache peut être répétée sans problème et un ensemble conserve les identifiants des réservations déjà comptées pour éviter d'incrémenter plusieurs fois le classement. Dans Cassandra, une écriture avec la même clé primaire remplace la ligne existante. Dans Neo4j, MERGE évite de créer plusieurs fois la même relation. Sans ces mécanismes, le rejeu pourrait créer des doublons et fausser le classement des locations.

- **Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?**

La boîte d'envoi garantit la conservation des événements associés aux réservations validées et permet d'obtenir une cohérence à terme si la propagation finit par réussir. Elle ne garantit pas une cohérence immédiate : une recommandation peut ignorer une location pendant toute la durée de la panne et jusqu'à la fin du rattrapage. Une transaction distribuée avec une validation à deux phases serait plus complexe, nécessiterait la participation de toutes les bases et pourrait bloquer les réservations en cas de panne. De plus, les quatre bases ne proposent pas toutes un protocole de transaction distribuée commun.

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 | Transactions ACID, cohérence forte du stock | 10 réservations confirmées pour 10 unités disponibles et 50 clients simultanés. |
| Catalogue des équipements | MongoDB | 1 | Atomicité au niveau du document | La méthode atomique confirme 10 locations contre 38 avec la méthode naïve. |
| Panier | Redis | 1 | Opérations atomiques et expiration automatique | Les quantités du panier sont correctement conservées avec un TTL de 1 800 secondes. |
| Cache des fiches, équipements les plus loués | Redis | 1 | Cohérence à terme, TTL et invalidation du cache | Avec 16 clients, le P95 passe de 23,387 ms avec MongoDB à 11,68 ms avec Redis. |
| Historique de navigation | Cassandra | 3 | QUORUM en lecture et en écriture | Débit de 1 310 événements/s et maintien de la disponibilité malgré la panne d'un nœud. |
| Recommandations | Neo4j | 1 | Cohérence à terme grâce à la propagation idempotente | À trois sauts, Cypher prend 42,260 ms contre 2 213,135 ms en SQL, soit environ 52 fois plus rapide. |
| Recherche (mots et sens) | PostgreSQL + pgvector | 1 | Recherche textuelle pour les références exactes et recherche vectorielle approchée | Pour les intentions, le MRR atteint 0,88 avec la fusion contre 0,62 avec les mots seuls. |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
Je pense que PostgreSQL pourrait devenir le premier goulot d'étranglement, car toutes les réservations et les modifications du stock passent par cette base. Si beaucoup de clients souhaitent louer le même équipement, les transactions risquent d'attendre les unes après les autres.

La boîte d'envoi pourrait également accumuler un grand nombre d'événements si les locations arrivent plus rapidement que leur propagation. Il faudrait donc améliorer le traitement des événements, répartir la charge et surveiller les temps de réponse des différentes bases.