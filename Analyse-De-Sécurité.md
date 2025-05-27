# 1. Identification des Biens à Protéger

## 1.1 Biens Physiques
- VPS de Martin

## 1.2 Biens Logiques
- Base de données MariaDB
- Boîtes mail des différents utilisateurs

## 1.3 Services Hébergés
- Serveur DNS
- Serveur de messagerie (Mail)
- Serveur Web

---

# 2 Lister les vulnérabilités et menaces pesant sur ces biens

> ⚠️ Tous les services (qu’ils soient hébergés sur le VPS ou via des conteneurs — DNS, mail, web) sont exposés aux attaques **DDoS** et aux risques liés à l’**absence de mises à jour**.

## VPS

> Le serveur VPS est hébergé chez **OVH**.

### Vulnérabilités physiques

- **Catastrophes naturelles** : des événements comme les inondations, les séismes ou les incendies peuvent gravement endommager les infrastructures.
- **Défauts matériels** : une panne d’un composant (disque, alimentation, etc.) peut entraîner une indisponibilité du service.
- **Accès non autorisé** : si la salle serveur est mal sécurisée, une personne malveillante peut y accéder physiquement.
- **Réseau local en panne** : la défaillance d’un switch ou d’un routeur sur le chemin d’accès peut isoler le serveur.
- **Services accessibles sans protection suffisante** : un service exposé publiquement et mal configuré peut être une faille d’entrée.
- **Mots de passe faibles** : s’ils sont simples ou réutilisés, ils peuvent être devinés ou brute-forcés.
- **Vandalisme ou vol** : les actes malveillants physiques peuvent rendre le matériel inutilisable.

### Vulnérabilités réseau

- **Port SSH exposé** : même si déplacé, le port SSH reste atteignable depuis l’extérieur et peut être ciblé par des attaques automatisées.
- **Connexion directe au serveur** : l’absence d’un bastion ou d’un point d’accès sécurisé centralisé augmente le risque en cas d’attaque.
- **Pas de double authentification (2FA)** : la connexion SSH repose uniquement sur une clé ou un mot de passe.
- **Accès ouvert à tous les services** : le web, le mail et autres services sont exposés sans restriction d’origine IP, ce qui élargit la surface d’attaque.
