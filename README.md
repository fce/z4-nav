# Z4 Nav

Webbemulator av navigationsskärmen, radiopanelen och instrumentklustret i en Z4 E85, som installerbar PWA.

## Publicera på GitHub Pages

```bash
cd ~/Developer/GitHub/z4-nav
git init -b main
git add .
git commit -m "Z4 Nav PWA"
gh repo create z4-nav --public --source=. --push
gh api -X POST repos/{owner}/z4-nav/pages -f "source[branch]=main" -f "source[path]=/"
```

Sidan hamnar på `https://<ditt-användarnamn>.github.io/z4-nav/`. Öppna den på telefonen och välj "Lägg till på hemskärmen" (Safari) eller "Installera app" (Chrome).

## Köra lokalt

```bash
python3 -m http.server 8000
```
Öppna http://localhost:8000.
