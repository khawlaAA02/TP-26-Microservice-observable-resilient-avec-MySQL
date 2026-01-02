# TP-26 — Microservices observables & résilients avec MySQL (Docker Compose)

## Vue d’ensemble
Ce TP construit **2 microservices** et les déploie dans **Docker Compose** avec observabilité, résilience et multi-instances.

### 1) pricing-service
- Renvoie un **prix** (mock).
- Peut **simuler une panne** pour tester la robustesse.

### 2) book-service
- Gère des **livres** (title, author, stock) en **MySQL**.
- Lors d’un emprunt (`borrow`) :
  1. Décrémente le stock en base
  2. Appelle `pricing-service` pour récupérer un prix
  3. Si `pricing-service` est en panne, **book-service continue** grâce à un **fallback**

---

## Objectifs pédagogiques
- **Actuator** : vérifier si un service est *UP/READY*
- **Docker healthcheck** : Docker détecte automatiquement si un service est OK
- **Spring Profiles** : config différente selon l’environnement (`dev`, `docker`)
- **MySQL volume** : persister les données après redémarrage
- **Wait strategy** : attendre MySQL avant de démarrer (évite “connection refused”)
- **Résilience (Resilience4j)** : retry + circuit breaker + fallback
- **Multi-instances** : comprendre les conditions de course et utiliser un **verrou DB**

---

## Architecture finale
- `pricing-service` : **port machine 8082**
- `book-service` (3 instances) :
  - instance 1 : **8081**
  - instance 2 : **8083**
  - instance 3 : **8084**
- `mysql` : **3306** + **volume** (persistance)

---
## Vidéo de démonstration :

https://github.com/user-attachments/assets/2777c044-6739-4e48-a773-fff93f70a575



## Prérequis
- Java 17+
- Maven
- Docker Desktop + Docker Compose

---

## Lancer tout le stack (Docker Compose)

### 1) Build + Run
```bash
docker compose up --build
