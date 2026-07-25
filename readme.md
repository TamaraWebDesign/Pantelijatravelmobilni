# Pantelija Travel — sajt

Statički sajt turističke agencije Pantelija Travel. Spreman za hostovanje (GitHub Pages, Netlify ili bilo koji web server).

## Sadržaj foldera

```
site/
├── index.html      → početna strana (kompletan sajt: hero, destinacije, ponude, o nama, utisci, kontakt)
├── utisci.html     → posebna strana sa utiscima putnika
├── images/         → sve fotografije (hero, destinacije, ponude, o nama)
└── readme.md       → ovaj fajl
```

`index.html` je samostalan — sve slike i kod su ugrađeni u fajl, pa radi i offline dvoklikom.
Folder `images/` sadrži iste fotografije kao zasebne datoteke, za dalju upotrebu ili izmene.
Strane `index.html` i `utisci.html` su međusobno povezane (link „Utisci" i „Nazad na sajt").

## Hostovanje na GitHub Pages

1. Napravi novi repozitorijum na GitHub-u.
2. Otpremi **sav sadržaj `site/` foldera** u koren repozitorijuma (`index.html` mora biti u korenu, ne u podfolderu).
   - Preko sajta: `Add file → Upload files`, prevuci fajlove i `images/` folder, pa `Commit changes`.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch.**
4. Izaberi granu `main` i folder `/ (root)`, pa `Save`.
5. Sačekaj minut — sajt će biti dostupan na `https://<korisnicko-ime>.github.io/<repo>/`.

## Izmene sadržaja

Tekst, cene i opise menjaš direktno u `index.html`. Fotografije zameni datotekama u `images/` (zadrži ista imena) ili prevuci nove slike u editoru pre ponovnog eksporta.
