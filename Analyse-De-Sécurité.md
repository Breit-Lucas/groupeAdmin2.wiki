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

## Base de données

> 📌 Instance MariaDB conteneurisée

### Vulnérabilités

- **Port MariaDB exposé** : la base de données est accessible publiquement, ce qui la rend vulnérable aux scans et tentatives d’intrusion.
- **Droits root utilisés** : en cas de compromission, un accès root donne un contrôle total sur la base.
- **Absence d’isolation stricte entre conteneurs** : un service compromis pourrait accéder aux données d’un autre.
- **Informations sensibles non protégées** : mots de passe ou identifiants stockés en clair dans le code ou les fichiers de conf.
- **Volumes partagés non sécurisés** : absence de chiffrement ou de restrictions d’accès sur les volumes contenant les données.

## Mailbox

### Vulnérabilités

- **Boîtes mail non chiffrées** : les volumes contenant les mails ne sont pas protégés → risque de fuite en cas d'accès non autorisé.
- **Fonctionnement en open relay** : si le serveur permet l'envoi de mails sans authentification, il peut être utilisé pour du spam ou du phishing.
- **Sécurité faible des comptes** : mots de passe peu robustes, absence d’authentification à plusieurs facteurs.

## Service mail

### Vulnérabilités

- **Communication non chiffrée** : les messages peuvent transiter en clair et être interceptés.
- **Configuration incomplète ou incorrecte des protections anti-usurpation** : absence ou mauvaise mise en place de SPF, DKIM, DMARC favorise le spoofing.
- **Pas de filtre anti-spam** : sans outil comme SpamAssassin, le système est exposé au spam et aux tentatives de phishing.

## Services DNS

### Vulnérabilités

- **Poisoning du cache DNS** : un attaquant peut injecter de fausses réponses pour rediriger le trafic.
- **Tunnel DNS** : certaines requêtes peuvent être détournées pour faire passer du trafic malveillant en contournant les pare-feux.
- **DNSSEC non activé** : sans signature des réponses, aucune vérification de leur authenticité n’est possible.
- **Transfert de zone ouvert** : permet à un attaquant de récupérer l’ensemble des enregistrements DNS internes si non restreint.

## Services Web

### Vulnérabilités

- **Contrôle d’accès mal implémenté** : certains utilisateurs peuvent accéder à des ressources qui ne leur sont pas destinées.
- **Failles liées au chiffrement** : usage d’algorithmes faibles ou mal implémentés peut exposer des données sensibles.
- **Paramètres serveur peu sécurisés** : options par défaut ou erreurs de configuration qui augmentent la surface d’attaque.
- **Surveillance inexistante** : absence de logs ou d’alertes rend difficile la détection des comportements suspects.

> 🧠 Remarque : Ces risques sont en partie issus de l’analyse théorique vue en cours.


