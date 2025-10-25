# מדריך פריסה

## פריסה ל-GitHub Pages

### שלב 1: הכנת הפרויקט
```bash
# התקנת תלויות
npm install

# בניית הפרויקט
npm run build
```

### שלב 2: העלאה ל-GitHub
```bash
# אתחול Git
git init

# הוספת קבצים
git add .
git commit -m "Initial commit"

# חיבור ל-GitHub
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### שלב 3: הגדרת GitHub Pages
1. לך ל-Settings של ה-repository
2. גלול למטה ל-"Pages"
3. בחר "Deploy from a branch"
4. בחר "main" branch ו-"/ (root)" folder
5. לחץ "Save"

### שלב 4: קבלת הקישור
אחרי כמה דקות, האפליקציה תהיה זמינה בכתובת:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME
```

## פריסה ל-Netlify

1. התחבר ל-[Netlify](https://netlify.com)
2. לחץ "New site from Git"
3. בחר את ה-repository שלך
4. הגדר:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. לחץ "Deploy site"

## פריסה ל-Vercel

1. התחבר ל-[Vercel](https://vercel.com)
2. לחץ "New Project"
3. בחר את ה-repository שלך
4. הגדר:
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. לחץ "Deploy"

## פריסה מקומית

```bash
# בניית הפרויקט
npm run build

# הצגת הפרויקט
npm run preview
```

הפרויקט יהיה זמין בכתובת: http://localhost:4173
