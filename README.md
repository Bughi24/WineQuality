# Predicția calității vinului roșu cu un MLP (regresie)

Proiect pentru cursul de Deep Learning (tema 2.4, *Wine Quality Prediction*). Un perceptron multistrat (MLP) scris în PyTorch prezice nota de calitate a unui vin roșu pornind de la 11 proprietăți fizico-chimice.

**Autor:** Calafeteanu Bogdan-Ștefan

## Conținut

| Fișier | Descriere |
|---|---|
| `WineQuality.ipynb` | Notebook-ul cu tot codul experimentului, testele și interfața |
| `winequality-red.csv` | Setul de date (Red Wine Quality) |
| `Raport_Wine_Quality.docx` | Raportul tehnic |
| `Prezentare_Wine_Quality.pptx` | Prezentarea (14 slide-uri) |

## Ce conține experimentul

- **Model:** MLP 11 → 64 → 32 → 1, activare ReLU, ieșire liniară (2881 de parametri), optimizator Adam (lr = 0,001), mini-batch-uri de 32, 100 de epoci.
- **Baseline:** predicția constantă (media notelor din train).
- **Extensii din temă:**
  - funcție de cost Huber implementată de mine, comparată cu MSE;
  - urmărirea experimentelor cu MLflow;
  - analiza efectului standardizării (Z-score), cu statistici calculate doar pe train.
- **Termen de comparație:** Random Forest (100 de arbori, parametri impliciți).
- **Rigoare:** împărțire train/validation/test 70/15/15, repetare pe 5 seed-uri, test folosit o singură dată, teste automate în notebook.

## Rezultate pe setul de test (MSE)

| Model | MSE |
|---|---|
| Baseline (media din train) | 0,670 |
| MLP, MSE, nestandardizat | 0,390 |
| MLP, Huber, nestandardizat | 0,387 |
| Random Forest | 0,341 |

Detaliile complete (toate configurațiile, abateri standard, curbe de învățare) sunt în raport.

## Cum rulezi

1. Deschide `WineQuality.ipynb` în Google Colab:
   [Deschide în Colab](https://colab.research.google.com/github/Bughi24/WineQuality/blob/main/WineQuality.ipynb)
2. Încarcă `winequality-red.csv` în Colab (panoul din stânga → Files → Upload), astfel încât să ajungă în `/content/sample_data/winequality-red.csv`.
   Setul de date poate fi descărcat și de pe [Kaggle](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009).
3. Rulează celulele de sus în jos (Runtime → Run all). Prima celulă instalează `mlflow`, iar celula cu interfața instalează `gradio`; restul bibliotecilor sunt preinstalate în Colab.
4. Rularea completă durează câteva minute pe CPU. Rezultatele sunt reproductibile: împărțirea datelor folosește `random_state=42`, iar antrenările folosesc seed-urile 42 (rulările principale) și 0–4 (repetările).

## Teste și interfață

La finalul notebook-ului există două celule suplimentare:

- **Teste:** verifică dimensiunile setului și ale împărțirii (1119 / 240 / 240), lipsa suprapunerilor între train, validation și test, standardizarea fără scurgere de informație, valoarea baseline-ului, corectitudinea funcției Huber (comparată cu `nn.HuberLoss`), arhitectura (2881 de parametri), faptul că antrenarea bate baseline-ul și reproductibilitatea pe seed.
- **Interfață (Gradio):** antrenează modelul final (MLP cu Huber, date nestandardizate) și afișează 11 slidere pentru proprietățile chimice, plus nota prezisă. Se deschide direct în Colab.

### Versiuni folosite

Python 3.13.18, PyTorch 2.14.1+cpu, scikit-learn 1.6.1, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, MLflow 3.19.0.

## Referințe

- P. Cortez, A. Cerdeira, F. Almeida, T. Matos, J. Reis, „Modeling wine preferences by data mining from physicochemical properties”, *Decision Support Systems*, 2009.
- Setul de date: [Red Wine Quality, Kaggle](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009).
- Lista completă de referințe este în raportul tehnic.
