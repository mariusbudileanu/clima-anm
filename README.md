# Clima ANM

[![teste](https://github.com/mariusbudileanu/clima-anm/actions/workflows/teste.yml/badge.svg)](https://github.com/mariusbudileanu/clima-anm/actions/workflows/teste.yml)
[![licență: MIT](https://img.shields.io/badge/licen%C8%9B%C4%83-MIT-0f6b8c)](LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24564871.svg)](https://doi.org/10.5281/zenodo.24564871)

**Clima ANM** este o aplicație pentru studiul climei României. Puteți compara temperaturile și precipitațiile
din două perioade, cartografia tendințele și analiza seceta și extremele climatice la nivel național,
pe județe sau în zone definite de utilizator.

De exemplu, puteți compara pe aceeași climatogramă regimul lunar al temperaturilor și precipitațiilor
din perioadele **1961–1990** și **1991–2020** pentru un punct sau o zonă.

Aplicația citește datele zilnice ANM din **1961 până în prezent**, pe o grilă de **1 km**, direct din cubul Zarr
[`anm-daily-grids`](https://eocube.ro) de pe EOCube.ro. Rulează local, cu interfață în browser, fără drepturi
de administrator sau instalare prealabilă de Python. Fiecare analiză salvează parametrii de calcul și un paragraf
„Date și metode” în română și engleză.

*English: Clima ANM is a local application for mapping climate trends, analysing drought and extremes, and
comparing climate normals across Romania. It reads daily 1 km ANM grids (1961–present) from EOCube.ro.
The browser interface and documentation are in Romanian.*

## Pornire

1. Descărcați ultima versiune (*Releases* → `Source code (zip)`) și dezarhivați-o într-o cale scurtă, de ex. `C:\ClimaANM`.
2. Dublu-clic pe **`porneste.bat`** (Linux / macOS: `./porneste.sh`).

Prima pornire descarcă `pixi` și instalează mediul fixat în `pixi.lock` (Python 3.12, GDAL, xarray, zarr…) în folderul
programului: 3–10 minute, o singură dată. Ștergerea folderului înseamnă dezinstalare completă.
Manualul complet: [`CITESTE_MA.md`](CITESTE_MA.md).

## Fișierele vectoriale (de adăugat în `date`)

Limitele administrative nu sunt incluse în program. Pentru analizele pe județe și pentru conturul de pe hărți,
copiați în folderul **`date`** două fișiere (recomandat: **GeoPackage**, `.gpkg`), cu exact aceste nume:

| Fișier | Ce conține | Folosit de |
|---|---|---|
| `date/ro_judete_poligon.gpkg` | poligoanele județelor, cu o coloană cu numele județului (implicit `name`) | analizele pe județe: r4 „Județele în ultimele 30 de zile”, s5 „Recordurile județelor”, atlasul și statisticile pe zone |
| `date/ro_frontiera_poligon.gpkg` | conturul României (un poligon) | linia de contur de pe hărțile PNG |

Datele se găsesc în catalogul geo-spatial.org: https://services.geo-spatial.org/geonetwork/srv/eng/catalog.search#/search?from=1&to=30
(căutați limitele administrative ale județelor și limita de stat; descărcați în format GeoPackage și respectați
licența și atribuirea fiecărui set).

* **Sistemul de coordonate** nu contează (Stereo 70, ETRS89, WGS84 …): programul reproiectează.
* **Coloana cu numele** se poate alege din formular, pentru fiecare analiză; `name` e doar valoarea implicită.
* **Fără aceste fișiere**, programul funcționează, dar analizele care cer județele se opresc cu un mesaj, iar hărțile
  PNG nu au contur. Pentru zone proprii (bazine hidrografice, regiuni etc.) se poate folosi orice GPKG, SHP sau
  GeoJSON pus în `date`: apare automat în listele de fișiere.

## Ce face

* **Hărți și serii**: medii pe ani, anomalii, trenduri (OLS cu test Student, Sen + Mann–Kendall), praguri,
  indicatori ETCCDI, percentile față de o perioadă de bază (implicit 1991–2020), SPI și SPEI, ariditate, îngheț,
  grade-zile, legătura cu altitudinea; pe toată țara, pe un dreptunghi sau pe poligoane proprii.
* **Analize rapide**: sub 1 GB de descărcat și în jur de un minut de calcul.
* **Superlative**: cea mai caldă vară, cea mai ploioasă lună mai, cea mai geroasă săptămână din noiembrie, pe
  pixel sau pe zone.
* **Rezultate reproductibile**: un folder pe rulare cu GeoTIFF (COG), PNG, GeoPackage, CSV, o fișă vizuală
  `index.html` și parametrii necesari refacerii. Fiecare metodă are o fișă teoretică în tabul *Indicatori*.
* **Climatograma Walter–Lieth**: un punct sau o zonă, normalele 1961–1990 și 1991–2020 una lângă alta.
* **Harta interactivă**: comparație A | B cu cortină, relief, animația pe ani cu export video, modul prezentare.
* **Pentru lucrări**: lângă fiecare GeoTIFF, un stil QGIS (`.qml`) cu culorile hărții; pe fiecare rulare, un paragraf
  „Date și metode” (RO + EN) cu bibliografia, gata de copiat.
* **Refacerea analizelor**: „Refă” încarcă parametrii unei rulări în formular; o fișă de reproducere trimisă altcuiva
  reface exact aceeași analiză.
* **Verifică datele**: chunk-urile lipsă și blocurile nescrise din cub sunt găsite și tratate ca date lipsă, nu ca 0.
* **Tutorial** în program: șapte pași, de la prima analiză la lucrul cu studenții.

## Teste

Din folderul programului, după prima pornire (care descarcă `pixi` în `instrumente`):

```
instrumente\pixi.exe run --locked python instrumente/teste_cunoscute.py     # răspunsuri cunoscute, câteva secunde
instrumente\pixi.exe run --locked python instrumente/testeaza_retete.py     # toate rețetele, pe un cub sintetic (~4 min)
```

Pe Linux / macOS: `instrumente/pixi run --locked python …`.

Rulează automat pe GitHub la fiecare modificare.

## Citare

Budileanu, M. (2026). *Clima ANM: analize climatice pe cubul Zarr anm-daily-grids (EOCube.ro)* [Software].
Zenodo. https://doi.org/10.5281/zenodo.24564871

DOI-ul de mai sus e al proiectului și duce mereu la ultima versiune. Fiecare versiune are și DOI-ul ei, pe pagina
Zenodo (de ex. 1.0.0: [10.5281/zenodo.24564872](https://doi.org/10.5281/zenodo.24564872)); într-o lucrare, citați
versiunea folosită. Vezi și [`CITATION.cff`](CITATION.cff) (butonul *Cite this repository*).

## Licențe și atribuiri

* Cod: [MIT](LICENSE). Documentație: [CC BY 4.0](LICENSE-DOCS.md).
* Datele analizate (nu sunt incluse): ANM / MeteoRomania, procesare UVT – EOCube.Ro, CC BY 4.0.
* Relieful inclus (`date/dem_grila_zarr.tif`): Copernicus DEM GLO-30 © DLR e.V. 2010–2014 și © Airbus Defence and
  Space GmbH 2014–2018, furnizat în cadrul COPERNICUS de Uniunea Europeană și ESA.
* Chart.js 4.4.4 (MIT), inclus în `clima/chart.umd.js`.

Marius Budileanu · Universitatea din București, Facultatea de Geografie ·
[ORCID 0000-0002-4840-5707](https://orcid.org/0000-0002-4840-5707)
