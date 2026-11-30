# Podstawy uczenia maszynowego: wycena domów regresją liniową

**Studia podyplomowe „Sztuczna inteligencja i analiza danych w Pythonie”** · Politechnika Gdańska

**Autor:** Patryk Jarmużewski

Projekt zaliczeniowy z przedmiotu: regresja liniowa na zbiorze **Ames Housing**, czyli 2930 transakcji sprzedaży domów w Ames (Iowa) z lat 2006–2010. Zbiór ma 80 zmiennych liczbowych i tekstowych oraz dużo braków. Na liście tematów projektowych był oznaczony jako „trudniejszy”.

📓 [`ames_housing_regresja.ipynb`](ames_housing_regresja.ipynb)

## Co jest w notatniku

| Etap (checklista projektu) | Realizacja |
|---|---|
| Wczytanie danych i statystyki | 2930 × 82, rozkład ceny, typy zmiennych |
| Wizualizacja | rozkład ceny i jej logarytmu, korelacje, powierzchnia a cena, cena wg jakości i dzielnicy |
| Brakujące dane | `NA` = brak elementu (basen, garaż, piwnica) zamieniane na „Brak” lub 0; długość frontu działki uzupełniana medianą w dzielnicy; usunięte 3 nietypowe transakcje |
| Inżynieria cech | łączna powierzchnia, wiek w chwili sprzedaży, lata od remontu, liczba łazienek, oceny jakości przeliczone na liczby, one-hot dla kategorii |
| Podział danych | 80/20 + 5-krotna walidacja krzyżowa |
| Algorytmy | model naiwny → prosta regresja liniowa → wielokrotna regresja liniowa → **Ridge** i **Lasso** (dobór `alpha` walidacją krzyżową); gradient boosting jako punkt odniesienia |
| Ewaluacja | R², RMSE, MAE, MAPE, prognoza vs. rzeczywistość, wykres reszt, rozkład błędu procentowego |
| Interpretacja | współczynniki Lasso jako % zmiany ceny |

## Wyniki (zbiór testowy)

| Model | R² | MAE | MAPE |
|---|---:|---:|---:|
| Naiwny (mediana) | −0,06 | 59 594 $ | 32,3% |
| Prosta regresja (łączna powierzchnia) | 0,71 | 31 526 $ | 18,1% |
| Regresja liniowa (wszystkie cechy) | 0,956 | 13 096 $ | 7,5% |
| Ridge | 0,958 | 12 643 $ | 7,2% |
| **Lasso** | **0,959** | **12 568 $** | **7,1%** |
| Gradient boosting (porównawczo) | 0,955 | 12 354 $ | 6,9% |

- Kluczowa decyzja to **modelowanie logarytmu ceny**. Cena jest silnie prawoskośna, a w logarytmie zależności stają się liniowe, a błąd względny.
- Regularyzowana regresja liniowa jest **tak samo dokładna jak gradient boosting**, a przy tym w pełni interpretowalna. Lasso samo wyzerowało połowę z 253 cech.
- Połowa domów jest wyceniona z błędem ≤ 5,5%, a 90% domów z błędem ≤ 14%.
- **Co podnosi cenę:** jakość wykonania, powierzchnia, stan techniczny i lokalizacja (dzielnice StoneBr, NridgHt, Crawford). **Co obniża:** poważne usterki, strefa komercyjna i sprzedaż w nietypowych warunkach (np. przymusowa).

## Dane

`AmesHousing.csv` pochodzi z repozytorium kursu ([mateuszr/ml-course-1](https://github.com/mateuszr/ml-course-1)). Oryginalnie zbiór opublikował D. De Cock (2011), *Ames, Iowa: Alternative to the Boston Housing Data*, Journal of Statistics Education.

## Uruchomienie

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook ames_housing_regresja.ipynb
```
