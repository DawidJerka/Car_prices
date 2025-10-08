# 🚗 Analiza cen samochodów

## 📋 Opis projektu
Projekt dotyczy analizy danych z ogłoszeń motoryzacyjnych oraz budowy modeli przewidujących cenę samochodu na podstawie jego cech technicznych i użytkowych.  
Celem było przygotowanie kompletnego procesu analitycznego – od wczytania danych po ocenę jakości modeli regresyjnych.

## 🧠 Zakres prac
Notebook obejmuje kolejne etapy pracy z danymi:
1. **Wczytanie danych** z trzech plików CSV i ich połączenie w jedną bazę.
2. **Wstępne czyszczenie danych:**
   - usunięcie duplikatów,
   - zastąpienie braków danych wartościami `NaN`,
   - filtrowanie wybranych rekordów.
3. **Analiza eksploracyjna danych (EDA):**
   - sprawdzenie rozkładów cech (marka, model, rodzaj paliwa, skrzynia biegów, nadwozie),
   - analiza liczby braków danych i podstawowych zależności między zmiennymi.
4. **Przygotowanie danych do modelowania:**
   - kodowanie zmiennych kategorycznych,
   - skalowanie cech liczbowych,
   - tworzenie nowych zmiennych pomocniczych.
5. **Modelowanie:**
   - podział danych na zbiory treningowy i testowy,
   - trenowanie i porównanie różnych modeli regresyjnych (m.in. Random Forest, XGBoost, LightGBM, CatBoost),
   - strojenie hiperparametrów przy użyciu GridSearchCV i RandomizedSearchCV.
6. **Ewaluacja modeli** przy użyciu podstawowych metryk regresyjnych.
