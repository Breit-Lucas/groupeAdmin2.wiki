# Rapport de Troubleshooting - Service API Docker Swarm

---

## Objectif

Analyser et résoudre le problème empêchant le service **api** de démarrer correctement dans la stack Docker Swarm, où le statut du service est **REPLICAS = 0/1**, indiquant que le container ne passe pas le contrôle de santé (healthcheck).

---

## 1. Vérification initiale des containers

Nous commençons par vérifier l'état des containers dans la stack Docker Swarm.

**Observation :**  
Le container **api** est lancé, mais son statut est **unhealthy**.  
Conséquence : Il est automatiquement ignoré par le reverse proxy, ce qui empêche la mise en ligne effective du service.

`screen`

---

## 2. Inspection détaillée du container API

Nous inspectons le container pour identifier la cause du healthcheck échoué.

**Constat :**  
Le healthcheck tente d'accéder à la route HTTP `http://localhost:5000/api/misc/boom`, qui **n'existe pas** dans l'API.

`screen`

---

## 3. Test manuel de la route healthcheck

Nous effectuons un test manuel avec `curl` vers la route ciblée par le healthcheck.

**Résultat :**  
La route `/api/misc/boom` ne répond pas, confirmant que la cible du healthcheck est incorrecte.

`screen`

---

## 4. Analyse des logs du container API

Nous analysons les logs générés par le container.

**Observation :**  
Les logs confirment que la route `/api/misc/boom` n'est pas définie dans l'application.  
Le healthcheck échoue donc logiquement.

`screen`

---

## 5. Analyse réseau avec Wireshark

Pour mieux comprendre le refus de connexion, une capture réseau a été réalisée sur le VPS via tcpdump, puis analysée sous Wireshark.

**Détails de la capture :**

- Envoi de paquets TCP SYN vers `127.0.0.1:5000` (tentative de connexion).  
- Réception immédiate d'un paquet TCP `[RST, ACK]`, indiquant un refus actif de la connexion.  

**Interprétation :**

- Le port **5000** n’est pas ouvert ou aucun service ne l'écoute au moment du test.  
- Ce refus explicite cause l'échec du healthcheck.

`screen`

---

## 6. Identification de la cause racine

Le fichier `main.py` de l'API définit une route valide :

```python
# ### 1. Misc service ###
@app.route('/api/misc/time', methods=['GET'])
def get_time():
    return f'misc: {datetime.now()}'
```

La route correcte et disponible pour le healthcheck est donc /api/misc/time et non /api/misc/boom.

## 7. Proposition de résolution

Pour corriger le problème, il est nécessaire de modifier la configuration du **healthcheck** dans le `Dockerfile`, le `docker-compose.yml` ou le fichier de déploiement de la stack Swarm.  
La route actuelle `/api/misc/boom` étant inexistante, il faut la remplacer par une route **réelle et stable**, telle que `/api/misc/time`.

Voici la configuration corrigée du healthcheck :

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/api/misc/time"]
  interval: 30s
  timeout: 10s
  retries: 3
```

Cette route retourne un code HTTP 200 si l’API fonctionne correctement, ce qui est adapté pour un contrôle de santé.

## 8. Résultat après correction

Après modification de la configuration du healthcheck et redéploiement de la stack Docker Swarm :

- ✅ Le container **API** passe désormais le **healthcheck** avec succès.
- ✅ Son **statut** est marqué comme **`healthy`**.
- ✅ Le **reverse proxy** peut enfin l’inclure dans le routage des requêtes.
- ✅ Le service **API** est désormais **fonctionnel et accessible** via les endpoints attendus.

`screen`

---

## ✅ Conclusion

Le dysfonctionnement du service **API** dans la stack Docker Swarm provenait d’un **healthcheck incorrectement configuré**, pointant vers une route HTTP inexistante (`/api/misc/boom`).  
Cela provoquait l’échec systématique du contrôle de santé, entraînant un **statut `unhealthy`** du container et son exclusion automatique par le reverse proxy.

 **Solution apportée :** remplacement de la route du healthcheck par une **route valide et stable** (`/api/misc/time`), disponible dans le code de l’application.

✅ Résultat : le service est redevenu opérationnel et intégré correctement dans l’infrastructure.


