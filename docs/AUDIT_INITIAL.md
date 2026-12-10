# Premier audit technique — Pièces Auto

Date de l'audit : 10 décembre 2026

## Périmètre et méthode

Audit documentaire des dépôts amont et des commits épinglés dans les sous-modules. Les sources ont été consultées via GitHub. Aucun code amont n'a été modifié, aucun paquet n'a été installé et aucun test/build n'a été exécuté dans un environnement local : les résultats ci-dessous ne prétendent donc pas valider une exécution réelle.

Dépôt agrégateur : https://github.com/zyko69i/pi-ce-auto-

## Résumé des décisions

| Composant | Licence annoncée/vérifiée | Fonction utile | Décision |
|---|---|---|---|
| Etna | MIT | Catalogue de pièces, vues éclatées, repères cliquables, recherche, garage, export de listes | Conserver. Candidat principal pour le catalogue interactif. |
| parts-diagram-ocr | MIT | OCR des repères et groupes sur planches raster, export JSON et viewer HTML | Conserver. Brique complémentaire à Etna, à tester sur de vrais schémas autorisés. |
| ARK Core | AGPL-3.0-only | Gestion d'atelier de réparation, clients, véhicules, ordres, inspections, devis, rôles | Conserver provisoirement comme référence, mais ne pas le choisir comme cœur de casse sans étude d'adaptation. |
| AutoTraQ | Aucune licence identifiée dans le dépôt consulté | Stock de pièces, compatibilités, mouvements, codes-barres, rôles, CSV | Ne pas intégrer tant qu'une licence explicite n'autorise pas la réutilisation. Projet de capstone universitaire. |
| Motor Parts Shelf Finder | Aucune licence identifiée dans le dépôt consulté | PWA hors ligne, IndexedDB, compatibilités, emplacements, historique, import/export | Ne pas intégrer sans licence. À garder comme référence fonctionnelle uniquement. |
| Desarmadero | Tous droits réservés / code déclaré non réutilisable | Prototype très proche du métier : vente, caisse, ordre de démontage, affectation, plan du parc, rôles | Ne pas copier ni ajouter comme sous-module. Peut servir à étudier les processus métier décrits dans sa documentation. Projet archivé et alimenté en données fictives. |
| Junkyard Index | AGPL-3.0-only | Recherche dans les stocks de plusieurs casses | Pas un cœur de gestion interne ; dépend de services externes (base, recherche, facturation, notifications). À évaluer seulement si une fonction de recherche inter-casses devient souhaitée. |

## Analyse des trois sous-modules présents

### 1. Etna — catalogue et vues éclatées

- Dépôt : https://github.com/complex256/etna
- Commit épinglé : `91660377b91fbb31dc84eb4aabaff2e795a94987`
- Licence : MIT (LICENSE et package.json).
- Stack : Vue 3, TypeScript, Pinia, Vue Router, Vite+.
- Pages repérées : accueil, catalogue, navigation graphique, vues/planche, recherche, véhicules/garage, codes, équipement, liste de pièces et références croisées.
- Capacités annoncées : lecture locale de dumps catalogue dans le navigateur, navigation par illustrations, clic entre repère et ligne de pièce, recherche de références, filtre selon données véhicule, garage et export CSV/impression.
- Mode d'utilisation : l'application peut être construite en un fichier HTML et ouverte localement ; un dump peut aussi être servi depuis un NAS ou un hébergement statique.
- Limite majeure : Etna est un lecteur de dumps, pas une base OEM gratuite. Les dumps, images, schémas, textes et données constructeur doivent être obtenus légalement et leurs droits vérifiés séparément.
- Présence d'une démo intégrée : oui, avec un véhicule jouet fictif ; ne pas confondre avec un catalogue automobile réel.

**Décision :** conserver Etna comme candidat de référence pour l'écran « Catalogue / vues éclatées ». Étudier ensuite comment lancer Etna depuis l'application de gestion sans recopier son code ni dupliquer ses données.

### 2. parts-diagram-ocr — lecture des planches scannées

- Dépôt : https://github.com/tegos/parts-diagram-ocr
- Commit épinglé : `6422372f2e7a92b7e3e02109495e7c6940ef7504`
- Licence : MIT (LICENSE).
- Stack : Python 3.10+, OpenCV, NumPy, Pillow, EasyOCR ; EasyOCR entraîne l'installation de PyTorch.
- Entrées : images raster de schémas, notamment PNG/GIF.
- Sorties : JSON contenant les numéros détectés, leur confiance et leurs coordonnées, ainsi que les groupes/accolades ; viewer HTML interactif généré séparément.
- Limites documentées par l'auteur : erreurs possibles sur des détails de dessin, groupes partiellement détectés, suffixes de repères limités à A/B.
- Les scores de précision/recall figurant dans le README sont des résultats annoncés par l'auteur sur son jeu d'évaluation ; ils n'ont pas été reproduits dans cet audit.
- Les images et jeux de données présents dans le dépôt doivent faire l'objet d'une vérification de provenance et de droits indépendante de la licence du code.

