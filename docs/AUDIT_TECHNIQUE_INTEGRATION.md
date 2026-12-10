# Audit technique — intégration des trois composants

Date : 10 décembre 2026  
Dépôt d'assemblage : `zyko69i/pi-ce-auto-`

## Périmètre et méthode

Audit documentaire du code et des fichiers de configuration des versions épinglées dans les sous-modules. Les sources ont été consultées via GitHub. Aucun clone local, aucune installation de dépendances, aucun lancement de build et aucun test automatisé n'ont été exécutés à cette étape. Les conclusions ci-dessous distinguent donc les faits vérifiés dans les fichiers des points qui nécessitent encore une exécution réelle.

## 1. Etna — composant principal pour les catalogues et vues éclatées

Source : https://github.com/complex256/etna  
Version épinglée dans ce dépôt : `91660377b91fbb31dc84eb4aabaff2e795a94987`  
Licence annoncée : MIT.

### Éléments vérifiés

- Application Vue 3 + TypeScript, Pinia et Vue Router.
- Le point d'entrée `src/main.ts` crée l'application Vue, installe Pinia et le routeur.
- Le README décrit la lecture de dumps de catalogues dans le navigateur, les vues éclatées interactives, les repères cliquables, la recherche de références, les données véhicule, le garage et l'export CSV.
- Le stockage du garage est actuellement effectué dans `localStorage` via `src/lib/storage.ts` et `src/stores/garage.ts`.
- Le garage sait enregistrer, renommer, supprimer, exporter et importer des fiches véhicule au format JSON.
- La configuration Vite+ inclut `vite-plugin-singlefile` et vise un HTML autonome.
- Le package déclare `private: true`, ce qui signifie qu'il n'est pas présenté comme un paquet npm public prêt à installer comme dépendance.

### Conséquences pour notre assemblage

Etna est le meilleur candidat parmi les trois pour fournir l'écran catalogue et les vues éclatées. Il doit rester un composant autonome au départ, plutôt que d'être artificiellement transformé en bibliothèque.

Son garage localStorage n'est pas un stock professionnel partagé : il ne gère pas à lui seul les entrées de véhicules donneurs, les opérations de démontage, les pièces extraites, les réservations, les ventes ni une synchronisation multi-utilisateur. Il faudra définir une passerelle de données et une source de vérité distincte pour le stock.

Le build autonome HTML offre une piste d'intégration comme application séparée ou écran embarqué, à valider par un build réel et des essais de navigation. Il ne prouve pas à lui seul que les routes, les fichiers de catalogue et les imports fonctionneront depuis une autre application.

Sources de code consultées :
- https://github.com/complex256/etna/blob/91660377b91fbb31dc84eb4aabaff2e795a94987/package.json
- https://github.com/complex256/etna/blob/91660377b91fbb31dc84eb4aabaff2e795a94987/src/main.ts
- https://github.com/complex256/etna/blob/91660377b91fbb31dc84eb4aabaff2e795a94987/src/lib/storage.ts
- https://github.com/complex256/etna/blob/91660377b91fbb31dc84eb4aabaff2e795a94987/src/stores/garage.ts
- https://github.com/complex256/etna/blob/91660377b91fbb31dc84eb4aabaff2e795a94987/vite.config.ts

## 2. ARK Core — application atelier distincte, pas cœur de casse retenu à ce stade

Source : https://github.com/EdwardSoaresJr/ark-core  
Version épinglée dans ce dépôt : `2230c5fbfff85ae05b8445613493fa01cc371793`  
Licence déclarée dans `composer.json` : AGPL-3.0-only.

### Éléments vérifiés

- Application Laravel, avec exigence PHP `^8.4.1`.
- Le fichier Composer déclare Laravel `^13.8` et plusieurs composants additionnels.
- La configuration d'exemple utilise MySQL par défaut.
- Les scripts d'installation et de développement font intervenir Composer, npm, migrations et plusieurs processus Laravel.
- Les routes consultées montrent un périmètre très développé de réparation automobile : ordres de réparation, inspections, photos, devis, autorisations, lignes de réparation, communications et intégrations atelier.

### Conséquences pour notre assemblage

ARK Core est un logiciel de gestion d'atelier de réparation, pas un module directement spécialisé dans le cycle d'une casse (achat du véhicule donneur → dépollution → démontage → création des fiches pièces → stockage → vente).

Il pourrait servir de référence fonctionnelle pour certains concepts (clients, documents, rôles, devis), mais le fusionner maintenant avec Etna augmenterait fortement la complexité technique. Sa licence AGPL-3.0-only impose également une analyse juridique sérieuse avant toute combinaison ou distribution d'un ensemble logiciel dérivé. Le sous-module reste une référence séparée ; aucune copie de son code dans l'application n'est effectuée par cet audit.

Décision provisoire : ne pas utiliser ARK Core comme backend ou cœur de l'application à ce stade. Réévaluer uniquement si un besoin concret justifie son adoption et si les obligations AGPL sont acceptées.

