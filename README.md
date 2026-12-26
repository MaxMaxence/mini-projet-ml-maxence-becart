# API d'analyse de sentiment : mise en production

Mini-projet de **Maxence BECART** (M1 IA & Data Computing). Application de départ : [AlexisBCD/tp-cloud-sentiment](https://github.com/AlexisBCD/tp-cloud-sentiment).
Choix, preuves et note d'architecture : [rapport.pdf](rapport.pdf).

## Prérequis
Docker Desktop (Kubernetes activé), Git, Helm, PowerShell. Toutes les commandes se lancent à la racine du dépôt.

```powershell
git clone https://github.com/MaxMaxence/mini-projet-ml-maxence-becart.git
cd mini-projet-ml-maxence-becart
```

## 1. Docker Compose
Choisir un mot de passe (lettres et chiffres).

```powershell
"POSTGRES_PASSWORD=<mot-de-passe>" | Set-Content .env -Encoding ascii
docker compose up --build -d
```

Page de test : http://localhost:8000. Arrêt : `docker compose down`.

## 2. CI/CD
`.github/workflows/ci.yml` : ruff et pytest, puis build. Sur `main`, publication de `ghcr.io/maxmaxence/sentiment-api` (tags SHA et `1.0.0`).
Dans un fork : remplacer le nom de l'image dans `ci.yml` et `k8s/api.yaml`, et rendre le package public.

## 3. Kubernetes

```powershell
kubectl create secret generic db-secret --from-literal=POSTGRES_PASSWORD=<mot-de-passe> --from-literal=DATABASE_URL=postgresql://sentiment:<mot-de-passe>@postgres:5432/sentiment
kubectl apply -f k8s/
kubectl get pods,svc,pvc
```

API : http://localhost:8080

## 4. Supervision (Grafana Cloud)
1. Créer une stack en région européenne. Reporter son URL Remote Write et son Instance ID dans `monitoring/alloy-values.yaml`.
2. Créer un jeton avec le droit `metrics:write`, puis :

```powershell
kubectl create namespace monitoring
$t = Read-Host "Jeton Grafana"
kubectl create secret generic grafana-secret -n monitoring --from-literal=GRAFANA_TOKEN=$t
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install alloy grafana/alloy -n monitoring -f monitoring/alloy-values.yaml
kubectl apply -f monitoring/rbac.yaml
```

3. Dans Grafana, importer `monitoring/dashboard.json`.
4. Créer l'alerte (seuil : supérieur à 5, pending 5 min, évaluation 1 min) :

```
100 * sum(rate(http_requests_total{job="api",route="/predict",status=~"5.."}[5m])) / sum(rate(http_requests_total{job="api",route="/predict"}[5m]))
```

## Tester l'alerte
Envoyer du trafic, puis provoquer 30 % d'erreurs :

```powershell
kubectl set env deployment/api FAULT_ERROR_RATE=0.3
# dans une autre fenêtre
1..900 | ForEach-Object { try { Invoke-RestMethod -Method Post http://localhost:8080/predict -ContentType "application/json" -Body '{"text":"Un film magnifique !"}' | Out-Null } catch {}; Start-Sleep 1 }
# retirer la panne
kubectl set env deployment/api FAULT_ERROR_RATE-
```
