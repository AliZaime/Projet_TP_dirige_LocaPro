# Rapport · Projet TP dirigé LocaPro

**Étudiant :** Ali ZAIME

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations confirmées sur 50 demandes pour 10 unités. La table large a 82,1 % de cases vides sur 18 colonnes d’attributs. Pour trois critères, les temps médians sont de 4,567 ms en table large et de 7,325 ms en EAV, avec trois jointures en EAV. | La table large réserve des colonnes à des attributs qui concernent seulement certains équipements. Dans la requête EAV, chaque critère d’attribut ajoute une jointure. | MongoDB permet de stocker chaque fiche dans un document dont les attributs varient selon le type de matériel. PostgreSQL reste utilisé pour les réservations et le stock. |
| 2 | MongoDB | Pour 10 unités, la location naïve confirme 35 demandes et la location atomique en confirme 10. Dans le test fourni, le p95 passe de 0,618 ms avec un client à 1,999 ms avec 16 clients, pour 14 938 lectures par seconde à ce dernier palier. | Relire en boucle les mêmes fiches augmente le travail côté MongoDB et allonge la latence sous forte charge. | Redis peut servir en mémoire les fiches fréquemment relues et gérer l’expiration des paniers temporaires. MongoDB conserve le catalogue de référence. |
| 3 | Redis | À 16 clients, le cache atteint 25 179 lectures/s avec un p95 de 1,131 ms, contre 15 853 lectures/s et 1,824 ms depuis MongoDB. Sur 50 000 vues, Redis utilise environ 38 octets par événement. À 30 millions de vues par jour, cela représente environ 413 Go pour un an. | Le cache peut servir un tarif périmé jusqu’à l’expiration de la fiche. La projection de l’historique dépasse largement les 8 Go de mémoire indiqués par Redis sur ce poste. | Cassandra permet de conserver l’historique sur disque et de le répartir et de le répliquer entre plusieurs nœuds. Redis reste adapté au panier, au cache et au classement. |
| 4 | Cassandra | 2 818 écritures par seconde et 1,965 ms en médiane pour les dernières consultations d’un client. Pendant la panne, `ONE` et `QUORUM` répondent, tandis que `ALL` échoue. | La table par client sert une lecture ciblée. La recherche par équipement est refusée sans `ALLOW FILTERING` ou sans une table adaptée. | Neo4j permet de parcourir les relations entre clients et équipements pour produire des recommandations. |
| 5 | Neo4j | À deux sauts, les médianes sont de 5,980 ms en Cypher et 60,488 ms en SQL. À trois sauts, elles sont de 45,525 ms et 1 378,159 ms. | Le graphe permet de suivre les liens de location. Le filtre sur le mot « ponceuse » laisse de côté 337 équipements adaptés à la terrasse dont le nom ne contient pas ce mot. | La recherche vectorielle permet de rapprocher les fiches de l’intention exprimée dans la requête. |
| 6 | pgvector | Le meilleur rappel@10 mesuré est de 0,833 avec `ef_search = 320`. Sur les requêtes d’intention du jeu fourni, le MRR passe de 0,62 par mots à 0,77 par sens et 0,88 en fusion. | HNSW peut manquer des voisins. Une référence exacte est surtout un identifiant à retrouver par égalité. | On conserve les recherches par mots et par sens, puis on combine les classements. L’assemblage doit ensuite maintenir les données dérivées lors d’une location. |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

Les mesures de l’étape 1 ont été réalisées sous Ubuntu dans WSL2 sur Windows, avec un Intel Core i7-11800H et environ 7,6 Gio accessibles au moteur Docker. Docker Desktop, JupyterLab et le navigateur étaient utilisés pendant les mesures. Les recherches passent par une seule connexion PostgreSQL. Le test de réservation lance 50 clients simultanément.

## Expériences

### Étape 1 · Recherche en entité-attribut-valeur

J’ai gardé le même catalogue et le même filtre de prix, puis ajouté les critères d’attribut un par un. Les temps sont les médianes de 50 exécutions par requête.

| Critères EAV | Critère ajouté | Temps médian (ms) | Équipements trouvés |
| ---: | --- | ---: | ---: |
| 1 | Type perceuse | 9,334 | 1 019 |
| 2 | Sans fil | 8,071 | 720 |
| 3 | Tension minimale de la batterie | 10,219 | 527 |
| 4 | Percussion | 4,685 | 120 |

Le temps augmente quand on ajoute le filtre sur la tension, alors que le nombre de résultats diminue. Avec la percussion, la requête renvoie beaucoup moins d’équipements et sa médiane baisse. Chaque jointure ajoute une opération, tandis qu’un filtre plus sélectif peut réduire le nombre de lignes à traiter et à renvoyer. Le temps dépend donc aussi de la sélectivité des critères et du plan d’exécution.

### Étape 2 · Lectures MongoDB sous charge

Dans le même environnement WSL2, chaque client lit les mêmes fiches populaires en boucle avec son propre processus et sa propre connexion. Chaque palier dure 3 secondes.