**Décision :** conserver comme outil de préparation de planches. Avant intégration, mesurer les résultats sur un petit lot de schémas dont l'utilisation est autorisée et vérifier le coût/temps de chargement du modèle OCR.

### 3. ARK Core — gestion atelier

- Dépôt : https://github.com/EdwardSoaresJr/ark-core
- Commit épinglé : `2230c5fbfff85ae05b8445613493fa01cc371793`
- Licence : AGPL-3.0-only.
- Stack observée : Laravel 13, PHP 8.4.1+, MySQL 8 ; Docker Compose fournit aussi Redis, files de tâches et services temps réel. Frontend via Vite, Alpine.js et Tailwind.
- Dépendances applicatives importantes : Laravel Horizon, Reverb, Sanctum, Spatie Permission, génération de QR, génération/parsing PDF.
- Tests annoncés : Pest/PHPUnit et tests JavaScript ; ils n'ont pas été exécutés.
- Fonctions : clients, véhicules, VIN, ordres de réparation, inspections numériques, devis, rendez-vous, suivi atelier, documents, rapports et permissions.
- Écart métier : ARK est conçu pour la réparation automobile. Il ne fournit pas, d'après les éléments consultés, le processus central d'une casse : achat du véhicule donneur, démontage pièce par pièce, localisation du véhicule dans un parc, traçabilité du stock issu du donneur, rentabilité par véhicule et vente de pièces d'occasion.
- Coût technique : pile plus lourde qu'une simple PWA hors ligne et différente de la pile Vue d'Etna.

**Décision :** ne pas fusionner ARK avec Etna à ce stade. Le conserver comme référence de gestion client/permissions/documents, puis décider s'il apporte assez de valeur pour justifier une adaptation et les obligations AGPL.

## Recherche de composants spécialisés casse / démontage

### Desarmadero

- Dépôt : https://github.com/HanifCarroll/desarmadero
- Correspondance métier : très forte. Le prototype décrit vente au comptoir, caisse, ordre de démontage, affectation à un démonteur, carte du parc et rôles.
- Stack : SvelteKit, Drizzle, SQLite/Cloudflare D1.
- Statut : archivé, prototype de démonstration ; les phases stock pièces, tableaux de bord et rapports sont décrites mais non construites.
- Licence : le dépôt précise que le code est publié comme exemple de travail et n'est pas réutilisable.

**Décision :** ne pas intégrer le code. Sa documentation peut aider à vérifier que le futur flux métier couvre bien les opérations réelles.

### AutoTraQ

- Dépôt : https://github.com/an5onc/autotraq
- Fonctions intéressantes : catalogue, état, compatibilité, stock, mouvements, codes-barres, rôles, journal d'audit, CSV.
- Le README le présente comme projet universitaire/capstone. Aucun fichier LICENSE n'a été trouvé à la racine lors de la vérification.

**Décision :** pas de réutilisation tant qu'une licence explicite n'est pas publiée ou confirmée par l'auteur.

### Motor Parts Shelf Finder

- Dépôt : https://github.com/Jake-agra/motor-parts-shelf-finder
- Fonctions intéressantes : PWA sans dépendance, stockage IndexedDB, hors ligne, emplacements, compatibilités, historique, import/export.
- Le README décrit un catalogue initial vide et des sauvegardes JSON. Aucun fichier LICENSE n'a été trouvé à la racine lors de la vérification.

**Décision :** pas de réutilisation du code sans licence explicite. À garder comme exemple d'approche offline-first.

## Architecture recommandée à ce stade

Ne pas fusionner immédiatement les trois logiciels dans un seul runtime.

1. **Etna** reste un outil catalogue indépendant, lancé depuis l'interface principale.
2. **OCR** reste un outil de préparation des schémas, appelé à la demande ; il ne doit pas bloquer l'application de stock.
3. **Gestion de casse** : rechercher encore un cœur métier réellement libre et maintenu. Si aucun n'est trouvé, décider explicitement si une adaptation d'ARK est acceptable ou si un module métier séparé est nécessaire.
4. **Données** : distinguer strictement les données internes (véhicules achetés, pièces démontées, emplacements, ventes) des catalogues OEM externes et de leurs licences.
5. **Hors ligne** : privilégier un stockage local avec export/sauvegarde contrôlée ; la synchronisation serveur sera un choix d'architecture à valider, pas une dépendance obligatoire à un service payant.

## Contrôles restant à effectuer

- Cloner le dépôt agrégateur avec `--recurse-submodules` et vérifier que les trois sous-modules se récupèrent à leurs commits épinglés.
- Installer et exécuter les tests/build d'Etna.
- Installer et exécuter les tests/build d'ARK dans un environnement Docker adapté.
- Installer OCR et exécuter ses tests sur des images autorisées.
- Inspecter les données, migrations, permissions, sauvegardes et mécanismes d'import/export avant toute intégration.
- Établir un modèle de données commun uniquement après avoir identifié les flux réellement nécessaires.
