# Rapport · Projet TP dirigé LocaPro

**Étudiant :** Ali ZAIME

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 réservations confirmées sur 50 demandes pour 10 unités. La table large a 82,1 % de cases vides sur 18 colonnes d’attributs. Pour trois critères, les temps médians sont de 4,567 ms en table large et de 7,325 ms en EAV, avec trois jointures en EAV. | La table large réserve des colonnes à des attributs qui concernent seulement certains équipements. Dans la requête EAV, chaque critère d’attribut ajoute une jointure. | MongoDB permet de stocker chaque fiche dans un document dont les attributs varient selon le type de matériel. PostgreSQL reste utilisé pour les réservations et le stock. |
| 2 | MongoDB | | | |
| 3 | Redis | | | |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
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
