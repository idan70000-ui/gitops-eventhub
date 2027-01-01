# שלב 4 — Kubernetes (feature/kubernetes)

## מה עשינו

כתבנו את כל manifest הקבצים להרצת האפליקציה על Kubernetes (k3s על שרת EC2).
כל שירות קיבל Deployment ו-Service, הגדרנו resource limits, health probes, ConfigMap ו-Secret.

> ה-manifests יושבים בריפו GitOps הזה, וה-images שלהם מ-ECR. ראו `../README.md`.

---

## קבצים שנוצרו

### backend.yml
- **Deployment** עם 2 replicas של image ה-backend מ-ECR (`eventhub-backend:<commit SHA>`). התג מתעדכן אוטומטית ע"י ה-CI
- **Liveness probe** על `/health` — k8s מאתחל את ה-pod אם השרת לא מגיב
- **Readiness probe** על `/health` — k8s לא שולח traffic עד שהשרת מוכן
- **Resource limits**: CPU 100m–500m, Memory 128Mi–256Mi
- **Service** מסוג ClusterIP — גישה פנימית בלבד בתוך ה-cluster

### frontend.yml
- **Deployment** עם 2 replicas של image ה-frontend מ-ECR (`eventhub-frontend:<commit SHA>`). התג מתעדכן אוטומטית ע"י ה-CI
- **Liveness + Readiness probes** על `/health` (endpoint של nginx עצמו, בלי תלות ב-backend)
- **Service** מסוג **NodePort 30081** — גישה מבחוץ דרך `<IP>:30081`
- nginx מעביר בקשות `/events` ל-`backend:3000`, ולכן הדף פונה ל-API בנתיב יחסי

### ingress.yml
- **Ingress** (Traefik, שמגיע עם k3s) שמעביר את כל התעבורה בפורט 80 לשירות `frontend`: `http://<IP>/`

### mongo.yml
- **PersistentVolumeClaim** של 1Gi — הנתונים נשמרים גם אם ה-pod נפל
- **Deployment** עם replica אחת של `mongo:7`
- **Liveness + Readiness probes** מסוג `tcpSocket` על פורט 27017. בדיקה עם `mongosh` נכשלה ב-timeout של שנייה (הכלי כבד ואיטי תחת מגבלת ה-CPU), וגרמה ל-k8s להרוג את MongoDB שוב ושוב
- **`strategy: Recreate`** — ל-MongoDB יש replica אחת וכרך אחסון אחד, ו-mongod נועל את תיקיית הנתונים. בהחלפה רגילה (RollingUpdate) ה-pod החדש לא יכול לעלות כל עוד הישן עדיין רץ, ולכן קודם מורידים את הישן ורק אז מעלים את החדש
- **Service** מסוג ClusterIP — רק ה-backend מתחבר ל-MongoDB

### cronjob.yml
- **CronJob `mongo-backup`** — מריץ את ה-image `eventhub-backup` (הסקריפט `backup/backup.js` מריפו האפליקציה) כל יום ב-02:00 (UTC)
- `MONGO_URI` נלקח מה-Secret, ו-`S3_BUCKET` ו-`AWS_REGION` מה-ConfigMap. אין מפתחות AWS: ה-pod ניגש ל-S3 דרך ה-IAM Role של שרת ה-k3s
- `concurrencyPolicy: Forbid` — לא מתחיל גיבוי חדש כל עוד הקודם רץ. נשמרות 3 הרצות מוצלחות ו-3 שנכשלו, לצורך בדיקה
- תג ה-image מתעדכן אוטומטית על ידי ה-pipeline, כמו ב-backend וב-frontend
- הרצה ידנית לבדיקה: `kubectl create job --from=cronjob/mongo-backup backup-test`

### configmap.yml
- משתני סביבה לbackend: `PORT=3000`, `NODE_ENV=production`
- לגיבוי: `S3_BUCKET` (`eventhub-backups-idannadler`) ו-`AWS_REGION`

### secret.yml
- `mongo-uri` — כתובת ה-MongoDB בתוך ה-cluster (`mongodb://mongo:27017/eventhub`). אין בה סיסמה, כי ל-MongoDB אין אימות והוא נגיש רק מתוך ה-cluster

---

## הרצה

```bash
kubectl apply -f kubernetes/
kubectl get pods        # לראות שהכל רץ
kubectl get services    # לראות ports
```

---

## למה הגדרות אלה?

| הגדרה | סיבה |
|-------|------|
| 2 replicas | זמינות גבוהה — אם pod אחד נפל השני ממשיך |
| Resource limits | מונע מ-pod אחד לצרוך את כל משאבי ה-node |
| Liveness probe | k8s מאתחל pod תקוע אוטומטית |
| Readiness probe | traffic מגיע רק כשהשרת מוכן |
| PVC למongo | הנתונים שורדים restart של ה-pod |
| Secret | לא שומרים פרטים רגישים כטקסט רגיל |
