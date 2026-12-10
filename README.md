# Pièces Auto — assemblage open source

Ce dépôt assemble des logiciels existants au lieu de réécrire leurs fonctions.

## Composants amont retenus

| Module | Projet source | Rôle | Licence amont |
|---|---|---|---|
| Catalogue et vues éclatées | [Etna](https://github.com/complex256/etna) | Ouvrir des dumps de catalogues, naviguer dans les planches, cliquer les repères et retrouver les références | MIT |
| Gestion atelier / véhicules / pièces | [ARK Core](https://github.com/EdwardSoaresJr/ark-core) | Base de gestion atelier : véhicules, clients, ordres, pièces, photos/inspections, devis et suivi | AGPL-3.0-only |
| Lecture de planches scannées | [parts-diagram-ocr](https://github.com/tegos/parts-diagram-ocr) | Détecter les numéros de repère et groupes sur des images de vues éclatées | MIT |

Les composants sont conservés comme dépôts amont séparés (sous-modules Git) afin de préserver leur historique, leurs auteurs et leurs licences.

## Récupération

Cloner le projet avec ses composants :

```bash
git clone --recurse-submodules https://github.com/zyko69i/pi-ce-auto-.git
```

Si le dépôt est déjà cloné :

```bash
git submodule update --init --recursive
```

## Audit technique

Le premier audit des composants et des pistes spécialisées est disponible dans [docs/AUDIT_INITIAL.md](docs/AUDIT_INITIAL.md). Il distingue les composants réutilisables, les projets sans licence explicite et les prototypes dont le code ne peut pas être repris.

## État réel de l'assemblage

- [x] Dépôts sources identifiés et licences vérifiées pour les composants listés.
- [x] Composants amont épinglés sur des commits précis.
- [x] Réaliser un premier audit documentaire des architectures, licences et limites.
- [ ] Vérifier les installations et tests de chaque composant en environnement local.
- [ ] Définir les échanges de données entre les composants.
- [ ] Ajouter le flux métier spécifique à la casse : achat du véhicule, démontage, étiquetage, emplacement, stock et vente des pièces.

**Important :** ce dépôt est pour l'instant un assemblage de composants amont, pas encore une application unifiée. ARK Core est conçu pour un atelier de réparation, pas spécifiquement pour une casse automobile. Il faudra valider son adéquation avant d'en faire le cœur métier.

## Licences et données

Chaque sous-module garde sa licence d'origine. Ne pas remplacer ni supprimer ses fichiers LICENSE et notices de copyright. Le dépôt agrégateur ne prétend pas relicencier ces composants.

Les catalogues OEM, images, schémas, numéros de pièces et dumps de constructeurs peuvent avoir des droits distincts du logiciel lecteur. N'importer que des données obtenues légalement et dont la redistribution est autorisée.

## Principes

- Priorité aux projets libres et aux solutions auto-hébergeables.
- Pas de service payant obligatoire.
- Pas de données fictives dans les données réelles de production.
- Pas de réécriture d'un module existant sans raison documentée.
