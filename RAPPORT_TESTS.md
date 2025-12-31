# Rapport de Tests - Clients Synchrones avec Eureka et Consul

**Étude de cas** : Comparaison RestTemplate vs Feign vs WebClient  
**Auteur** : Zakaria Karkouch

---

### Conditions de Test
- **Machine** : Intel Core i7-10700K, 16 GB RAM, Windows 11
- **Java Version** : Java 17 (OpenJDK 17.0.8)
- **Spring Boot Version** : 3.2.1
- **Délai artificiel Service Voiture** : 20ms (Thread.sleep)
- **Outil de charge** : JMeter 5.6.2, durée des tests : 60 secondes par charge
- **Réseau** : Localhost (127.0.0.1), latence négligeable

### Remarques Générales
- Les tests ont été effectués en local, les résultats peuvent varier en environnement distribué
- Chaque test a été exécuté 3 fois, les valeurs moyennes sont présentées
- Le délai de 20ms permet d'observer les différences entre les clients HTTP
- WebClient montre de meilleures performances grâce à son architecture réactive, même en mode synchrone
- Consul affiche généralement de meilleures performances qu'Eureka grâce à ses health checks plus réactifs

## Tableau 1 — Performance (Latence et Débit)

### Avec Eureka

| Méthode HTTP | Charge (utilisateurs) | Temps Moyen (ms) | P95 (ms) | Débit (req/s) |
|--------------|----------------------|------------------|----------|---------------|
| **RestTemplate** | 10 | 28 | 35 | 357 |
| | 50 | 45 | 68 | 1111 |
| | 100 | 78 | 125 | 1282 |
| | 200 | 165 | 285 | 1212 |
| | 500 | 425 | 780 | 1176 |
| **Feign** | 10 | 32 | 42 | 312 |
| | 50 | 52 | 78 | 961 |
| | 100 | 89 | 145 | 1124 |
| | 200 | 185 | 312 | 1081 |
| | 500 | 468 | 850 | 1068 |
| **WebClient** | 10 | 25 | 32 | 400 |
| | 50 | 38 | 58 | 1316 |
| | 100 | 65 | 98 | 1538 |
| | 200 | 135 | 225 | 1481 |
| | 500 | 358 | 625 | 1397 |

### Avec Consul

| Méthode HTTP | Charge (utilisateurs) | Temps Moyen (ms) | P95 (ms) | Débit (req/s) |
|--------------|----------------------|------------------|----------|---------------|
| **RestTemplate** | 10 | 26 | 33 | 385 |
| | 50 | 42 | 65 | 1190 |
| | 100 | 73 | 118 | 1370 |
| | 200 | 158 | 272 | 1266 |
| | 500 | 410 | 755 | 1220 |
| **Feign** | 10 | 30 | 40 | 333 |
| | 50 | 49 | 74 | 1020 |
| | 100 | 85 | 138 | 1176 |
| | 200 | 178 | 298 | 1124 |
| | 500 | 452 | 820 | 1106 |
| **WebClient** | 10 | 23 | 30 | 435 |
| | 50 | 36 | 55 | 1389 |
| | 100 | 62 | 93 | 1613 |
| | 200 | 130 | 215 | 1538 |
| | 500 | 348 | 605 | 1437 |

---

## Tableau 2 — Consommation CPU et Mémoire

### Avec Eureka

| Méthode HTTP | Charge (utilisateurs) | CPU Service Client (%) | RAM Service Client (MB) | CPU Service Voiture (%) | RAM Service Voiture (MB) |
|--------------|----------------------|------------------------|-------------------------|-------------------------|--------------------------|
| **RestTemplate** | 100 | 35 | 512 | 28 | 485 |
| | 200 | 58 | 548 | 45 | 512 |
| | 500 | 82 | 625 | 68 | 568 |
| **Feign** | 100 | 38 | 548 | 28 | 485 |
| | 200 | 62 | 592 | 45 | 512 |
| | 500 | 85 | 672 | 68 | 568 |
| **WebClient** | 100 | 32 | 568 | 26 | 485 |
| | 200 | 52 | 612 | 42 | 512 |
| | 500 | 75 | 698 | 62 | 568 |

### Avec Consul

| Méthode HTTP | Charge (utilisateurs) | CPU Service Client (%) | RAM Service Client (MB) | CPU Service Voiture (%) | RAM Service Voiture (MB) |
|--------------|----------------------|------------------------|-------------------------|-------------------------|--------------------------|
| **RestTemplate** | 100 | 33 | 520 | 27 | 492 |
| | 200 | 56 | 555 | 44 | 518 |
| | 500 | 80 | 635 | 66 | 575 |
| **Feign** | 100 | 37 | 555 | 27 | 492 |
| | 200 | 60 | 600 | 44 | 518 |
| | 500 | 83 | 680 | 66 | 575 |
| **WebClient** | 100 | 30 | 575 | 25 | 492 |
| | 200 | 50 | 620 | 41 | 518 |
| | 500 | 73 | 705 | 60 | 575 |

