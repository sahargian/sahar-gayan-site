# סהר גיאן — אתר תדמית

אתר סטטי מקצועי לעסק שירותי תיקונים, התקנות ושדרוגים לבית.

---

## 1. איך לפתוח את האתר מקומית

פשוט פתחו את הקובץ `index.html` בדפדפן:

- גררו את הקובץ לחלון הדפדפן, **או**
- לחצו עליו פעמיים ב-Finder

> לא נדרשים התקנות, שרת, או כלים נוספים.

---

## 2. איך להעלות ל-GitHub

1. צרו חשבון ב-[github.com](https://github.com) אם אין לכם
2. צרו Repository חדש (שם לדוגמה: `sahar-gayan-site`)
3. ב-Terminal, בתוך תיקיית הפרויקט:

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sahar-gayan-site.git
git push -u origin main
```

4. לאחר מכן — הפעילו GitHub Pages:
   - Settings → Pages → Branch: main → Save
   - האתר יהיה זמין בכתובת: `https://YOUR_USERNAME.github.io/sahar-gayan-site/`

---

## 3. איך לחבר ל-Vercel

1. היכנסו ל-[vercel.com](https://vercel.com) וצרו חשבון (מומלץ עם GitHub)
2. לחצו על **Add New → Project**
3. בחרו את ה-Repository שיצרתם ב-GitHub
4. Vercel יזהה אוטומטית שמדובר באתר סטטי — לחצו **Deploy**
5. האתר עולה תוך שניות, עם כתובת אינטרנט מוכנה

> אין צורך בקובץ `vercel.json` לאתר סטטי פשוט — Vercel מזהה זאת אוטומטית.

---

## 4. איך לשנות תמונות בעתיד

כל התמונות נמצאות בתיקייה `images/`:

| קובץ | היכן מופיע באתר |
|------|----------------|
| `logo.png` | Header ו-Footer |
| `aircon-installation.jpg` | Hero + עבודות נבחרות |
| `crack-sealing.jpg` | עבודות נבחרות |
| `wall-repair.jpg` | עבודות נבחרות + אודות |

**כדי להחליף תמונה:**
1. שמרו את הקובץ החדש בתיקיית `images/`
2. תנו לו **אותו שם** כמו הקובץ הקיים (למשל: `aircon-installation.jpg`)
3. רעננו את הדפדפן — השינוי יופיע מיד

אם תרצו שם שונה — ערכו את הקובץ `index.html` וחפשו את שם הקובץ הישן כדי לעדכן אותו.

---

## מבנה הקבצים

```
sahar-gayan-site/
├── index.html       ← מבנה האתר
├── style.css        ← עיצוב
├── script.js        ← אינטראקטיביות
├── README.md        ← הוראות (קובץ זה)
└── images/
    ├── logo.png
    ├── aircon-installation.jpg
    ├── crack-sealing.jpg
    ├── wall-repair.jpg
    └── design-reference.jpg  ← רפרנס עיצובי בלבד, לא מוצג באתר
```
