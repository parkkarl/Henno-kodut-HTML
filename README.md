# HTML5 Struktuuri Ülesanne

## Valitud teenus
YouTube (https://youtube.com)

## Struktuuri kirjeldus
Leht koosneb järgmistest plokkidest:
- **Header** - Ülemine fikseeritud navigatsiooniriba (60px kõrge), sisaldab brändi pealkirja (h1) ja navigatsiooni elementi
- **Aside** - Vasakul külgmenüü (200px lai), mis peitub mobiilis
- **Main** - Põhisisu ala, mis sisaldab section elementi videokastide grid-paigutusega (8 article elementi)
- **Footer** - Alumine jalus (80px kõrge), fikseeritud ekraani allääres

## Semantilised elemendid
Kasutatud HTML5 semantilised elemendid:
- `<header>` - Lehe päis navigatsiooniga
- `<h1>` - Pealkiri (YouTube)
- `<nav>` - Navigatsiooniplokk
- `<aside>` - Külgmenüü
- `<main>` - Peamine sisuala
- `<section>` - Sisu jaotis
- `<article>` - Individuaalsed videokastid
- `<footer>` - Lehe jalus

## Ligipääsetavus
- Skip-link peasisuni navigeerimiseks (TAB klahviga aktiveeruv)
- Loogiline pealkirjahierarhia (h1, h2)
- Korrektne viewport ilma kasutaja skaleerimise piiranguteta
- ARIA vastavus: `lang="en"` atribuut ja `id="main"` põhisisuks

## Responsive disain
- Mobiilis (alla 768px): külgmenüü peidetud, üks veerg
- Desktop: külgmenüü nähtav, grid-paigutus

## W3C Valideerimine
Leht läbib W3C HTML validaatori ilma vigadeta.
