# Predviđanje cene noćenja Airbnb oglasa u Njujorku

Projekat iz mašinskog učenja. Na osnovu karakteristika oglasa (tip i veličina smeštaja, lokacija, pogodnosti, podaci o domaćinu, ocene) predviđamo cenu noćenja u dolarima. Problem je **regresija**, a ciljna promenljiva je `price`. Model može da posluži kao predlog cene novom domaćinu ili za proveru da li je cena postojećeg oglasa neuobičajena.

## Podaci

- Izvor: [Inside AirBnB: NYC](https://www.kaggle.com/datasets/dominoweir/inside-airbnb-nyc) (Kaggle, licenca CC BY 4.0), stanje iz juna 2022.
- Fajl `dataset.csv` je već u repozitorijumu, pa ga nije potrebno posebno preuzimati. Na Kaggle-u se zove `listings 2.csv`.

## Pokretanje

Potreban je Python 3.14.

```
git clone https://github.com/nevenamm/airbnb-nyc-price-regression.git
cd airbnb-nyc-price-regression
python -m venv .venv
```

Aktiviranje okruženja:

- Windows (PowerShell): `.venv\Scripts\Activate.ps1`
- Linux i macOS: `source .venv/bin/activate`

Instalacija paketa i otvaranje sveske:

```
pip install -r requirements.txt
jupyter notebook projekat.ipynb
```

Zatim izabrati *Restart Kernel and Run All Cells*.