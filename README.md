# Lab 1 Copernicus – obliczanie wskaźnika NDVI w QGIS

## Autor

| | |
|---|---|
| **Imię i nazwisko** | Dawid Parobczy |
| **Numer indeksu** | 102446 |
| **Data utworzenia** | 26.10.2026 |
| **Obszar analizy** | Nysa i okolice (woj. opolskie) |
| **Źródło danych** | Copernicus – Sentinel-2 (Copernicus Data Space Ecosystem) |

---

## Cel pracy

Celem pracy było obliczenie i wizualizacja wskaźnika wegetacyjnego **NDVI** (*Normalized Difference Vegetation Index*) dla wybranego obszaru na podstawie zobrazowań satelitarnych misji **Sentinel-2** z programu Copernicus. Zadanie obejmowało:

- pobranie kanałów spektralnych **B04 (Red)** i **B08 (NIR)** z serwisu Copernicus Browser,
- wczytanie danych do programu **QGIS** i nałożenie ich na mapę podkładową,
- obliczenie NDVI za pomocą **Kalkulatora rastra**,
- nadanie warstwie wynikowej czytelnej symbolizacji kolorystycznej,
- interpretację otrzymanej mapy – rozróżnienie terenów z roślinnością, terenów zabudowanych / odsłoniętych oraz wód.

---

## Wskaźnik NDVI – podstawy teoretyczne

NDVI wykorzystuje różnicę w odbiciu promieniowania przez roślinność w dwóch zakresach widma:

- zdrowa roślinność **silnie pochłania światło czerwone** (chlorofil wykorzystuje je w fotosyntezie),
- jednocześnie **silnie odbija bliską podczerwień** (NIR) dzięki strukturze komórkowej liści.

Wzór:

```
NDVI = (NIR − RED) / (NIR + RED)
```

Dla Sentinel-2:

| Kanał | Zakres | Długość fali (środek) | Rozdzielczość przestrzenna |
|---|---|---|---|
| **B04** | Red (czerwony) | ~665 nm | 10 m |
| **B08** | NIR (bliska podczerwień) | ~842 nm | 10 m |

Wartości NDVI mieszczą się w przedziale **⟨−1; 1⟩**. Orientacyjna interpretacja:

| Zakres NDVI | Typ pokrycia terenu |
|---|---|
| < 0 | woda, śnieg, chmury |
| 0 – 0,2 | zabudowa, drogi, odsłonięta gleba, skały |
| 0,2 – 0,5 | roślinność rzadka lub słaba (łąki, uprawy we wczesnej fazie) |
| > 0,5 | roślinność gęsta i zdrowa (lasy, bujne uprawy) |

---

## Wykorzystane narzędzia i dane

