# Analyse de sécurité

## 1. Identification des biens

![SCHEMA RESEAU](https://github.com/user-attachments/assets/5f865b97-db9c-414f-94e0-106f4293babf)

### Bien(s) physique(s)

* _VPS_ (Virtual Private Server)

### Bien(s) logique(s)

* _Service_ : 
  * DNS

### Bien(s) immatériel(s)

* _Non applicable dans ce cas_

---

## 2. Vulnérabilités et menaces

### 2.2. Serveur DNS

Sur un VPS, un service DNS peut subir différentes attaques.  
Par exemple, le **tunneling DNS** peut être utilisé pour exfiltrer des données sensibles.  
On retrouve également le **cache poisoning**, une technique consistant à injecter de fausses entrées dans la mémoire du résolveur DNS, ce qui permet de rediriger les utilisateurs vers des sites malveillants.  

Une autre menace courante est l’**attaque par déni de service (DDoS)**, qui empêche l’accès au service en saturant le serveur de requêtes.  
Enfin, on peut citer le **DNS spoofing**, qui consiste à se faire passer pour un serveur DNS légitime afin de modifier les réponses aux requêtes.

---

## 3. Analyse des risques

### 3.5. DNS

Chacune des menaces présentées ci-dessus peut avoir un impact important sur le service et, par conséquent, sur le site web hébergé.

* **Tunneling DNS** : cette attaque permet de contourner le pare-feu et de voler des données. L’impact serait élevé en cas de succès, mais la probabilité reste relativement faible si le trafic est correctement filtré et les protections bien configurées.

* **Cache poisoning** : l’impact est modéré, car le risque principal est la redirection des utilisateurs vers des sites frauduleux. La probabilité est moyenne et dépend surtout de la configuration du serveur DNS et des protections en place.

* **Déni de service (DDoS)** : ces attaques bloquent l’accès au service et perturbent le fonctionnement du site web en empêchant la résolution des noms de domaine. Sur une petite infrastructure comme celle-ci, l’impact reste limité faute de trafic important, mais sur des plateformes à forte audience, il peut être critique. La probabilité est élevée, mais elle peut être réduite grâce à des protections comme Fail2ban ou d’autres systèmes de mitigation adaptés.

* **DNS spoofing** : l’impact est élevé, car l’attaquant peut manipuler les réponses DNS et rediriger le trafic vers de fausses destinations. La probabilité est moyenne, mais l’activation et la bonne configuration de **DNSSEC** permettent de fortement limiter ce risque.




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



LA SYNTAXE ET L'ORTHOGRAPHE DE CE TRAVAIL ONT ETE CORRIGE PAR L'IA. 