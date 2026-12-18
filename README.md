# gitops-eventhub

ריפו GitOps לפרויקט EventHub — מכיל את כל הגדרות ה-deployment.

## מבנה

```
gitops-eventhub/
├── kubernetes/          # Kubernetes manifests
│   ├── backend.yml      # Deployment + Service
│   ├── frontend.yml     # Deployment + NodePort
│   ├── mongo.yml        # Deployment + PVC + Service
│   ├── configmap.yml    # משתני סביבה
│   └── secret.yml       # MONGO_URI
└── argocd/
    └── application.yaml # ArgoCD Application
```

## איך זה עובד

ArgoCD מסתכל על הריפו הזה ומוודא שהcluster תואם לתוכן שלו.
כשמשנים image tag כאן → ArgoCD מזהה ועושה deploy אוטומטית.

## Deploy ידני

```bash
kubectl apply -f kubernetes/
```

## ArgoCD

```bash
kubectl apply -f argocd/application.yaml
```
