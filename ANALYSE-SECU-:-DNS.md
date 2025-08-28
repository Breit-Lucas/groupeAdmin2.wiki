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

| #  | Menace                     | Type                        | Probabilité | Impact                               | Estimation du risque | Contre-mesure                                                                 |
|----|----------------------------|-----------------------------|-------------|--------------------------------------|----------------------|------------------------------------------------------------------------------|
| 1  | Tunneling DNS              | Contournement de firewall   | Faible      | Élevé (vol de données)               | Moyen                | - Filtrage DNS strict<br>- Inspection approfondie du trafic<br>- IDS/IPS    |
| 2  | Cache Poisoning            | Altération de cache DNS     | Moyenne     | Modéré (redirection malveillante)    | Moyen                | - Utilisation de serveurs DNS sécurisés<br>- Randomisation des ports<br>- DNSSEC |
| 3  | Attaque par déni de service (DoS) | Saturation des services DNS | Élevée     | Variable (faible à critique selon cible) | Moyen à élevé       | - Protection anti-DDoS<br>- Configuration de fail2ban / iptables<br>- Redondance DNS |
| 4  | DNS Spoofing               | Falsification de réponse DNS| Moyenne     | Élevé (usurpation de site)           | Élevé                | - Activation de DNSSEC<br>- Surveillance du trafic DNS<br>- Chiffrement DoT/DoH |

# 4. Contre-mesures

Différentes mesures ont été mises en place pour prévenir les menaces potentielles. Les plus importantes sont probablement les protections principales comme l’authentification SSH ou la désactivation de l’accès root.

Des filtres anti-spam, des protections anti-DDoS et un serveur DNS de secours ont également été mis en place. Pour ce qui est du vol potentiel d’informations, les connexions ont été chiffrées de bout en bout. On pourrait également sécuriser les entrées dans les formulaires ou autres entrées utilisateur pour éviter les injections SQL.

Enfin, une attaque moins courante dans ce cas, mais contre laquelle il faudrait pouvoir se défendre, est l'attaque par phishing ou par chantage pour voler des mots de passe. Pour cela, la solution la plus simple et efficace est d’informer sur les bonnes pratiques à adopter.





LA SYNTAXE ET L'ORTHOGRAPHE DE CE TRAVAIL ONT ETE CORRIGE PAR L'IA. 