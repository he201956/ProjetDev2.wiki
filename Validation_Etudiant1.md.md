# Validation individuelle

---

## Nom de l'étudiant
Victor Somers

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?*
*Les avez-vous relues, complétées et corrigées ?*
*(Contenu et qualité suffisants.)*

J'ai rédigé l'intégralité du cahier des charges (contexte, objectifs, périmètre, fonctionnalités, contraintes techniques, données, livrables, critères de validation) sur base de la discussion menée avec le chatbot client. Le document a été relu et complété au fil de l'avancement du projet (ex. ajout des User Stories 3.2/3.3 pour la modification et la suppression d'abonnés, initialement sous-implémentées).

[Cahier des charges](https://github.com/he201956/ProjetDev2/blob/main/docs/cahierDesCharges.md)

---

## Concevoir et modéliser une solution sur base d'un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*
*(Contenu et qualité suffisants.)*

J'ai conçu l'ensemble du diagramme de classes : `Parking`, `Etage`, `Place`, `Vehicule`, `Abonne`, `Historique`, `Passage`, `Tarification`, `ParkingService`, avec leurs attributs, méthodes et cardinalités.

[Diagramme UML](https://github.com/he201956/ProjetDev2/blob/main/docs/diagrammeUml.pdf)

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*

Classes métier définies et instanciées : `Parking`, `Etage`, `Place`, `Vehicule`, `Abonne`, `Historique`, `Passage`, avec relations entre elles (un `Parking` contient des `Etage`, qui contiennent des `Place`, etc.).

[`src/models/`](https://github.com/he201956/ProjetDev2/tree/main/src/models)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*

`Abonne.reduction` (getter/setter avec validation 0 ≤ valeur ≤ 1) et `Place.vehicule` (getter/setter).

[`src/models/abonne.py`](https://github.com/he201956/ProjetDev2/blob/main/src/models/abonne.py) · [`src/models/place.py`](https://github.com/he201956/ProjetDev2/blob/main/src/models/place.py)

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*

Listes (`etages`, `places`, `abonnes`, `passages`) et dictionnaires (répartitions statistiques par heure/jour, sérialisation JSON).

[`src/models/parking.py`](https://github.com/he201956/ProjetDev2/blob/main/src/models/parking.py)

### 6. Séance 2 — Exception
*Définir votre propre exception, l'utiliser à bon escient, la lancer et l'attraper.*

Trois exceptions personnalisées : `PlaqueInvalideException`, `PlaceIndisponibleException`, `VehiculeIntrouvableException`, levées dans `Parking.enregistrer_entree` / `enregistrer_sortie` et interceptées dans la CLI et la GUI pour afficher un message d'erreur clair sans planter l'application.

[`src/exceptions/parking_exceptions.py`](https://github.com/he201956/ProjetDev2/blob/main/src/exceptions/parking_exceptions.py)

### 7. Séance 2 — Avancé
*Utilisation d'au moins trois fonctionnalités parmi : expressions régulières, filtres et maps, fonctions lambda, générateurs (hors property), décorateurs.*

- **Expressions régulières** : validation du format de plaque (`PLAQUE_REGEX`) dans `Parking.valider_plaque`.
- **Lambda + map** : calcul de la recette totale (`recette_totale`) via `map(lambda p: p.montant_paye, ...)`.
- **Générateur** : `passages_termines_generator`, qui parcourt paresseusement les passages terminés.

[`src/models/parking.py`](https://github.com/he201956/ProjetDev2/blob/main/src/models/parking.py)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*
*Deux tests unitaires pertinents.*

Spécifications PRE/POST rédigées pour `Parking.enregistrer_entree` et `Parking.enregistrer_sortie` (conditions requises, garanties postérieures, exceptions levées), avec tests couvrant à la fois le cas nominal et les violations de précondition (plaque invalide, place indisponible, véhicule introuvable).

[`src/tests/test_pre_post.py`](https://github.com/he201956/ProjetDev2/blob/main/src/tests/test_pre_post.py)

---

## Comprendre et participer à l'organisation d'un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*
- *en pratique*
- *dans l'organisation*

J'ai réalisé l'ensemble du projet seul, mais j'ai utilisé chatGPT pour l'organisation du planning.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*
- *format de noms de commits*
- *nombre de commits*
- *utilisation de branches*
- *autres éléments pertinents*

- **Format des commits** : messages courts en français décrivant l'action réalisée (ex. `"ajout recherche par date CLI et GUI"`, `"implémentation stockage en json"`), sans convention type Conventional Commits.
- **Nombre de commits** : 14 au moment de la rédaction de cette page (nombre appelé à augmenter jusqu'au commit final de rendu).
- **Branches** : aucune branche secondaire utilisée — développement effectué directement sur `main`, cohérent avec un travail individuel sur ce module.

J'ai essayé de faire un maximum de commit mais ça a été assez compliqué étant seul.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants.*

- Sauvegarde automatique après chaque action modifiante + sauvegarde manuelle.
- Statistiques avec graphiques matplotlib intégrés nativement dans la GUI Tkinter (`FigureCanvasTkAgg`).
- Gestion complète du cycle de vie d'un abonné (ajout, modification, suppression avec libération automatique de la place réservée).

---

*Dernière mise à jour : 23/08/2026*
