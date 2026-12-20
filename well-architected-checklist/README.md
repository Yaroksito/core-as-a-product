# מתודולוגיה וצ'ק-ליסט בקרה — מבוסס AWS Well-Architected Framework

תיקייה זו מתאימה את **6 עמודי התווך של AWS Well-Architected Framework** לסביבות **OpenShift / On-Prem בענן טקטי (Core as a Product)**, ומשמשת כבסיס לסקירות פערים (Gap Reviews) ולאישור ה-Blueprint.

## 1. מצוינות תפעולית (Operational Excellence)
- [ ] כל תצורת התשתית והאפליקציה מנוהלת ב-Git (ללא שינויים ידניים / ClickOps ב-Cluster).
- [ ] קיימת אוטומציה (Argo CD / AAP) לפריסה ולפעולות תחזוקה יום-0 ויום-2.
- [ ] תיעוד מעודכן נמצא צמוד לקוד (Docs-as-Code).
- [ ] קיים נוהל ברור לשדרוגים ולטיפול בתקלות (Runbooks).

## 2. אבטחה (Security)
- [ ] תעודות (PKI) מנוהלות ומתחדשות אוטומטית.
- [ ] הרשאות RBAC מוגדרות לפי עקרון Least Privilege.
- [ ] סודות אינם שמורים בטקסט גלוי ב-Git (שימוש ב-Vault / External Secrets / Sealed Secrets).
- [ ] מוגדרות NetworkPolicies והפרדת סביבות.

## 3. אמינות ושרידות (Reliability)
- [ ] קיימים Health Checks (Readiness / Liveness Probes) בכל השירותים.
- [ ] מוגדרים גיבויים ותוכנית התאוששות (Backup & Restore) שנבדקה בפועל.
- [ ] השירות תומך בגרסאות OCP ואופרטורים נתמכות.
- [ ] שדרוגים מבוצעים ללא השבתה (Zero Downtime) היכן שניתן.

## 4. יעילות ביצועים (Performance Efficiency)
- [ ] מוגדרים Requests ו-Limits לכל Workload.
- [ ] קיים ניטור על ניצולת משאבים וצווארי בקבוק (CPU / Memory / Storage).
- [ ] נעשה שימוש בגדלים ותבניות סטנדרטיות (T-shirt sizing) למניעת חוסר או עודף הקצאה.

## 5. אופטימיזציית עלויות (Cost Optimization)
- [ ] מניעת כפילות כלים, אופרטורים ותחזוקה בין צוותים (ליבת 80/20).
- [ ] קיימת שקיפות וניטור על צריכת משאבים לפי צוות / פרויקט.
- [ ] זיהוי וניקוי של משאבים לא מנוצלים (Idle Workloads / Orphan PVCs).

## 6. קיימות (Sustainability) — מותאם ל-On-Prem / ענן טקטי
- [ ] אופטימיזציה של ניצולת החומרה והשרתים הפיזיים (Density & Consolidation).
- [ ] כיבוי או צמצום סביבות לא-ייצוריות (Dev/Test) בשעות שאינן פעילות היכן שניתן.
