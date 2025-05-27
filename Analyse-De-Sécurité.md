# 1. Identification des Biens à Protéger


![Diagramme sans nom drawio (2)](https://github.com/user-attachments/assets/7d8b61f8-d222-4479-88d9-7dc87d28b926)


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

# 3 Évaluer les risques

## Général

### Attaques par DDoS

- **Risque** : saturation des ressources réseau ou système, rendant les services inaccessibles.
- **Probabilité** : faible. L’infrastructure est de petite taille (seulement trois services), ce qui la rend peu attractive pour ce type d’attaque à grande échelle.

### Absence de mises à jour

- **Risque** : exploitation de vulnérabilités connues via des versions obsolètes de logiciels ou d’images conteneurisées.
- **Probabilité** : élevée. Les images utilisées, même lorsqu'elles sont officielles ou "vérifiées", ne sont pas toujours basées sur les dernières versions disponibles.

## VPS

### Défaillance matérielle

- **Risque** : indisponibilité prolongée des services, perte partielle ou totale de données si les sauvegardes ne sont pas fiables.
- **Probabilité** : modérée. OVH offre des garanties de redondance matérielle, mais aucun hébergeur n'est totalement à l'abri de pannes physiques.

### Intrusion physique

- **Risque** : accès non autorisé aux disques, modification malveillante du système ou installation de dispositifs d'espionnage.
- **Probabilité** : faible. Les centres de données d'OVH sont fortement sécurisés (badge, vidéo-surveillance, gardiennage), mais un scénario ciblé reste envisageable.

### Catastrophes naturelles

- **Risque** : destruction partielle ou totale des serveurs, perte définitive des données si aucune redondance géographique.
- **Probabilité** : très faible. Les data centers sont conçus pour résister à ce type d’événements, mais le risque zéro n’existe pas.

### Panne réseau externe

- **Risque** : interruption de tous les services hébergés (DNS, mail, web...) suite à une coupure entre l'utilisateur et le datacenter.
- **Probabilité** : moyenne à haute. Des incidents réseau chez les fournisseurs comme OVH (ex. erreurs BGP ou ruptures de fibre) peuvent causer une perte d’accès même si le serveur est opérationnel.

### Actes de malveillance physique

- **Risque** : dégradation du matériel, vol de serveurs, ou exfiltration de données en local.
- **Probabilité** : faible. Bien que rare, des événements comme l’incendie du datacenter OVH de Strasbourg (2021) rappellent que le risque physique existe malgré les mesures en place.

## Base de données

> 📌 MariaDB déployée en conteneur

### Port exposé publiquement

- **Risque** : accès direct non autorisé à la base par des tiers malveillants.
- **Probabilité** : moyenne. Les ports peuvent être exposés par défaut dans Docker si la configuration n’est pas rigoureuse.

### Faible cloisonnement entre conteneurs

- **Risque** : si un autre conteneur (ex. application web) est compromis, l’attaquant peut pivoter vers la base.
- **Probabilité** : élevée. Les conteneurs partagent souvent le même réseau virtuel bridge sans restrictions.

### Identifiants peu protégés

- **Risque** : vol de mots de passe s’ils sont stockés en clair dans des fichiers ou variables d’environnement.
- **Probabilité** : moyenne à forte. C’est une pratique répandue lors de déploiements rapides ou peu sécurisés.

### Volumes exposés ou mal sécurisés

- **Risque** : lecture ou modification des fichiers de données sans authentification.
- **Probabilité** : moyenne. Peut découler d’un mauvais montage de volumes ou d’un oubli de permissions.

### Utilisation du compte root

- **Risque** : si les identifiants sont compromis, la base est totalement maîtrisée.
- **Probabilité** : moyenne à élevée. Le compte root est souvent utilisé par défaut pour simplifier les connexions.

## Mailbox

> 📧 Stockage des emails des utilisateurs

### Volumes non chiffrés

- **Risque** : accès direct aux mails via les fichiers s’ils ne sont pas protégés.
- **Probabilité** : moyenne. La sécurité des volumes n’est pas toujours priorisée.

### Open relay

- **Risque** : le serveur pourrait être détourné pour envoyer du spam, nuisant à la réputation du domaine.
- **Probabilité** : faible à moyenne. Cela dépend fortement des réglages du MTA (Postfix, Exim...).

### Faible sécurité des comptes utilisateurs

- **Risque** : accès abusif à des boîtes mail via des attaques par force brute.
- **Probabilité** : élevée. Les mots de passe simples ou réutilisés sont encore courants.

## Service mail

> ✉️ Fonction d’envoi/réception (SMTP, IMAP)

### Connexions non sécurisées

- **Risque** : les identifiants ou contenus de mails peuvent être capturés (sniffing).
- **Probabilité** : moyenne. Les protocoles sécurisés comme STARTTLS sont parfois désactivés ou mal configurés.

### Mauvais paramétrage des protections d'identité

- **Risque** : les mails du domaine peuvent être usurpés, rendant le spoofing trivial.
- **Probabilité** : élevée. Les erreurs SPF/DKIM/DMARC sont fréquentes, surtout dans les petits déploiements.

### Absence d’un filtre anti-spam

- **Risque** : réception massive de spam, et risque de phishing.
- **Probabilité** : moyenne. L’installation de filtres comme SpamAssassin est souvent négligée.

## Services DNS

> 🌐 Résolution de noms et publication des services

### Réponses DNS falsifiées

- **Risque** : l’utilisateur est redirigé vers une fausse adresse IP via du cache poisoning.
- **Probabilité** : moyenne. Cela dépend de la robustesse du serveur DNS et de son cache.

### DNS comme canal de contournement

- **Risque** : exfiltration de données ou contournement des règles réseau via tunneling DNS.
- **Probabilité** : faible à moyenne. Le risque augmente si le trafic DNS sortant n’est pas surveillé.

### Pas de DNSSEC

- **Risque** : les réponses DNS ne sont pas authentifiées → possibilité de modification en transit.
- **Probabilité** : moyenne. DNSSEC est encore rarement activé par défaut.

### Transfert de zone ouvert

- **Risque** : un attaquant peut aspirer la totalité des enregistrements DNS internes.
- **Probabilité** : moyenne à forte. C’est souvent négligé dans les configurations initiales (AXFR non filtré).

## Services Web

> 💻 Applications web (front/back)

### Accès non restreint à certaines zones

- **Risque** : exposition de pages d’administration ou de données internes.
- **Probabilité** : moyenne. Le filtrage IP ou par rôle est souvent mal appliqué.

### Chiffrement faible ou obsolète

- **Risque** : les données sensibles peuvent être interceptées ou déchiffrées.
- **Probabilité** : moyenne. Cela dépend des bibliothèques utilisées et des certificats.

### Configuration incorrecte ou incomplète

- **Risque** : faille de sécurité due à des ports laissés ouverts, des services inutiles actifs, ou des identifiants par défaut.
- **Probabilité** : élevée. Les erreurs de configuration sont une des premières causes d’attaques réussies.

### Absence de journalisation et d’alertes

- **Risque** : les intrusions ou erreurs passent inaperçues, ce qui empêche toute réaction rapide.
- **Probabilité** : moyenne à élevée. Peu de petites équipes mettent en place un système de logs et d’alerting dès le début.


## 3.7. Table des risques

| #  | Menace                                       | Probabilité        | Impact                                 | Estimation du risque | Contre-mesure                                |
|----|----------------------------------------------|---------------------|----------------------------------------|-----------------------|----------------------------------------------|
| 1  | Mauvaise configuration (ports, patchs, mots de passe) | Élevée        | Failles facilement exploitables        | Élevé                 | Scan régulier (Nessus, OpenVAS), durcissement |
| 2  | Panne matérielle                              | Moyenne             | Perte de données / indisponibilité     | Élevé                 | Sauvegardes fréquentes, redondance            |
| 3  | Comptes mail mal sécurisés                    | Élevée              | Prise de contrôle de boîtes mail       | Élevé                 | Politiques mots de passe forts + MFA          |
| 4  | Mauvais contrôle d’accès                       | Moyenne             | Accès non autorisé à des zones sensibles| Élevé                | Contrôle IP, authentification renforcée       |
| 5  | Logiciel non mis à jour                      | Élevée              | Exploitation de failles connues        | Élevé                 | Politique de mise à jour régulière             |
| 6  | Exposition du port MariaDB                    | Moyenne             | Accès non autorisé                     | Élevé                 | Restriction du port via firewall               |
| 7  | Identifiants en clair                         | Moyenne à élevée    | Vol d'identifiants                     | Élevé                 | Variables d’environnement sécurisées, vault   |
| 8  | Absence de logs / monitoring                   | Moyenne à élevée    | Aucune détection d’attaque en cours    | Élevé                 | Centralisation logs, alerting, SIEM            |
| 9  | Open relay                                    | Faible à moyenne    | Usage malveillant pour spam            | Moyen                 | Restriction relay à IP internes/authentification |
| 10 | Absence de chiffrement (STARTTLS)             | Moyenne             | Interception des identifiants          | Élevé                 | Configuration stricte TLS, forçage STARTTLS   |
| 11 | DNS tunneling                                 | Faible à moyenne    | Contournement de firewall/exfiltration| Moyen                 | Inspection DNS, filtrage applicatif            |
| 12 | Failles cryptographiques                      | Moyenne             | Compromission de données               | Élevé                 | Audit des libs, chiffrement, certificats       |
| 13 | Mauvaise isolation inter-conteneurs           | Élevée              | Accès entre conteneurs compromis       | Élevé                 | Réseaux Docker personnalisés, segmentation     |
| 14 | DDoS                                          | Faible              | Déni de service temporaire             | Faible                | Reverse proxy / système anti-DDoS              |
| 15 | Transfert de zone non restreint                | Moyenne à élevée    | Fuite d’informations réseau interne    | Élevé                 | Restriction des requêtes AXFR par IP           |
| 16 | Absence de DNSSEC                             | Moyenne             | Risque falsification réponses DNS      | Moyen                 | Activation DNSSEC sur serveur + domaine        |
| 17 | Catastrophe naturelle                         | Très faible         | Perte de données / infrastructure      | Moyen                 | Sauvegardes géographiques / multi-datacenter   |
| 18 | Volumes non sécurisés (DB et Mailbox)         | Moyenne             | Accès aux données ou mails stockés     | Élevé                 | Permissions strictes, chiffrement               |
| 19 | SPF / DKIM / DMARC mal configurés              | Élevée              | Spoofing, mails refusés                 | Élevé                 | Outils validation mail (Mail-tester, etc.)     |
| 20 | Incident sécurité physique (incendie...)      | Faible              | Dommages matériels / perte de données  | Élevé                 | Sauvegarde hors site, assurance, PRA           |
| 21 | Défaillance réseau                            | Moyenne à élevée    | Perte de connectivité                   | Élevé                 | Plan de reprise réseau, supervision             |
| 22 | Absence de filtre anti-spam                    | Moyenne             | Réception massive de spam               | Moyen                 | Déploiement SpamAssassin ou équivalent          |
| 23 | Cache poisoning / spoofing                     | Moyenne             | Détournement vers serveurs malveillants| Élevé                | Serveur DNS à jour + configuration stricte     |
| 24 | Utilisation du compte root                     | Moyenne à élevée    | Contrôle total DB en cas de compromission | Élevé              | Création d’utilisateurs avec droits minimaux    |
| 25 | Volumes non sécurisés                          | Moyenne             | Compromission messages stockés          | Élevé                 | Chiffrement données + contrôle d’accès          |
| 26 | Accès physique non autorisé                    | Faible              | Compromission données, matériel         | Moyen                 | Datacenter sécurisé (OVH)                        |

# 4 Sécurité de l'Infrastructure : Contre-mesures et Gestion des Risques

##  Choisir et mettre en œuvre des contre-mesures pour contrer les risques

### Contre-mesures mises en place

- Mises à jour régulières du système et des logiciels.
- Installation et configuration de **fail2ban** pour bloquer les IP après plusieurs tentatives SSH infructueuses.
- Utilisation de clés SSH pour l’accès, désactivation de l’authentification par mot de passe.
- Configuration d’un pare-feu (**ufw**) limitant les ports ouverts au strict nécessaire.
- Application de permissions restrictives sur les fichiers sensibles.
- Mise en place du chiffrement TLS/SSL pour tous les services.
- Suppression de l’usage direct du compte root ; création de comptes utilisateurs à privilèges limités.

### Mesures à mettre en place

- Automatisation des procédures de restauration pour réduire le temps de récupération (RTO).
- Centralisation des journaux (logs) et configuration d’alertes via des outils de supervision (Zabbix, Prometheus).
- Élaboration et tests réguliers d’un plan de gestion des incidents.
- Sauvegardes automatiques quotidiennes de la base de données via des scripts **cron**.

---

## 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident

### 5.1. Risques résiduels

Malgré les mesures mises en place, certaines vulnérabilités peuvent persister :  
- Ouverture temporaire de ports lors de maintenances ou déploiements.  
- Délai entre publication et application des mises à jour, laissant une fenêtre d’exploitation.  
- Erreurs humaines lors de configurations ou manipulations.  
- Failles zero-day inconnues au moment de l’attaque.  
- Sauvegardes incomplètes pouvant ne pas couvrir certains fichiers ou bases secondaires.

### 5.2. Objectifs de reprise : RPO / RTO

#### 5.2.1. RPO (Recovery Point Objective) : 24 heures  
Durée maximale de données qu’on accepte de perdre en cas de sinistre.  
- Sauvegardes planifiées quotidiennement.  
- Acceptation de perdre jusqu’à 24h de données dans ce contexte.  
- Amélioration possible : sauvegardes différentielles/incrémentielles pour réduire ce délai.

#### 5.2.2. RTO (Recovery Time Objective) : 2 heures  
Durée maximale d’indisponibilité acceptable, incluant détection, analyse, réaction et rétablissement.  
- Pas de service critique en production, mais disponibilité souhaitée pour les démos.  
- RTO de 2h jugé correct, avec sauvegardes accessibles rapidement.

### 5.3. Détection
Pour une surveillance efficace, les outils suivants sont envisagés :  
- Centralisation des logs via **rsyslog**, **Graylog** ou **ELK**.  
- Système d’alertes temps réel avec **Prometheus** + **Alertmanager**.  
- Utilisation de **fail2ban** avec notifications sur détection d’intrusions.  
- Surveillance réseau via IDS comme **Suricata** ou **Snort**.  
- Tests réguliers d’intégrité des fichiers critiques.



### 5.4. Réaction
Procédure à suivre une fois une attaque détectée, pour minimiser les impacts :  
- Mobilisation immédiate de l’équipe technique.  
- Vérification de l’étendue de la panne (partielle ou totale).  
- Contact avec l’hébergeur ou l’équipe réseau si problème externe (DNS, routage, VPS).  
- Basculement vers le plan de reprise d’activité (PRA).  
- Communication rapide aux utilisateurs (mail, site statique) avec ETA (Estimated Time of Attack).  
- Documentation en temps réel pour analyse post-mortem.

### 5.5. Récupération
Parallèlement à la réaction, mise en œuvre du rétablissement :  
- Restauration des services à partir des dernières sauvegardes.  
- Déploiement des conteneurs/services selon l’infrastructure définie.  
- Tests fonctionnels des services critiques (base de données, web, mail).  
- Validation complète avant réouverture aux utilisateurs.  
- Mise à jour des journaux et documentation post-incident.

---

## 6. Évaluer et maintenir les contre-mesures

Pour assurer une sécurité durable, il est indispensable d’établir un processus continu :  
- Analyse régulière des menaces émergentes et évolution des contre-mesures.  
- Vérification du bon fonctionnement quotidien des outils et configurations.  
- Adaptation proactive face aux nouvelles vulnérabilités.  
- Révision périodique des procédures d’incident et des plans de sauvegarde.



## Remarque

Ce document a été rédigé avec l'aide de **ChatGPT**, qui a fourni des exemples et structuré les informations pour faciliter la rédaction.  
Cette collaboration a permis d'améliorer la clarté et la cohérence des contre-mesures et des procédures présentées.
