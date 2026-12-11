# D&D Character Tracker

Karaktärstracker för D&D 5e (Fira Bofinir + import av D&D Beyond-PDF:er).
Hostas på https://dnd.akegauffin.com via GitHub Pages.

## Publicera

```bash
cd dnd-site
git init
git add .
git commit -m "D&D Character Tracker"
git branch -M main
git remote add origin git@github.com:Ake-Gauffin/dnd.git
git push -u origin main
```

1. Skapa repot `dnd` på GitHub först (tomt, utan README).
2. På GitHub: Settings → Pages → Source: "Deploy from a branch", branch `main`, mapp `/ (root)`.
3. Custom domain: `dnd.akegauffin.com` (filen CNAME sätter det automatiskt). Bocka i "Enforce HTTPS" när certifikatet är klart.

## DNS hos Porkbun

| Typ   | Host | Svar                    |
|-------|------|-------------------------|
| CNAME | dnd  | ake-gauffin.github.io   |

Det kan ta upp till en timme innan domänen och HTTPS fungerar.

## Bra att veta

- Allt sparas i webbläsarens localStorage, alltså per enhet och per webbläsare.
- Data som sparats i Claude-versionen följer inte med, eftersom det är en annan adress.
