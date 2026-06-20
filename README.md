# Ildikó Gymjourney — Receptek (PDF tár)

Ez a repó **csak a receptek PDF-jeit** tárolja. A receptböngésző weboldal külön,
az AI Studio-ban fut, és innen, GitHub Pages-ről tölti be a PDF-eket.

## Beállítás (egyszer)

1. Hozz létre egy **új, publikus** GitHub repót.
2. Töltsd fel ide a `Ildiko_Receptek_PDF` mappát (a benne lévő PDF-ekkel együtt).
3. Kapcsold be a GitHub Pages-t: **Settings → Pages → Branch: `main` / root → Save**.
4. Pár perc múlva a PDF-ek elérhetők lesznek ezen a címen (példa):
   `https://<felhasznalonev>.github.io/<repo-nev>/Ildiko_Receptek_PDF/<fajlnev>.pdf`

## Fontos

A weboldal HTML-fájljában (`ildiko-receptek-aistudio.html`) a szkript tetején
állítsd be ennek a repónak a nevét, hogy a kettő összetalálkozzon:

```js
var PDF_GITHUB_USER = 'stubanlukacs07-cyber';   // GitHub felhasználónév
var PDF_GITHUB_REPO = 'Ildiko-receptek-pdf';    // <-- ennek a repónak a neve
var PDF_SUBFOLDER   = 'Ildiko_Receptek_PDF';    // a mappa neve a repón belül
```

Ha a PDF-eket a repó gyökerébe töltöd (mappa nélkül), akkor `PDF_SUBFOLDER = ''`.
