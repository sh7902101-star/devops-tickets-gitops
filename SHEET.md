<!-- Written by instructor tooling from the same source as the chat's formula sheet. -->
# דף נוסחאות: Git מחליט מה רץ

הערכים האישיים שלכם (מזהה הקופה וההופעה) בראש ההודעה הראשונה של הצ׳אט. מה שבסוגריים משולשים, כמו `<name>`, מחליפים בערך שלכם, בלי הסוגריים.

## 1. הטרמינל וה־Codespace

ה־Codespace הוא מחשב Linux בענן שנפתח בדפדפן: למעלה עורך קבצים, ולמטה טרמינל שבו מקלידים פקודות. בפרק הזה הפקודות הבסיסיות של הטרמינל, שמשמשות בכל השלבים.

| פקודה | מה היא עושה, והארגומנטים |
|---|---|
| ‏`Ctrl+C` | עוצר את מה שרץ בטרמינל הזה |
| ‏`↑`, ואז `Enter` | מריץ שוב את הפקודה הקודמת |
| ‏`+` בחלונית הטרמינל | טרמינל נוסף. באחד רצה פקודת המדידה, בשני `kubectl get pods -w`, ובשלישי שאר הפקודות |
| הלשונית `PORTS` | הפורטים של ה־Codespace. סמל הגלובוס בשורה של 8080 פותח את האפליקציה בדפדפן |
| ‏`cd "$CODESPACE_VSCODE_FOLDER"` | חזרה לתיקייה הראשית של ה־repository. כל הפקודות רצות ממנה |
| ‏`date +%T` | השעה עכשיו, בשניות. למשל `14:03:27` |
| ‏`echo $<VAR>` | מדפיס משתנה סביבה. ב־Codespace: ‏`GITHUB_REPOSITORY` הוא `<user>/<repo>` של ה־repository, ו־`GITHUB_TOKEN` הוא ה־token שלו: שייך ל־Codespace הזה, ופותח את ה־repository שלו לקריאה ולכתיבה. למשל `echo $HOME` |

## 2. האפליקציה

האפליקציה של התרגיל היא קופת כרטיסים קטנה ב־`Node.js`: היא מוכרת כרטיסים להופעה אחת, ורושמת כל כרטיס שנמכר במסד הנתונים שלה. בפרק הזה הגרסאות שלה, ה־chart שלה, והכתובות שלה.

| פקודה | מה היא עושה, והארגומנטים |
|---|---|
| ‏`v1/`, ‏`v2/` | גרסה 1.0.0 וגרסה 2.1.0. ה־images שלהן: ‏`tickets:1` ו־`tickets:2.1` |
| ‏`chart/tickets/` | ה־chart של Helm של האפליקציה, מוכן: התבניות, ‏`values.yaml` (ברירות המחדל, ובהן המזהה), ו־`values-main.yaml` (האולם הראשי: שלושה עותקים, ‏Postgres, והתג של הגרסה) |
| ‏`/stats` | מה האפליקציה יודעת: ‏`sold`, ‏`version`, ‏`host` (ה־pod שענה), ‏`store`, ‏`id` |
| ‏`/health`, ‏`/ready` | ‏200 כל עוד ה־process עונה; ‏200 רק כשהאפליקציה פתוחה למכירה ומסד הנתונים שלה עונה |
| הדף של האפליקציה | בדפדפן, מהלשונית `PORTS`: ההופעה, קנייה של כרטיס, וה־pod שענה |

## 3. ‏Docker, ‏kind ו־kubectl

‏kind מקים cluster של Kubernetes בתוך ה־Docker של ה־Codespace, ו־`kubectl` מדבר איתו. בפרק הזה בונים images, מכניסים אותם ל־cluster, ומסתכלים על מה שרץ בו ומשנים אותו.

