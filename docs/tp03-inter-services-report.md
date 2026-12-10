# TP 03 — rapport de communication inter-services

## Contrat attendu

| Situation | Réponse Java | Appel au service Python |
|---|---|---|
| `ABC123`, trois jours | `200`, `economy`, `daily_rate=40.0`, `total=120.0`, `EUR` | `POST /quotes` |
| voiture inconnue | `404` | aucun |
| durée nulle | `400` | aucun |
| service Python indisponible | `503` | tentative en échec |

Le contrat Java utilise `QuoteRequest` et `Quote`. Le champ Python
`daily_rate` est explicitement associé à `dailyRate` avec `@JsonProperty`.

## Configuration et délais

`PRICING_SERVICE_URL` vaut `http://pricing-service:8000` dans Compose. Ce nom
est résolu par le DNS du réseau Compose ; aucune adresse IP fixe ni
`container_name` n'est nécessaire.

- `connect-timeout=2s` borne l'établissement de la connexion TCP au service ;
- `read-timeout=3s` borne l'attente de données après l'envoi de la requête.

Le `healthcheck` Python et `depends_on.condition: service_healthy` empêchent le
démarrage Java avant que l'API de tarification soit prête.

## Diagnostic des ruptures

### URL erronée

La valeur a été temporairement remplacée par
`http://pricing-service-wrong:8000`.

- premier contrôle en échec : appel inter-services de `smoke` ;
- code HTTP observé : `503` ;
- preuve utile : `getent hosts pricing-service` retourne une adresse et le code
  `0`, tandis que `getent hosts pricing-service-wrong` ne retourne rien et sort
  avec le code `2` ;
- couche responsable : réseau, plus précisément résolution DNS.

### Nom de champ JSON incorrect

Le mapping a été temporairement remplacé par `daily_rate_broken`.

- premier test unitaire en échec :
  `PricingClientTest.createsQuoteFromRemoteService`, valeur attendue `40.0` mais
  valeur reçue `0.0` ;
- premier test boîte noire en échec :
  `test_quote_crosses_the_service_boundary` ;
- code HTTP observé : `200`, mais le JSON ne contient plus `daily_rate` et le
  test lève `KeyError: 'daily_rate'` ;
- couche responsable : contrat et mapping JSON.

Ces deux modifications ont été restaurées après le diagnostic. Une assertion
sur `dailyRate` existe dans le test Java et une assertion sur `daily_rate`
existe dans le test d'intégration pour empêcher cette régression.

## Validation

Les commandes suivantes doivent réussir :

```bash
python scripts/course.py verify
python scripts/course.py compose-test
```

Le job GitHub Actions `Inter-service integration` exécute le chemin nominal,
arrête `pricing-service`, vérifie le code `503`, conserve les journaux Compose
et nettoie les conteneurs avec `if: always()`.
