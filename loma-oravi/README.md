# Loma Oravi · Saimaa Lakeside

Staattinen vuokrausmökkisivusto Oravin kohteelle. Yksi itsenäinen HTML-tiedosto,
ei build-vaihetta eikä riippuvuuksia — toimii sellaisenaan GitHub Pagesissa.

## Rakenne

```
loma-oravi/
  index.html   koko sivusto (HTML + CSS + JS samassa tiedostossa)
  README.md    tämä tiedosto
```

## Katselu paikallisesti

Avaa `index.html` selaimessa, tai:

```sh
python3 -m http.server 8000
# http://localhost:8000/loma-oravi/
```

## Kaksikielisyys (FI / EN)

Molemmat kieliversiot ovat HTML:ssä rinnakkain, ja toinen piilotetaan CSS:llä:

```html
<span data-l="fi">Oma ranta</span><span data-l="en">Private shore</span>
```

```css
html[data-lang="fi"] [data-l="en"] { display: none !important; }
html[data-lang="en"] [data-l="fi"] { display: none !important; }
```

JS ainoastaan vaihtaa `<html data-lang>` -attribuuttia ja muistaa valinnan
`localStorage`iin. Oletuskieli tulee selaimen kielestä. Kun lisäät uutta
sisältöä, lisää **aina molemmat** kieliversiot — muuten teksti katoaa toisella
kielellä.

Lomakkeen placeholder-tekstit tulevat attribuuteista `data-ph-fi` / `data-ph-en`.

## Täydennettävä sisältö

Kaikki keksimätön tieto on merkitty `class="ph"` -luokalla, joka näkyy sivulla
oranssina katkoviivakorostuksena. **Poista `ph`-luokka kun oikea tieto on
paikallaan.** Löydät ne kaikki kerralla:

```sh
grep -n 'class="ph"' index.html
```

Täydennettävää on ainakin:

- henkilömäärä, makuuhuoneet, rantaviiva, etäisyydet
- makuu-, keittiö- ja peseytymistilojen varustelu (poista se mitä ei ole)
- lemmikki-, tupakointi- ja esteettömyyskäytännöt
- kaikki hinnat, minimivuokra-ajat, lisämaksut ja maksuaikataulu
- **peruutusehdot** ja vuokrausehtojen linkki
- sähköposti, puhelin ja vuokraajan nimi / y-tunnus
- `RECIPIENT`-vakio `index.html`:n lopun scriptissä (varauslomakkeen vastaanottaja)

## Varauslomake

Lomake rakentaa `mailto:`-linkin ja avaa vieraan oman sähköpostiohjelman.
Se toimii ilman palvelinta, mutta ei sovi kaikille — osalla vieraista ei ole
sähköpostiohjelmaa konfiguroituna, eikä lähetyksestä jää sinulle jälkeä.

Kun tarve kasvaa, vaihda lomake palveluun jossa on lomakepääte, esim.
[Formspree](https://formspree.io) tai Netlify Forms: aseta `<form action="...">`
ja `method="post"`, ja poista `submit`-kuuntelija scriptistä.

## Kuvat

Gallerian ruudut ovat paikanpitäjiä ja toimivat samalla kuvauslistana
(8 otosta). Kun kuvat ovat valmiit, korvaa jokainen

```html
<div class="shot">…</div>
```

elementillä

```html
<img src="kuvat/terassi.jpg" alt="Terassi ja näkymä järvelle" loading="lazy">
```

ja lisää `.gallery img { width:100%; aspect-ratio:4/3; object-fit:cover;
border-radius:var(--radius); }`.

Huom. repon juuren sivut upottavat kuvansa base64-muodossa HTML:ään. Älä tee
niin täällä — mökkikuvia on paljon ja ne ovat isoja. Laita ne omaan
`kuvat/`-hakemistoon ja pakkaa noin 1600 px leveiksi.

Lisää samalla `og:image` ja `og:url` `<head>`-osaan, jotta linkin jako
somessa näyttää kuvan.

## Julkaisu

Repon juuri palvelee `arcbackyardultra.com`-domainia (`/CNAME`), joten tämä
sivu näkyy oletuksena osoitteessa `arcbackyardultra.com/loma-oravi/`.
Se on väliaikainen sijainti. Kun kohteelle hankitaan oma domain, siirrä
`loma-oravi/` omaan repoonsa ja aseta sinne oma `CNAME` — juuren `CNAME`
sitoo koko tämän repon yhteen domainiin.