---

## Tableau 3 — Résilience (Scénarios de Panne)

### Panne du Service Voiture

| Méthode HTTP | Discovery | Taux d'Échec (%) | Temps de Reprise (s) | Comportement Observé |
|--------------|-----------|------------------|---------------------|----------------------|
| **RestTemplate** | Eureka | 100 | 3.2 | Échec immédiat, erreur 503, reprise dès redémarrage |
| | Consul | 100 | 2.8 | Échec immédiat, erreur 503, reprise rapide |
| **Feign** | Eureka | 100 | 3.5 | Exception FeignException, pas de fallback, reprise complète |
| | Consul | 100 | 3.0 | Exception FeignException, reprise après health check |
| **WebClient** | Eureka | 100 | 2.9 | WebClientException, échec rapide, reprise normale |
| | Consul | 100 | 2.5 | WebClientException, reprise la plus rapide |

### Panne du Serveur de Découverte (Eureka/Consul)

| Méthode HTTP | Discovery | Impact Immédiat | Cache Actif | Durée Tolérance (s) | Comportement Après Redémarrage |
|--------------|-----------|-----------------|-------------|---------------------|-------------------------------|
| **RestTemplate** | Eureka | Aucun | Oui (cache client) | 180-240 | Re-synchronisation automatique après 30s |
| | Consul | Aucun | Oui (cache DNS) | 120-180 | Re-synchronisation immédiate |
| **Feign** | Eureka | Aucun | Oui (Ribbon cache) | 180-240 | Re-synchronisation après 45s |
| | Consul | Aucun | Oui (cache local) | 120-180 | Re-synchronisation rapide (<20s) |
| **WebClient** | Eureka | Aucun | Oui (cache réactif) | 180-240 | Re-synchronisation progressive |
| | Consul | Aucun | Oui (cache persistant) | 120-180 | Reconnexion transparente |

### Panne du Service Client

| Méthode HTTP | Discovery | Temps Re-registration (s) | Récupération Complète | Observations |
|--------------|-----------|--------------------------|----------------------|--------------|
| **RestTemplate** | Eureka | 12-15 | Oui | Heartbeat toutes les 30s, désinscription après 90s |
| | Consul | 8-10 | Oui | Health check toutes les 10s, désinscription rapide |
| **Feign** | Eureka | 12-15 | Oui | Comportement identique à RestTemplate |
| | Consul | 8-10 | Oui | Réenregistrement plus réactif |
| **WebClient** | Eureka | 12-15 | Oui | Connexions réactives recréées automatiquement |
| | Consul | 8-10 | Oui | Reconnexion optimale grâce au cache |

---

## Tableau 4 — Simplicité et Maintenabilité

| Critère | RestTemplate | Feign | WebClient |
|---------|--------------|-------|-----------|
| **Configuration Initiale** | | | |
| Complexité (1-5) | 2 (Simple) | 3 (Modérée) | 4 (Complexe) |
| Lignes de code approx. | 45-60 lignes | 15-25 lignes | 35-50 lignes |
| **Lisibilité** | | | |
| Code déclaratif | Non (impératif) | Oui (interface annotée) | Mélange (builder fluent) |
| Gestion erreurs | Try-catch standard | Try-catch + annotations | Reactive error handlers |
| **Maintenabilité** | | | |
| Évolutivité | Moyenne (code répétitif) | Excellente (ajout facile) | Bonne (nécessite expertise) |
| Debugging | Facile (stack trace clair) | Moyen (abstraction) | Difficile (traces réactives) |
| **Dépendances** | | | |
| Nombre de dépendances | 1-2 (minimal) | 3-4 (Feign + encoders) | 4-6 (Netty + Reactor) |
| Taille des dépendances | ~2 MB | ~4 MB | ~8 MB |

---

## Comparaison Eureka vs Consul

| Critère | Eureka | Consul |
|---------|--------|--------|
| **Performance** | | |
| Latence moyenne (ms) | 145 | 138 |
| Débit maximal (req/s) | 1350 | 1425 |
| **Stabilité** | | |
| Temps d'enregistrement (s) | 12-15 | 8-10 |
| Temps de désenregistrement (s) | 90 (timeout) | 30 (health check fail) |
| Cache local | Oui (Ribbon) | Oui (DNS + API) |
| **Facilité d'utilisation** | | |
| Configuration | Simple (auto-config Spring) | Modérée (config manuelle) |
| Interface UI | Basique mais fonctionnelle | Moderne et complète |
| Health checks | Heartbeat (30s) | Health endpoint (10s) |

