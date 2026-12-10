# Repérage complémentaire — dépôts sans licence explicite ou avec droits incertains

Date : 10 décembre 2026  
Projet : `zyko69i/pi-ce-auto-`

## Règle de tri

Un dépôt public sur GitHub n'est pas automatiquement open source. En l'absence de licence explicite, le droit d'auteur reste applicable et la réutilisation, la modification ou l'intégration du code ne sont pas autorisées par défaut. Les dépôts de cette liste sont donc des pistes d'étude, pas des composants approuvés pour intégration.

Une mention comme « educational purposes » n'est pas une licence open source standard et ne suffit pas à autoriser une réutilisation commerciale ou une redistribution.

## Candidats repérés

| Dépôt | Fonction utile repérée | État licence / réutilisation | Intérêt |
|---|---|---|---|
| [Motor Parts Shelf Finder](https://github.com/Jake-agra/motor-parts-shelf-finder) | PWA hors ligne, stock de pièces, compatibilités véhicule, photos, historique, emplacements, scan code-barres, import CSV et sauvegarde JSON via IndexedDB | Aucun fichier LICENSE visible dans la liste des fichiers consultée. Ne pas copier/intégrer sans autorisation ou licence ajoutée par l'auteur. | Très pertinent pour stock, fonctionnement iPhone hors ligne et rangement. |
| [AutoTraq](https://github.com/an5onc/autotraq) | Catalogue SKU, état, compatibilité véhicule, mouvements de stock, codes-barres, demandes, rôles, journal d'audit, CSV | README : « created for educational purposes » ; pas de licence open source explicite identifiée. Ne pas intégrer sans clarification écrite. | Très pertinent fonctionnellement pour stock et ventes, mais projet académique full-stack plus lourd. |
| [AutoPartsManager App](https://github.com/ouacrime/autopartsmanager-app) | Gestion de stock de pièces, mouvements, commandes et réapprovisionnement ; Java/Spring Boot + Angular | Aucun fichier LICENSE visible dans la liste consultée. Pas de droit de réutilisation présumé. | Piste pour le stock et les commandes, moins spécifique au démontage. |
| [Nexora — Spare Parts Database](https://github.com/6rotkiv/nexora-spare-parts-database) | Base de pièces, références, catégories, images, recherche et plan technique avec points cliquables ; HTML/CSS/JS, localStorage | Le README affiche un en-tête « License » sans préciser de licence dans le contenu consulté ; aucun droit de réutilisation confirmé. | Très intéressant pour le besoin de photo/plan interactif et de fiches pièces. |
| [BMW Parts Catalog](https://github.com/DAN4OOO/BMW-parts) | Catalogue BMW, VIN via NHTSA, familles de pièces, vues éclatées SVG, références OE et tableau lié au schéma ; Spring Boot/MySQL | Aucun fichier LICENSE visible dans la liste consultée. Données de démonstration et marques/données BMW à vérifier séparément. | Bon exemple technique pour les vues éclatées cliquables, mais limité à BMW. |
| [Bildelsbasen — codelist](https://github.com/Bildelsbasen/codelist) | Fichiers de classification pour marques, modèles, codes génériques de pièces et positions d'origine des pièces | Le README décrit des listes gratuites et ouvertes, mais une licence explicite de réutilisation/redistribution n'a pas été confirmée. Demander les conditions à l'éditeur avant import ou redistribution. | Très forte valeur potentielle pour normaliser les catégories et positions d'une casse. Ce sont des données, pas un logiciel de gestion. |
| [Part Scout](https://github.com/930turbo/part-scout) | Projet de recherche de pièces auto repéré dans les résultats GitHub | Licence et périmètre exacts à confirmer par lecture complète du dépôt. Non approuvé pour intégration. | Piste secondaire à auditer avant toute décision. |
| [Desarmadero](https://github.com/HanifCarroll/desarmadero) | Prototype de gestion de casse : véhicules, démontage, parc, pièces et paiements | Dépôt archivé ; licence propriétaire / droits réservés selon le fichier LICENSE précédemment consulté. Code non réutilisable sans permission. | Référence métier précieuse pour comprendre le flux d'une casse, mais pas un module à intégrer. |

## Classement fonctionnel provisoire

### À examiner en priorité (sans copier le code pour l'instant)
1. Motor Parts Shelf Finder — offline, stock, emplacement et scan.
2. Nexora — plan technique interactif et association des repères aux fiches pièces.
3. BMW Parts Catalog — exemple de navigation catalogue → groupe → vue éclatée → référence.
4. AutoTraq — mouvements de stock, compatibilité, rôles et audit.
5. Bildelsbasen codelist — nomenclatures et positions normalisées, sous réserve de droits sur les données.

### À ne pas intégrer tant que les droits ne sont pas clarifiés
- AutoPartsManager App : licence absente.
- Part Scout : licence et périmètre encore à confirmer.
- AutoTraq : usage éducatif indiqué, sans licence open source explicite.
- Desarmadero : code non réutilisable selon sa licence actuelle.

## Étape suivante pour chaque candidat

Avant d'ajouter un dépôt en sous-module à `modules/`, il faut :
1. vérifier l'existence et le contenu du fichier LICENSE sur la branche et le commit ciblés ;
2. vérifier les notices de copyright et les licences des dépendances ;
3. distinguer le code, les images, les schémas et les bases de données ;
4. vérifier si le dépôt est actif, installable et testable ;
5. demander une autorisation à l'auteur si aucune licence ne permet clairement la réutilisation.

## Conclusion

Cette recherche fait ressortir plusieurs briques intéressantes qui n'étaient pas encore dans l'assemblage, notamment une PWA de stock hors ligne, un visualiseur de plans interactifs et des listes de classification propres au démontage automobile. Elles restent dans une liste de veille tant que leurs droits ne sont pas clarifiés. Aucun de ces dépôts n'a été ajouté comme sous-module par ce rapport.
