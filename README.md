# TP Docker – WordPress + MySQL

- [Niveau 1 : Novice](#niveau-1--novice)
- [Niveau 2 : Engineer](#niveau-2--engineer)
- [Niveau 3 : Architect](#niveau-3--architect)

# Niveau 1 : Novice

Déployer WordPress et MySQL avec la CLI Docker et prouver que les données survivent à la suppression des conteneurs.


---

## 1. Vérifier Docker

```
docker --version
docker run hello-world
```
Affiche la version installée et lance un conteneur de test.

![docker version](images/01-docker-version.png)

## 2. Créer le réseau et les volumes

```
docker network create wp-net
docker volume create db-data
docker volume create wp-data
```
Le réseau permet aux conteneurs de se joindre par leur nom. 

![réseau et volumes](images/02-network-volumes.png)

## 3. Lancer MySQL

```
docker run -d --name db --network wp-net -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wp -e MYSQL_PASSWORD=pass123 -v db-data:/var/lib/mysql mysql:8.4
```
Lance MySQL en arrière-plan sur le réseau `wp-net`. Les `-e` créent la base et l'utilisateur, et `-v` branche le volume.

![lancement MySQL](images/03-run-mysql.png)

```
docker logs db
```
Affiche les logs : `ready for connections ... port: 3306`, MySQL est prêt.

![logs MySQL](images/04-logs-mysql.png)

## 4. Lancer WordPress

```
docker run -d --name wordpress --network wp-net -e WORDPRESS_DB_HOST=db:3306 -e WORDPRESS_DB_USER=wp -e WORDPRESS_DB_PASSWORD=pass123 -e WORDPRESS_DB_NAME=wordpress -v wp-data:/var/www/html -p 3000:80 wordpress
```
Lance WordPress sur le même réseau. Il joint MySQL par son nom (`db:3306`), et `-p 3000:80` l'ouvre sur le port 3000.

![lancement WordPress](images/05-run-wordpress.png)

```
docker ps
```
Liste les conteneurs actifs, les deux sont `Up`.

![docker ps](images/05b-docker-ps.png)

## 5. Installer WordPress et créer un article

Installation sur http://localhost:3000, puis création de l'article « Test Docker ».

![installation](images/06-install-wordpress.png)
![article publié](images/07-article-avant.png)

## 6. Supprimer les conteneurs

```
docker stop wordpress db
docker rm wordpress db
```
Arrête puis supprime les deux conteneurs.

![stop et rm](images/08-stop-rm.png)

```
docker ps -a
docker volume ls
```
`db` et `wordpress` ont disparu (les autres conteneurs viennent d'un projets entreprise), mais `db-data` et `wp-data` sont toujours là.

![docker ps -a](images/09-ps-a.png)
![docker volume ls](images/09b-volume-ls.png)

## 7. Relancer et vérifier

Je relance les mêmes commandes `docker run` qu'aux étapes 3 et 4.

```
docker ps
```
Ce sont de nouveaux conteneurs (leurs IDs ont changé), mais ils utilisent les mêmes volumes.

![relance](images/10-relance-ps.png)

L'article « Test Docker » est toujours là, sans réinstallation.

![article après relance](images/11-article-apres.png)

## 8. Inspecter le réseau

```
docker network inspect wp-net
```
Montre les deux conteneurs sur le même réseau : `db` en 172.20.0.2 et `wordpress` en 172.20.0.3.

![network inspect 1](images/12-network-inspect.png)
![network inspect 2](images/12b-network-inspect.png)

---

## Erreurs rencontrées (niveau 1)

### 1. `invalid reference format` / `'-e' n'est pas reconnu`

![erreur antislash](images/err-01-antislash.png)

- **Cause** : j'avais écrit la commande sur plusieurs lignes avec `\`. cmd a donc lu chaque ligne comme une commande séparée.
- **Correction** : j'ai écrit la commande sur une seule ligne.

### 2. `ready for connections` avec `port: 0` dans les logs

![logs port 0](images/err-02-logs-port0.png)

- **Cause** : au premier démarrage, MySQL lance un serveur temporaire sans réseau (port 0) pour créer la base et l'utilisateur, puis redémarre pour de vrai.
- **Correction** : j'ai attendu quelques secondes et relancé `docker logs db` jusqu'à voir `port: 3306`.

### 3. Mot de passe admin WordPress oublié

- **Cause** : je n'avais pas noté le mot de passe choisi à l'installation.
- **Correction** : comme j'étais encore connecté, j'en ai défini un nouveau dans **Comptes → Profil**.


### 4. `'docker stop' requires at least 1 argument`

![docker stop sans argument](images/err-05-docker-stop.png)

- **Cause** : j'avais tapé `docker stop` sans dire quel conteneur arrêter.
- **Correction** : `docker stop wordpress db`.

---

# Niveau 2 : Engineer

Objectifs : un Dockerfile basé sur WordPress, un health check, une restart policy, une limite de 512 Mo de mémoire, l'inspection du réseau et les mots de passe dans un fichier `.env`.

Les fichiers sont dans le dossier [`niveau2/`](niveau2/) :

| Fichier | Rôle |
|---|---|
| [`Dockerfile`](niveau2/Dockerfile) | part de l'image WordPress et ajoute un health check |
| [`.env.example`](niveau2/.env.example) | modèle des variables (sans les vrais mots de passe) |
| [`.gitignore`](niveau2/.gitignore) | empêche d'envoyer le vrai `.env` sur GitHub |

Le vrai `.env` reste sur mon PC, il contient les mots de passe et n'est donc pas versionné.

## 1. Les fichiers du dossier

```
cd C:\Users\kevla\niveau2
dir /a
```
`dir /a` affiche aussi les fichiers cachés comme `.env`.

![dir](images/niveau2/01-dir.png)

Le Dockerfile :
```dockerfile
FROM wordpress:latest
LABEL description="WordPress personnalise - TP Docker niveau 2"
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD curl -fs -o /dev/null http://localhost/ || exit 1
```
Toutes les 30 secondes, Docker teste que le site répond. Après 3 échecs, le conteneur passe en `unhealthy`.

## 2. Construire l'image

```
docker build -t mon-wordpress .
docker images
```
`build` crée l'image à partir du Dockerfile, `-t` lui donne un nom et `.` indique le dossier courant.

![build](images/niveau2/02-build.png)
![images](images/niveau2/03-images.png)

## 3. Lancer MySQL avec le `.env` et une restart policy

```
docker run -d --name db --network wp-net --env-file .env --restart unless-stopped -v db-data:/var/lib/mysql mysql:8.4
```
`--env-file .env` lit les variables dans le fichier : il n'y a plus de mot de passe dans la commande. `--restart unless-stopped` relance le conteneur s'il plante, sauf si je l'arrête moi-même.

![run mysql](images/niveau2/04-run-mysql.png)

```
docker logs db 2>&1 | findstr "ready for connections"
```
MySQL est prêt sur le port 3306. 
![logs mysql](images/niveau2/05-logs-mysql.png)

## 4. Lancer WordPress avec mon image et 512 Mo de mémoire

```
docker run -d --name wordpress --network wp-net --env-file .env --restart unless-stopped --memory 512m -v wp-data:/var/www/html -p 3000:80 mon-wordpress
```
On lance `mon-wordpress` (mon image) à la place de `wordpress`, et `--memory 512m` limite la RAM.

![run wordpress](images/niveau2/06-run-wordpress.png)

## 5. Vérifier le health check

```
docker ps
```
Au démarrage, le statut est `(health: starting)`. Il passe à `(healthy)` une fois le premier test réussi.

![health starting](images/niveau2/07-ps-starting.png)
![healthy](images/niveau2/08-ps-healthy.png)

## 6. Vérifier la restart policy et la limite mémoire

```
docker inspect --format "{{.State.Health.Status}}" wordpress
docker inspect --format "{{.HostConfig.RestartPolicy.Name}}" wordpress
docker stats --no-stream wordpress
```
Résultats : `healthy`, `unless-stopped`, et `60.98MiB / 512MiB` (la limite est bien appliquée).

![inspect et stats](images/niveau2/09-inspect-stats.png)

## 7. Inspecter le réseau

```
docker network inspect wp-net
```
`db` (172.20.0.2) et `wordpress` (172.20.0.3) sont sur le même réseau bridge.

![network inspect](images/niveau2/10-network-inspect.png)

## 8. Le site fonctionne toujours

L'article « Test Docker » du niveau 1 est toujours là, les volumes ont été réutilisés.

![site](images/niveau2/11-site.png)

## 9. Bonus : tester la restart policy

```
docker exec wordpress kill 1
docker ps
docker inspect --format "{{.RestartCount}}" wordpress
```
`kill 1` arrête le processus principal du conteneur, ce qui simule un crash. Docker le relance tout seul : il est `Up 9 seconds` alors qu'il a été créé une minute plus tôt, et `RestartCount` vaut `1`.

![kill et ps](images/niveau2/12-kill-ps.png)
![restart count](images/niveau2/13-restart-count.png)

---

# Niveau 3 : Architect

Objectifs : décrire toute la stack dans un `docker-compose.yml`, la lancer et l'arrêter avec `docker compose up` / `down`, ajouter phpMyAdmin sur le port 8081, et ne pas publier le port de MySQL sur l'hôte.

Les fichiers sont dans le dossier [`niveau3/`](niveau3/) :

| Fichier | Rôle |
|---|---|
| [`docker-compose.yml`](niveau3/docker-compose.yml) | décrit les 3 services, le réseau et les volumes |
| [`.env.example`](niveau3/.env.example) | modèle des variables (sans les vrais mots de passe) |
| [`.gitignore`](niveau3/.gitignore) | empêche d'envoyer le vrai `.env` sur GitHub |

Les 3 services du `docker-compose.yml` :
- **db** : MySQL 8.4 avec un health check, et **sans `ports:`**, donc inaccessible depuis l'hôte.
- **wordpress** : construit depuis le Dockerfile du niveau 2 (`build: ../niveau2`), sur le port 3000, limité à 512 Mo, et lancé seulement quand MySQL est `healthy`.
- **phpmyadmin** : l'interface web de la base, sur le port 8081.

## 1. Préparer

```
docker rm -f wordpress db
cd C:\Users\kevla\niveau3
dir /a
```
Supprime les conteneurs du niveau 2, qui occupaient le port 3000 et les volumes, puis affiche les fichiers du dossier.

![préparation](images/niveau3/01-rm-dir.png)

## 2. Tout lancer en une commande

```
docker compose up -d
```
Compose crée le réseau, construit l'image et démarre MySQL, puis WordPress et phpMyAdmin une fois MySQL prêt.

![compose up](images/niveau3/02-up.png)

Le `WARN` indique que le volume a été créé à la main au niveau 1 et pas par Compose. Ce n'est pas bloquant : Compose le réutilise quand même.

```
docker compose ps
```
WordPress est sur `3000->80` et phpMyAdmin sur `8081->80`. MySQL affiche seulement `3306/tcp`, sans flèche : son port n'est pas publié.

![compose ps](images/niveau3/03-ps.png)

## 3. phpMyAdmin

Sur http://localhost:8081, je me connecte avec l'utilisateur `wp`. phpMyAdmin joint MySQL par son nom (`db via TCP/IP`).

![phpmyadmin](images/niveau3/04-phpmyadmin.png)

Dans la table `wp_posts`, on retrouve l'article « Test Docker ».

![wp_posts](images/niveau3/05-wp-posts.png)

## 4. MySQL n'est pas accessible depuis l'hôte

```
docker compose port db 3306
```
La commande renvoie `:0` : aucun port de l'hôte n'est relié au 3306 de MySQL.

![port db](images/niveau3/06-port-db.png)

## 5. Tout arrêter

```
docker compose down
```
Arrête et supprime les 3 conteneurs et le réseau.

![compose down](images/niveau3/07-down.png)

```
docker compose ps
docker volume ls
```
Il n'y a plus aucun conteneur, mais `db-data` et `wp-data` sont toujours là.

![ps et volumes](images/niveau3/08-ps-volumes.png)

## 6. Relancer

```
docker compose up -d
docker compose ps
```
Toute la stack revient en une seule commande.

![relance](images/niveau3/09-up-relance.png)
![ps relance](images/niveau3/10-ps-relance.png)

L'article « Test Docker » est toujours là.

![site](images/niveau3/11-site.png)