| Clients simultanés | Débit (lectures/s) | Médiane (ms) | p95 (ms) |
| ---: | ---: | ---: | ---: |
| 1 | 2 158 | 0,444 | 0,620 |
| 2 | 4 346 | 0,451 | 0,571 |
| 4 | 7 150 | 0,542 | 0,718 |
| 8 | 11 281 | 0,666 | 0,983 |
| 16 | 15 731 | 0,891 | 1,796 |
| 32 | 9 245 | 2,387 | 9,370 |

Le double du p95 de référence vaut 1,240 ms. Le premier palier testé qui l’atteint est celui de 16 clients. À 32 clients, le débit total recule et le p95 monte fortement. La capacité de servir des lectures concurrentes est saturée sur ce poste pour cette charge. Le test mesure cette saturation de bout en bout, avec les processus clients, le passage par Docker et le serveur MongoDB sur la même machine.

### Étape 3 · Expiration du cache des tarifs

Pour chaque durée, j’ai chargé la même fiche en cache, changé son tarif dans MongoDB puis relu la fiche à intervalles réguliers. La durée mesurée va de la mise à jour dans MongoDB à la première lecture du tarif réduit. Elle inclut donc l’attente entre deux lectures et le temps des appels aux bases.

| Expiration du cache (s) | Ancien tarif visible (s) |
| ---: | ---: |
| 2 | 2,07 |
| 5 | 5,05 |
| 10 | 10,05 |
| 30 | 31,69 |

Je choisirais 5 secondes pour les tarifs. Dans cet essai, l’ancien prix est resté visible environ 5 secondes. Ce réglage laisse davantage de temps pour réutiliser une fiche qu’une expiration de 2 secondes, tout en répercutant les changements plus vite qu’avec les durées de 10 ou 30 secondes.

### Étape 4 · Recherche par équipement dans Cassandra

J’ai chargé le même flux dans une seconde table, avec `equipement_id` comme clé de partition. Pour l’équipement 7, les deux requêtes ont retrouvé la même consultation. La médiane est de **2,021 ms** avec la partition dédiée et de **37,792 ms** avec `ALLOW FILTERING` dans cette série. La table dédiée permet une lecture ciblée au prix d’une copie des événements sur disque et d’une écriture dans chaque table. Les deux tables doivent rester synchronisées.

### Étape 5 · Popularité et temps de recommandation

J’ai classé les équipements selon le nombre de clients distincts qui les ont loués. Pour le cas peu loué, j’ai retenu un équipement pour lequel la requête produit des recommandations. Les deux requêtes à deux sauts donnent les mêmes classements et les mêmes comptages pour les deux équipements.

| Équipement | Clients distincts | Médiane Cypher (ms) | Médiane SQL (ms) |
| ---: | ---: | ---: | ---: |
| 18 180 | 27 | 5,736 | 56,078 |
| 4 | 1 | 5,191 | 84,025 |

Cypher est plus rapide dans les deux cas. Sur ces équipements, le plus loué prend légèrement plus de temps en Cypher et moins de temps en SQL. Le nombre de clients du premier équipement ne suffit donc pas à prévoir le temps total. Le nombre d’autres locations à parcourir et le plan de jointure comptent aussi.

### Étape 6 · Trois requêtes personnelles

J’ai encodé les requêtes avec le même modèle que les fiches du TP. Le notebook donne les cinq premières fiches de chaque méthode, dans la limite des résultats disponibles.

| Requête | Mots, pertinents | Sens, pertinents | Fusion, pertinents |
| --- | ---: | ---: | ---: |
| « visseuse » | 5 | 0 | 3 |
| « nettoyer des dalles extérieures encrassées » | 0 | 0 | 0 |
| « NF-508 » | 1 | 0 | 1 |

Pour « visseuse », les mots ramènent notamment la Visseuse Tellam RK-674. Le sens propose surtout des débroussailleuses et la fusion mélange les deux listes. Pour les dalles, les mots ne renvoient aucune fiche et le sens comme la fusion proposent surtout des aspirateurs eau et poussière. J’ai considéré comme pertinents les équipements de nettoyage portant le thème terrasse. Dans cet exemple précis, aucune méthode n’en retrouve dans les premiers résultats, même si la fusion obtient le meilleur MRR sur le jeu d’intentions fourni. La référence NF-508 est retrouvée en tête par les mots et par la fusion.

## Questions de l'étape 4

- **Avec trois répliques**, les couples `(R, W)` qui vérifient `R + W > 3` sont `(1,3)`, `(2,2)`, `(2,3)`, `(3,1)`, `(3,2)` et `(3,3)`. Au moins une réplique ayant confirmé la dernière écriture réussie participe à la lecture. Le couple `(2,2)` permet aussi de lire et d’écrire avec deux répliques disponibles.
- **Pendant la panne**, `QUORUM` a obtenu les deux réponses requises et `ONE` la seule réponse requise. `ALL` a échoué car il exige trois réponses.
- **Pour recommander d’autres équipements**, une table de locations par équipement fournit les clients qui l’ont loué. Une table de locations par client donne leurs autres locations. L’application regroupe les résultats, retire l’équipement de départ et classe les autres selon le nombre de clients qui les ont loués.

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
