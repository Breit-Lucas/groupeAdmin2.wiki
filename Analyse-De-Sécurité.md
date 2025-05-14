## 1. Identification des Biens à Protéger

### Biens Physiques

* **VPS de Martin** : Hébergé chez OVH, il supporte les différents services (DNS, mail, web) nécessaires au bon fonctionnement de l’infrastructure.

### Biens Logiques

* **Base de données MariaDB** : Contient les données critiques de l’application.
* **Mailbox des utilisateurs** : Stocke les messages et informations personnelles des utilisateurs.

### Services

* **DNS** : Assure la résolution des noms de domaine.
* **Mail** : Gère l’envoi et la réception de courriels.
* **Web** : Héberge l’interface frontale de l’application.

## 2. Identification des Vulnérabilités et Menaces

> **Remarque :** Tous les services sont exposés aux attaques DDoS et aux risques liés à l'absence de mises à jour régulières.

### 2.1 VPS

* **Panne matérielle** : Risque d’indisponibilité prolongée.
* **Accès physique non autorisé** : Compromission des données.
* **Catastrophes naturelles** : Perte totale ou partielle des données.
* **Défaillance de l’infrastructure réseau** : Perturbation des services.
* **Incidents de sécurité physique** : Dommages matériels, perte de données.

### 2.2 Base de Données

* **Exposition du port MariaDB** : Risque d’accès non autorisé.
* **Mauvaise isolation inter-conteneurs** : Risque d’intrusion d’un conteneur vers un autre.
* **Identifiants stockés en clair** : Compromission possible si un attaquant y accède.
* **Volumes non sécurisés** : Fichiers de données accessibles sans restriction.
* **Utilisation du compte root** : Accès total à la base en cas de compromission.

### 2.3 Mailbox

* **Volumes non sécurisés** : Risque d’accès ou de modification directe des courriels.
* **Open relay** : Possibilité d’envoyer du spam à partir du serveur.
* **Comptes mal sécurisés** : Accès abusif facilité par des mots de passe faibles.

### 2.4 Service Mail

* **Absence de chiffrement (STARTTLS)** : Interception possible des identifiants.
* **Mauvaise configuration de SPF, DKIM, DMARC** : Spoofing et classification en spam.
* **Absence d’anti-spam** : Réception massive de courriers indésirables.

### 2.5 Services DNS

* **Injection d’informations falsifiées** : Détournement vers de fausses adresses.
* **Tunneling DNS** : Exfiltration de données à travers le protocole DNS.
* **Absence de DNSSEC** : Les réponses DNS peuvent être modifiées en transit.
* **Fuite d’informations par transfert de zone** : Un attaquant peut récupérer l’ensemble des hôtes du domaine.

### 2.6 Services Web

* **Mauvais contrôle d’accès** : Certaines zones sensibles peuvent être accessibles publiquement.
* **Failles cryptographiques** : Compromission possible des données.
* **Mauvaises configurations de sécurité** : Ports exposés, services non patchés, mots de passe par défaut.
* **Surveillance insuffisante** : Les attaques peuvent passer inaperçues.

## 3. Évaluation des Risques

### 3.0 Général

* **DDoS (Déni de service distribué)**

  * **Risque** : Indisponibilité temporaire des services.
  * **Probabilité** : Faible, compte tenu de la petite taille de l'infrastructure (3 services).

* **Logiciels non mis à jour**

  * **Risque** : Failles de sécurité non corrigées, exposition aux vulnérabilités connues.
  * **Probabilité** : Élevée, les versions utilisées ne sont pas toujours les plus récentes.

### 3.1 VPS

* **Panne matérielle**

  * **Risque** : Indisponibilité prolongée, perte de données si les sauvegardes sont incomplètes.
  * **Probabilité** : Moyenne, malgré les redondances d'OVH, le risque matériel existe.

* **Accès physique non autorisé**

  * **Risque** : Compromission des données, altération ou vol d’informations.
  * **Probabilité** : Faible, les centres OVH sont bien sécurisés, mais le risque n’est pas nul.

* **Catastrophes naturelles**

  * **Risque** : Perte de matériel, interruption de service prolongée.
  * **Probabilité** : Très faible, les datacenters sont conçus pour résister à ces risques.

* **Défaillance de l’infrastructure réseau**

  * **Risque** : Interruption des services DNS, mail, web.
  * **Probabilité** : Moyenne à élevée, OVH peut subir des incidents réseau (BGP, fibre optique).

* **Incidents de sécurité physique**

  * **Risque** : Dommages matériels, perte de données.
  * **Probabilité** : Faible, mais des événements exceptionnels peuvent survenir (incendie de Strasbourg en 2021).

### 3.2 Base de Données

* **Exposition du port MariaDB**

  * **Risque** : Accès non autorisé.
  * **Probabilité** : Moyenne, si la configuration Docker est laxiste.

* **Mauvaise isolation inter-conteneurs**

  * **Risque** : Accès d’un conteneur compromis vers un autre.
  * **Probabilité** : Élevée, les réseaux Docker partagés facilitent ce risque.

