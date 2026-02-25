# Projekt predviđanja kvalitete zraka

## Opis projekta
Ovaj projekt bavi se predviđanjem indeksa kvalitete zraka (AQI) na temelju podataka okolišnih senzora.

## Skup podataka
Air Quality Data in India (Kaggle)

Korištena je datoteka `city_day.csv`, koja sadrži dnevne podatke o koncentracijama zagađivača.

## Korišteni modeli
- Linearna regresija
- Random Forest regresor

## Rezultati
Random Forest model ostvario je R² = 0.908  
Linearna regresija ostvarila je R² = 0.809  

Rezultati pokazuju da Random Forest model pruža znatno preciznije predviđanje AQI vrijednosti u odnosu na linearnu regresiju.

## Tehnologije
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
