# 🏠 Przewidywanie cen nieruchomości

Projekt analityczny zrealizowany w R z wykorzystaniem Quarto, obejmujący eksplorację danych o nieruchomościach mieszkalnych oraz budowę i porównanie modeli uczenia maszynowego do przewidywania cen.

---

## 📋 Zawartość repozytorium

| Plik | Opis |
|------|------|
| `Projekt.qmd` | Główny raport Quarto z pełną analizą i modelowaniem |
| `Housing_Price_Data.csv` | Zbiór danych z Kaggle – 545 nieruchomości, 13 atrybutów |

---

## 🎯 Cel projektu

Budowa optymalnego modelu predykcyjnego z wykorzystaniem wybranych algorytmów uczenia maszynowego, którego zadaniem jest przewidywanie cen mieszkań na podstawie ich cech fizycznych i lokalizacyjnych.

---

## 📊 Dane

Zbiór **Housing Price Data** pochodzi z platformy [Kaggle](https://www.kaggle.com/) i zawiera informacje o **545 nieruchomościach** opisanych przez **13 atrybutów**:

| Zmienna | Typ | Opis |
|---|---|---|
| `price` | numeryczna | Cena nieruchomości *(zmienna docelowa)* |
| `area` | numeryczna | Powierzchnia w stopach kwadratowych |
| `bedrooms` | jakościowa (1–6) | Liczba sypialni |
| `bathrooms` | jakościowa (1–4) | Liczba łazienek |
| `stories` | jakościowa (1–4) | Liczba pięter |
| `mainroad` | binarna (yes/no) | Położenie przy głównej drodze |
| `guestroom` | binarna (yes/no) | Obecność pokoju gościnnego |
| `basement` | binarna (yes/no) | Obecność piwnicy |
| `hotwaterheating` | binarna (yes/no) | Ogrzewanie ciepłej wody |
| `airconditioning` | binarna (yes/no) | Klimatyzacja |
| `parking` | jakościowa (0–3) | Liczba miejsc parkingowych |
| `prefarea` | binarna (yes/no) | Lokalizacja w preferowanym obszarze |
| `furnishingstatus` | jakościowa (3 poziomy) | Status umeblowania |

---

## 🔍 Zakres analizy

### Analiza eksploracyjna (EDA)
- Sprawdzenie braków danych
- Statystyki opisowe dla zmiennych numerycznych (`price`, `area`)
- Wykresy rozkładów wszystkich zmiennych
- Wykresy zależności między ceną a wybranymi cechami (boxploty, scatter plot)
- Macierz korelacji (metoda Spearmana)

### Modelowanie
Dane podzielono w proporcji **80% / 20%** na zbiory treningowy i testowy, a zmienne numeryczne poddano standaryzacji. Porównano cztery podejścia:

| Model | Opis |
|---|---|
| **Regresja liniowa** | Model bazowy |
| **Random Forest 1** | Las losowy (500 drzew, domyślne parametry) |
| **Random Forest 2** | Las losowy (700 drzew, `mtry = 4`, `max_depth = 6`) |
| **SVR** | Support Vector Regression (`eps-regression`) |

Modele oceniano metrykami **MSE** (błąd średniokwadratowy) i **R²** (współczynnik determinacji) osobno dla zbioru treningowego i testowego.

> ✅ **Najlepszy model:** Random Forest 1

---

## 🚀 Uruchomienie

### Wymagania

Zainstaluj R (≥ 4.0) oraz [Quarto](https://quarto.org/docs/get-started/), a następnie wymagane pakiety R:

```r
install.packages(c(
  "tidyverse",
  "rio",
  "knitr",
  "kableExtra",
  "ggplot2",
  "gridExtra",
  "tidyr",
  "vcd",
  "ggcorrplot",
  "rpart",
  "rpart.plot",
  "caret",
  "randomForest",
  "e1071"
))
```

### Renderowanie raportu

```bash
quarto render Projekt.qmd
```

Lub z poziomu RStudio: otwórz `Projekt.qmd` i kliknij **Render**.

---

## 🛠️ Technologie

![R](https://img.shields.io/badge/R-%23276DC3.svg?style=flat&logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Quarto-grey?style=flat&logo=quarto)

- **[Quarto](https://quarto.org/)** – raportowanie i dokumentacja
- **[tidyverse](https://www.tidyverse.org/)** – przetwarzanie i wizualizacja danych
- **[randomForest](https://cran.r-project.org/package=randomForest)** – modele lasu losowego
- **[e1071](https://cran.r-project.org/package=e1071)** – Support Vector Regression
- **[ggcorrplot](https://cran.r-project.org/package=ggcorrplot)** – macierz korelacji
- **[caret](https://topepo.github.io/caret/)** – framework modelowania

---

## 👩‍💻 Autorka

**Karolina Kiełt** – [@KarolinaKielt](https://github.com/KarolinaKielt)
