[README.md](https://github.com/user-attachments/files/37015686/README.md)
# Analiza szkół podstawowych w Poznaniu

Projekt w Google Colab (`Podstawowki_Final.ipynb`) do porównywania 130 szkół podstawowych w Poznaniu pod kątem wyników egzaminu ósmoklasisty i tego, co znajduje się w ich otoczeniu (jeziora, parki, lasy, Stare Miasto, atrakcje). Wszystko opiera się na realnych danych z oficjalnych źródeł.

## Jak działa punktacja

Każda szkoła dostaje łączną punktację z dwóch części:

- **Wyniki egzaminu CKE** — średni wynik szkoły mnożony przez wagę (domyślnie `x4.0`). Szkoły bez wyników w bazie mają wpisane `brak danych` i `0 pkt`.
- **Otoczenie przyrodnicze i kulturowe** — liczone na bazie realnych odległości w metrach (`EPSG:2177`) w zasięgu do `1760 m`:
  - do `800 m` (próg bazowy) obiekt daje pełną wagę,
  - powyżej `800 m` punkty spadają co `160 m` (krok degradacji),
  - przy wielu obiektach tej samej kategorii każdy kolejny daje mniej punktów, żeby pojedynczy typ nie dominował rankingu.
- **Warstwy informacyjne (`0 pkt`)** — przystanki ZTM/PKM, obwody szkolne i drogi rowerowe nie wpływają na punktację, służą tylko do podglądu na mapie.

## Funkcje mapy i suwaków

- **Suwaki na żywo w Google Colab** — zmiana wag (CKE, jeziora, Zoo/Palmiarnia, Stare Miasto, lasy, parki) oraz progów odległości od razu przelicza ranking, wykres i mapę.
- **Bilans zmian** — przy każdej szkole widać, ile punktów zyskała lub straciła (osobno za egzaminy i środowisko) oraz strzałkę awansu/spadku w rankingu.
- **Kolory wyników CKE względem średniej Poznania (`68,3%`)** — czerwony poniżej średniej, żółty od średniej do `+10%`, zielony powyżej `+10%`.
- **Wyszukiwarka i filtry na mapie** — szybkie filtrowanie po typie szkoły (Publiczne / Niepubliczne), obwodzie, wyniku CKE i Top 15.
- **Panel boczny po kliknięciu szkoły** — szczegóły placówki, wyniki CKE, ranking WaszaEdukacja, strona WWW / Facebook, najbliższe przystanki (autobus, tramwaj, pociąg PKM/PKP), strefy dojścia `800 m` i `1760 m` oraz obwód szkolny.
- **Porównanie 2 szkół (A/B)** — zestawienie dwóch wybranych placówek obok siebie.
- **Warstwy na mapie** — obrysy jezior, parków, lasów, Starego Miasta, obwodów szkolnych oraz sieci dróg rowerowych.

## Geopaczka do QGIS (`poznan_szkoly_podstawowe.gpkg`)

Plik `poznan_szkoly_podstawowe.gpkg` zawiera 14 warstw wektorowych w układzie `EPSG:2177` : szkoły z rankingiem, Top 15, bufory dojścia `800 m` i `1760 m`, linie połączeń do najbliższych przystanków, obwody GEOPOZ, rozdzielone warstwy przyrodnicze (jeziora, parki i lasy, Stare Miasto i atrakcje, sport), przystanki ZTM, drogi i stojaki rowerowe oraz granicę Poznania.

W pliku zapisane są domyślne style warstw oraz gotowy projekt QGIS (`Poznan_Szkoly_Podstawowe`) — wystarczy otworzyć go w QGIS przez **Projekt → Otwórz z → GeoPackage** (lub kliknąć projekt w panelu Przeglądarka).

## Źródła danych

Wszystkie dane w notatniku są zapisane jawnym tekstem (CSV / GeoJSON / JSON) z podanym źródłem:

- **Wyniki egzaminu ósmoklasisty (CKE) i średnia Poznania:** [WaszaEdukacja.pl — egzaminy Poznań](https://waszaedukacja.pl/egzaminy/egzamin-osmoklasisty/wyniki/wielkopolskie/poznan)
- **Ranking szkół i status placówki:** [WaszaEdukacja.pl — ranking Poznań](https://waszaedukacja.pl/ranking/poznan/szkoly-podstawowe) oraz RSPO (MEiN)
- **Obwody szkół podstawowych (77 rejonów):** [GEOPOZ / SIP Miasta Poznania](https://www.poznan.pl/mim/plan/map_service.html?mtype=education&co=podstawowe2021)
- **Przystanki autobusowe, tramwajowe i stacje PKM/PKP:** [ZTM Poznań (GTFS)](https://www.ztm.poznan.pl/pl/dla-deweloperow/getGTFSFile)
- **Drogi rowerowe (465,2 km) i stojaki / stacje naprawcze:** [ZDM / GEOPOZ Poznań](https://www.poznan.pl/mim/plan/map_service.html?mtype=cycling&co=bike_paths) oraz [GEOPOZ FeatureServer](https://www.poznan.pl/featureserver/featureserver.cgi/stojak_rowerowy/all.geojson)
- **Jeziora, parki, lasy, Stare Miasto i granica miasta:** [OpenStreetMap](https://www.openstreetmap.org) / [PRG GUGiK](https://www.geoportal.gov.pl/dane/panstwowy-rejestr-granic) / BDOT10k
