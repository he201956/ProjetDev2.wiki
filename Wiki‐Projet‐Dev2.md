# Page principale du projet


---

## Infos

### Membres du groupe
- Étudiant 1 — Victor Somers

### Sujet du groupe
> **Parking Manager** : application locale de gestion de parking pour un gestionnaire travaillant seul dans sa cabine, sans connexion Internet ni matériel additionnel (pas de caméra, pas de badge, pas d'imprimante). L'application permet de suivre l'état du parking (étages, places libres/occupées/réservées), d'enregistrer les entrées et sorties des véhicules, de gérer les abonnés et leurs réductions, de calculer automatiquement les montants à payer, et de fournir un historique et des statistiques (occupation, recettes, heures/jours de pointe) sous forme de graphiques.

---

## Validations individuelles

- [Validation Étudiant 1 – Victor Somers](./Validation_Etudiant1.md)

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges

Le cahier des charges couvre : contexte et définition du problème, objectifs (principaux et secondaires), périmètre et limites, fonctionnalités attendues, contraintes techniques, données et stockage, livrables et échéances, critères de validation, ressources et responsabilités.

[Lien vers le cahier des charges](https://github.com/he201956/ProjetDev2/blob/main/docs/cahierDesCharges.md)

#### Fournir le texte de la conversation réalisée avec le chatbot !
https://chatgpt.com/share/6a8b23c3-f970-83eb-aded-a9ae2dcc94b7

---

### 2. Concevoir et modéliser une solution sur base d'un cahier des charges

#### 2.1 Diagrammes de classes
*(++) Les diagrammes UML sont corrects et répondent au besoin.*

Le diagramme de classes définit `Parking`, `Etage`, `Place`, `Vehicule`, `Abonne`, `Historique`, `Passage`, `Tarification` et `ParkingService`, avec leurs attributs, méthodes et relations (cardinalités). L'implémentation Python suit fidèlement ce diagramme pour les classes du cœur métier (`Parking`, `Etage`, `Place`, `Vehicule`, `Abonne`, `Historique`, `Passage`).

[Diagramme UML](https://github.com/he201956/ProjetDev2/blob/main/docs/diagrammeUml.pdf)

#### 2.2 EPIC / User stories
*(+) L'application est découpée en EPIC et User Stories.*

Le projet est découpé en 6 EPIC (Gestion du parking, Gestion des véhicules, Gestion des abonnés, Gestion de la caisse, Statistiques et graphiques, Sauvegarde/sécurité/fiabilité), totalisant 26 User Stories rédigées au format *"En tant que gestionnaire, je veux..., afin de..."*.

[EPIC / User Stories](https://github.com/he201956/ProjetDev2/blob/main/docs/UserStories.md)

#### 2.3 Application obtenue
*(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).*

L'application couvre l'ensemble des EPIC principaux (parking, véhicules, abonnés — y compris modification et suppression, caisse, statistiques avec graphiques, sauvegarde automatique/manuelle) via une CLI complète (12 options) et une GUI Tkinter équivalente.

---

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques
*(+) Respect des bonnes pratiques : choix des variables, style PEP8, structures de contrôle claires, mise en page…*

Noms de variables et méthodes explicites en français cohérent avec le domaine métier (`enregistrer_entree`, `taux_occupation`, `repartition_par_heure`...), séparation claire des responsabilités par module (`models`, `cli`, `gui`, `persistence`, `exceptions`, `tests`).

#### 3.2 IDE et Linter
*(+) Utilisation d'un IDE avec un linter adéquatement configuré.*

J'ai utilisé VS Code.

#### 3.3 MVP
*(+) Un MVP a été réalisé.*

Un MVP fonctionnel (gestion des entrées/sorties, caisse, historique) a été obtenu avant l'ajout des fonctionnalités secondaires (statistiques graphiques, modification/suppression d'abonnés).

#### 3.4 Interface console
*(+++) Programme Python interactif avec interface en ligne de commande claire et documentée.*

CLI avec menu numéroté (12 options + quitter), gestion des erreurs affichée clairement (`❌ Erreur : ...`), confirmations d'action (`✅ ...`).

[`src/cli/menu.py`](https://github.com/he201956/ProjetDev2/blob/main/src/cli/menu.py)

#### 3.5 Cohérence
*(+) Le code correspond aux diagrammes de classes.*

Les classes du modèle (`Parking`, `Etage`, `Place`, `Vehicule`, `Abonne`, `Historique`, `Passage`) reprennent les attributs et méthodes définis dans le diagramme UML (adaptés aux conventions Python : `snake_case`).

#### 3.6 Interface GUI
*(+++) Programme Python interactif avec interface graphique claire et ergonomique.*

GUI Tkinter : arborescence de l'état du parking par étage, formulaires d'action regroupés, fenêtre de statistiques dédiée avec 2 graphiques matplotlib intégrés (`FigureCanvasTkAgg`).

[`src/gui/app.py`](https://github.com/he201956/ProjetDev2/blob/main/src/gui/app.py)

#### 3.7 Fichiers
*(++) Manipulation de fichiers.*

Sauvegarde et rechargement de l'état complet du parking au format JSON.

[`src/persistence/storage.py`](https://github.com/he201956/ProjetDev2/blob/main/src/persistence/storage.py)

#### 3.8 Qualité
*(+++) Application de qualité : technique, stable, sans bug.*

Testée manuellement en CLI et GUI (entrée, sortie, recherche, abonnés, statistiques, sauvegarde/rechargement) ; gestion d'erreurs par exceptions personnalisées plutôt que par plantage.

---

### 4. Valider le code produit

#### 4.1 Testing
*(++) Tests réalisés, politique de tests et code coverage.*

13 tests unitaires avec `pytest`, répartis en 4 fichiers (`test_models.py`, `test_parking_entries.py`, `test_pre_post.py`, `test_tarification.py`), incluant les spécifications PRE/POST de `enregistrer_entree` et `enregistrer_sortie` avec leurs cas d'erreur.

[`src/tests/`](https://github.com/he201956/ProjetDev2/tree/main/src/tests)

---

### 5. Comprendre et participer à l'organisation d'un projet informatique

#### 5.1 Projet
*(++) Lister ce que vous avez réalisé ou non pour chacune des étapes d'un projet informatique :*

1. **Analyse** — rédaction du cahier des charges sur base de la discussion avec le bot client.
2. **Planning** — découpage en EPIC/User Stories, planning horaire par créneaux (gestion parking, tarification, historique, fonctionnalités avancées, tests, CLI, GUI, statistiques, README, wiki).
3. **Design** — diagramme de classes UML avant implémentation.
4. **Développement** — implémentation itérative par commits (modèles → tarification/historique → CLI → GUI → statistiques → gestion complète des abonnés).
5. **Testing** — tests unitaires + PRE/POST + tests manuels CLI/GUI.
6. **Déploiement** — pas de déploiement au sens classique : application locale exécutée depuis les sources.
7. **Maintenance** — /
8. **Évaluation** — /

---

*Dernière mise à jour : 23/08/2026*