# 📱 Mobile Price Analysis

Análisis exploratorio de datos (EDA) sobre características técnicas de celulares y su relación con el rango de precio.

Dataset original: [Mobile Price Classification – Kaggle](https://www.kaggle.com/datasets/iabhishekofficial/mobile-price-classification)

---

## 🎯 Objetivo

Explorar qué características técnicas de un celular (RAM, batería, resolución, etc.) tienen mayor influencia en su rango de precio.

---

## 📊 Dataset

- **Fuente:** Kaggle – Mobile Price Classification
- **Filas:** 2.000 celulares
- **Columnas:** 21 características técnicas
- **Variable objetivo:** `price_range` (0 = barato → 3 = muy caro)
- **Valores nulos:** Ninguno ✅

### Variables principales

| Variable | Descripción |
|---|---|
| `ram` | Memoria RAM (MB) |
| `battery_power` | Capacidad de batería (mAh) |
| `px_height` / `px_width` | Resolución de pantalla |
| `int_memory` | Memoria interna (GB) |
| `price_range` | Rango de precio (0–3) |

---

## 🔍 Hallazgos principales

- **La RAM es el factor más determinante del precio**, con una correlación de 0.92 — por lejos la más alta de todas las variables.
- La batería y la resolución de pantalla tienen una influencia moderada (~0.15–0.20).
- Características como Bluetooth, WiFi, 4G o pantalla táctil tienen una correlación casi nula con el precio.
- El dataset está perfectamente balanceado: 500 celulares por cada rango de precio.

---

## 🛠️ Herramientas utilizadas

- Python 3
- Pandas
- Matplotlib
- Seaborn
- Google Colab

---

## 📁 Estructura del repositorio

```
mobile-price-analysis/
│
├── mobile_price_analysis.ipynb   # Notebook principal con el análisis
├── train.csv                     # Dataset
└── README.md                     # Este archivo
```

---

## 🚀 ¿Cómo ejecutarlo?

1. Clona el repositorio
2. Abre `mobile_price_analysis.ipynb` en [Google Colab](https://colab.research.google.com) o Jupyter
3. Ejecuta las celdas en orden

---

*Proyecto personal de práctica en análisis de datos con datasets de Kaggle.*
