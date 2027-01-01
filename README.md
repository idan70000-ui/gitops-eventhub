# gitops-eventhub

ריפו GitOps לפרויקט EventHub — מכיל את כל הגדרות ה-deployment (מה צריך לרוץ ב-cluster). קוד האפליקציה, Terraform, Ansible וה-CI נמצאים בריפו [`app-eventhub`](https://github.com/idan70000-ui/app-eventhub).

## מבנה

```
gitops-eventhub/
├── kubernetes/          # Kubernetes manifests
│   ├── backend.yml      # Deployment (2 replicas) + Service
│   ├── frontend.yml     # Deployment (2 replicas) + NodePort 30081
│   ├── mongo.yml        # PVC + Deployment + Service
│   ├── ingress.yml      # Ingress (Traefik) לפורט 80
│   ├── cronjob.yml      # CronJob: גיבוי MongoDB ל-S3 כל יום
│   ├── configmap.yml    # משתני סביבה
│   └── secret.yml       # MONGO_URI
└── argocd/
    └── application.yaml # ArgoCD Application
```

## איך הריפו מתעדכן

ה-images של backend, frontend והגיבוי יושבים ב-ECR (`eventhub-backend`, `eventhub-frontend`, `eventhub-backup`) עם תג **commit SHA**, בלי `latest`.

העדכון נעשה **אוטומטית** על ידי ה-pipeline של `app-eventhub`:

1. מיזוג ל-`main` ב-`app-eventhub` ← בדיקות ← build ← דחיפה ל-ECR
2. השלב האחרון ב-pipeline מחליף את תג ה-image בשורות `image:` ב-`kubernetes/backend.yml`, ב-`kubernetes/frontend.yml` וב-`kubernetes/cronjob.yml`
3. הוא פותח PR בריפו הזה (ענף `update-image-<sha7>`, הודעה `ci: update eventhub images to <sha7>`) וממזג אותו

אין צורך לערוך את התג ידנית. עריכה ידנית תידרס ב-build הבא.

## ArgoCD

`argocd/application.yaml` מגדיר Application שעוקב אחרי `kubernetes/` בענף `main`, עם `automated sync`, `prune` ו-`selfHeal`.
כשהתג משתנה כאן — ArgoCD אמור לזהות ולפרוס.

> **מצב נוכחי:** ArgoCD עדיין לא מותקן על ה-k3s, ולכן הפריסה עוד לא אוטומטית. כדי שה-pods יעלו, ל-k3s דרושה גם הרשאת משיכה מ-ECR (ה-images פרטיים).

כשיותקן:

```bash
kubectl apply -f argocd/application.yaml
```

## Deploy ידני

```bash
kubectl apply -f kubernetes/
```
