# TP Docker – Niveau 1 : WordPress + MySQL en CLI

Déployer WordPress et MySQL avec la CLI Docker (réseau dédié, volumes, port 3000) et prouver que les données survivent à la suppression des conteneurs.

Environnement : Windows 11, invite de commandes (cmd), Docker 29.10.2.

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
Le réseau permet aux conteneurs de se joindre par leur nom. Les volumes gardent les données.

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
Affiche les logs : `ready for connections ... port: 3306` veut dire que MySQL est prêt.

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
Liste les conteneurs actifs : les deux sont `Up`.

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
`db` et `wordpress` ont disparu (les autres conteneurs viennent d'anciens projets), mais `db-data` et `wp-data` sont toujours là.

![docker ps -a](images/09-ps-a.png)
![docker volume ls](images/09b-volume-ls.png)

## 7. Relancer et vérifier

Je relance les mêmes commandes `docker run` qu'aux étapes 3 et 4.

```
docker ps
```
Ce sont de nouveaux conteneurs (leurs IDs ont changé), mais ils utilisent les mêmes volumes.

![relance](images/10-relance-ps.png)

L'article « Test Docker » est toujours là, sans réinstallation : **le conteneur est jetable, le volume persiste.**

![article après relance](images/11-article-apres.png)

## 8. Inspecter le réseau

```
docker network inspect wp-net
```
Montre les deux conteneurs sur le même réseau : `db` en 172.20.0.2 et `wordpress` en 172.20.0.3.

![network inspect 1](images/12-network-inspect.png)
![network inspect 2](images/12b-network-inspect.png)

---

## Erreurs rencontrées

### 1. `invalid reference format` / `'-e' n'est pas reconnu`

![erreur antislash](images/err-01-antislash.png)

- **Cause** : j'avais écrit la commande sur plusieurs lignes avec `\`. Ce caractère sert à continuer une commande sous Linux et Mac, pas dans cmd sous Windows. cmd a donc lu chaque ligne comme une commande séparée.
- **Correction** : j'ai écrit la commande sur une seule ligne (dans cmd, on peut aussi utiliser `^`).

### 2. `ready for connections` avec `port: 0` dans les logs

![logs port 0](images/err-02-logs-port0.png)

- **Cause** : au premier démarrage, MySQL lance un serveur temporaire sans réseau (port 0) pour créer la base et l'utilisateur, puis redémarre pour de vrai.
- **Correction** : j'ai attendu quelques secondes et relancé `docker logs db` jusqu'à voir `port: 3306`.

### 3. Mot de passe admin WordPress oublié

- **Cause** : je n'avais pas noté le mot de passe choisi à l'installation.
- **Correction** : comme j'étais encore connecté, j'en ai défini un nouveau dans **Comptes → Profil**.

### 4. Mon article n'apparaissait pas

- **Cause** : « Bonjour tout le monde ! » est l'article créé par défaut par WordPress. Le mien était resté en brouillon, parce qu'il faut cliquer deux fois sur « Publier » pour confirmer.
- **Correction** : j'ai confirmé la publication, et l'article est apparu.

### 5. `'docker stop' requires at least 1 argument`

![docker stop sans argument](images/err-05-docker-stop.png)

- **Cause** : j'avais tapé `docker stop` sans dire quel conteneur arrêter.
- **Correction** : `docker stop wordpress db`.