| פקודה | מה היא עושה, והארגומנטים |
|---|---|
| ‏`docker build -t <name>:<tag> -f <Dockerfile> <folder>` | בונה image. למשל `docker build -t web:0.1 -f Dockerfile.web site` |
| ‏`kind create cluster --name <name> --config <file> --wait <time>` | מקים cluster, ומחכה עד שהוא מוכן. למשל `kind create cluster --name lab --wait 1m` |
| ‏`kind load docker-image <image> <image> --name <cluster>` | מכניס images של Docker ל־cluster. בלי זה kind לא רואה אותם |
| ‏`kubectl apply -f <file>` | יוצר או משנה את מה שכתוב בקובץ |
| ‏`kubectl get pods`, ‏`kubectl get pods -w` | ה־pods; ‏`-w` ממשיך לרוץ ומדפיס שורה בכל שינוי, עד Ctrl+C |
| ‏`kubectl get deploy <name> -o wide` | ה־Deployment: כמה עותקים מוכנים (`READY`), וה־image שלו (`IMAGES`) |
| ‏`kubectl describe pod <pod>`, ‏`kubectl logs <pod>` | הפרטים והאירועים של pod; מה שהוא הדפיס |
| ‏`kubectl scale deployment <name> --replicas=<n>` | משנה את מספר העותקים, ישר ב־cluster |
| ‏`kubectl rollout undo deployment/<name>` | מחזיר Deployment לגרסה הקודמת שלו, ישר ב־cluster |
| ‏`kubectl -n <namespace> wait --for=condition=Ready pods --all --timeout=<time>` | מחכה שכל ה־pods של ה־namespace מוכנים |
| ‏`kubectl -n <namespace> create secret generic <name> --from-literal=<key>=<value>` | יוצר Secret ישר ב־cluster, בלי קובץ, כדי שסוד לא ייכנס ל־Git. כותבים `--from-literal` לכל מפתח, ו־`--from-file=<key>=<file>` לוקח את הערך מקובץ. למשל `kubectl create secret generic mail --from-literal=user=news --from-literal=host=mail-server` |
| ‏`kubectl -n <namespace> label secret <name> <key>=<value>` | מוסיף label ל־Secret. למשל `kubectl label secret mail team=news` |
| ‏`kubectl -n <namespace> delete secret <name>` | מוחק Secret, למשל כדי ליצור אותו מחדש עם ערך אחר |

## 4. ‏Git ו־GitHub

‏Git שומר את ההיסטוריה של הקבצים כ־commits, ו־GitHub שומר עותק שלה בענן. בפרק הזה שולחים שינוי ל־GitHub, קוראים את ההיסטוריה, מבטלים commit, ומשנים את ההגדרות של repository.

| פקודה | מה היא עושה, והארגומנטים |
|---|---|
| ‏`git add -A` | מוסיף לשמירה הבאה את כל הקבצים ששונו |
| ‏`git commit -m "<message>"` | שומר commit עם הודעה, מכל מה שנוסף עם `git add`. למשל `git commit -m "fix typo"` |
| ‏`git commit -m "<message>" <file>` | ‏commit רק של הקובץ הזה, בלי `git add`. למשל `git commit -m "new logo" site/logo.svg` |
| ‏`git push` | שולח את ה־commits ל־repository ב־GitHub |
| ‏`git log --oneline -<n>` | ‏n ה־commits האחרונים, שורה לכל אחד: המספר המקוצר שלו וההודעה |
| ‏`git revert --no-edit <commit>` | ‏commit חדש שמבטל commit קודם. ‏`HEAD` הוא ה־commit האחרון. שניהם נשארים בהיסטוריה |
| ‏**Settings**, ‏**Change visibility** | בדף של ה־repository ב־GitHub, בלשונית Settings, בסוף הדף: מי רואה את ה־repository. ‏`Private`: רק אתם. ‏`Public`: כל אחד באינטרנט |
| ‏**Settings**, ‏**Deploy keys**, ‏**Add deploy key** | מפתח SSH שפותח רק את ה־repository הזה. מדביקים את החלק הציבורי של המפתח. בלי סימון ב־**Allow write access** הוא פותח לקריאה בלבד |
| ‏`ssh-keygen -t ed25519 -f <file> -N ""` | יוצר זוג מפתחות SSH: ‏`<file>` הוא החלק הפרטי, ו־`<file>.pub` הציבורי. למשל `ssh-keygen -t ed25519 -f ~/my-key -N ""`, ואז `cat ~/my-key.pub` |

## 5. ‏Argo CD

