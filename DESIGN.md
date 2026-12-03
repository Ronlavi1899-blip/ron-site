# העיצוב של האתר האישי - למי שבונה דפים נוספים

הכל בתוך `index.html`, בבלוק ה-`<style>` שבראש הקובץ. אין קובץ CSS נפרד.

## צבעים (`:root`, שורה ~19)
```css
--paper:#faf6ef;  /* רקע הדף */
--sand:#f1e9dc;   /* רקע לסקשנים מתחלפים */
--card:#fffdf9;   /* כרטיסים */
--ink:#1d1c1a;    /* טקסט */
--ink-soft:#5f5a52; /* טקסט משני */
--night:#1f2b45;  --night-2:#2a3858; /* כרטיס ראשי כהה, פוטר */
--dawn:#c98a2b;   --dawn-soft:#f3dfb8; /* הדגשה, כפתורים, סימון */
--line:rgba(29,28,26,.12);
--radius:14px;
--gutter:clamp(1rem,5vw,3rem);
```

## פונטים (מקומיים, תיקיית `fonts/`)
- כותרות: Rubik 700/900 (`--display`)
- גוף: IBM Plex Sans Hebrew 400/500/700 (`--body`)
- ה-`@font-face` בשורות 12-17. להעתיק אותן יחד עם הקבצים.

## רכיבים
- `.wrap` - מכל ברוחב 72rem. `.narrow` - 46rem לטקסט.
- `.btn`, `.btn--ghost`, `.btn--light`, `.btn--sm`, `.btn-note` - כפתורים.
- `.eyebrow` - כותרת-על קטנה מעל h2.
- `.ln` - קישור בתוך טקסט.
- `.shots` - גלריית צילומי הודעות (2 עמודות בנייד, 4 במחשב).
- אייקונים: ספרייט SVG בתחילת ה-body (`i-ig`, `i-yt`, `i-wa`, `i-pen`, `i-mail`), שימוש: `<svg><use href="#i-wa"/></svg>`.

## תמונות (`assets/`)
- `ron-portrait.jpg` - התמונה הראשית (תרמיל בשקיעה).
- `ron-workshop.jpg`, `ron-army.jpg`, `ron-pai.jpg`, `ron-desert.jpg`.
- `proof/proof-6..9.jpg` - הודעות תודה אנונימיות.
- `monogram.png`, `icon-32.png`, `icon-180.png`.

## מקור ופריסה
- טיוטת העבודה: `../personal-site-draft/index.html` (עם באנר ״טיוטה״).
- התיקייה הזו = מה שבאוויר, ריפו `Ronlavi1899-blip/ron-site`, GitHub Pages מ-`main`.
