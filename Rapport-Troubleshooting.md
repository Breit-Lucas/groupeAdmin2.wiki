# Rapport de Troubleshooting — Service API Docker Swarm

## Objectif

Analyser les raisons pour lesquelles le service **api** ne démarre pas dans la stack Docker Swarm (REPLICAS = 0/1) et proposer une solution corrective efficace.

---

## Contexte

Le service **api** est censé être déployé et accessible, mais la stack indique que le nombre de réplicas est `0/1`, ce qui signifie que le service ne fonctionne pas correctement. Cela impacte notamment le reverse proxy qui ignore ce container à cause de son état **unhealthy**.

---

## Étapes de diagnostic

### 1. Vérification des containers avec `docker ps`

Commande utilisée :

```bash
docker ps
Observation :
Le container api est bien lancé, mais son statut est unhealthy, ce qui empêche son intégration au reverse proxy.

screen

2. Inspection détaillée du container api
Commande utilisée :

bash
Copier
Modifier
docker inspect <container_api_id>
Analyse :
Le healthcheck configuré tente d’atteindre la route suivante :
http://localhost:5000/api/misc/boom

Cette route est absente de l’API, provoquant l’échec du healthcheck et la classification du container comme unhealthy.

screen

3. Test manuel de la route avec curl
Commande utilisée :

bash
Copier
Modifier
curl -v http://localhost:5000/api/misc/boom
Résultat :
La requête retourne une erreur HTTP 404, confirmant que la route ciblée par le healthcheck n’existe pas.

screen

4. Analyse des logs du container
Commande utilisée :

bash
Copier
Modifier
docker logs <container_api_id>
Interprétation :
Les logs confirment que la route /api/misc/boom n’est pas implémentée dans l’API.

screen

5. Analyse réseau avec Wireshark
Capture réalisée avec tcpdump sur le VPS.

Analyse via Wireshark.

Observations :

Paquets TCP SYN envoyés de 127.0.0.1 vers le port 5000.

Réponses immédiates RST, indiquant un refus actif de connexion.

Conclusion : aucun service n’écoute réellement sur le port 5000.

screen

Diagnostic synthétique
Le healthcheck est configuré sur une route HTTP inexistante.

Le container est marqué unhealthy à cause de l’échec du healthcheck.

Le port 5000 n’est pas accessible (service non en écoute).

En conséquence, Docker Swarm n’arrive pas à démarrer correctement le service api.

Résolution
Vérification dans le code source (main.py)
Voici la route valide disponible dans l’API :

python
Copier
Modifier
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'
Mise à jour du healthcheck
Modifier la configuration du healthcheck dans le fichier Docker (ex. docker-compose.yml ou stack Swarm) pour pointer vers la route valide :

yaml
Copier
Modifier
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/api/misc/time"]
  interval: 30s
  timeout: 10s
  retries: 3
Validation
Après mise à jour :

Le container passe en état healthy.

Le service est reconnu par le reverse proxy.

Le nombre de réplicas passe à 1/1.

La stack fonctionne normalement.

screen

Conclusion
Le problème principal provenait d’un healthcheck mal configuré, pointant vers une route inexistante. Cela provoquait l’échec du healthcheck et le marquage du container comme unhealthy, empêchant ainsi le démarrage correct du service.

La correction consiste à utiliser une route existante, stable et accessible pour le healthcheck.

Recommandations
Toujours valider les routes utilisées pour les healthchecks avant déploiement.

Mettre en place des logs spécifiques pour faciliter la détection d’erreurs liées aux healthchecks.

Tester manuellement les endpoints de healthcheck dans l’environnement cible.

Documenter clairement les routes de santé dans le dépôt source afin d’éviter toute confusion future.

Fin du rapport.

css
Copier
Modifier
