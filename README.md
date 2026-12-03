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