Sources consultées :
- https://github.com/EdwardSoaresJr/ark-core/blob/2230c5fbfff85ae05b8445613493fa01cc371793/composer.json
- https://github.com/EdwardSoaresJr/ark-core/blob/2230c5fbfff85ae05b8445613493fa01cc371793/.env.example
- https://github.com/EdwardSoaresJr/ark-core/blob/2230c5fbfff85ae05b8445613493fa01cc371793/routes/web.php

## 3. Parts Diagram OCR — outil spécialisé pour préparer les vues raster

Source : https://github.com/tegos/parts-diagram-ocr  
Version épinglée dans ce dépôt : `6422372f2e7a92b7e3e02109495e7c6940ef7504`  
Licence annoncée : MIT.

### Éléments vérifiés

- Projet Python ; le README indique Python 3.10+.
- Les dépendances déclarées comprennent NumPy, OpenCV, Pillow et EasyOCR, lequel installe PyTorch en CPU selon la documentation du projet.
- L'entrée principale consultée est une CLI : `python -m src.detect`.
- Le programme lit des images raster, détecte les numéros de repère et les accolades de regroupement, puis écrit un JSON et éventuellement une image annotée.
- Le JSON contient notamment les textes détectés, les niveaux de confiance, les boîtes englobantes en pixels, les groupes et les accolades ouvertes.
- Un second programme, `python -m src.viewer`, génère une page HTML interactive à partir de l'image et du JSON.
- Le README annonce des mesures sur 20 images annotées issues d'un jeu de 100 images : F1 de 98 % pour les numéros et 86 % pour les groupes. Ces chiffres sont ceux du projet amont ; ils n'ont pas été reproduits dans notre environnement.

### Conséquences pour notre assemblage

Ce projet peut aider à rendre cliquables des schémas raster qui ne contiennent pas déjà de zones interactives. Il ne constitue pas un catalogue automobile, ne reconnaît pas à lui seul la référence commerciale de chaque pièce et ne fournit pas, dans les fichiers examinés, un serveur HTTP/API prêt à être appelé par Etna.

La dépendance EasyOCR/PyTorch et le chargement du modèle ont un coût mémoire et démarrage à mesurer sur notre hébergement. Le README annonce environ 25 secondes de chargement initial du modèle et environ 1 seconde par image sur son environnement de test ; ce ne sont pas des garanties de performance sur notre serveur.

Décision provisoire : conserver ce composant comme outil optionnel de préparation/import des schémas, sans le lancer dans le navigateur ni à chaque ouverture d'une fiche.

Sources consultées :
- https://github.com/tegos/parts-diagram-ocr/blob/6422372f2e7a92b7e3e02109495e7c6940ef7504/README.md
- https://github.com/tegos/parts-diagram-ocr/blob/6422372f2e7a92b7e3e02109495e7c6940ef7504/requirements.txt
- https://github.com/tegos/parts-diagram-ocr/blob/6422372f2e7a92b7e3e02109495e7c6940ef7504/src/detect.py
- https://github.com/tegos/parts-diagram-ocr/blob/6422372f2e7a92b7e3e02109495e7c6940ef7504/src/viewer.py

## 4. Architecture provisoire recommandée

Ne pas fusionner les trois applications en un seul runtime.

1. **Etna** : écran catalogue, décodage et consultation des vues éclatées lorsque l'utilisateur possède un dump de catalogue légalement obtenu.
2. **Gestion de casse à identifier** : application ou module dédié à l'achat des véhicules donneurs, à leur suivi, à la dépollution, au démontage, à l'extraction des pièces, aux emplacements, aux ventes et aux clients. Aucun des trois composants actuels ne couvre seul tout ce flux.
3. **OCR** : outil de préparation facultatif pour transformer certains schémas raster en données de repérage exploitables.
4. **ARK Core** : isolé et non intégré pour le moment ; son adoption demanderait une décision de licence et une justification fonctionnelle.

## 5. Prochaine séquence de travail

- [ ] Identifier un projet open source de gestion de casse automobile avec une licence explicite et vérifiable.
- [ ] Auditer ses modèles de données et son cycle véhicule donneur → pièces.
- [ ] Examiner les formats d'import/export et les possibilités d'interopérabilité d'Etna.
- [ ] Définir les identifiants communs (véhicule donneur, pièce, référence OEM, emplacement, vente) avant toute liaison.
- [ ] Cloner et installer les projets dans un environnement de test, puis exécuter leurs tests et builds.
- [ ] Vérifier le fonctionnement mobile et hors ligne sur iPhone.
- [ ] Vérifier séparément les licences et droits des dumps, images, schémas et bases de références : une licence MIT sur le code ne rend pas les données de catalogue libres.

## État honnête

À la date de cet audit, le dépôt contient des références Git vers les trois projets et des rapports documentaires. Il ne contient pas encore une application unifiée, un backend commun, un stock de pièces fonctionnel ni une validation de build/test réalisée dans un environnement d'exécution.
