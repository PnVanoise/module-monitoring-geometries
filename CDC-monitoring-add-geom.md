# GeoNature Monitoring - Géométries des visites et observations - Cahier des charges

![Bannière programme Cross-DBio](./images/banner-alcotra-cross-dbio-pngp-pnv.png)

- [GeoNature Monitoring - Géométries des visites et observations - Cahier des charges](#geonature-monitoring---géométries-des-visites-et-observations---cahier-des-charges)
  - [Contexte](#contexte)
    - [Origine du projet](#origine-du-projet)
    - [Groupe de travail](#groupe-de-travail)
  - [Expression du besoin](#expression-du-besoin)
    - [Modèle de données](#modèle-de-données)
    - [Configuration JSON](#configuration-json)
    - [Backend](#backend)
    - [Remontée dans la synthese](#remontée-dans-la-synthese)
    - [Frontend, affichage cartographique](#frontend-affichage-cartographique)
      - [Global](#global)
      - [Liste](#liste)
      - [Détail](#détail)
      - [Modification](#modification)
      - [Ajout](#ajout)
  - [Modalité de réalisation](#modalité-de-réalisation)
    - [Version](#version)
    - [Dépôt](#dépôt)
    - [Développments](#développments)
    - [Tests](#tests)
    - [Documentation](#documentation)
    - [Livraison de la commande](#livraison-de-la-commande)

## Contexte

### Origine du projet

Dans l'issue [#37](https://github.com/PnX-SI/gn_module_monitoring/issues/37) du module monitoring, un échangé a été mené sur plusieurs années pour ajouter des géométries au niveau de l'observation et de la visite.

Le Parc national de la Vanoise, dans le cadre du projet européen [Alcotra Interreg Cross-DBio](https://vanoise-parcnational.fr/nos-actions/contribuer-des-programmes-de-cooperation-transfrontalieres/cross-dbio-2025-2028) souhaite financer ces développements en faisant appel à une prestation de développement sur l'environnement GeoNature.

### Groupe de travail

Un atelier s'est tenu le [23/11/2026](./CR-workshop-20161123.md) pour convenir de l'orientation du cahier des charges.

Composition :

- Mainteneurs de GeoNature (Amandine Sahl, Camille Monchicourt)
- Contributeurs à GeoNature (Donovan Maillard, Maxime Toma, Alain Delvare, Anès Nobbigh, William Boffy)
- PN Vanoise coordinateur du projet (Claire Lagaye, Cynthia Borot)

## Expression du besoin

Dans le module monitoring de GeoNature, nous souhaiterions que des géométries dites additionnelles' soient ajoutées aux visites et observations. Ces géométries répondraient aux besoins d'analyse de données (statistiques) propre à chaque sous-module et donc chaque protocole de monitoring.

### Modèle de données

Ajout d'un champ `geom` de type `Geometry` en WGS84 et `NULLABLE` dans les tables `t_base_visits` et `t_observations`.

Ces champs devront comporter un index spatial.

### Configuration JSON

Il existe déjà la propriété `geometry_type` à la racine des différents fichiers de configuration permettant de spécifier le type de géométrie. Il s'agirait donc d'activer la saisie et le stockage de géométries au niveau de la visite (visit.json) et de l'observation (observation.json).

Il sera cependant nécessaire de rajouter la propriété `geometry_required` globale et optionnelle dans `visit.json` et `observation.json`.

Exemple de configuration :

```json
{
    "display_properties": [...],
    "display_list": [...],
    "specific": { ... },
    "geometry_type": ["LineString", "Point", "Polygon"],
    "geometry_required": true,
}
```

`geometry_type` : Indique le type de géométries qui peuvent être saisies. La valeur de ce champ peut prendre une liste des valers parmi `LineString`, `Point` et `Polygon`.

`geometry_required`: Propriété optionnelle, boolean `true/false` indiquant si la saisie de la géométrie est obligatoire ou non.

### Backend

- **Routes d'ajout et de modification d'une observation/d'une visite (POST/PUT)**

Il sera nécessaire de modifier les routes d'ajout et modification des visites et observations afin de pouvoir envoyer la géométrie saisie au backend, seulement si la fonctionnalité est activée et renseignée.

- **Routes de consultation d'une observation ou visite (GET)**

Il est demandé de créer une nouvelle route `/geometries` aux visites et observations, pour ne remonter que les géométries de manière optimisée, s'inspirer des sites.

### Remontée dans la synthese

Le standard d'échange SOT v3.0 précise est défini par une date, une personne et un lieu. Pour les sous-modules monitoring, la géométrie du site précise le lieu, la date et la personne sont précisées par la visite.  

A ce titre, Les géométries additionnelles n'ont pas vocation à remonter dans la synthèse : le comportement par défaut et recommandé reste l'utilisation de la géométrie du site non nullable, comme géométrie principale. Ce sera de la responsabilité de l'administrateur du sous-module utilisant les fonctionnalités de géométries additionnelles, d'en faire autrement s'il le souhaite.

### Frontend, affichage cartographique

#### Global

**Demandé :**

Chaque type d'entité doit avoir un code couleur différent.

#### Liste

**Actuellement :**

Affichage de l'ensemble des géométries (+/- filtrées) de l'entité courante, c'est-à dire du site ou groupe de sites.

**Demandé :**

>Version CB :
>
>Afin d'aboutir à un comportement homogène :
>
>Affichage de l'ensemble des géométries (+/- filtrées) de l'entité courante, c'est-à dire du >groupe de sites, site, **visite ou observation**.

#### Détail

**Actuellement :**

- Groupe de sites : affichage de l'entité courante + ses enfants (c-a-d site)
- Site : affichage de l'entité courante ou si groupe de site affichage du groupe de site + ensemble des sites
- Visite : affichage de la géométrie du site

 **Demandé :**

>Version AS et CM :
>
>- visite : affichage de la géométrie de l'entité courante (si présente) + géométrie du site parent
>- observation : affichage de la géométrie de l'entité courante (si présente) + géométrie de la visite (si existante) + géométrie du site parent

>Version CB :
>
>Afin d'aboutir à un comportement homogène :
>
>- Affichage par défaut de l'entité consultée qui doit être mise en évidence (trait ou point plus épais).
>- Possibilité d'afficher toutes les entités parentes ou enfants ayant une géométrie, chaque type d'entité devant être dans des layers différents.

#### Modification

**Actuellement :**

- Groupe de sites : Affichage de l'entité courante + ses enfants (c-a-d site) + ensemble des grp de sites du module dans un layer complémentaire
- Site : Affichage de l'entité courante + ensemble des grp de sites et des sites du module dans des layers complémentaires (activées par défaut)
- Visite : Affichage de la géométrie du site

 **Demandé :**

>Version AS et CM :
>
>- Visite : Affichage de la géométrie de l'entité courante modifiable (si présente) + géométrie de tous les sites dans un layer complémentaire
>- observation : affichage de l'entité courante (si présente) + géométrie de toutes les visites (si existante) dans un layer complémentaire + géométrie de tous les sites dans un layer complémentaire

>Version CB :
>
>Afin d'aboutir à un comportement homogène :
>
>- Par défaut, afficher l'entité éditée qui doit être mise en évidence (trait ou point plus épais).
>- Possibilité d'afficher toutes les entités parentes ou enfants ayant une géométrie, chaque type d'entité devant être dans des layers différents.
>- Possibilité d'afficher toutes les entités de même type que celle en cours d'ajout.
  
#### Ajout

**Actuellement :**

- Groupe de sites : Ensemble des grp de sites du module dans un layer complémentaire
- Site : Ensemble des grp de sites et des sites du module dans des layers complémentaires

**Demandé :**

>Version AS et CM :
>
>- visite : site parent
>- observation : site parent

>Version CB :
>
>Afin d'aboutir à un comportement homogène :
>
>- Par défaut, afficher toutes les entités parentes ayant une géométrie, chaque type d'entité devant être dans des layers différents pouvant être désactivés par l'utilisateur.
>- Possibilité d'afficher toutes les entités de même type que celle en cours d'ajout.

## Modalité de réalisation

### Version

Les nouveau développements devront être à jour de la branche develop du dépot [https://github.com/PnX-SI/gn_module_monitoring](https://github.com/PnX-SI/gn_module_monitoring) dans la mesure où aucun autre développement ne soit en conflit avec la fonctionnalité à implémenter.

### Dépôt

Travailler sur Github.

Le client réalisera un fork [https://github.com/PnX-SI/gn_module_monitoring](https://github.com/PnX-SI/gn_module_monitoring) et sera attentif à tenir la branche develop à jour de celle du dépôt d'origine.

Le nom du dépôt ainsi que la branche de fusion des développements devront être communiqués dès le début du projet au client.

### Développments

Se référérer aux [bonnes pratiques](https://docs.geonature.fr/development.html#pratiques-et-regles-de-developpement) détaillées dans la documentation de GeoNature, section "Développement".

Les développements seront réalisés dans les languages imposés par la plateforme GeoNature. Il est attendu que le code soit clair :

- Noms de variables et de fonctions explicites et en anlais.
- Fonctions : Elles doivent être écrites dans le principe de responsabilité unique.
- Simplicité du code : Les commentaires des commits et du code ainsi qu'un code auto-lisible doivent suffir à la compréhension de ce qui est implémenté.
- Réutiliser au maximun les composants / les modules du coeur de GeoNature.
- Pensez à expliquer les démarches présentant une forte complexité dans une documentation externe au code.
- Etre très attentifs à n'écrire aucun texte en "dur", mais passer systématiquement par les fonctions de traduction et les fichiers de langue.
- Attention à la généricité du code.
- Git : Ne pas hésiter à publier des commits fonctionnellement cohérent et comportant peu de modifications :
  - Explicite
  - En anglais
  - Utilisant les en-têtes en vigeur (fix/feat/doc/chore ...)
  
### Tests

Des tests unitaires sur le backend devront être réalisés, de façon à passer le taux de recouvrement du code exigé par le dépôt [https://github.com/PnX-SI/gn_module_monitoring](https://github.com/PnX-SI/gn_module_monitoring).

Le client dispose d'une instance de GeoNature, il pourra donc tester la fonctionnalité de façon autonome.

### Documentation

Il est attendu que la documentation des sous-modules du module monitoring ([doc/sous_module.md](https://github.com/PnX-SI/gn_module_monitoring/blob/main/docs/sous_module.md)) soit mise à jour en conséquence.

En collaboration avec le PNV, il est de même demandé qu'un sous module soit créé et configuré en utilisant ces nouvelles fonctionnalités (à titre d'exemple protocole IPS/IPA) et déposé sous [PnX-SI/protocoles_suivi](https://github.com/PnX-SI/protocoles_suivi).

### Livraison de la commande

Les délais seront à convenir avec les prestataires lors de la signature mais l'ensemble des devs devra être contenu dans une seule et unique branche nommée `feat/additionalGeom`.

Une PR, à jour de la branche `develop` devra être créée sur [https://github.com/PnX-SI/gn_module_monitoring](https://github.com/PnX-SI/gn_module_monitoring) afin que les mainteneurs puissent relire et valider les développements avant fusion à la branche `develop`.
