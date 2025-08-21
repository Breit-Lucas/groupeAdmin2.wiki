# Analyse de sécurité

Comme convenu lors de la session de juin, nous avons recommencé notre analyse de sécurité de zéro (à l'exception du schéma).

# 1. Identification des biens

![Diagramme sans nom drawio (2)](https://github.com/user-attachments/assets/7d8b61f8-d222-4479-88d9-7dc87d28b926)

## Bien(s) physique(s)

*   _VPS_ (Virtual Private Server)

## Bien(s) logique(s)

*   _Services_ :
    *   WEB
    *   DNS
    *   MAIL
*   _Base de données_ : MariaDB
*   _Boîte de messagerie_

## Bien(s) immatériel(s)

*   _Non applicable ici_

# 2. Vulnérabilités et menaces

## 2.1. VPS

### Confidentialité :

*   **Vulnérabilité** : SSH avec mot de passe faible.
*   **Menace** : Accès illégal par une personne via un port ouvert (par exemple, SSH).

### Intégrité :

*   **Vulnérabilité** : Pas de protection anti-spam ou de mécanismes de validation des en-têtes.
*   **Menace** : Une personne peut usurper une identité avec le spoofing d'adresse e-mail, rendant les messages falsifiés difficiles à identifier.

### Disponibilité :

*   **Vulnérabilité** : Absence de mécanismes de prévention contre les attaques DDoS.
*   **Menace** : Un attaquant peut lancer une attaque DDoS, rendant les services du VPS indisponibles pour les utilisateurs.

## 2.2. Serveur DNS

### Confidentialité :

*   **Vulnérabilité** : Pas de DNSSEC (Domain Name System Security Extensions).
*   **Menace** : Attaques de type "cache poisoning" qui permettent de rediriger le trafic des utilisateurs vers des sites malveillants.

### Intégrité :

*   **Vulnérabilité** : Le serveur DNS est mal configuré (exemple : transferts de zone ouverts).
*   **Menace** : Falsification de réponses DNS permettant des attaques d'altération des résultats DNS.

### Disponibilité :

*   **Vulnérabilité** : Pas de mécanisme de redondance ou de serveurs DNS secondaires.
*   **Menace** : Si le serveur DNS principal devient indisponible, tous les autres domaines ou services peuvent devenir inaccessibles.

## 2.3. Base de données

### Confidentialité :

*   **Vulnérabilité** : Port MariaDB ouvert au public.
*   **Menace** : Attaques par force brute ou injection SQL qui permettent à un attaquant de récupérer des données.

### Intégrité :

*   **Vulnérabilité** : Pas de validation des données (comme des contrôles d'intégrité sur les tables).
*   **Menace** : Un attaquant peut altérer des données en ayant pris le contrôle du compte root ou par un malware injecté.

### Disponibilité :

*   **Vulnérabilité** : Absence de sauvegardes régulières ou de mécanismes de réplication des données.
*   **Menace** : La perte de données suite à une panne système ou une attaque peut entraîner une indisponibilité des services utilisant la base de données.

## 2.4. Serveur de messagerie (Mail)

### Confidentialité :

*   **Vulnérabilité** : Communications non chiffrées (par exemple, envoi d'e-mails en clair via SMTP).
*   **Menace** : Un attaquant peut intercepter des messages sur le réseau (attaque de type "man-in-the-middle").

### Intégrité :

*   **Vulnérabilité** : Pas d'anti-spam ou de mécanismes de validation des en-têtes (ex : SPF, DKIM, DMARC).
*   **Menace** : Une personne peut usurper une identité avec le spoofing d'adresse e-mail, rendant les messages falsifiés difficiles à identifier.

### Disponibilité :

*   **Vulnérabilité** : Absence de solutions de redondance ou de sauvegarde pour le serveur de messagerie.
*   **Menace** : Un problème technique ou une attaque (DDoS) peut rendre le serveur de messagerie indisponible.

## 2.5. Services Web

### Confidentialité :

*   **Vulnérabilité** : Utilisation d’une connexion HTTP au lieu de HTTPS ou stockage d'informations sensibles en clair.
*   **Menace** : L’attaquant intercepte les données sensibles (identifiants, mots de passe, etc.) lors de la navigation non chiffrée.

### Intégrité :

*   **Vulnérabilité** : Présence de failles permettant des attaques par injection (XSS, SQLi, etc.).
*   **Menace** : L’attaquant injecte du code SQL ou XSS, compromettant les données et l'intégrité de l'application.

### Disponibilité :

*   **Vulnérabilité** : Protection insuffisante contre les attaques DDoS ou autres attaques visant à rendre le site indisponible.
*   **Menace** : Les attaques DDoS ou autres attaques par surcharge peuvent rendre le site web ou l'application hors ligne.

## 2.6. Boîte Mail

### Confidentialité :

*   **Vulnérabilité** : Absence de chiffrement de bout en bout pour les échanges d'e-mails (par exemple, avec PGP ou S/MIME).
*   **Menace** : Interception des messages par des attaquants lors de leur transit, ce qui pourrait exposer des informations sensibles.

### Intégrité :

*   **Vulnérabilité** : Pas de mécanismes de validation des en-têtes d'e-mail.
*   **Menace** : Usurpation d'identité (spoofing) : un attaquant peut falsifier l'adresse de l'expéditeur.

### Disponibilité :

*   **Vulnérabilité** : Pas de sauvegarde automatique ou de synchronisation des e-mails sur un autre serveur.
*   **Menace** : Un problème technique ou une panne peut rendre la boîte de messagerie inaccessible.

# 3. Analyse des risques

## 3.1. Risques généraux

### Attaque DDoS
*   **Risque** : Attaque par déni de service (DDoS) qui pourrait rendre les services indisponibles.
*   **Probabilité** : Réduite pour les infrastructures de petite taille.

### Mauvaise maintenance
*   **Risque** : Exploitation de failles et de vulnérabilités.
*   **Probabilité** : Moyenne, les services ne sont pas toujours basés sur les versions les plus récentes.

## 3.2. VPS

### Problème matériel (intrusion, panne, dégâts physiques)
*   **Risque** : Risque de perte de données ou d'indisponibilité sur l'ensemble de l'infrastructure à cause de dégâts ou de pannes.
*   **Probabilité** : Assez faible, étant donné la faible taille de l'infrastructure et surtout le fait qu'elle soit sur des serveurs avec de nombreuses redondances et systèmes de protection.

## 3.3. Base de données

### Intrusion dans la base de données
*   **Risque** : Risque d'intrusion si les mots de passe sont stockés dans la BDD ou si le compte root n'est pas désactivé.
*   **Probabilité** : Forte si le déploiement se fait de manière non sécurisée.

### Mauvaise configuration du réseau
*   **Risque** : Si le réseau est mal configuré, des volumes peuvent se retrouver au mauvais endroit et par conséquent mener à des vols de données.
*   **Probabilité** : Élevée si le réseau virtuel au sein du VPS n'est pas correctement monté et sécurisé.

## 3.4. Service web

### Aucun ou peu de chiffrement des données
*   **Risque** : Avec un mauvais chiffrement des données ou des requêtes, une personne mal intentionnée pourrait intercepter les requêtes.
*   **Probabilité** : Modérée si on utilise les bons systèmes de chiffrement.

### Mauvaise configuration
*   **Risque** : Si un service web est mal configuré, des ports ouverts ou des comptes administrateur non utilisés peuvent être à l'origine d'intrusions.
*   **Probabilité** : Forte, la configuration d'une infrastructure est souvent la protection la plus importante.

## 3.5. DNS

### Empoisonnement du cache (Cache poisoning)
*   **Risque** : De fausses entrées DNS sont injectées dans le cache DNS.
*   **Probabilité** : De faible à moyenne si le cache est bien sécurisé.

### DNS non sécurisé
*   **Risque** : Si DNSSEC n'est pas activé, une personne malveillante peut modifier les informations des réponses car elles ne seront pas authentifiées.
*   **Probabilité** : Relativement faible si on active DNSSEC, mais peut facilement être oublié.

### Espionnage des requêtes
*   **Risque** : Si les requêtes DNS ne sont pas chiffrées, il est possible d'espionner le trafic DNS.
*   **Probabilité** : Faible, dans ce cas-ci le trafic DNS n'est pas considéré comme critique.

## 3.6. Service mail

### Boîte mail non sécurisée
*   **Risque** : Si des mots de passe sont trop faibles ou s'ils peuvent être volés (erreur humaine), les risques d'intrusion sont élevés.
*   **Probabilité** : Élevée, les attaques par phishing ou par faux e-mails sont très courantes et parfois très bien faites.

### Interception des e-mails
*   **Risque** : Si les communications ne sont pas chiffrées, il y a un risque d'interception des e-mails et de potentiels vols de données.
*   **Probabilité** : Élevée, surtout pour des petites infrastructures mal implémentées.

### Aucun filtre anti-spam
*   **Risque** : Si aucun filtre anti-spam n'est implémenté (SpamAssassin par exemple), il est possible de ralentir le trafic des e-mails avec du spam.
*   **Probabilité** : Relativement faible pour de petites structures car il n'y a aucun intérêt pour les attaquants.

## 3.7. Tableau des risques

| #  | Menace                                                               | Type                 | Probabilité | Impact                               | Estimation du risque | Contre-mesure                                                                    |
|----|----------------------------------------------------------------------|----------------------|-------------|--------------------------------------|----------------------|----------------------------------------------------------------------------------|
| 1  | Accès non autorisé                                                   | Sécurité / Intégrité | Modérée     | Fort                                 | Fort                 | Mise en place d’authentification SSH et désactivation du root                    |
| 2  | Exploitation de vulnérabilité                                        | Sécurité / Intégrité | Modérée     | Fort                                 | Fort                 | Maintenance régulière et application des correctifs                              |
| 3  | Interception de données sensibles (mdp, clés)                        | Confidentialité      | Modérée     | Fort                                 | Fort                 | Sécurisation et chiffrement des connexions (TLS/SSH)                             |
| 4  | Attaque par force brute ou injections SQL (BDD)                      | Confidentialité      | Modérée     | Fort (présence de mdp dans la DB)    | Fort                 | Sécurisation des requêtes, usage de requêtes préparées                           |
| 5  | DDoS ou surconsommation de ressources via des requêtes récursives abusives (DNS flood) | Disponibilité        | Modérée     | Fort                                 | Fort                 | Mise en place de redondance ou de serveurs DNS secondaires                       |
| 6  | Attaque DDoS                                                         | Disponibilité        | Modérée     | Moyen                                | Moyen                | Mise en place de protections anti-DDoS / anti-spam                               |
| 7  | Endommagement des données (panne matérielle)                         | Intégrité            | Faible      | Fort                                 | Moyen                | Création de redondance et mise en place de sauvegardes                           |
| 8  | DNS spoofing ou falsification de réponse                             | Sécurité / Intégrité | Modérée     | Moyen                                | Moyen                | Mettre en place DNSSEC pour assurer l’intégrité des réponses DNS et sécurisation du cache DNS |
| 9  | Usurpation d’identité, phishing, spam                                | Sécurité             | Modérée     | Moyen                                | Moyen                | Prévenir les potentielles cibles du danger                                     |
| 10 | Interception des messages via une attaque de type man-in-the-middle  | Confidentialité      | Faible      | Fort                                 | Modéré               | Chiffrement des messages                                                         |
| 11 | Analyse du trafic DNS (espionnage)                                   | Confidentialité      | Modérée     | Faible                               | Faible               | Chiffrement des requêtes                                                         |

# 4. Contre-mesures

Différentes mesures ont été mises en place pour prévenir les menaces potentielles. Les plus importantes sont probablement les protections principales comme l’authentification SSH ou la désactivation de l’accès root.

Des filtres anti-spam, des protections anti-DDoS et un serveur DNS de secours ont également été mis en place. Pour ce qui est du vol potentiel d’informations, les connexions ont été chiffrées de bout en bout. On pourrait également sécuriser les entrées dans les formulaires ou autres entrées utilisateur pour éviter les injections SQL.

Enfin, une attaque moins courante dans ce cas, mais contre laquelle il faudrait pouvoir se défendre, est l'attaque par phishing ou par chantage pour voler des mots de passe. Pour cela, la solution la plus simple et efficace est d’informer sur les bonnes pratiques à adopter.

# 5. Gestion des risques résiduels et procédures de détection/réaction/récupération

## Risques résiduels

Dans les niveaux de risques, le risque résiduel est le plus faible. Il persiste malgré les différentes mesures de protection mises en place. Il est important de le prendre en compte.

Il est divisé en 3 parties :

*   **Risques techniques :**
    *   Attaques DDoS
    *   Erreur de sauvegarde
    *   Faille zero-day

*   **Risques humains :**
    *   Ingénierie sociale
    *   Techniques de Phishing
    *   Mauvaise configuration
    *   Fuite de données suite à une mauvaise gestion des accès

*   **Risques liés au fournisseur :**
    *   Intrusion au sein de l'entreprise du fournisseur
    *   Indisponibilité du service suite à une erreur du fournisseur

## RPO et RTO

### _**RPO**_ (Recovery Point Objective)

*   Fenêtre de perte de données acceptable en cas d'incident.
    *   **Temps estimé :** Un jour
    *   Grâce à des sauvegardes fréquentes, on permet de diminuer la perte de données maximale autorisée. Plus la fréquence de sauvegarde est élevée, plus le RPO diminue.

### _**RTO**_ (Recovery Time Objective)

*   Durée maximale durant laquelle un service ou une application peut rester indisponible.
    *   **Temps estimé :** Une heure
    *   Dépend du service impacté. La remise en état est rapide en fonction de l'ancienneté de la dernière sauvegarde.

# 6. Amélioration continue

La sécurité de cette infrastructure, bien que de niveau moyen, devrait être suffisante pour le moment. Cependant, il est important de maintenir et de faire évoluer cette sécurité afin de parer aux futures éventualités. Pour cela, il est du devoir du responsable de la sécurité de :

*   Se tenir à jour de l’évolution des menaces potentielles qui pourraient impacter l’infrastructure.
*   Faire régulièrement des vérifications complètes pour s'assurer qu’il n’y ait aucune erreur.
*   Faire évoluer l’infrastructure pour corriger les éventuels bugs et la rendre plus robuste.

# 7. Sources

*   https://www.forum-des-competences.org/
*   https://www.acronis.com/fr-fr/
*   https://www.hosteur.com/web
*   https://www.axido.fr/


LA SYNTAXE ET L'ORTHOGRAPHE DE CE TRAVAIL ONT ETE CORRIGE PAR L'IA. 