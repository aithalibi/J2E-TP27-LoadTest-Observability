# TP27 — Mettre la résilience sous surveillance

Suite du TP26. La chaîne `book` → `pricing` fonctionne et se protège ; ce TP vérifie **qu'on peut le prouver** : un scénario de charge contrôlé, des métriques exploitables, et des résultats archivés.

## Chaîne observée

```
charge ──► book-service ──► pricing-service :8082
               │                    │
        /actuator/prometheus  (idem)
               │
      métriques lues directement par curl
```

Trois instances de `book-service` sont sollicitées en parallèle : `8081`, `8083` et `8084` côté hôte, toutes sur `8081` en interne, toutes reliées au même MySQL `bookdb`.

Pas de Prometheus dans le `docker-compose.yml` : Micrometer expose le format texte sur `/actuator/prometheus`, suffisant pour les relevés de ce TP et volontairement plus simple à exécuter.

## Politiques instrumentées

| Mécanisme | Réglage |
|---|---|
| Retry | 3 tentatives, 300 ms d'espacement |
| Coupe-circuit | fenêtre 10 appels, minimum 5, seuil 50 %, ouverture 10 s, semi-ouverture 2 appels |
| Exposition | `health,info,metrics,prometheus,circuitbreakers,retries` |

Les compteurs `resilience4j_retry_calls_total` et `resilience4j_circuitbreaker_state` sont produits par Micrometer : aucune métrique maison à maintenir.

## Le scénario de charge

`scripts/loadtest.ps1` et `scripts/loadtest.sh` frappent `POST /api/books/1/borrow` en répartissant **50 requêtes sur les trois ports** (`$i % 3`). Deux issues seulement sont attendues :

- `200` — l'achat a réussi, le stock a diminué ;
- `409` — stock épuisé, refus **métier**, pas erreur technique.

Le script catégorise explicitement succès / conflits / autres, ce qui empêche de confondre un refus légitime avec une panne.

## Résultats conservés

| Indicateur | Valeur mesurée |
|---|---|
| Succès (200) | 10 |
| Conflits (409) | 40 |
| Autres erreurs | 0 |
| Coupe-circuit | passe `OPEN` après 4 échecs sur 8 |

Aucune erreur 5xx : les refus viennent de la règle métier, pas d'un incident d'infrastructure — c'est précisément ce qu'une résilience correcte doit garantir.

## Lancer

```bash
docker compose up -d --build
curl http://localhost:8081/actuator/health

# générer la charge
powershell -File scripts/loadtest.ps1 -BookId 1 -Requests 50
# ou
bash scripts/loadtest.sh
```

Puis relever l'état :

```bash
curl http://localhost:8081/actuator/circuitbreakers
curl http://localhost:8081/actuator/prometheus | grep resilience4j
```

## Captures

![Métriques de retry](docs/01-retry-metrics.png)

![Métriques du coupe-circuit](docs/02-cb-metrics.png)

![État du stock après la campagne](docs/03-final-stock.png)

## Tests

```bash
mvn -q test
```

## Structure

```
book-service/       # service appelant, protégé et instrumenté
pricing-service/    # service appelé
scripts/            # loadtest.ps1 / loadtest.sh (50 requêtes, 3 ports)
docker-compose.yml  # MySQL + 1 pricing + 3 books
docs/               # captures des métriques
```

Stack : Spring Boot · Resilience4j · Micrometer (format Prometheus) · MySQL 8.4 · Docker Compose
