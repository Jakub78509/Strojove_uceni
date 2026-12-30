# Predikce pódia ve Formuli 1 – semestrální projekt SU

Semestrální projekt do předmětu Strojové učení (PEF MENDELU). Používáme jen techniky z přednášek a cvičení.

**Rozhodovací problém:** skončí jezdec v závodě na pódiu (1.–3. místo), když známe jen informace dostupné **před startem**, tedy kvalifikaci, formu z předchozích závodů, sílu týmu a trať?

- **Typ úlohy:** učení s učitelem, binární klasifikace (pódium ano/ne). Instance je jeden jezdec v jednom závodě.
- **Úprava úlohy:** cíl „body“, tedy dojezd do 10. místa (`points_finish`).
- **Rozdělení dat podle času, ne náhodně:** trénink 2014–2023, test 2024–2026. Křížová validace `GroupKFold(5)` po sezónách.
- **Test na skutečné budoucnosti:** modely natrénované na datech k 17. 10. 2026 tipují posledních 6 závodů sezóny 2026.

## Data

- **Zdroj:** [Jolpica F1 API](https://github.com/jolpica/jolpica-f1) (nástupce Ergast), JSON převedený na CSV, sezóny 2014–2026.
- **Data jsou zafixovaná k 17. 10. 2026**, tedy po 17 z 23 závodů sezóny 2026. Obsahují 275 závodů v kalendáři, 5 479 výsledků a 5 458 kvalifikací. Na pódiu je 14,7 % instancí (nevyvážené třídy).
- **Zbývajících 6 závodů** (kola 18–23: USA, Mexiko, Brazílie, Las Vegas, Katar, Abú Zabí) je v samostatném souboru `data/zbyvajici_zavody_2026.csv`. Data jsou přepsaná z oficiálních výsledků formula1.com (kola 18–22 i z crash.net), protože API nebylo dostupné.
- **Zafixovaná CSV se nepřepisují.** V `Stazeni_dat.ipynb` musí zůstat `REFRESH_CURRENT = False`.

## Notebooky (v pořadí spouštění)

Všechny jsou ve složce `notebooks/`.

| # | notebook | co dělá | hlavní výsledek |
|---|---|---|---|
| 1 | `Stazeni_dat.ipynb` | stažení z API (s cache v `data/raw/json/`) a převod JSON → CSV | `races.csv`, `results.csv`, `qualifying.csv` |
| 2 | `Analyza_a_priprava.ipynb` | EDA, čištění (statusy, přejmenované týmy, start z boxů), chybějící a odlehlé hodnoty, 11 odvozených atributů se `shift(1)`, multikolinearita | `features.csv` (17 atributů); nejsilnější vztah k pódiu mají startovní pozice a podíl pódií |
| 3 | `Modelovani.ipynb` | baseline, logistická regrese, rozhodovací strom (Gini/entropie, prořezávání), pravidlo „top 3 v závodě“ | žádný model nepřekonal baseline „start ≤ 3“ (F1 0,687) |
| 4 | `Dalsi_modely_a_shlukovani.ipynb` | k-NN (normalizace, volba *k*), náhodný les, K-Means tratí | náhodný les má nejvyšší ROC AUC (0,946); 3 skupiny tratí |
| 5 | `Uprava_ulohy.ipynb` | úprava úlohy na cíl „body“ (top 10) | u bodů jsou modely na úrovni baselinu (náhodný les a k-NN 0,792 vs. 0,791) |
| 6 | `Bayes_SVM_PCA.ipynb` | naivní Bayes (Gauss, diskretizovaný), SVM (lineární, RBF), PCA, srovnání všech modelů | u bodů je nejlepší SVM RBF (0,798); 2 hlavní komponenty ≈ 17 atributů |
| 7 | `Ensembly_a_shlukovani.ipynb` | AdaBoost, gradient boosting, soft voting (přednáška 09), silueta shluků tratí (přednáška 10), srovnání všech 10 modelů | ani boosting u pódia baseline prakticky nepřekonal (AdaBoost 135 vs. 134 trefených ze 195); silueta 0,21–0,24 pro všechna K |
| 8 | `Predikce_2026.ipynb` | tipy uložených modelů na 6 závodů po 17. 10., bez přeučení | pódium: baseline 9/18, nejlepší model 11/18; body: 48/60 vs. 51/60 |

## Složky

- `data/`
  - `races.csv`, `results.csv`, `qualifying.csv`: zafixovaná data z API,
  - `raw/json/`: původní odpovědi API ze 17. 10. 2026, ze kterých `Stazeni_dat.ipynb` skládá CSV (proto jsou v gitu),
  - `features.csv`: tabulka pro modelování (výstup notebooku 2),
  - `trate_shluky.csv`: shluky tratí z K-Means (výstup notebooku 4),
  - `zbyvajici_zavody_2026.csv`: kvalifikace a výsledky kol 18–23.
- `models/`: uložené modely `*_2026-10-17.joblib`. Bez předpony jsou modely pro pódium, s předponou `top10_` modely pro body. Každý soubor obsahuje model (sklearn `Pipeline`) a seznam vstupních atributů.
- `dokumentace/`: podklady k dokumentaci.

## Jak spustit

Projekt používá Python 3.13 a virtuální prostředí `.venv` v kořeni repozitáře.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

`requirements.txt` obsahuje přesné verze, se kterými notebooky běžely (mimo jiné pandas 3.0.6, scikit-learn 1.9.1, seaborn 0.13.2, matplotlib 3.11.2, scipy 1.18.1). Uložené modely je potřeba načítat se stejnou verzí scikit-learn.

Notebook musí běžet s kernelem z `.venv`. Ověřit to jde v buňce příkazem `import sys; print(sys.executable)`: výstup musí končit na `.venv/bin/python`. Data jsou v repozitáři, takže notebook 1 není nutné spouštět.

## Výsledky

Testovací data 2024–2026, tip = N jezdců s nejvyšší pravděpodobností v závodě (`Bayes_SVM_PCA.ipynb`, ensembly z `Ensembly_a_shlukovani.ipynb`):

| model | F1 pódium | ROC AUC pódium | F1 body | ROC AUC body |
|---|---|---|---|---|
| **baseline: startovní pozice** | 0,687 | 0,928 | 0,791 | 0,852 |
| náhodný les | 0,677 | **0,946** | 0,792 | **0,874** |
| SVM (RBF) | 0,656 | 0,939 | **0,798** | 0,870 |
| SVM (lineární) | 0,651 | 0,936 | 0,794 | 0,851 |
| rozhodovací strom | 0,662 | 0,939 | 0,774 | 0,861 |
| logistická regrese | 0,651 | 0,936 | 0,788 | 0,868 |
| k-NN | 0,615 | 0,936 | 0,792 | 0,873 |
| naivní Bayes (diskretizovaný) | 0,656 | 0,933 | 0,771 | 0,855 |
| naivní Bayes (Gauss) | 0,600 | 0,920 | 0,771 | 0,848 |
| AdaBoost | **0,692** | 0,944 | 0,783 | 0,868 |
| gradient boosting | 0,677 | 0,943 | 0,788 | 0,873 |
| soft voting (5 modelů) | 0,667 | 0,942 | 0,785 | 0,871 |

Test na 6 závodech po 17. 10. 2026 (`Predikce_2026.ipynb`, počet správně tipovaných jezdců):

| model | pódium (z 18) | body (z 60) |
|---|---|---|
| baseline: startovní pozice | 9 | 48 |
| nejlepší model (naivní Bayes, diskretizovaný) | 11 | 51 |
| gradient boosting | 9 | 51 |
| náhodný les | 8 | 50 |
| obě SVM | 10 | 47 |

## Hlavní zjištění

- **U pódia žádný model baseline „start ≤ 3“ (F1 0,687) významně nepřekonal.** Nejblíž je AdaBoost s rozdílem jednoho jezdce. Kvalifikace obsahuje skoro všechno, co se dá před startem vědět, zbytek je náhoda (nehody, poruchy). Modely lépe řadí jezdce podle šance (vyšší ROC AUC), ale tip „první tři na startu“ v F1 nepřekonají.
- **U bodů jsou modely na úrovni baselinu** (SVM RBF 0,798, náhodný les 0,792 vs. 0,791). Je to rozdíl 1–5 trefených jezdců ze 650, tedy v mezích náhody, a pravidlo „prvních deset v kvalifikaci“ trefí stejně (520). Výrazněji se modely uplatnily jen v sezóně 2026 s novými pravidly (náhodný les 0,771 vs. 0,741).
- **Test na skutečné budoucnosti:** u bodů je osm z deseti modelů nad baselinem, obě SVM ale pod ním. U pódia jsou rozdíly 1–2 jezdci z 18. Vše je v mezích náhody.
- **Ani boosting u pódia baseline významně nepřekonal.** AdaBoost má F1 0,692 vs. 0,687, ale to je 135 vs. 134 trefených jezdců ze 195, tedy jeden jezdec. Soft voting nepomohl, protože Spearmanova korelace pravděpodobností modelů je 0,88–0,99, takže dělají stejné chyby.
- **Rozdíly mezi algoritmy jsou malé.** PCA ukázala, že data jsou „nízkorozměrná“: první komponenta je rychlost auta a jezdce a tu nejpříměji měří startovní pozice.
- **Accuracy u nevyvážených tříd zavádí** (model „vždy ne“ má 85 %), proto hodnotíme pomocí F1, ROC AUC a matice záměn.
