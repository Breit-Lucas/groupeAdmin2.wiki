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

## 2.2. Serveur DNS

### Confidentialité :

- **Vulnérabilité** : pas de DNSSEC (Domain Name System Security Extensions)
- **Menace** : Attaques de cache poisoning qui va permettre de rediriger le trafic des utilisateurs vers des sites malveillants.

### Intégrité :

- **Vulnérabilité** : le serveur dns est mal configuré ( exemple : transferts de zone ouverts ) .
- **Menace** : Falsification de réponses DNS permettant des attaques d'altération des résultats DNS.


#  3. Analyse des risques

#  4. Contre-mesures

#  5. Gestion des risques résiduels et procédures de détection/réaction/récupération

#  6. Amélioration continue






