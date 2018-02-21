# Résumé des tendances actuelles

Comme dans le blogPost de Jolicode.com, on peut voir qu'il conseille de ne pas versionner les traductions. A la place, on utiliser une interface externe avec une API sur laquelle on communique toutes les clefs non traduites. Les traducteurs peuvent travailler et via l'API on vient exporter les traductions pour chaque environnement. 
D'ailleurs, il a modifié l'interface du profiler pour les traductions ce qui permet d'ajouter les clefs manquantes aux fichiers de trads. Plus besoin de passer par les devs :)

Cependant, cet article étant un peu vieux, je propose [la version récente (de 2017)](https://jolicode.com/blog/how-to-properly-manage-translations-in-symfony).
Dans cet article, on découvre (ou pas) l'existence du bundle php-translation. Avec de l'Edit-in-place, de la synchro avec service externe, etc. 
[La documentation du bundle :)](http://php-translation.readthedocs.io/en/latest/symfony/index.html)

Deux articles utiles :
- https://jolicode.com/blog/translation-workflow-with-symfony2
- http://developer.happyr.com/how-happyr-work-with-symfony-translations

# Tests de bundles existant

## Lexik

### Installation

composer require "lexik/translation-bundle": "4.0.5"

### Description

Ce bundle permet d'importer le contenu des fichiers de traduction dans la base de données et de fournir une interface graphique pour éditer les traductions.

### Config

a ajouter dans :
 # app/config/config.yml:

```
    lexik_translation:
         fallback_locale: [fr]   
         managed_locales: [fr, en] 
         auto_cache_clean: true
         auto_cache_clean_interval: 600
```

### Options

auto_cache_clean: false
 auto_cache_clean_interval: 600

ici 600 c'est le nombre de secondes à attendre avant d'essayer de vérifier si les traductions ont changé dans la base de données.

Les deux options suivantes peuvent être utilisées si vous souhaitez que les fichiers de cache de traduction seront supprimé automatiquement .

Pour ce faire, le bundle vérifiera la dernière date de mise à jour parmi les traductions (dans la base de données).

## commande d'Import:

```
       bin/console lexik:translations:import
```
## commande d'Export:

```
      bin/console lexik:translations:export
```
Ici Les traducteurs vont intervenir sur la préprod et il faut avoir un développeur qui passe pour importer les nouvelles trads sur la prod

source: https://github.com/lexik/LexikTranslationBundle

## JMSTranslationBundle

source : http://jmsyst.com/bundles/JMSTranslationBundle/master/installation

https://jolicode.com/blog/how-to-properly-manage-translations-in-symfony

http://developer.happyr.com/how-happyr-work-with-symfony-translations