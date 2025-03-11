# TP3 : Sécurisation des VPS

Noms des auteurs :  Mertens Corentin Breitenstein Lucas Stocq Martin
Date de réalisation : 11-03-2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation : sudo apt update && sudo apt upgrade
- [X] Modifier le port d'écoute SSH par défaut. : Dans sudo nano /etc/ssh/sshd_config on a enleve le diese devant port et on l'a remplacer par nos ports
- [x] Créer un utilisateur avec des droits restreints : sudo adduser username et on remplace username par notre nom
- [x] Désactiver l'accès SSH de l'utilisateur ```root``` : dans sudo nano /etc/ssh/sshd_config et on enleve le diese du permitRootLogin
- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) : on utilise ufw et les regles sont :  sudo ufw allow ssh,sudo ufw allow port_choisis
- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre) : sudo apt install fail2ban puis sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local pour copier le fichier jail.conf dans le fichier jail.local ensuite on ajoute ces diférentes règles sous [sshd] : enabled = true ,port = ssh ,filter = sshd ,maxretry = 3,findtime = 5m ,bantime  = 30m


## 2. Mise en place de l'authentification SSH par clé

L'authentification par clés est activée et les étapes pour y parvenir sont : 
* génerer une clé avec ssh-keygen dans C:\Users\WindowsUsername\.ssh
* l'enregistrer dans les authorized keys sur le chemin : ~/.ssh/authorized_keys
* ensuite désactiver l'authentification par mdp via : sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf et changer le 'yes' en 'no'


Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 