* **Identifiants stockés en clair**

  * **Risque** : Vol d'identifiants en cas de compromission du conteneur.
  * **Probabilité** : Moyenne à élevée.

* **Volumes non sécurisés**

  * **Risque** : Accès non restreint aux données stockées.
  * **Probabilité** : Moyenne, surtout en cas de mauvaises permissions.

* **Utilisation du compte root**

  * **Risque** : Prise de contrôle totale en cas de compromission.
  * **Probabilité** : Moyenne à élevée.

### 3.3 Mailbox

* **Volumes non sécurisés**

  * **Risque** : Accès ou modification directe des courriels.
  * **Probabilité** : Moyenne.

* **Open relay**

  * **Risque** : Usage du serveur pour envoyer du spam.
  * **Probabilité** : Faible à moyenne, selon la configuration SMTP.

* **Comptes mail mal sécurisés**

  * **Risque** : Compromission par force brute ou devinette.
  * **Probabilité** : Élevée.

### 3.4 Service Mail

* **Absence de chiffrement (STARTTLS)**

  * **Risque** : Interception de données sensibles.
  * **Probabilité** : Moyenne.

* **Mauvaise configuration SPF, DKIM, DMARC**

  * **Risque** : Spoofing, classification en spam.
  * **Probabilité** : Élevée.

* **Absence d’anti-spam**

  * **Risque** : Réception massive de spams.
  * **Probabilité** : Moyenne.

### 3.5 Services DNS

* **Injection d’informations falsifiées**

  * **Risque** : Redirection vers des adresses malveillantes.
  * **Probabilité** : Moyenne.

* **DNS tunneling**

  * **Risque** : Exfiltration de données ou contournement de pare-feu.
  * **Probabilité** : Faible à moyenne.

* **Absence de DNSSEC**

  * **Risque** : Modifications non détectées des réponses DNS.
  * **Probabilité** : Moyenne.

* **Fuite d’informations par transfert de zone**

  * **Risque** : Accès à la liste complète des hôtes du domaine.
  * **Probabilité** : Moyenne à élevée.

### 3.6 Services Web

* **Mauvais contrôle d’accès**

  * **Risque** : Zones sensibles accessibles publiquement.
  * **Probabilité** : Moyenne.

* **Failles cryptographiques**

  * **Risque** : Compromission des données.
  * **Probabilité** : Moyenne.

* **Mauvaise configuration de sécurité**

  * **Risque** : Ports exposés, services non patchés, mots de passe par défaut.
  * **Probabilité** : Élevée.

* **Surveillance insuffisante**

  * **Risque** : Les attaques ne sont pas détectées.
  * **Probabilité** : Moyenne à élevée.

## 4. Choix et Mise en Œuvre des Contre-Mesures

### 4.0 Général

* **Mise à jour régulière des services** :

  * Objectif : Réduire les vulnérabilités liées aux failles connues.
  * Mise en place : Automatisation avec un script de mise à jour hebdomadaire (apt-get update/upgrade, Docker pull).
  * Priorité : Élevée.

* **Sauvegarde régulière des données** :

  * Objectif : Prévenir les pertes de données en cas de panne matérielle ou d’attaque.
  * Mise en place : Sauvegarde incrémentale quotidienne et complète chaque semaine vers un stockage externe chiffré.
  * Priorité : Très élevée.

* **Surveillance et alertes en temps réel** :

  * Objectif : Détecter les comportements anormaux et les tentatives d’intrusion.
  * Mise en place : Utilisation de Fail2Ban, Wazuh, et un monitoring centralisé (Zabbix, Prometheus).
  * Priorité : Élevée.

### 4.1 VPS

* **Firewall applicatif (iptables, UFW)** :

  * Objectif : Restreindre l’accès aux ports critiques (SSH, MariaDB, Mail).
  * Mise en place : Autoriser uniquement les IP autorisées, limitation par géolocalisation.
  * Priorité : Très élevée.

* **Accès SSH sécurisé** :

  * Objectif : Empêcher les tentatives de brute force.
  * Mise en place : Utilisation de clés SSH, désactivation de l’accès par mot de passe, changement du port SSH.
  * Priorité : Élevée.

* **Chiffrement des disques** :

  * Objectif : Sécuriser les données en cas d’accès physique non autorisé.
  * Mise en place : LUKS pour le chiffrement complet du disque.
  * Priorité : Moyenne.

### 4.2 Base de Données

* **Authentification renforcée** :

  * Objectif : Protéger l’accès à la base de données.
  * Mise en place : Utilisation de mots de passe forts et stockage sécurisé (vault, .env chiffré).
  * Priorité : Élevée.

* **Chiffrement des données au repos (at rest)** :

  * Objectif : Protéger les informations sensibles.
  * Mise en place : Chiffrement des volumes Docker (eCryptfs, LUKS).
  * Priorité : Élevée.

* **Isolation des conteneurs** :

  * Objectif : Empêcher les mouvements latéraux entre services.
  * Mise en place : Réseaux Docker isolés, namespace.
  * Priorité : Moyenne.

### 4.3 Mailbox

