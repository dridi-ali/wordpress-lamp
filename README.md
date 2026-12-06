# Mini-Projet : Déploiement Dockerisé de WordPress (architecture LAMP)

Réalisé par : **Ali Dridi & Adam Guinichi & Aziz Sdiri & Ghada Kaabi**

## 1. Objectif

Déployer WordPress avec Docker Compose en utilisant **nos propres images** (une par service), un **réseau dédié** et des **volumes persistants**.

## 2. Architecture

```
 Navigateur ──► :8080 ──► [ nginx ] ──FastCGI :9000──► [ wordpress (PHP 8.3-FPM) ] ──:3306──► [ db (MariaDB) ]
                              │                                │                                    │
                              └──── volume wp_data ────────────┘                                    └── volume db_data
                         (tous les conteneurs sont sur le réseau bridge « wp_net »)
```

| Service     | Image construite       | Base            | Rôle                                         |
|-------------|------------------------|-----------------|----------------------------------------------|
| `nginx`     | `isg/wp-nginx:1.0`     | nginx:1.27-alpine | Serveur web, sert les statiques, relaie le PHP vers PHP-FPM |
| `wordpress` | `isg/wp-php-fpm:1.0`   | php:8.3-fpm-alpine | PHP 8.3 + extensions + code WordPress       |
| `db`        | `isg/wp-mariadb:1.0`   | mariadb:11.4    | Base de données MariaDB                      |

Le « L » de LAMP est Linux (Alpine) dans chaque conteneur ; Nginx remplace Apache (autorisé par le sujet).

## 3. Structure du projet

```
wordpress-lamp/
├── docker-compose.yml
├── .env                  # mots de passe et variables
├── db/         Dockerfile, custom.cnf
├── wordpress/  Dockerfile, wp-config.php, php.ini, zz-env.conf
└── nginx/      Dockerfile, default.conf
```

## 4. Prérequis : installation de Docker (Ubuntu/Debian)

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER      # puis se reconnecter
docker --version
docker compose version             # Compose v2 est inclus comme plugin
```

## 5. Déploiement

```bash
cd wordpress-lamp
docker compose build        # construit les 3 images
docker compose up -d        # crée réseau, volumes et conteneurs
docker compose ps           # les 3 services doivent être « running » (db « healthy »)
```

Ouvrir **http://localhost:8080** : l'écran d'installation de WordPress s'affiche. Renseigner le titre du site, un administrateur et un mot de passe.

## 6. Explication des configurations

**Réseau (`wp_net`)** : réseau bridge défini dans le compose. Les conteneurs s'y résolvent par nom de service (`db`, `wordpress`). Seul Nginx publie un port (`8080:80`) ; la base et PHP-FPM ne sont **pas** exposés à l'hôte.

**Volumes**
- `db_data` → `/var/lib/mysql` : données MariaDB persistantes.
- `wp_data` → `/var/www/html` : fichiers WordPress (thèmes, plugins, uploads). Monté en lecture seule dans Nginx, qui n'a besoin que de lire les fichiers statiques.

**Base de données** : l'utilisateur, le mot de passe et la base dédiée sont créés au premier démarrage via `MARIADB_USER`, `MARIADB_PASSWORD`, `MARIADB_DATABASE` (fichier `.env`). `custom.cnf` impose l'encodage utf8mb4. Un `healthcheck` permet à WordPress de ne démarrer qu'une fois la base prête (`depends_on: condition: service_healthy`).

**WordPress / PHP-FPM** : `wp-config.php` lit ses paramètres dans les variables d'environnement (`getenv`), les clés de sécurité sont dérivées de `WORDPRESS_SECRET`. `zz-env.conf` (`clear_env = no`) permet à PHP-FPM de voir ces variables. `php.ini` règle mémoire, taille d'upload et OPcache.

**Nginx** : `try_files` pour les permaliens WordPress, `fastcgi_pass wordpress:9000` pour exécuter le PHP, cache navigateur sur les fichiers statiques.

## 7. Tests et validation

1. **Fonctionnement** : `http://localhost:8080` → installation puis page d'accueil du site et `/wp-admin`.
2. **Réseau** : `docker network inspect wp_net` (les 3 conteneurs apparaissent) ; `docker compose exec wordpress ping -c2 db`.
3. **Persistance** :
   1. Créer un article « Test persistance » dans WordPress.
   2. `docker compose restart` puis `docker compose down` (**sans** `-v`) puis `docker compose up -d`.
   3. Recharger le site : l'article et la configuration sont toujours là.
   4. Preuve : `docker volume ls` montre `db_data` et `wp_data` encore présents.
4. **Contre-test (optionnel)** : `docker compose down -v` supprime les volumes → WordPress redemande l'installation.

Commandes utiles : `docker compose logs -f`, `docker compose exec db mariadb -u wpuser -p wordpress`, `docker inspect wp_db`.

## 8. Dépannage

| Problème | Solution |
|---|---|
| Port 8080 déjà utilisé | changer `8080:80` dans le compose (ex. `8081:80`) |
| « Error establishing a database connection » | `docker compose logs db` ; si les mots de passe du `.env` ont changé après le 1er démarrage : `docker compose down -v` puis `up -d` |
| Page blanche / 502 | `docker compose logs wordpress nginx` |
| Image WordPress reconstruite mais ancien code | le volume `wp_data` garde les anciens fichiers : `down -v` pour repartir de zéro |

## 9. Conclusion

La plateforme est déployée en une commande, reproductible, avec des services isolés sur un réseau dédié et des données persistantes.
