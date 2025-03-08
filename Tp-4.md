Noms des auteurs : Martin Stocq Lucas Breitenstein Corentin Mertens

Date de réalisation : 08-03-2025

# TP4 : Configuration et Sécurisation d’un Serveur DNS Public

## 1. Installation et configuration de Bind en tant que serveur DNS autoritaire sur un VPS

Avant de mettre en place un serveur DNS public, il est indispensable d’avoir un nom de domaine. Pour ce TP, nous utilisons le domaine principal ephec-ti.be, et chaque groupe se voit attribuer un sous-domaine sous la forme suivante :
- l[1|2]-[#groupe].ephec-ti.be

Exemple : pour le groupe 2TL2-1, le domaine assigné sera :  

- l2-1.ephec-ti.be.

## 1.1. Préparation de l’environnement

### Organisation du VPS et structure des répertoires

Les fichiers du projet sont stockés dans /shared/TP4, qui inclut notamment un dossier config_file contenant les fichiers de configuration DNS.

### Gestion du repository GitHub et du Wiki

Le dépôt GitHub réplique fidèlement l’arborescence du serveur, ne contenant que le dossier TP4 avec sa structure interne.

### Méthode de gestion des configurations

La configuration DNS repose sur named.conf et des fichiers de zones, et est déployée via Docker avec un fichier docker-compose.yml.