* **Chiffrement des mails (PGP, S/MIME)** :

  * Objectif : Sécuriser le contenu des messages.
  * Mise en place : Formation des utilisateurs et implémentation automatique.
  * Priorité : Moyenne.

* **Configuration anti-spam (SpamAssassin, Rspamd)** :

  * Objectif : Réduire les courriers indésirables.
  * Mise en place : Intégration au serveur mail avec filtres configurés.
  * Priorité : Élevée.

### 4.4 Service Mail

* **STARTTLS et SSL/TLS** :

  * Objectif : Sécuriser les communications.
  * Mise en place : Forcer l’utilisation de TLS pour tous les échanges.
  * Priorité : Très élevée.

* **SPF, DKIM, DMARC configurés correctement** :

  * Objectif : Éviter le spoofing et renforcer la légitimité des mails.
  * Mise en place : Ajout des entrées DNS et vérification avec MXToolbox.
  * Priorité : Très élevée.

### 4.5 Services DNS

* **DNSSEC activé** :

  * Objectif : Empêcher le spoofing DNS.
  * Mise en place : Activation chez OVH et configuration dans les entrées DNS.
  * Priorité : Élevée.

* **Limitation des transferts de zone** :

  * Objectif : Restreindre l’accès à la liste des enregistrements DNS.
  * Mise en place : Restreindre aux IP autorisées.
  * Priorité : Moyenne.

### 4.6 Services Web

* **HTTPS avec certificat SSL** :

  * Objectif : Sécuriser les échanges client-serveur.
  * Mise en place : Certbot ou Let’s Encrypt, redirection HTTP → HTTPS.
  * Priorité : Très élevée.

* **Sécurité applicative (CSP, X-Content-Type-Options)** :

  * Objectif : Éviter les attaques XSS et les injections.
  * Mise en place : Ajout d’en-têtes HTTP de sécurité.
  * Priorité : Élevée.

* **Contrôle d’accès renforcé** :

  * Objectif : Limiter l’accès aux zones sensibles.
  * Mise en place : Authentification forte et segmentation des privilèges.
  * Priorité : Moyenne.

## 5. Anticiper les Risques Résiduels et Gérer les Incidents (Détection, Réaction et Récupération)  

### 5.1. Évaluation des Objectifs de Récupération (RPO, RTO)  

#### 5.1.1. **Recovery Point Objective (RPO)**  
**Définition :**  
Le RPO (Recovery Point Objective) représente le laps de temps maximal de perte de données qu’une organisation peut tolérer lors d’un incident. Cet indicateur permet de définir la fréquence des sauvegardes pour garantir un retour à l’état antérieur en cas de panne ou de cyberattaque.  

Dans le cadre de l’entreprise fictive **"WoodyToys"**, les données sont principalement statiques, notamment la base de données. Cela permet de ne pas définir de RPO strict, puisque les données ne changent pas fréquemment. Un simple backup déporté sur un site externe permet de restaurer l’intégralité en cas de corruption.  
En revanche, les boîtes mail contenant des informations critiques nécessitent une attention particulière. Pour limiter l'impact d’une éventuelle perte, un RPO de **24 heures** est recommandé, avec des sauvegardes régulières.  

#### 5.1.2. **Recovery Time Objective (RTO)**  
**Définition :**  
Le RTO (Recovery Time Objective) détermine le temps maximal acceptable pour restaurer un service après un incident. Cette durée inclut la détection, l’analyse, la réaction ainsi que la mise en place des solutions de secours nécessaires.  

Pour **WoodyToys**, les services ne sont pas soumis à une exigence de disponibilité critique, car ils sont principalement utilisés lors de démonstrations. Néanmoins, un RTO de **48 heures** est conseillé pour garantir un retour à un fonctionnement normal dans un délai raisonnable.  

### 5.2. **Détection**  
La mise en place d’outils de surveillance réseau est essentielle pour identifier rapidement les tentatives d'intrusion et les comportements anormaux. Des solutions comme **Fail2ban**, **Suricata** ou des systèmes de détection d'intrusion (IDS) permettent de prévenir les attaques.  

### 5.3. **Réaction**  
Une fois une attaque détectée, il est crucial d'agir rapidement pour en limiter l'impact. Cela inclut :  
- L’isolation des services compromis.  
- La mise en œuvre de plans de reprise d’activité.  
- La mobilisation des ressources humaines et techniques pour résoudre l’incident.  

L’objectif principal est de stopper l’attaque, protéger les données sensibles et limiter les dégâts.  

### 5.4. **Récupération**  
Parallèlement à l’action corrective, la phase de récupération permet de restaurer le fonctionnement normal des services :  
- Restauration des sauvegardes sécurisées.  
- Réactivation des services sur des infrastructures de secours si nécessaire.  
- Vérification de l'intégrité des données avant la remise en production.  
  

## 6. Évaluer et Maintenir les Contre-Mesures  

Pour garantir la sécurité de l'infrastructure sur le long terme, un processus d’évaluation et de mise à jour des contre-mesures doit être établi. 

! Ce rapport a été réalisé avec l'aide de ChatGPT pour la rédaction et l'organisation des différentes sections de sécurité informatique. !