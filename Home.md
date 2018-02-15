Welcome to the Lexik wiki!
POC : Je souhaite préparer une traduction du site en anglais

Installation

composer require "lexik/translation-bundle": "4.0.5"

##Description 

Ce bundle permet d'importer le contenu des fichiers de traduction dans la base de données et de fournir une interface graphique pour éditer les traductions.

Config

a ajouter dans : # app/config/config.yml:

lexik_translation:
    fallback_locale: [fr]         # (required) default locale(s) to use
    managed_locales: [fr, en] # (required) locales that the bundle has to manage
    auto_cache_clean: true
    auto_cache_clean_interval: 600

Options

auto_cache_clean: false
 auto_cache_clean_interval: 600

ici 600 c'est le nombre de secondes à attendre avant d'essayer de vérifier si les traductions ont changé dans la base de données.

Les deux options suivantes peuvent être utilisées si vous souhaitez que l'ensemble supprime automatiquement les fichiers de cache de traduction.

Pour ce faire, le bundle vérifiera la dernière date de mise à jour parmi les traductions (dans la base de données).

Import:
bin/console lexik:translations:import

Export:
bin/console lexik:translations:export