| Element | Opis |
|---|---|
| Serwis danych | [Copernicus Browser](https://browser.dataspace.copernicus.eu/) |
| Satelita | Sentinel-2 (L2A) |
| Pobrane warstwy | B04, B08, True Color |
| Format danych | TIFF (32-bit float) |
| Oprogramowanie GIS | [QGIS](https://qgis.org/) |
| Mapy podkładowe | Google Satellite, OpenStreetMap |
| Format wyniku | GeoTIFF |

Obszar obejmuje miasto Nysa wraz z fragmentem **Jeziora Nyskiego** oraz okoliczne tereny rolnicze i leśne.

---

## Przebieg pracy

### 1. Pobranie danych z Copernicus Browser

1. Zalogowanie się w serwisie [Copernicus Browser](https://browser.dataspace.copernicus.eu/) (wcześniej rejestracja konta).
2. Wybranie obszaru zainteresowania – Nysa i okolice.
3. Wyszukanie najnowszego dostępnego zobrazowania za pomocą opcji **„Show latest date”**.
4. Kliknięcie ikony pobierania i przejście do zakładki **Analytical**.
5. Ustawienie parametrów pobierania:
   - format: **TIFF (32-bit float)** – zachowuje rzeczywiste wartości odbicia, co jest niezbędne do poprawnych obliczeń,
   - rozdzielczość odpowiadająca kanałom 10 m,
   - zaznaczone warstwy: **B04**, **B08** (oraz dodatkowo **True Color** do wizualnego porównania).
6. Pobranie i rozpakowanie plików.

### 2. Przygotowanie projektu w QGIS

1. Utworzenie nowego projektu w QGIS.
2. Dodanie map podkładowych przez *XYZ Tiles* (Google Satellite, Terrain, Roadmap, OpenStreetMap) – zgodnie z [instrukcją Hatari Labs](https://hatarilabs.com/ih-en/how-to-add-a-google-map-in-qgis-3-tutorial).
3. Wczytanie warstw rastrowych B04, B08 oraz True Color.
4. Zmiana nazw warstw na krótkie i jednoznaczne (`B04`, `B08`, `TrueColor`), aby ułatwić budowanie wyrażenia w kalkulatorze.

### 3. Obliczenie NDVI – Kalkulator rastra

Z menu: **Raster → Kalkulator rastra…**

Wprowadzone wyrażenie:

```
("B08@1" - "B04@1") / ("B08@1" + "B04@1")
```

gdzie `B08@1` to kanał NIR, a `B04@1` to kanał czerwony. Wynik zapisano jako nową warstwę **NDVI** w formacie GeoTIFF.

![Kalkulator rastra](img/kalkulator_rastra.png)

### 4. Symbolizacja wyniku

W **Właściwościach warstwy → Symbolizacja** ustawiono:

- typ renderowania: **Jednokanałowy pseudokolor** (*Singleband pseudocolor*),
- rampa kolorów: **czerwony → żółty → zielony** (RdYlGn),
- zakres wartości odczytany automatycznie z danych.

![Panel warstw z legendą NDVI](img/warstwy_legenda.png)

---

## Wyniki

Warstwa NDVI nałożona na zdjęcie satelitarne:

![Mapa NDVI – Nysa i okolice](img/ndvi_mapa.png)

**Zakres otrzymanych wartości NDVI:**

| Statystyka | Wartość |
|---|---|
| Minimum | −0,736762 |
| Maksimum | 0,981383 |

**Interpretacja kolorów na mapie:**

| Kolor | Wartości NDVI | Co przedstawia |
|---|---|---|
| Zielony (ciemny) | wysokie (> 0,5) | zdrowa, gęsta roślinność – lasy, zadrzewienia, łąki, uprawy ozime |
| Żółty / jasnozielony | niskie (ok. 0 – 0,3) | zabudowa miejska Nysy, drogi, odsłonięta gleba (pola po zbiorach / zaorane) |
| Czerwony | ujemne (< 0) | woda – **Jezioro Nyskie** oraz mniejsze zbiorniki |

---

## Wnioski

1. **NDVI skutecznie rozróżnia podstawowe typy pokrycia terenu.** Na mapie wyraźnie widać trzy klasy: wodę (czerwony), tereny zabudowane i odsłonięte (żółty) oraz roślinność (zielony).
2. **Woda ma wartości ujemne.** Jezioro Nyskie jest jednoznacznie wydzielone (wartości do ok. −0,74), ponieważ woda odbija więcej światła czerwonego niż podczerwieni – w przeciwieństwie do roślinności.
3. **Zabudowa miejska ma NDVI bliskie zeru.** Centrum Nysy i sieć dróg (widoczne jako jasne, żółte linie i obszary) cechują się niską wartością wskaźnika, ponieważ beton, asfalt i dachy odbijają podobnie w obu kanałach.
4. **Mozaika pól jest bardzo zróżnicowana.** Sąsiadujące działki rolne mają skrajnie różne wartości NDVI. Wynika to z pory roku (koniec października) – część pól jest po zbiorach lub zaorana (niskie NDVI, kolor żółty), a część porośnięta uprawami ozimymi lub międzyplonami (wysokie NDVI, kolor zielony). Kolor żółty nie oznacza więc wyłącznie zabudowy, lecz także odsłoniętą glebę.
5. **Lasy i zadrzewienia wzdłuż cieków osiągają najwyższe wartości** – jest to roślinność trwała, aktywna fotosyntetycznie nawet jesienią.
6. **Znaczenie formatu danych.** Pobranie kanałów jako 32-bit float pozwoliło na obliczenia na rzeczywistych wartościach odbicia; użycie 8-bitowych obrazów wizualizacyjnych dałoby wyniki zniekształcone.
7. **Zastosowania praktyczne.** NDVI może służyć do monitorowania stanu upraw, wykrywania suszy, oceny terenów zielonych w mieście czy śledzenia zmian pokrycia terenu w czasie – szczególnie przy porównaniu zobrazowań z różnych dat (np. lato vs. jesień).

---

## Struktura repozytorium

```
.
├── README.md
└── img/
    ├── ndvi_mapa.png           # mapa NDVI nałożona na podkład satelitarny
    ├── warstwy_legenda.png     # panel warstw QGIS z legendą NDVI
    └── kalkulator_rastra.png   # wyrażenie NDVI w Kalkulatorze rastra
```

---


# Lab 3 Simple Cars Detector – wykrywanie samochodów na ortofotomapie

## Autor

| | |
|---|---|
| **Imię i nazwisko** | Dawid Parobczy |
| **Numer indeksu** | 102446 |
| **Data utworzenia** | 03.12.2026 |
| **Obszar analizy** | centrum Opola (woj. opolskie) |
| **Dane** | ortofotomapa `centrum_10cm.tif` – GeoTIFF, 10 cm/piksel, EPSG:2180 |

---

## Cel pracy

Celem było zbudowanie aplikacji webowej w **Streamlit**, która:

- wczytuje zdjęcie lotnicze / ortofotomapę w formacie **GeoTIFF** wraz z georeferencją,
- wykrywa pojazdy modelem **YOLO11n-obb** (obrócone ramki, model trenowany na zbiorze DOTA),
- zaznacza je na interaktywnym podglądzie z przybliżaniem,
- pozwala filtrować wyniki progiem pewności (i kolorem – rozszerzenie),
- podaje położenie każdego pojazdu w pikselach i we współrzędnych mapy (PL-1992).

Aplikację budowano etapami – po każdym etapie program działa samodzielnie (pliki w katalogu `etapy/`).

---

## Wykorzystane narzędzia

| Element | Opis |
|---|---|
| Język | Python 3.14 (testowane także na 3.13) |
| Interfejs | [Streamlit](https://streamlit.io/) ≥ 1.50 |
| Dane rastrowe | [rasterio](https://rasterio.readthedocs.io/) – odczyt GeoTIFF, CRS, transformacja afiniczna |
| Detekcja | [Ultralytics](https://docs.ultralytics.com/) – `yolo11n-obb.pt` (15 klas DOTA, m.in. *small vehicle*, *large vehicle*) |
| Wizualizacja | [Plotly](https://plotly.com/python/) – podgląd z zoomem i ramkami |
| Pozostałe | pandas (tabela wyników), Pillow (zmniejszanie, JPEG), NumPy |

---

## Uruchomienie

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py              # wersja z filtrem kolorów: streamlit run app_kolory.py
```

Aplikacja otwiera się pod adresem `http://localhost:8501`. Przy pierwszym wykrywaniu pobiera się model `yolo11n-obb.pt` (~6 MB).

---

## Przebieg pracy

### Etap 1 – strona w Streamlit (`etapy/etap1_app.py`)

- `st.set_page_config` (tytuł, ikona, `layout="wide"`) jako pierwsze wywołanie `st.*`, nagłówek i opis.
- Kluczowa obserwacja: **przy każdej interakcji Streamlit wykonuje cały skrypt od nowa**. Wynikają z tego dwie potrzeby: buforowanie kosztownych operacji (`@st.cache_data`, `@st.cache_resource`) i przechowywanie wyników w `st.session_state`.

### Etap 2 – wczytywanie obrazów (`etapy/etap2_app.py`)

1. **Zwykły obraz (2.1)** – `PIL` → tablica NumPy `(wysokość, szerokość, 3)`, `uint8`. Nie zawiera informacji, gdzie leży piksel ani jaki ma rozmiar w terenie.
2. **GeoTIFF (2.2)** – plik z `st.file_uploader` jest w pamięci, więc odczyt przez `rasterio.io.MemoryFile`. Czytane są maks. 3 pasma, kolejność `(pasma, H, W)` zamieniana na `(H, W, pasma)`, obraz jednokanałowy powielany do RGB. Metadane: rozmiar, liczba pasm, typ danych, **CRS**, **rozdzielczość**, **transformacja**. Funkcja jest buforowana `@st.cache_data`.
3. **Obrazy nie-8-bitowe (2.3)** – `to_uint8` rozciąga wartości między 2. a 98. percentylem do 0–255 (16-bit, float, NaN).
4. **Interaktywny podgląd (2.4)** – zamiast `st.image` wykres Plotly. Kopia do wyświetlenia zmniejszona do maks. 3000 px i wysłana jako JPEG (data URI); parametry `dx`, `dy` rozciągają ją tak, że **osie są w pikselach oryginału** (8000 / 3000 ≈ 2,67). Odwrócona oś Y, zablokowane proporcje, zoom kółkiem myszy.
5. **Zadanie – narożniki obrazu** w układzie mapy, wyświetlane w panelu bocznym:

```python
left, top = meta["transform"] * (0, 0)
right, bottom = meta["transform"] * (meta["width"], meta["height"])
```

Transformacja działa na krawędziach pikseli, więc `(width, height)` to zewnętrzny narożnik ostatniego piksela.

![Etap 2 – metadane i podgląd](img/etap2_podglad.png)

### Etap 3 – model YOLO (`etapy/etap3_app.py`)

- Model **YOLO11n-obb**: wersja *nano* (działa na CPU), zwraca **obrócone ramki** (OBB), które dobrze przylegają do aut stojących pod różnymi kątami.
- Ładowanie przez `@st.cache_resource` – model to zasób tworzony raz na cały czas działania aplikacji (`cache_data` zwracałby kopie).
- Predykcja na **całym obrazie naraz**, `conf=0.25`. Kanały odwrócone RGB → BGR (konwencja OpenCV/Ultralytics).
- **Obserwacja:** wykryć jest bardzo mało. Model skaluje obraz do rozmiaru wejścia (1024 px), więc obraz 8000 px zmniejsza się ok. 8×, a samochód o długości 45 px zamienia się w plamkę 5–6 px. Wynik znika też po każdej innej interakcji, bo był tylko w zmiennej lokalnej.

![Etap 3 – predykcja na całym obrazie](img/etap3_caly_obraz.png)

### Etap 4 – kafelki, ramki, próg pewności, tabela (`app.py`)

1. **Podział na kafelki** 1024 × 1024 px z zakładką 128 px (krok 896 px), aby auto na granicy kafelków było w całości w co najmniej jednym z nich.
2. **Detekcja na kafelku** w natywnej rozdzielczości (`imgsz=1024`), z niskim progiem `conf=0.1` (właściwy próg ustawia suwak) i `agnostic_nms=True` (jedno auto nie wraca jako *small* i *large vehicle*). Duplikaty z zakładek usuwa reguła środka – pojazd zostaje tylko w kafelku, w którego wewnętrznej części (64 px od brzegu) leży środek ramki. Współrzędne przeliczane na cały obraz: `corners + (col, row)`.
3. **`st.session_state`** przechowuje listę pojazdów – przesunięcie suwaka nie uruchamia ponownie modelu; nowy plik (`file_id`) czyści wyniki. Pasek postępu pokazuje kolejne kafelki.
4. **Rysowanie ramek** – wszystkie ramki w jednej serii `Scatter` oddzielone `None` (szybkie nawet dla tysięcy obiektów) + niewidoczne punkty w środkach ramek do podpowiedzi (klasa, pewność).
5. **Próg pewności** – suwak filtruje gotową listę.
6. **Tabela wyników** – dla każdego pojazdu: klasa, pewność, kolumna/wiersz oraz `x, y` w EPSG:2180 (`transform * środek_ramki`). Obliczenia w float64, bo float32 (~7 cyfr znaczących) gubi dokładność centymetrową przy współrzędnych rzędu 10⁵ m.

![Etap 4 – wykryte pojazdy](img/etap4_wykrycia.png)

### Rozszerzenie – filtr po kolorze (`app_kolory.py`)

Wstęp instrukcji wymienia filtrowanie po kolorze, którego nie opisuje żaden z etapów – zrealizowano je jako osobny plik:

- w każdej ramce próbkowana jest siatka 9 × 9 punktów z centralnych 40% × 40% (dach, bez asfaltu i cienia),
- piksele w HSV klasyfikowane progami: czarny, biały, srebrny/szary, czerwony, żółty/pomarańczowy, zielony, niebieski, inny; kolor pojazdu wybiera głosowanie większościowe,
- filtr `st.pills` (wielokrotny wybór) z licznikami, kolor w podpowiedzi i kolumna z próbką koloru w tabeli.

![Filtr po kolorze](img/kolory_filtr.png)

---

## Wyniki

**Odpowiedzi na pytania z instrukcji:**

| Pytanie | Odpowiedź |
|---|---|
| Obszar obejmowany przez obraz 8000 px × 0,1 m | 800 × 800 m = **0,64 km²** |
| Długość samochodu (~4,5 m) w pikselach | 4,5 m / 0,1 m = **45 px** |
| Liczba kafelków dla 8000 × 8000 px | starty 0, 896, …, 7168 → **9 × 9 = 81** |

**Wyniki dla `centrum_10cm.tif`:**

| | Wartość |
|---|---|
| Metadane | 8000 × 8000 px, 3 pasma (uint8), EPSG:2180, piksel 0,10 × 0,10 m |
| Etap 3 – cały obraz naraz | 48 obiektów  |
| Etap 4 – 81 kafelków, próg 0,25 | 1422 pojazdów  |
| Czas wykrywania (CPU) | ok. 10 s |

**Weryfikacja na danych z etykietami** – obraz walidacyjny DOTA P1478 (parking, 1401 oznaczonych pojazdów, ~12,5 cm/piksel), zapisany jako GeoTIFF EPSG:2180:

| Wariant | Pojazdy (próg 0,25) | Precyzja | Czułość |
|---|---|---|---|
| Etap 3 – cały obraz | 300 (limit `max_det`) | – | – |
| Etap 4 – kafelki | 908 | 98,8% | 64,0% |
| Etap 4 + `max_det=1000` | 1333 | 97,4% | 92,6% |

---

## Wnioski

1. **Kafelkowanie jest kluczowe dla małych obiektów.** Predykcja na całym obrazie skaluje go ok. 8-krotnie i samochody stają się nierozpoznawalne; analiza kafelków w natywnej rozdzielczości daje wielokrotnie więcej poprawnych wykryć.
2. **Zakładka kafelków + reguła środka** eliminuje ucinanie aut na granicach i podwójne liczenie (0 duplikatów w teście).
3. **Model działania Streamlit wymusza architekturę:** cache dla danych i modelu, `session_state` dla wyników – dzięki temu zmiana progu działa natychmiast, bez ponownej detekcji.
4. **Georeferencja zamienia detekcję w dane przestrzenne** – transformacja afiniczna z GeoTIFF daje położenie każdego pojazdu w PL-1992 (metry), które można dalej analizować w GIS.
5. **Ograniczenie:** Ultralytics zwraca domyślnie maks. 300 obiektów na obraz (`max_det=300`). Na bardzo gęstych parkingach kafelek może zawierać więcej aut – podniesienie limitu zwiększyło czułość z 64% do 93%.
6. **Kolory pojazdów** da się wyznaczyć prostą heurystyką HSV, jednak progi zależą od oświetlenia zdjęcia i mogą wymagać dostrojenia dla innej ortofotomapy.
7. **Uwaga techniczna:** w Windows 11 z włączoną *Inteligentną kontrolą aplikacji* (Smart App Control) instalacja/import bibliotek kończy się błędem „Zasady kontroli aplikacji zablokowały ten plik” – trzeba ją wyłączyć lub uruchomić projekt w innym środowisku.

---

## Struktura repozytorium

```
.
├── README.md
├── requirements.txt
├── app.py              # wersja końcowa (etap 4) + zadanie z narożnikami
├── app_kolory.py       # rozszerzenie: kolor pojazdu i filtr po kolorze
├── etapy/
│   ├── etap1_app.py    # pusta strona
│   ├── etap2_app.py    # GeoTIFF, metadane, podgląd
│   └── etap3_app.py    # model YOLO na całym obrazie
├── data/               # centrum_10cm.tif (niedołączony – rozmiar)
└── img/                # zrzuty ekranu do sprawozdania
```

---

# Lab 2 GeoPandas i Rasterio – PM2.5 i zieleń w Opolu

## Autor

| | |
|---|---|
| **Imię i nazwisko** | Dawid Parobczy |
| **Numer indeksu** | 102446 |
| **Data utworzenia** | 05.12.2026 |
| **Obszar analizy** | Opole – 29 dzielnic (woj. opolskie) |
| **Dane** | czujniki PM2.5 (CSV, dane syntetyczne), dzielnice i szkoły podstawowe (OpenStreetMap, GeoJSON), Sentinel-2 L2A z 06.10.2026 – pasma B04 i B08 (GeoTIFF, float32) |

---

## Cel pracy

Celem było przeprowadzenie pełnej analizy przestrzennej w Pythonie – od surowego pliku „prosto z terenu” do wyników gotowych do otwarcia w QGIS – oraz opakowanie jej w aplikację **Streamlit**. Praca składa się z dwóch części:

- **Część A – GeoPandas (dane wektorowe):** wczytanie i wyczyszczenie pliku CSV z odczytami PM2.5, świadomy dobór układu współrzędnych, złączenie przestrzenne (`sjoin`), bufory i zapis wyników. Pytania badawcze: *które dzielnice Opola mają najgorsze powietrze?* oraz *jak wygląda sytuacja w pobliżu szkół podstawowych?*
- **Część B – Rasterio (dane rastrowe):** odczyt GeoTIFF, transformacja afiniczna, nodata, reprojekcja rastra, obliczenie **NDVI** i statystyki strefowe (raster × wektor). Pytanie badawcze: *które dzielnice są najbardziej zielone i czy zieleń ma związek z PM2.5?*

Myśl przewodnia całych zajęć: **dane przestrzenne = zwykłe dane + geometria + układ współrzędnych** (dla rastra: tablica + transformacja afiniczna + CRS + nodata). Każdy z tych elementów może się zepsuć niezależnie od pozostałych.

---

**Dane wejściowe (`dane/`):**

| Plik | Zawartość |
|---|---|
| `pm25_sensors.csv` | 145 odczytów PM2.5 z czujników (dane syntetyczne, celowo z błędami) |
| `opole_districts.geojson` | granice 29 dzielnic Opola (OSM, EPSG:4326) |
| `opole_schools.geojson` | 19 szkół podstawowych (OSM, EPSG:4326) |
| `S2_L2A_2026-10-06_B04.tiff` | Sentinel-2, pasmo B04 – czerwone (Red) |
| `S2_L2A_2026-10-06_B08.tiff` | Sentinel-2, pasmo B08 – bliska podczerwień (NIR) |

---

## Uruchomienie

```bash
python -m venv .venv
source .venv/bin/activate          # Windows (PowerShell): .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

python -m jupyter lab              # najpierw lab_geopandas.ipynb, potem lab_rasterio.ipynb
python -m streamlit run app.py     # aplikacja – obie części
```

Aplikacja otwiera się pod adresem `http://localhost:8501`. Notatnik B w kroku B6 korzysta z pliku `wyniki/pm25.gpkg`, który tworzy notatnik A (krok A9) – kolejność uruchamiania ma znaczenie.

> **Windows 11 + Smart App Control:** system blokował pliki `pip.exe`/`streamlit.exe` w `.venv\Scripts` oraz bibliotekę scipy (`_hausdorff…pyd`), z której korzysta mapclassify. Rozwiązanie: wywoływanie narzędzi przez `python -m …` oraz moduł `mapclassify_fallback.py` (szczegóły w części *Wnioski*).

---

## Przebieg pracy

### 0. Przygotowanie środowiska

Utworzono katalog roboczy z podkatalogiem `dane/` i środowisko wirtualne. Pierwsza komórka notatnika sprawdza instalację: GeoPandas 1.2, Rasterio 1.5 (GDAL 3.12), Shapely 2.2 – wszystkie biblioteki zaimportowały się bez błędów.

---

### Część A – GeoPandas (`lab_geopandas.ipynb`, strona „Część A” aplikacji)

#### A1. Geometria i GeoDataFrame od zera

Zbudowano punkt (Rynek) i kwadrat jako obiekty Shapely, a z nich `GeoDataFrame` w EPSG:4326. Kolejność współrzędnych w GIS to **(x, y) = (długość, szerokość)**. Pole kwadratu wychodzi 0,0001 – w *stopniach kwadratowych*, czyli bez fizycznego sensu.

#### A2. Wczytanie surowych danych

CSV wczytano zwykłym pandas (to jeszcze nie są dane przestrzenne). Przegląd ujawnił cztery problemy:

| Problem | Objaw |
|---|---|
| duplikaty | 5 zduplikowanych wierszy (ta sama wiadomość wysłana dwukrotnie) |
| braki współrzędnych | 3 braki w `lat`, 4 w `lon` |
| zamienione współrzędne | minimum `lat` ≈ 17,87 (Opole leży na ok. 50,7° N) |
| kod błędu czujnika | minimum `pm25` = −999 |

#### A3. Czyszczenie danych

Każdy krok jest liczony w słowniku `report`, żeby na końcu umieć powiedzieć, co stało się z danymi:

```python
df = df.drop_duplicates()                                   # 145 -> 140
df = df.dropna(subset=["lat", "lon"])                       # 140 -> 134
swapped = df["lat"].between(14, 24.5) & df["lon"].between(49, 55)
df.loc[swapped, ["lat", "lon"]] = df.loc[swapped, ["lon", "lat"]].to_numpy()   # 3 rows fixed
df = df[df["pm25"] >= 0].reset_index(drop=True)             # 134 -> 130
```

`.to_numpy()` jest konieczne – bez niego pandas dopasowuje kolumny po nazwach i zamiana „odwraca się” z powrotem. Po czyszczeniu `lat` mieści się w 50,62–50,77, a `pm25` w 9,2–35,3 µg/m³.

> 📸 **Screenshot `img/a3_czyszczenie.png`** – aplikacja, strona *Część A*, zakładka **1. Dane i czyszczenie**: widoczny raport czyszczenia (145 → 140 → 134 → 130) i podgląd surowych danych.

![Raport czyszczenia danych](img/a3_czyszczenie.png)

#### A4. Z tabeli do GeoDataFrame

```python
sensors = gpd.GeoDataFrame(df, geometry=gpd.points_from_xy(df["lon"], df["lat"]), crs="EPSG:4326")
```

Wynik: 130 punktów, CRS EPSG:4326, `total_bounds` = [17.79, 50.62, 18.02, 50.77] – wszystkie czujniki leżą w Opolu.

> 📸 **Screenshot `img/a4_czujniki.png`** – notatnik `lab_geopandas.ipynb`, komórka `sensors.explore(column="pm25", …)`: interaktywna mapa czujników pokolorowanych wg PM2.5.

![Czujniki PM2.5 na mapie](img/a4_czujniki.png)

#### A5. Układy współrzędnych

Odległość między dwoma pierwszymi czujnikami w EPSG:4326 to 0,045 – **stopnia**, liczba bez znaczenia. Po przejściu do PUWG 1992 (EPSG:2180): **4906 m**.

Porównanie układów na odcinku Gdańsk – Zakopane (punkt odniesienia: odległość geodezyjna na elipsoidzie WGS84, `pyproj.Geod`):

| Układ | Odległość | Błąd |
|---|---|---|
| geodezyjna (WGS84) | 569,3 km | – |
| EPSG:4326 | 5,22 (stopnie!) | nie jest odległością |
| EPSG:2180 (PUWG 1992) | 568,9 km | −0,07% |
| EPSG:3857 (Web Mercator) | 922,8 km | **+62,09%** |

Merkator rozciąga odległości o czynnik 1/cos(φ) ≈ 1,62 dla szerokości Polski. Zasada: **przechowuj w EPSG:4326, licz w układzie metrycznym właściwym dla obszaru (EPSG:2180), wyświetlaj w czym chcesz** – EPSG:3857 służy do kafli mapy, nie do pomiarów.

> 📸 **Screenshot `img/a5_uklady.png`** – aplikacja, zakładka **2. Układy współrzędnych**: tabela Gdańsk – Zakopane z błędami procentowymi.

![Porównanie układów współrzędnych](img/a5_uklady.png)

#### A6. Poligony – dzielnice Opola

Dzielnice wczytano `gpd.read_file` (29 poligonów, EPSG:4326) i od razu przeliczono do EPSG:2180. Powierzchnia miasta: **148,8 km²**; największa dzielnica to Czarnowąsy (14,1 km²), najmniejsza – Borki (0,66 km²).

> 📸 **Screenshot `img/a6_dzielnice.png`** – notatnik, wykres matplotlib *„Opole districts by area [km²]”* (dzielnice w odcieniach niebieskiego).

![Dzielnice Opola wg powierzchni](img/a6_dzielnice.png)

#### A7. Złączenie przestrzenne

Czujniki przypisano do dzielnic relacją przestrzenną `within` (`how="left"`, oba zbiory w EPSG:2180), a następnie policzono średnie PM2.5 zwykłym `groupby`. Wynik: 130 czujników po złączeniu, 0 poza dzielnicami, 3 dzielnice bez żadnego czujnika (złączenie `how="left"` zachowuje je w tabeli i na mapie jako szare).

Dzielnice z najgorszym powietrzem (tylko te z ≥ 3 czujnikami – średnia z jednego czujnika to słaba podstawa do wniosków):

| Dzielnica | Średnie PM2.5 [µg/m³] | Liczba czujników |
|---|---|---|
| **Stare Miasto** | **29,6** | 3 |
| Śródmieście | 26,8 | 7 |
| Zaodrze | 22,5 | 6 |

> 📸 **Screenshot `img/a7_kartogram_pm25.png`** – aplikacja, zakładka **3. Dzielnice**: kartogram średniego PM2.5 (5 klas kwantylowych, szare dzielnice bez czujników) i tabela najgorszych dzielnic.

![Kartogram PM2.5 w dzielnicach](img/a7_kartogram_pm25.png)

#### A8. Bufory wokół szkół

„W pobliżu” zamieniono na geometrię – bufor 500 m wokół każdej szkoły (w metrach dzięki EPSG:2180) – i powtórzono `sjoin`, tym razem z buforami. Pokrycie miasta liczono po złączeniu buforów (`union_all`) i przycięciu do granic miasta (bufory mogą na siebie nachodzić).

| Wskaźnik | Wartość |
|---|---|
| liczba szkół | 19 |
| szkoły z czujnikiem w promieniu 500 m | 11 |
| średnie PM2.5 przy szkołach | 22,3 µg/m³ |
| część miasta w zasięgu 500 m od szkoły | 9,5% |
| szkoły z czujnikiem w promieniu 1500 m | 19 (wszystkie) |

> 📸 **Screenshot `img/a8_bufory.png`** – aplikacja, zakładka **4. Szkoły** (promień 500 m) albo notatnik, mapa wielowarstwowa: dzielnice (szare), bufory 500 m (pomarańczowe), czujniki (czarne punkty).

![Bufory 500 m wokół szkół](img/a8_bufory.png)

#### A9. Zapis wyników

```python
summary.to_file(out / "pm25.gpkg", layer="districts", driver="GPKG")      # GeoPackage: many layers, any CRS
sensors_m.to_file(out / "pm25.gpkg", layer="sensors", driver="GPKG")
summary.to_crs("EPSG:4326").to_file(out / "pm25_districts.geojson", driver="GeoJSON")   # web -> always WGS 84
```

Kontrola: `list_layers` pokazuje dwie warstwy (`districts`, `sensors`), a wczytana z powrotem warstwa ma 29 wierszy i CRS EPSG:2180.

> 📸 **Screenshot `img/a9_qgis.png`** – QGIS po przeciągnięciu `wyniki/pm25.gpkg`: panel warstw z `districts` i `sensors`, dzielnice pokolorowane wg `pm25_mean`, na wierzchu czujniki.

![Wyniki części A w QGIS](img/a9_qgis.png)

---

### Część B – Rasterio (`lab_rasterio.ipynb`, strona „Część B” aplikacji)

Ćwiczenia ze strony prowadzącego (`rasterio_page`, rozdziały 2–9) zrealizowano w notatniku jako kroki B1–B7:

| Rozdział prowadzącego | Krok w notatniku |
|---|---|
| 2. Otwarcie pliku i metadane | B1 |
| 3. Piksel ↔ współrzędne | B2 |
| 4. Odczyt pasm i statystyki (`masked=True`) | B3 |
| 5. Wspólna siatka w metrach | B1 (`same_grid`) + B4 |
| 6. Obliczenie NDVI | B5 |
| 7. Klasyfikacja i powierzchnie | B5 |
| 8. Statystyki strefowe | B6 |
| 9. Zapis do GeoTIFF | B7 |

#### B1. Otwarcie GeoTIFF i metadane

| Właściwość | Wartość |
|---|---|
| rozmiar | 2138 × 2500 px, 1 pasmo |
| typ danych | float32 (odbicie / reflectance, ok. 0–1) |
| CRS | EPSG:4326 |
| zasięg (bounds) | 17,77–18,04° E, 50,58–50,78° N |
| rozdzielczość | 0,000126° × 0,00008° ≈ **8,9 × 8,9 m** |
| nodata | `None` |

Przed algebrą rastrową sprawdzono, że oba pasma leżą na tej samej siatce (ten sam CRS, transformacja i rozmiar) – `same_grid = True`.

#### B2. Transformacja afiniczna

Raster nie przechowuje współrzędnych każdego piksela – tylko macierz `T`, która zamienia (kolumna, wiersz) na (x, y): `x = a·col + c`, `y = e·row + f` (`e < 0`, bo wiersze rosną w dół). `T * (0, 0)` = (17,77; 50,78) to **narożnik**, a nie środek piksela; `T * (W, H)` = (18,04; 50,58) to dokładnie `bounds`.

Odwrotnie, `~T * (x, y)` daje (kolumna, wiersz), a `src.index(x, y)` – (wiersz, kolumna). Rynek wypada w pikselu (wiersz 1398, kolumna 1208): Red = 0,059, NIR = 0,068 – bruk, nie zieleń. Kliknięcie na mapie zawsze daje WGS 84, więc w ogólnym przypadku punkt trzeba najpierw przeliczyć do układu rastra (`rasterio.warp.transform`). Pojedynczy piksel i fragment rastra odczytano oknem (`Window`), bez wczytywania całego pliku.

> 📸 **Screenshot `img/b2_piksel.png`** – aplikacja, strona *Część B*, zakładka **1. Raster i transformacja**: metryki rastra, macierz transformacji, wartości Red/NIR/NDVI dla klikniętego punktu (najlepiej kliknąć teren zielony, np. park lub las) oraz podgląd okna 200 × 200 px.

![Transformacja afiniczna i odczyt piksela](img/b2_piksel.png)

#### B3. Nodata i maskowanie

`read(masked=True)` zwraca `MaskedArray`, ale w tym pliku nic nie jest zamaskowane – nodata nie jest zdefiniowane. Raster przycięto do granic miasta (`rasterio.mask.mask`, nodata = NaN): po przycięciu 2280 × 2003 px, z czego **58,9%** to NaN (piksele poza nieregularnym konturem miasta).

Demonstracja klasycznej pułapki:

| Sposób liczenia średniej (B04, miasto) | Wynik |
|---|---|
| `np.mean` (NaN jako nodata) | `nan` |
| `np.nanmean` (NaN jako nodata) | **0,0708** |
| tablica maskowana (`filled=False`) | 0,0708 |
| `np.mean` (0 jako nodata) | 0,0291 ← zaniżona ponad dwukrotnie |

> 📸 **Screenshot `img/b3_nodata.png`** – aplikacja, zakładka **2. Nodata i reprojekcja**, górna część: cztery metryki (udział NaN, mean, nanmean, mean z 0 jako nodata – z czerwonym wskaźnikiem błędu).

![Pułapka nodata](img/b3_nodata.png)

#### B4. Reprojekcja rastra do EPSG:2180

Oba pasma przeniesiono na nową, kwadratową siatkę 10 m w EPSG:2180 (`calculate_default_transform` + `reproject`, resampling dwuliniowy – dane ciągłe; dla danych kategorycznych użyłoby się `nearest`). Nowa siatka: 2252 × 1940 px, piksel 10 × 10 m; **2,9%** pikseli to NaN – narożniki, bo prostokąt w stopniach jest w PUWG 1992 lekko obrócony.

> 📸 **Screenshot `img/b4_reprojekcja.png`** – aplikacja, zakładka **2. Nodata i reprojekcja**, dolna część: trzy panele – EPSG:4326, EPSG:2180 (10 m) z pustymi narożnikami, raster przycięty do miasta.

![Reprojekcja rastra](img/b4_reprojekcja.png)

#### B5. NDVI i klasyfikacja

```python
with np.errstate(divide="ignore", invalid="ignore"):
    ndvi = (nir - red) / (nir + red)          # NDVI = (B08 - B04) / (B08 + B04)
```

NDVI na siatce 10 m: od **−0,64** do **0,93**, średnia 0,53 (w granicach miasta 0,50). Histogram ma dwa wyraźne maksima: zabudowa i pola po żniwach (ok. 0,2) oraz gęsta roślinność (ok. 0,8). Klasyfikacja progowa (`np.digitize`) w granicach miasta:

| Klasa | NDVI | Powierzchnia | Udział |
|---|---|---|---|
| woda | < 0 | 1,64 km² (164 ha) | 1,1% |
| zabudowa / odkryta gleba | 0 – 0,2 | 21,46 km² | 14,4% |
| rzadka roślinność | 0,2 – 0,5 | 45,84 km² | 30,8% |
| gęsta roślinność | > 0,5 | 79,87 km² | 53,7% |

> 📸 **Screenshot `img/b5_ndvi.png`** – notatnik `lab_rasterio.ipynb`, krok B5: mapa NDVI (RdYlGn) z granicami dzielnic i histogram z liniami progów 0 / 0,2 / 0,5.

![Mapa i histogram NDVI](img/b5_ndvi.png)

> 📸 **Screenshot `img/b5_klasy_app.png`** – aplikacja, zakładka **3. NDVI**: mapa z nakładką NDVI, suwaki progów klasyfikacji i tabela klas (ha, km², udział).

![Klasyfikacja NDVI w aplikacji](img/b5_klasy_app.png)

#### B6. Statystyki strefowe – raster × wektor

Dzielnice zrasteryzowano jednorazowo na siatkę NDVI (`rasterio.features.rasterize` – każdy piksel dostaje numer dzielnicy), a statystyki policzono zwykłym `groupby`. Wynik zweryfikowano metodą „klasyczną” (`rasterio.mask.mask` na rastrze w pamięci): dla Starego Miasta obie metody dają 0,362. Kolumna `coverage` (część dzielnicy pokryta pikselami sceny) wynosi 0,999–1,001 – scena obejmuje całe miasto.

| Dzielnica | Średnie NDVI | Udział zieleni (NDVI > 0,5) |
|---|---|---|
| Świerkle | **0,737** | 92% |
| Grudzice | 0,717 | 88% |
| Nadodrze | 0,661 | 82% |
| … | … | … |
| Śródmieście | 0,369 | 28% |
| Stare Miasto | **0,362** | 31% |

> 📸 **Screenshot `img/b6_ndvi_dzielnice.png`** – aplikacja, zakładka **4. Dzielnice: NDVI × PM2.5**, górna część: kartogram średniego NDVI i tabela dzielnic (z kolumną `coverage`).

![Średnie NDVI w dzielnicach](img/b6_ndvi_dzielnice.png)

**Zieleń a PM2.5.** Połączono wynik z warstwą `districts` z części A (17 dzielnic z ≥ 3 czujnikami):

| Zależność | Pearson r | Spearman ρ |
|---|---|---|
| średnie NDVI × średnie PM2.5 | −0,28 | −0,34 |
| odległość środka dzielnicy od Rynku × średnie PM2.5 | **−0,81** | **−0,93** |

Związek z zielenią jest słaby; PM2.5 znacznie lepiej tłumaczy położenie względem centrum. Nadodrze i Zaodrze są zielone (wyspa Bolko, tereny nad Odrą), ale leżą blisko centrum i mają wysokie PM2.5.

> 📸 **Screenshot `img/b6_ndvi_pm25.png`** – aplikacja, zakładka **4. Dzielnice: NDVI × PM2.5**, dolna część: trzy metryki korelacji i dwa wykresy punktowe (NDVI × PM2.5 oraz odległość od Rynku × PM2.5).

![NDVI i odległość od centrum a PM2.5](img/b6_ndvi_pm25.png)
(img/b6_pm25.png)

**Zieleń wokół szkół.** Bufory 500 m nachodzą na siebie, więc rasteryzacja do jednej tablicy nie zadziała – użyto `mask` w pętli. Średnie NDVI w buforach: od 0,29 (PSP nr 1, centrum) do 0,63 (PSP nr 31); średnio 0,47.

> 📸 **Screenshot `img/b6_szkoly.png`** – aplikacja, zakładka **5. Szkoły**: tabela szkół od najmniej zielonego otoczenia i mapa buforów pokolorowanych wg NDVI.

![NDVI wokół szkół](img/b6_szkoly.png)

#### B7. Zapis wyników

NDVI zapisano jako GeoTIFF `wyniki/ndvi_2180.tif` (EPSG:2180, piksel 10 m, float32, nodata = NaN, kompresja deflate, kafelkowanie 256 × 256, opis pasma). Wyniki wektorowe dopisano do `pm25.gpkg` jako nowe warstwy – plik ma teraz 4 warstwy: `districts`, `sensors`, `districts_ndvi`, `schools_ndvi`.

> 📸 **Screenshot `img/b7_qgis.png`** – QGIS: warstwa `ndvi_2180.tif` (symbolizacja *Singleband pseudocolor*, RdYlGn) z nałożonymi granicami `districts_ndvi`; w panelu warstw widoczne wszystkie 4 warstwy GeoPackage – raster i wektory powinny idealnie na siebie nachodzić.

![Wyniki części B w QGIS](img/b7_qgis.png)

---

### Aplikacja Streamlit (`app.py`)

Aplikacja wielostronicowa (`st.navigation`) z dwiema stronami odpowiadającymi częściom zajęć. Cała logika wspólna (wczytywanie, czyszczenie, reprojekcja, NDVI, statystyki strefowe) znajduje się w module `geo_core.py`; kosztowne operacje są buforowane `@st.cache_data`, dzięki czemu po pierwszym przeliczeniu rastrów zmiana suwaków działa natychmiast.

| Strona | Zakładki | Parametry w panelu bocznym |
|---|---|---|
| Część A – GeoPandas (PM2.5) | Dane i czyszczenie · Układy współrzędnych · Dzielnice · Szkoły · Zapis | promień bufora, min. liczba czujników |
| Część B – Rasterio (NDVI) | Raster i transformacja · Nodata i reprojekcja · NDVI · Dzielnice: NDVI × PM2.5 · Szkoły · Zapis | rozdzielczość reprojekcji (10–60 m), resampling, próg zieleni, promień bufora, min. liczba czujników |

Elementy interaktywne: odczyt piksela kliknięciem na mapie, suwaki progów klasyfikacji NDVI (z kontrolą kolejności), pobieranie NDVI jako GeoTIFF, zapis wszystkich wyników do `wyniki/`. Do wyświetlenia na mapie internetowej NDVI jest przeliczany do EPSG:3857 – zgodnie z zasadą z A5 (wyświetlaj w czym chcesz, licz w EPSG:2180).

> 📸 **Screenshot `img/app_strona_glowna.png`** – całe okno aplikacji ze stroną *Część A*: widoczny panel boczny z nawigacją między stronami i parametrami.

![Aplikacja Streamlit – część A](img/app_strona_glowna.png)

---

## Wyniki

### Odpowiedzi na pytania z instrukcji

| Krok | Pytanie | Odpowiedź |
|---|---|---|
| A2 | Skąd minimum `lat` ≈ 17,9? | To długość geograficzna Opola (ok. 17,9° E) – w 3 wierszach kolumny `lat` i `lon` są zamienione. |
| A3 | Dlaczego zamienione współrzędne naprawiono, a −999 usunięto? | Przy zamianie informacja jest kompletna, tylko w złej kolumnie – da się ją jednoznacznie odtworzyć. −999 to kod błędu: pomiaru nie ma, a wstawienie np. średniej oznaczałoby fabrykowanie danych. |
| A4 | Co daje `points_from_xy(df["lat"], df["lon"])`? | Punkty o x ≈ 50,7 i y ≈ 17,9, czyli 50,7° E, 17,9° N – czujniki lądują na Półwyspie Arabskim. |
| A6 | Wynik `.area` bez `to_crs`? | ok. 0,019 – w stopniach kwadratowych; GeoPandas ostrzega *„Geometry is in a geographic CRS. Results from 'area' are likely incorrect”*, bo stopień długości i szerokości mają różną długość w metrach. |
| A7 | `intersects` zamiast `within`? | Wynik bez zmian (130 czujników). Różnica pojawiłaby się dla punktów leżących dokładnie na granicy dzielnic (`within` = fałsz, `intersects` = prawda, możliwe dopasowanie do dwóch dzielnic) oraz dla linii i poligonów przecinających granice. |
| A8 | Promień 1500 m? Bufor 1500 w EPSG:4326? | Wszystkie 19 szkół ma czujnik w pobliżu. `buffer(1500)` w EPSG:4326 oznaczałby promień 1500 **stopni** – bufor obejmujący całą kulę ziemską, więc każdy czujnik „byłby przy” każdej szkole. |
| B2 | Dlaczego `T * (0, 0)` nie jest środkiem piksela? | Transformacja wskazuje narożniki pikseli (`AREA_OR_POINT=Area`). Przy pikselu 9 m różnica to ok. 4,5 m – bez znaczenia dla dzielnic, istotna przy próbkowaniu punktów i porównywaniu rastrów piksel po pikselu. |
| B3 | Dlaczego `mask` przyjmuje listę geometrii i co przy różnych CRS? | Rasterio nie zna GeoPandas i nie sprawdza CRS. Przy niezgodnych układach dostaje się błąd *„Input shapes do not overlap raster”* albo przypadkowe przecięcie – stąd `assert` zgodności CRS. |
| B4 | `nearest` zamiast `bilinear`? | Dla ciągłego NDVI różnica jest niewielka (lekko „schodkowy” obraz). Dla danych kategorycznych `bilinear` tworzyłby nieistniejące klasy (średnia z „lasu” i „wody”), więc tam `nearest` jest obowiązkowe. |
| B5 | Histogram NDVI w lipcu i lutym? | W lipcu przesunąłby się w prawo (pełnia wegetacji, uprawy przed żniwami). W lutym – w lewo (pola nagie lub pod śniegiem, drzewa liściaste bez liści; śnieg daje NDVI < 0). |
| B6 | Czy korelacja NDVI–PM2.5 dowodzi, że zieleń oczyszcza powietrze? | Nie – korelacja ≠ przyczynowość. Obie zmienne zależą od trzeciej: położenia względem centrum (r = −0,81). Do tego 17 dzielnic, dane syntetyczne i NDVI z jednego dnia. |

### Zestawienie

| Pytanie badawcze | Wynik |
|---|---|
| Które dzielnice mają najgorsze powietrze? | Stare Miasto (29,6 µg/m³), Śródmieście (26,8), Zaodrze (22,5) |
| Jak jest w pobliżu szkół? | 11 z 19 szkół ma czujnik w promieniu 500 m; średnie PM2.5 przy szkołach 22,3 µg/m³ – wyżej niż średnia wszystkich czujników (18,9 µg/m³) |
| Które dzielnice są najbardziej zielone? | Świerkle (NDVI 0,74), Grudzice (0,72), Nadodrze (0,66); najmniej: Stare Miasto (0,36), Śródmieście (0,37) |
| Czy zieleń ma związek z PM2.5? | Słaby (r = −0,28); silny jest związek z odległością od centrum (r = −0,81) |

---

## Wnioski

1. **Dane „z terenu” trzeba najpierw obejrzeć.** Z 145 odczytów do analizy nadało się 130. Każdy błąd wymagał innej decyzji: duplikaty i braki – usunąć, zamienione współrzędne – naprawić, kod −999 – usunąć, a nie uśredniać. Raport liczności po każdym kroku pozwala to udokumentować.
2. **Układ współrzędnych decyduje o poprawności wyniku.** Te same dane dają 0,045 (stopnie), 4906 m (EPSG:2180) albo odległość zawyżoną o 62% (Web Mercator). Pomiary w Polsce należy liczyć w EPSG:2180, a EPSG:3857 traktować wyłącznie jako układ wyświetlania.
3. **Złączenie przestrzenne zastępuje brakujący klucz.** `sjoin` przypisał wszystkie 130 czujników do dzielnic; `how="left"` jest istotne – złączenie wewnętrzne po cichu usuwa dzielnice bez czujników (26 zamiast 29 wierszy).
4. **Najgorsze powietrze jest w centrum** (Stare Miasto, Śródmieście, Zaodrze), a w otoczeniu szkół średnie PM2.5 (22,3 µg/m³) jest wyższe niż średnia wszystkich czujników (18,9 µg/m³).
5. **Raster = tablica + transformacja + CRS + nodata.** Transformacja afiniczna zamienia piksele na współrzędne; pomylenie kolejności (kolumna, wiersz) vs (wiersz, kolumna) to rastrowy odpowiednik pomyłki lat/lon.
6. **Nodata potrafi po cichu zepsuć statystyki.** Średnia z zerami jako nodata była zaniżona ponad dwukrotnie (0,029 zamiast 0,071). Dla danych float najbezpieczniejsze jest NaN + `nanmean` albo tablica maskowana.
7. **Statystyki strefowe przez rasteryzację** są równoważne pętli z `mask` (ten sam wynik), ale przeliczają raster raz zamiast 29 razy. Pętla z `mask` jest nadal potrzebna dla stref nakładających się (bufory szkół).
8. **Korelacja ≠ przyczynowość.** Słaby związek NDVI–PM2.5 znika na tle silnej zależności od odległości od centrum – centrum ma jednocześnie mało zieleni i dużo źródeł emisji (ruch, niska emisja, gęsta zabudowa).
9. **Uwaga o danych:** wartości w punktach kontrolnych części B dotyczą plików przekazanych do zajęć (scena 2138 × 2500 px, zasięg obejmujący całe miasto). Przykładowe liczby ze strony prowadzącego (np. piksel 858/1041, piksel 9e-05°) pochodzą z innego wycinka sceny, dlatego się różnią.
10. **Uwaga techniczna (Windows 11, Smart App Control):** system blokował niepodpisane pliki `pip.exe`/`streamlit.exe` oraz bibliotekę scipy, której używa mapclassify – a `GeoDataFrame.explore()` importuje mapclassify przy każdej mapie. Rozwiązano to bez wyłączania zabezpieczeń: narzędzia uruchamiane przez `python -m …`, a moduł `mapclassify_fallback.py` w razie blokady podstawia zamiennik klasyfikacji w NumPy (identyczne klasy kwantylowe, sprawdzone na danych testowych).

---

## Struktura repozytorium

```
.
├── README.md
├── requirements.txt
├── lab_geopandas.ipynb       # część A: A1–A9
├── lab_rasterio.ipynb        # część B: B1–B7
├── app.py                    # aplikacja Streamlit – punkt wejścia (nawigacja)
├── app_a.py                  # strona „Część A – GeoPandas (PM2.5)”
├── app_b.py                  # strona „Część B – Rasterio (NDVI)”
├── geo_core.py               # wspólne, buforowane funkcje obu stron
├── mapclassify_fallback.py   # zamiennik mapclassify przy blokadzie scipy (Windows)
├── dane/                     # dane wejściowe (CSV, GeoJSON, 2 × GeoTIFF)
├── wyniki/                   # tworzony automatycznie: pm25.gpkg, pm25_districts.geojson, ndvi_2180.tif
└── img/                      # zrzuty ekranu do sprawozdania
```

