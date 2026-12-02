# Predicción del precio de alquiler de viviendas

Proyecto de Machine Learning (regresión) que estima el precio mensual de alquiler de una vivienda a partir de sus características.

## ¿Qué problema resuelve?
Ayuda a propietarios y pequeñas inmobiliarias a fijar un precio de alquiler acorde al mercado, a partir de datos históricos de anuncios.

## Datos
Datos tabulares con superficie, número de habitaciones y baños, barrio, antigüedad, ascensor, garaje y precio (variable objetivo).
Los datos **no se incluyen** en el repositorio. Consulta `data/README.md` para conocer su origen y dónde colocarlos (`data/raw/`).

## Instalación del entorno
```bash
git clone https://github.com/pablojimenez1-cmd/alquiler-ml.git
cd alquiler-ml
python -m venv .venv
.venv\Scripts\activate        # En Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
```

## Entrenamiento
```bash
python src/models/train.py --data data/processed/alquileres.csv
```
El modelo entrenado se guarda en `models/`.

## Predicciones
```bash
python src/models/predict.py --input nuevos_datos.csv
```

## Estructura del repositorio
- `data/`: datos originales (`raw/`) y procesados (`processed/`)
- `notebooks/`: exploración y prototipos
- `src/`: código fuente (datos, variables, modelos)
- `models/`: modelos entrenados (no versionados)
- `reports/`: métricas y figuras
- `tests/`: pruebas
- `docs/`: documentación

## Limitaciones
Ruido en los precios anunciados, pocos datos en algunos barrios y posible obsolescencia del modelo con el tiempo.