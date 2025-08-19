Comme convenu lors de la session de juin, nous avons recommencer notre analyse de sécurité de 0 (à l'exception du schema).


#  1. Identification des biens

![Diagramme sans nom drawio (2)](https://github.com/user-attachments/assets/7d8b61f8-d222-4479-88d9-7dc87d28b926)

## Bien(s) physique(s)

* _VPS_ (Virtual Private Server)

## Bien(s) logiques(s)

* _Services_ : 
  - WEB
  - DNS
  - MAIL

* _Base de donnée_ : MariaDB

* _Boite de messagerie_ 

## Bien(s) immatériel(s)

_Non applicable ici_


#  2. Vulnérabilités et menaces

## 2.1 . VPS 

### Confidentialité :

- **Vulnérabilité** : (exemple, SSH avec mot de passe faible).

- **Menace** :  Accès illégal par une personnes par un port ouvert (par exemple ssh )
 

### Intégrité :

- **Vulnérabilité** : pas de protection anti-spam ou de mécanismes de validation des en-têtes

- **Menace** : Une personnes peux usurper une identité avec le spoofing d'adresse mail , rendant les message falsifiés difficiles à identifier.

### Disponibilité

- **Vulnérabilité** : Absence de mécanismes de prévention contre les attaques DDoS.

- **Menace** : Un attaquant peut lancer une attaque DDoS, rendant les services du VPS indisponibles pour les utilisateurs.

## 2.2 Serveur DNS

### Confidentialité :


- **Vulnérabilité** : pas de DNSSEC (Domain Name System Security Extensions)

- **Menace** : Attaques de cache poisoning qui va permettre de rediriger le trafic des utilisateurs vers des sites malveillants.

### Intégrité :

- **Vulnérabilité** : le serveur dns est mal configuré ( exemple : transferts de zone ouverts ) .

- **Menace** : Falsification de réponses DNS permettant des attaques d'altération des résultats DNS.

### Disponibilité

- **Vulnérabilité** : Pas de mécanisme contre la redondance ou de serveurs DNS secondaires.

- **Menace** : Si le serveur DNS principal devient indisponible, tout les autres domaine ou des services  peut devenir inaccessibles.

## 2.3 Base de données 
 
### Confidentialité : 
 
- **Vulnérabilité** : Port MariaDB ouvert au public  

-  **Menace** : Attaques par brute force ou injection SQL qui permettent à un attaquant de récupérer des données. 

### Intégrité :

- **Vulnérabilité** : pas de validation des données (comme des contrôles d'intégrité sur les tables).

- **Menace** :  un attaquant peut altérer des données en ayant pris le contrôle du compte root ou par un malware injecté.

### Disponibilité : 

- **Vulnérabilité** : Absence de sauvegardes régulières ou de mécanismes de réplication des données.

- **Menace** : La perte de données suite à une panne système ou une attaque peut entraîner une indisponibilité des services utilisant la base de données.

 
## 2.4 Serveur de messagerie (Mail) 
 

### Confidentialité : 
 
- **Vulnérabilité** :  Communications non chiffrées par exemple envoie de mail en clair via SMTP  

- **Menace** :  un attaquant peut intercepter des messages sur le reseaux (attaque de type man-in-the-middle)  

### Intégrité :

- **Vulnérabilité** : pas de anti-spam ou de mécanismes de validation des en-têtes (ex : SPF, DKIM, DMARC).

- **Menace** : Une personnes peux usurper une identité avec le spoofing d'adresse mail , rendant les message falsifiés difficiles à identifier.

### Disponibilité :

- **Vulnérabilité** : Absence de solutions de redondance ou de sauvegarde pour le serveur de messagerie.

- **Menace** : Un problème technique ou une attaque (DDoS) peut rendre le serveur de messagerie indisponible
 
## 2.5 Services Web 

### Confidentialité : 

- **Vulnérabilité**:  Utilisation d’une connexion HTTP au lieu de HTTPS ou stockage d'informations sensibles en clair. 

- **Menace** : l’attaquant intercepte les données sensibles (identifiants, mots de passe, etc.)  lors de la navigation non chiffrée. 

### Intégrité :

- **Vulnérabilité** : laisser des failles pour des attaques par injection (XSS, SQLi, etc.). 

- **Menace** : l’attaquant  injecte du  SQL ou XSS, compromettant les données et l'intégrité de l'application. 

### Disponibilité : 

- **Vulnérabilité** : pas assez de protection contre les attaques DDoS ou autres attaques visant à rendre le site indisponible.

- **Menace** : Les attaques DDoS ou autres attaques par surcharge peuvent rendre le site web ou l'application hors ligne.

## 2.6 Boîte Mail 

### Confidentialité :

- **Vulnérabilité** : Absence de chiffrement de bout en bout pour les échanges de mails (par exemple, avec PGP ou S/MIME).

- **Menace** : Interception des messages par des attaquants lors de leur transit, ce qui pourrait exposer des informations sensibles . 

### Disponibilité :

- **Vulnérabilité** : Pas de sauvegarde automatique ou de synchronisation des emails sur un autre serveur.

- **Menace** : Un problème technique ou une panne peut rendre la boîte de messagerie inaccessible

### Vulnérabilité :

- **Vulnérabilité** : pas de mécanismes de validation des en-têtes d'email 

- **Menace** : Usurpation d'identité (spoofing) : Un attaquant peut falsifier l'adresse de l'expéditeur 

#  3.1 Analyse des risques
## 3.1.1 risques général
### Attaque Ddos
- **risque** : attaque par déni de service (Ddos) qui pourrait rendre les services indisponnibles 
- **probabilité** : réduite pour les infrastructure de petites tailles

### Mauvaise maintenance
- **risque** : exploitation de faille et de vulnérabilités
- **probabilité** : moyenne, les services ne sont pas toujours basée sur les version les plus récentes 

## 3.1.2 vps
### problème matériel (intrusion, panne, dégâts physique )
- **risque** : risque de perte de donnée ou d'indisponibilité sur l'ensemble de l'infrastructure a cause de dégats ou de panne
- **probabilité** : assez faible, étant donnés la faible taille de l'infrastructure et surtout le fait qu'elle soit sur des server avec de nombreuse redondance et systèmes de protection

## 3.1.3 base de donnée
### intrusion dans la base de données
- **risque** : risque d'intrusion si les mdp sont stocké dans la bdd ou si le compte root n'est pas désactivé
- **Probabilité** : forte si le déployement se fait de manière non-sécurisée

### mauvaise configuration du réseau
- **risque** : si le raiseau est mal configurer,des volumes peuvent se retrouver au mauvais endroit et par conséquent mener a des vols de données
- **probabilité** : élevée si le reseau virtuel au sein du vps n'est pas correctement monté et sécurisé

## 3.1.4 service web
### aucun ou peu de chiffrement des données 
- **risque** : avec un mauvais chiffrement des données ou des requetes, une personne mal intentionnée pourrait intercepter les requêtes
- **probabilité** :  modérée si on utilise les bon systèmes de chiffrement

### mauvaise configuration
- **risque** : si un service web est mal configurer, des ports ouvert ou des compte administrateur non utilisés peuvent être a l'origine d'intrusion
- **probabilité**:forte, la configuration d'une infrastructure est souvent la protection la plus importante

## 3.1.5 Dns
### empoisonnement du cache
- **risque** : de fausse entrée dns sont injectée dans le cache Dns(cache poisoning)
- **probabilité** : de faible a moyenne si le cache est bien sécurisé

### Dns non sécuriser 
- **risque** : si DNSSEC n'est pas activé, une personne malveillante peut modifier les information des reponse car elle ne seront pas authentifiées 
- **probabilité** : relativement faible si on active le DNSSEC, mais peut facilement etre oublié

### Espionnage des requetes
- **risque** : si les requetes dns ne sont pas chiffrer, il est possible d'espionner le traffic dns
- **probabilité**:faible,dans ce cas ci le trafic dns n'est pas important

## 3.1.6 service mail
### boite mail non sécurisée
- **risque**: si des mdp sont trop faible ou s'il peuvent être volé (erreur humaine) les risques d'intrusions sont élevés
- **probabilité** : élevée , les attaque au phishing ou au faux mail sont très courantes et parfois très bien fait

### interception des mails
- **risque** : si les communications ne sont pas chiffrées, il y a un risque d'interception des mails et de potentiels vols de données
- ** probabilité**:élevée surtout pour des petites infrastructures mal implémentée

### aucun filtre anti-spam
- **risque** : si aucun film anti-spam n'est implémenté (SpamAssassin par exemple) il est possible de ralentir le traffic des mail avec du spam
- **probabilité** : relativement faible pour des petites structure car aucun intérêt


## 3.2 tableau des risques 

Voici le tableau mis à jour avec les informations que vous avez fournies sur les menaces liées au DNS et au courrier électronique :

Absolument. Voici le tableau mis à jour avec votre dernier ajout et trié par ordre décroissant d'estimation du risque.

| #  | Menace                                                               | Type                 | Probabilité | Impact                               | Estimation du risque | Contre-mesure                                                                    |
|----|----------------------------------------------------------------------|----------------------|-------------|--------------------------------------|----------------------|----------------------------------------------------------------------------------|
| 1  | Accès non autorisé                                                   | Sécurité / Intégrité | Modérée     | Fort                                 | Fort                 | Mise en place d’authentification SSH et désactivation du root                    |
| 2  | Exploitation de vulnérabilité                                        | Sécurité / Intégrité | Modérée     | Fort                                 | Fort                 | Maintenance régulière et application des correctifs                              |
| 3  | Interception de données sensibles (mdp, clés)                        | Confidentialité      | Modérée     | Fort                                 | Fort                 | Sécurisation et chiffrement des connexions (TLS/SSH)                             |
| 4  | Attaque brute-force ou injections SQL (BDD)                          | Confidentialité      | Modérée     | Fort (présence de mdp dans la DB)    | Fort                 | Sécurisation des requêtes, usage de requêtes préparées                             |
| 5  | DDoS ou surconsommation de ressources via des requêtes récursives abusives (DNS flood) | Disponibilité        | Modérée     | Fort                                 | Fort                 | Mise en place de redondance ou de serveurs DNS secondaires                         |
| 6  | Attaque DDoS                                                         | Disponibilité        | Modérée     | Moyen                                | Moyen                | Mise en place de protections anti-DDoS / anti-spam                               |
| 7  | Endommagement des données (panne matérielle)                         | Intégrité            | Faible      | Fort                                 | Moyen                | Création de redondance et mise en place de sauvegardes                             |
| 8  | DNS spoofing ou falsification de réponse                             | Sécurité / Intégrité | Modérée     | Moyen                                | Moyen                | Mettre en place DNSSEC pour assurer l’intégrité des réponses DNS et sécurisation du cache DNS |
| 9  | Usurpation d’identité, phishing, spam                                | Sécurité             | Modérée     | Moyen                                | Moyen                | Prévenir du danger les potentielles cibles                                       |
| 10 | Interception des messages via une attaque de type man-in-the-middle  | Confidentialité      | Faible      | Fort                                 | Modéré               | Chiffrement des messages                                                         |
| 11 | Analyse du trafic DNS (espionnage)                                   | Confidentialité      | Modérée     | Faible                               | Faible               | Chiffrement des requêtes                                                         |


#  4. Contre-mesures

| Menace | Contre-mesure |
|--------|---------------|
| Accès non autorisé | - Configurer l'authentification SSH<br>- Désactiver l'accès root |
| Exploitation de vulnérabilité | - Assurer une maintenance régulière<br>- Appliquer les correctifs de sécurité |
| Interception de données sensibles (mdp, clés) | - Sécuriser les connexions avec TLS/SSH<br>- Utiliser le chiffrement bout-en-bout |
| Attaque brute-force ou injections SQL (BDD) | - Sécuriser les requêtes SQL<br>- Utiliser des requêtes préparées ou un ORM |
| DDoS ou surconsommation de ressources via des requêtes DNS abusives | - Mettre en place des serveurs DNS secondaires<br>- Ajouter de la redondance |
| Attaque DDoS | - Déployer des protections anti-DDoS<br>- Mettre en place des filtres anti-spam |
| Endommagement des données (panne matérielle) | - Mettre en place des sauvegardes régulières<br>- Créer une infrastructure redondante |
| DNS spoofing ou falsification de réponse | - Activer DNSSEC<br>- Sécuriser le cache DNS |
| Usurpation d’identité, phishing, spam | - Sensibiliser les utilisateurs aux risques<br>- Former aux bonnes pratiques de sécurité |
| Interception des messages (MITM) | - Chiffrer tous les échanges (TLS, SSH, etc.)<br>- Vérifier les certificats et empreintes |
| Analyse du trafic DNS (espionnage) | - Utiliser DNS-over-HTTPS (DoH) ou DNS-over-TLS (DoT)<br>- Activer le chiffrement des requêtes DNS |


#  5. Gestion des risques résiduels et procédures de détection/réaction/récupération

## Risques résiduels

Dans les niveaux de risques, le risque résiduel est le plus faible. Il persiste malgré les différentes mesures de protections mises en places.
C'est important de le prendre en compte.

`Divisés en 3 parties :` 

* Risque technique :
  - Attaques DDOS 
  - Erreur de sauvegarde
  - Faille zero-day

* Risques humains : 
  - Ingénierie sociale
  - Technique de Phishing
  - Mauvaise configuration
  - Fuite de données suite à une mauvaise gestion des accès

* Risques liés au fournisseur
  - Intrusion au sein de l'entreprise du fournisseur
  - Indisponibilité du service suite à une erreur du fournisseur

## RPO et RTO 

### _**RPO**_ (Recovery Point Objective)

- Fenêtre de perte de données acceptable en cas d'incident.

  - Temps estimé : Un jour 

  - Grâces à des sauvegardes fréquentes, on permet de diminuer le temps que l'on autorise pour de la perte de données. Plus la fréquence de sauvegarde est élevée, plus le RPO diminue.

### _**RTO**_ (Recovery Time Objective)

- Durée maximale durant laquelle un service ou une application peut rester indisponible

  - Une heure

  - Dépend en fonction du service impacté. Remise en état rapide en fonction de la distance de la dernière sauvegarde.


# 6. Amélioration continue

La sécurité de cette infrastructure, bien que moyenne devrait être suffisante pour le moment. Cependant il est important de maintenir et de faire évoluer cette sécurité afin de parer aux future éventualité. 
Pour cela il est du devoir du responsable de la sécurité de :

* Se tenir a jour de l’évolutions des potentielles menaces qui pourraient impacter l’infrastructure
* Faire régulièrement des checks complets pour vérifier qu’il n’y ai aucune erreur
* Faire évoluer l’infrastructure pour corriger les éventuels bugs et la rendre plus robuste


# 7. Sources

  - https://www.forum-des-competences.org/
  - https://www.acronis.com/fr-fr/
  - https://www.hosteur.com/web
  - https://www.axido.fr/





