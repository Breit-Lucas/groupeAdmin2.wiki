
Noms des auteurs :  Martin Stocq Lucas Breitenstein Corentin Mertens

Date de réalisation : 04-03-2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

le terminal a affiché les différentes étapes suivies par le docker pour ouvrir le container et générer le message : Hello from Docker!

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
2. Quel est son nom ? 
3. Quel est son état ? 
4. Quel est le nom de son image? Avez-vous vu au point 1.1. d''où cette image provenait ?
5. Quelle commande le container a-t-il exécuté? 
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique?  

Reponses : 
1.  b453e5419a75
2.  eloquent_swirles
3.  Exited (0) About a minute ago
4.  hello-world, le client a contacté le docker daemon qui l'a pull du docker hub
5.  /hello
6. oui si on va dans les options du docker et puis dans la partie inspect

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

reponses : 
1. on voit la liste des images utilisées sur les docker ouverts notamment l'image hello-world
2. les images affichées sur l'interface graphiques correspondent à celle affichées sur le terminal
3. la commande est docker rmi xxxxx(image)

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
4. Avec quel utilisateur êtes-vous loggé? 
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

reponses :
1. * i: permet de maintenir l'entrée standard ouverte, même si aucun terminal n'est attaché. 
   * t: Alloue un pseudo-terminal, permettant une interaction avec le container comme si c'était un shell.
2. la commande est bash
3. * PID 1 → bash, le shell interactif lancé par Docker.
   * PID 10 → ps -ef, qui disparaît après avoir affiché la liste.
4. root@49fabd249a68
5. D'après plusieurs source il devrait mais les commandes ne fonctionnent pas donc je ne sais pas 
### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
2.  Votre container a-t'il des **ports** ouverts?  

Réponses : 
1. 172.17.0.3
2. non, pas dans l'interface graphique



### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
  rien vu qu'il n'y en a pas d'ouvert ?
![Capture d’écran 2025-03-04 210020](https://github.com/user-attachments/assets/93515332-9403-4d7b-a01f-e729f8cf95d4)
  

## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python