Comme convenu lors de la session de juin, nous avons recommencer notre analyse de sécurité de 0 (à l'exception du schema).


#  1. Identification des biens

![Diagramme sans nom drawio (2)](https://github.com/user-attachments/assets/7d8b61f8-d222-4479-88d9-7dc87d28b926)

## Bien principal 

_**VPS de Martin Stocq**_

## Ordre de valeur des parties du bien

1. _Partie logique_ : sécurité du VPS (fuite de données, hacking, vol de mot de passe)
2. _Partie physique_ : lieu d'hébergement (inondation, panne, destruction) 
3. _Partie immatérielle_ : Non applicable ici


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


#  3. Analyse des risques

#  4. Contre-mesures

#  5. Gestion des risques résiduels et procédures de détection/réaction/récupération

#  6. Amélioration continue






