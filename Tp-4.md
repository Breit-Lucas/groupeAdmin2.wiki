Noms des auteurs : Martin Stocq Lucas Breitenstein Corentin Mertens

Date de réalisation : 08-03-2025

# TP4 : Configuration et Sécurisation d’un Serveur DNS Public

## 1. Installation et configuration de Bind en tant que serveur DNS autoritaire sur un VPS

Avant de mettre en place un serveur DNS public, il est indispensable d’avoir un nom de domaine. Pour ce TP, nous utilisons le domaine principal ephec-ti.be, et chaque groupe se voit attribuer un sous-domaine sous la forme suivante :
- l[1|2]-[#groupe].ephec-ti.be

Exemple : pour le groupe 2TL2-8, le domaine assigné sera :  

- l2-8.ephec-ti.be.

## 1.1. Préparation de l’environnement


### Gestion du repository GitHub et du Wiki

Le dépôt GitHub réplique fidèlement l’arborescence du serveur, ne contenant que le dossier TP4 avec sa structure interne.

### Organisation du VPS et structure des répertoires

Les fichiers du projet sont stockés dans /shared/TP4, qui inclut notamment un dossier config_file contenant les fichiers de configuration DNS.

### Méthode de gestion des configurations

La configuration DNS repose sur named.conf et des fichiers de zones, et est déployée via Docker avec un fichier docker-compose.yml.

## 1.2. Mise en place du serveur DNS autoritaire

### 1.2.1. Premier test du conteneur

Observations et analyse du comportement initial de Bind avant toute configuration.

### 1.2.2. Configuration du mode autoritaire

- Justification de la désactivation de la récursion pour des raisons de sécurité, afin d’éviter une utilisation détournée du serveur comme résolveur public.

- Explication des différentes options activées dans Bind.

- Discussion sur la nécessité ou non d’une zone inverse pour le sous-domaine.

Extrait du fichier de zone : l2-8.zone

```conf

$TTL 86400
@       IN      SOA     ns.l2-8.ephec-ti.be. hostmaster.l1-1.ephec-ti.be. (
                                        2025022801 ; Numéro de série
                                        21600      ; Rafraîchissement
                                        3600       ; Tentative de nouvelle vérification
                                        604800     ; Expiration
                                        86400 )    ; Durée minimale du cache

        IN      NS      ns.l2-8.ephec-ti.be.
        IN      A       54.36.182.41
ns      IN      A       54.36.182.41
www     IN      CNAME   ns
```

Extrait du fichier de configuration : named.conf

```conf
directory "/var/cache/bind";

// Masquer la version du serveur pour éviter l’exploitation de failles connues
version "not currently available";

allow-query { any; };
allow-query-cache { none; };
recursion no;

zone "l2-8.zone" {
  type master;
  file "/etc/bind/l2-8.zone";  # Mettre à jour le chemin vers le fichier de zone dans le conteneur
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};

```

## 1.2.3. Création d’une image Docker pour Bind

- Validation de l’image et tests pour s’assurer du bon fonctionnement.
- Explication de la création du Dockerfile pour le serveur DNS.


## 1.3. Délégation de la zone

- Captures d’écran démontrant le bon fonctionnement de la délégation.
- Indication des Resource Records nécessaires pour la délégation.

## 1.4. Validation du serveur DNS autoritaire

- Explication détaillée des tests effectués.
- Identification des points d’amélioration et corrections avec preuves avant/après.
- Vérification avec Zonemaster.