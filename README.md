# תקציב המוסד

כתובת: https://nihul-mosad.github.io/budget/ · מאגר: `nihul-mosad/budget` · תיקייה: `C:\nihul-sites\budget`

אתר אחד (`index.html`), בלי שרת ובלי Service Worker. מפתחות בדפדפן מתחילים ב-`budget:`.

## מצבי עבודה
- **מצב ניסיון** (כש-`FIREBASE_CONFIG = null` בקובץ): הכול נשמר רק בדפדפן שבו עובדים. טוב לבדיקה בלבד.
- **מצב ענן**: פרויקט Firebase נפרד לתקציב. נדרשת כניסה עם דוא״ל וסיסמה.

## חיבור לענן (פעם אחת)
1. ב-console.firebase.google.com: פרויקט חדש (למשל `nihul-budget`), בלי Analytics.
2. Authentication → Sign-in method → Email/Password. Users → Add user למנהל.
3. Firestore Database → Create (אזור europe-west). Rules → להדביק את `firestore.rules` → Publish.
4. Firestore → אוסף `admins` → מסמך שהמזהה שלו הוא ה-UID של המשתמש (מעמוד Users), עם שדה כלשהו.
5. Project settings → Your apps → Web app → להעתיק את `firebaseConfig` לתוך `FIREBASE_CONFIG` ב-`index.html`.
6. Authentication → Settings → Authorized domains: להוסיף `nihul-mosad.github.io`.
7. בנטפרי: לוודא שהכתובות של Firebase פתוחות (firestore.googleapis.com, identitytoolkit.googleapis.com, securetoken.googleapis.com) — הן כבר בשימוש בניהול מוסד.

## נתונים
- `y/{שנה}`: התכנון (`plan`) · `y/{שנה}/exp`: הוצאות · `inc`: הכנסות · `tr`: העברות בין קטגוריות.
- `ph/{מזהה הוצאה}`: צילום החשבונית, מוקטן (עד ~650KB).
- הוצאות לא נמחקות, רק מסומנות כמבוטלות עם סיבה.
- שנת תקציב = ספטמבר עד אוגוסט.

## אסיפת הורים
החוקים של `nihul-mosad.github.io/asefa/` נמצאים ב-`firestore.rules` (בלוק "אסיפת הורים"), והנתונים באוסף `asefa`. הקוד במאגר `nihul-mosad.github.io`, תיקייה `asefa`. הדף לא נוגע בנתוני התקציב.
