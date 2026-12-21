# My Next Role

לוח אישי לחיפוש עבודה שרץ על Claude: משרות, סטטוסים, ראיונות ומייל במקום אחד, עם סוכן סריקה יומי. הכול נשמר בחשבון Claude של המשתמש/ת, ועל המכסה שלו/ה.

A personal job-search dashboard that runs on Claude: jobs, statuses, interviews and email in one place, plus a daily scanning agent. Everything stays in your own Claude account.

## מה בפנים
| קובץ | תפקיד |
|---|---|
| `dashboard.html` | הלוח, עם שאלון פתיחה (תחום, ניסיון, אזורים, מה להסתיר) |
| `capabilities.json` | ההרשאות שהלוח צריך בפרסום |
| `agents/job-scan.md` | הוראת הסריקה היומית של משרות |
| `install-guide.html` | מדריך התקנה מעוצב (פותחים בדפדפן) |
| `מדריך-התקנה.md` | אותו מדריך בטקסט |

## התקנה בקצרה
1. לוחצים Code ואז Download ZIP בעמוד הזה, פותחים את הקובץ, ופותחים שיחה חדשה ב-Claude (אפליקציית דסקטופ). מצרפים לה את התיקייה.
2. מבקשים: "נא לפרסם את dashboard.html כ-Artifact חדש בשם My Next Role עם ה-capabilities מ-capabilities.json".
3. פותחים את הקישור ועונים על השאלון.
4. מעלים קורות חיים בלשונית "קורות חיים והתאמה".
5. מבקשים: "נא ליצור משימה מתוזמנת יומית ב-11:00, ימים א-ה, עם ההוראה מ-agents/job-scan.md, ולהחליף את `<ARTIFACT_URL>` בקישור ללוח".

## טוב לדעת
- כל ריצה צורכת מהמכסה שלך. מומלצת ריצה אחת ביום.
- הסריקה קוראת לוחות משרות ציבוריים (Comeet, Greenhouse, Lever) ואת מאגר [Israeli Tech Map](https://github.com/mluggy/techmap). היא חזקה במשרות הייטק בישראל.
- הסוכנים לא שולחים מיילים ולא מגישים מועמדות בלי אישור מפורש.
- הפרויקט מוצע כמות שהוא, בלי אחריות.
