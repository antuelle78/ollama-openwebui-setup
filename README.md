# Guide de Configuration Ollama + Open-WebUI

Ce guide fournit des instructions étape par étape pour configurer Ollama sur Windows 11 et déployer Open-WebUI avec Docker Compose.

## Prérequis

- Windows 10 22H2 ou version ultérieure (Home ou Pro)
- Au moins 8 Go de RAM (16 Go recommandés pour les modèles plus volumineux)
- Carte graphique NVIDIA avec pilotes 452.39 ou ultérieurs (optionnel, pour l'accélération GPU)
- Docker Desktop installé
- Au moins 4 Go d'espace libre pour l'installation d'Ollama + espace supplémentaire pour les modèles

## Partie 1 : Installation d'Ollama sur Windows 11

### Étape 1 : Télécharger Ollama

1. Visitez https://ollama.com/download
2. Téléchargez `OllamaSetup.exe` pour Windows
3. Exécutez l'installateur (aucun droit administrateur requis)

### Étape 2 : Vérifier l'Installation

Après l'installation, Ollama s'exécutera en arrière-plan. Ouvrez l'invite de commandes ou PowerShell et exécutez :

```bash
ollama --version
```

### Étape 3 : Télécharger un Modèle

Téléchargez un modèle léger pour tester l'installation :

```bash
ollama pull llama3.2:1b
```

### Étape 4 : Tester Ollama

Exécutez le modèle de manière interactive :

```bash
ollama run llama3.2:1b
```

Tapez un message et appuyez sur Entrée. Tapez `/bye` pour quitter.

### Optionnel : Changer l'Emplacement de Stockage des Modèles

Si vous souhaitez stocker les modèles dans un emplacement différent :

1. Ouvrez Paramètres/Panneau de configuration → "Modifier les variables d'environnement pour votre compte"
2. Créez une nouvelle variable utilisateur : `OLLAMA_MODELS` = `D:\chemin\vers\modeles`
3. Redémarrez Ollama depuis le menu Démarrer

## Partie 2 : Déploiement d'Open-WebUI avec Docker Compose

### Étape 1 : Créer docker-compose.yml

Créez un fichier nommé `docker-compose.yml` dans votre répertoire de projet avec le contenu suivant :

```yaml
services:
  ollama:
    volumes:
      - ollama:/root/.ollama
    container_name: ollama
    pull_policy: always
    tty: true
    restart: unless-stopped
    image: ollama/ollama:${OLLAMA_DOCKER_TAG-latest}

  open-webui:
    build:
      context: .
      dockerfile: Dockerfile
    image: ghcr.io/open-webui/open-webui:${WEBUI_DOCKER_TAG-main}
    container_name: open-webui
    volumes:
      - open-webui:/app/backend/data
    depends_on:
      - ollama
    ports:
      - ${OPEN_WEBUI_PORT-3000}:8080
    environment:
      - 'OLLAMA_BASE_URL=http://ollama:11434'
      - 'WEBUI_SECRET_KEY='
    extra_hosts:
      - host.docker.internal:host-gateway
    restart: unless-stopped

volumes:
  ollama: {}
  open-webui: {}
```

### Étape 2 : Créer un fichier .env (Optionnel)

Créez un fichier `.env` pour personnaliser les ports et versions :

```env
OPEN_WEBUI_PORT=3000
WEBUI_DOCKER_TAG=main
OLLAMA_DOCKER_TAG=latest
```

### Étape 3 : Déployer la Pile

```bash
docker compose up -d
```

### Étape 4 : Accéder à Open-WebUI

Ouvrez votre navigateur et naviguez vers : http://localhost:3000

## Partie 3 : Connexion d'Open-WebUI à Ollama

### Connexion Automatique (Docker Compose)

Lorsque vous utilisez la configuration Docker Compose ci-dessus, Open-WebUI se connecte automatiquement à Ollama via le réseau Docker interne en utilisant la variable d'environnement :

```yaml
environment:
  - 'OLLAMA_BASE_URL=http://ollama:11434'
```

### Connexion Manuelle (Ollama Autonome)

Si Ollama s'exécute sur votre machine hôte (pas dans Docker) :

1. Ouvrez Open-WebUI dans votre navigateur
2. Allez dans Paramètres → Paramètres Administrateur → Connexions
3. Ajoutez une nouvelle connexion API Ollama :
   - **URL API** : `http://host.docker.internal:11434` (lorsque vous utilisez Docker Desktop)
   - **URL API** : `http://localhost:11434` (lorsqu'Ollama s'exécute nativement)

### Tester la Connexion

1. Dans Open-WebUI, allez dans l'interface de chat
2. Sélectionnez un modèle dans la liste déroulante (modèles que vous avez téléchargés avec Ollama)
3. Envoyez un message de test

## Dépannage

### Problèmes de Connexion Ollama

Si Open-WebUI ne peut pas se connecter à Ollama :

1. **Vérifiez le statut d'Ollama** : `ollama list`
2. **Vérifiez le point de terminaison API** : `curl http://localhost:11434/api/tags`
3. **Vérifiez la mise en réseau Docker** : Assurez-vous que les conteneurs peuvent communiquer

### Problèmes Courants

- **Conflits de ports** : Changez les ports dans docker-compose.yml si 3000/11434 sont utilisés
- **Problèmes de permissions** : Exécutez Docker Desktop en tant qu'administrateur
- **GPU non détecté** : Installez NVIDIA Container Toolkit pour le support GPU

### Support GPU

Pour l'accélération GPU NVIDIA, modifiez le service Ollama dans docker-compose.yml :

```yaml
ollama:
  # ... autre configuration
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: all
            capabilities: [gpu]
```

## Modèles Disponibles

Modèles populaires à essayer :

- `llama3.2:1b` - Rapide, léger (1B paramètres)
- `llama3.2:3b` - Performance équilibrée (3B paramètres)
- `llama3.2` - Modèle complet (7B paramètres)
- `mistral:7b` - Modèle alternatif 7B
- `codellama:7b` - Modèle orienté code

## Mise à Jour

Pour mettre à jour la pile :

```bash
docker compose down
docker compose pull
docker compose up -d
```

## Notes de Sécurité

- Open-WebUI stocke toutes les données localement
- Le premier compte utilisateur obtient les privilèges administrateur
- Les modèles sont privés par défaut
- Envisagez d'activer l'authentification pour un usage en production

## Ressources Supplémentaires

- [Documentation Ollama](https://docs.ollama.com)
- [Documentation Open-WebUI](https://docs.openwebui.com)
- [Bibliothèque de Modèles Ollama](https://ollama.com/library)
- [GitHub Open-WebUI](https://github.com/open-webui/open-webui)