‏Argo CD רץ בתוך ה־cluster, קורא repository של Git, ודואג שה־cluster יהיה זהה למה שכתוב בו. בפרק הזה המבנה של Application, איך רואים את המצב שלו, ואיך מבקשים ממנו לבדוק ולהחיל.

| פקודה | מה היא עושה, והארגומנטים |
|---|---|
| ‏`SYNC` | ‏`Synced`: ה־cluster זהה ל־Git. ‏`OutOfSync`: יש הבדל. ‏`Unknown`: ‏Argo CD לא הצליח להשוות, וההודעה שלו אומרת למה |
| ‏`HEALTH` | ‏`Healthy`: מה שרץ עובד. ‏`Progressing`: עוד מתעדכן. ‏`Degraded`: נתקע. ‏`Missing`: עוד לא נוצר ב־cluster |
| ‏`REVISION` | ה־commit ש־Argo CD השווה אליו, במספר המלא שלו |
| ‏`-o jsonpath='{.status.conditions[0].message}{"\n"}'` | אחרי `kubectl -n argocd get application <name>`: ההודעה של Argo CD על תקלה, אם יש |
| ‏annotation בשם `argocd.argoproj.io/refresh` | מבקש מ־Argo CD לבדוק את ה־repository עכשיו. בלעדיו הוא בודק בעצמו כל כמה דקות |
| ‏`operation` עם `sync` | מבקש מ־Argo CD להחיל עכשיו את מה שב־Git |

**המבנה של Application:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <name>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: <the repository's address>
    targetRevision: <branch>
    path: <the chart's folder in the repository>
    helm:
      valueFiles:
        - <a values file, from the chart's folder>
  destination:
    server: https://kubernetes.default.svc
    namespace: <namespace>
  syncPolicy:                     # without it: only when asked
    automated:                    # every new commit, by itself
      selfHeal: <true or false>   # true: also undoes changes made in the cluster
```

**המבנה של Secret של repository, ש־Argo CD נכנס איתו:**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: <name>
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository   # Argo CD reads it
stringData:
  type: git
  url: <exactly the repoURL of the Application>
  # with a token, and an address https://github.com/<user>/<repo>.git
  username: x-access-token
  password: <token>
  # or, instead of these two, with an SSH key, and an address git@github.com:<user>/<repo>.git
  sshPrivateKey: <the private key>
```

## 6. פקודת המדידה: `./probe <name>`

זו הפקודה היחידה שהתרגיל מביא איתו: היא שולחת לאפליקציה עשרה קונים בשנייה, וסופרת מה קרה לכל אחד מהם. מריצים אותה בטרמינל נפרד בזמן כל ניסוי, ומדביקים בצ׳אט את שורת ה־`SUMMARY` שהיא מדפיסה כשעוצרים אותה.

| פקודה | מה היא עושה, והארגומנטים |
|---|---|
| ‏`./probe <name>` | עשרה קונים בשנייה, עד Ctrl+C, אל `localhost:8080`. השם כתוב בכל שלב |
| שורה בכל שנייה | השעה, וסימן לכל קונה: ‏`●` קיבל כרטיס, ‏`✗` לא קיבל, ‏`◆` קיבל מספר שכבר נמכר. אחריהם כמה קיבלו מתוך כמה, למה האחרים לא (`refused` אף אחד לא מאזין, ‏`reset` החיבור נחתך, ‏`timeout` אין תשובה תוך שנייה, ‏`HTTP503` האפליקציה עמוסה, עולה או נסגרת), הגרסה שמכרה, ומי ענה: ה־pod, או כמה pods |
| שורה שמתחילה ב־`──` | משהו השתנה, ומתי: האפליקציה הפסיקה למכור (ולמה), מוכרת שוב, גרסה חדשה (`version 1.0.0 → 2.1.0`), או pod חדש שעונה |
| ‏`SUMMARY` | שורה אחת כשעוצרים, מתחת ל־`paste this line in the chat`: ‏`sent` נשלחו, ‏`sold` קיבלו, ‏`fail` לא קיבלו, ‏`dup` מספרים שנמכרו פעמיים, ‏`lost` כרטיסים שנמכרו והאפליקציה כבר לא מכירה, ‏`outage` ההפסקה הארוכה, ‏`versions` הגרסאות שמכרו, ‏`hosts` כמה pods מכרו |
