# Optimisation Docker — Guide de reproduction

Ce README permet à toute personne d' **optimiser un projet de zéro** avec Docker, étape par étape.  
Il couvre le multi-stage build, les images Alpine, l'optimisation du cache, et le Docker Compose multi-services.

---

## Prérequis

- [Docker](https://docs.docker.com/get-docker/) ≥ 24.x
- [Docker Compose](https://docs.docker.com/compose/) ≥ 2.x
- Node.js ≥ 18 (uniquement pour développement local, pas obligatoire)

Vérifier les versions installées :

```bash
docker --version
docker compose version
```

---

## Structure du projet

```
.
├── frontend/               # Application front-end (React / Vue / etc.)
│   ├── package.json
│   ├── package-lock.json
│   └── src/
├── backend/                # API back-end (Node.js / Express / etc.)
│   ├── package.json
│   └── src/
├── fichier.Dockerfile        # Dockerfile multi-stage pour le frontend
├── docker-compose.yml      # Orchestration des services
├── nginx.conf              # Configuration nginx pour SPA (routing client)
└── README.md
```

---

## Étape 1 — Cloner le projet

```bash
git clone <url-du-repo>
cd <nom-du-repo>
```

---

## Étape 2 — Comprendre le Dockerfile (multi-stage build)

Le fichier `fichier.Dockerfile` utilise un **multi-stage build** :  
- **Étape 1 `build`** : compile l'application avec Node.js  
- **Étape 2** : sert les fichiers statiques avec Nginx Alpine  

L'image finale ne contient **ni Node.js ni les dépendances de développement**.

```dockerfile
# ─── Étape 1 : Build ───────────────────────────────────────────────────────────
FROM node:18-alpine AS build

WORKDIR /app

# Copier package.json en premier → optimise le cache Docker
COPY frontend/package* .
RUN npm install

# Copier le reste du code source
COPY frontend/ .
RUN npm run build

# ─── Étape 2 : Serveur web ─────────────────────────────────────────────────────
FROM nginx:alpine

EXPOSE 80

# Configuration nginx pour le routing SPA (React Router, Vue Router…)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Récupérer uniquement le résultat du build
COPY --from=build /app/dist /usr/share/nginx/html

CMD ["nginx", "-g", "daemon off;"]
```

> **Pourquoi copier `package.json` en premier ?**  
> Docker met en cache chaque couche. Si `package.json` n'a pas changé, `npm install` est ignoré lors des builds suivants → gain de temps significatif en CI/CD.

---

## Étape 3 — Fichier nginx.conf (requis pour les SPA)

Créer le fichier `nginx.conf` à la racine du projet :

```nginx
server {
    listen 80;

    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }
}
```

> Sans ce fichier, toute navigation directe vers une route (ex : `/dashboard`) retourne une erreur **404**.

---

## Étape 4 — Builder l'image frontend

```bash
docker build -t name:fichier -f fichier.Dockerfile .
```

Vérifier que l'image est bien créée :

```bash
docker images | grep name
```

Résultat attendu :

```
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
name         fichier   a1b2c3d4e5f6   5 seconds ago   ~25MB
```

> L'image fait environ **25 MB** grâce à nginx:alpine, contre ~1 GB pour une image Node.js classique.

---

## Étape 5 — Tester le conteneur frontend seul

```bash
docker run -d -p 8082:80 --name name-frontend name:fichier
```

Ouvrir [http://localhost:8080](http://localhost:8080) dans le navigateur.

Vérifier que le conteneur tourne :

```bash
docker ps
```

Résultat attendu :

```
CONTAINER ID   IMAGE          COMMAND                  PORTS                  NAMES
xxxxxxxxxxxx   name:fichier   "/docker-entrypoint.…"   0.0.0.0:8080->80/tcp   name-frontend
```

Arrêter et supprimer le conteneur de test :

```bash
docker stop name-frontend
docker rm name-frontend
```

---

## Étape 6 — Docker Compose (stack complète)

Le fichier `docker-compose.yml` orchestre trois services :

| Service    | Image              | Port exposé   |
|------------|--------------------|---------------|
| `frontend` | `name:fichier`     | `8080 → 80`   |
| `backend`  | `node:18-alpine`   | `3000 → 3000` |
| `redis`    | `redis:7-alpine`   | _(interne)_   |

```yaml
services:
  frontend:
    build:
      context: .
      dockerfile: fichier.Dockerfile
    ports:
      - "8080:80"
    depends_on:
      - backend

  backend:
    build:
      context: ./backend
    ports:
      - "3000:3000"
    depends_on:
      - redis
    environment:
      - REDIS_URL=redis://redis:6379

  redis:
    image: redis:7-alpine
    restart: unless-stopped
```

---

## Étape 7 — Lancer la stack complète

Builder et démarrer tous les services en arrière-plan :

```bash
docker compose up --build -d
```

Vérifier que les trois conteneurs tournent :

```bash
docker ps
```

Résultat attendu :

```
CONTAINER ID   IMAGE            PORTS                    NAMES
xxxxxxxxxxxx   name:fichier     0.0.0.0:8080->80/tcp     projet-frontend-1
xxxxxxxxxxxx   node:18-alpine   0.0.0.0:3000->3000/tcp   projet-backend-1
xxxxxxxxxxxx   redis:7-alpine                            projet-redis-1
```

Accès aux services :

- **Frontend** → [http://localhost:8080](http://localhost:8080)
- **Backend** → [http://localhost:3000](http://localhost:3000)

---

## Commandes utiles au quotidien

### Voir les logs d'un service

```bash
docker compose logs frontend
docker compose logs backend
docker compose logs -f        # suivre tous les logs en temps réel
```

### Redémarrer un seul service

```bash
docker compose restart frontend
```

### Rebuilder après modification du code

```bash
docker compose up --build -d frontend
```

### Arrêter la stack

```bash
docker compose down
```

### Arrêter et supprimer les volumes

```bash
docker compose down -v
```

### Inspecter une image (taille des couches)

```bash
docker image inspect name:fichier
docker history name:fichier
```

### Voir la taille de toutes les images

```bash
docker images
```

### Nettoyer les images et conteneurs inutilisés

```bash
docker system prune -f
```

---

## Résumé des optimisations

| Optimisation         | Avant              | Après            | Gain                        |
|----------------------|--------------------|------------------|-----------------------------|
| Image frontend       | ~1 GB (node:18)    | ~25 MB (alpine)  | **× 40 plus léger**         |
| Rebuild deps         | À chaque build     | Mis en cache     | **Builds CI/CD plus rapides** |
| Image Redis          | redis:latest ~120MB| redis:7-alpine   | **~3× plus léger**          |
| Architecture         | Monolithique       | 3 services séparés | **Modulaire et maintenable** |

---

## Dépannage

**Le port 8080 est déjà utilisé**
```bash
# Identifier le processus
lsof -i :8080
# Changer le port dans docker-compose.yml : "8081:80"
```

**Permission denied sur Docker**
```bash
sudo usermod -aG docker $USER
newgrp docker
```

**Le frontend affiche une page blanche sur /route**  
→ Vérifier que `nginx.conf` est bien copié dans le Dockerfile et contient `try_files $uri $uri/ /index.html`.

**npm install échoue dans le build**  
→ Vérifier que `package-lock.json` est présent dans `frontend/` et que `.dockerignore` n'exclut pas les fichiers nécessaires.