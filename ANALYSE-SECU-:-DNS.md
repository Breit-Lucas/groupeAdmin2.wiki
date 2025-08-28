Voici mon analyse sécu uniquement du DNS



# Analyse de sécurité

Comme convenu lors de la session de juin, nous avons recommencé notre analyse de sécurité de zéro (à l'exception du schéma).

# 1. Identification des biens

SCHEMA

## Bien(s) physique(s)

*   _VPS_ (Virtual Private Server)

## Bien(s) logique(s)

*   _Service_ : 
    
    *   DNS


## Bien(s) immatériel(s)

*   _Non applicable ici_

# 2. Vulnérabilités et menaces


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


# 3. Analyse des risques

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