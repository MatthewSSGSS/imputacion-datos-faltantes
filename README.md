# ¿Con qué rellenar los datos que faltan?

Comparo cuatro formas de completar valores faltantes y mido cuál se equivoca menos. Trabajo de Visualización de Datos, Universidad del Norte.

![Comparación de métodos](figuras/comparacion_metodos.png)

## Cómo lo probé

La base tiene 1.000 registros simulados y hasta un 50 % de faltantes en una variable. Oculté el 20 % de los valores que sí conocía, los rellené con cada método y comparé con el dato real. Lo repetí 20 veces.

## Resultados

Error medio en desviaciones estándar; menos es mejor.

| Variable | Media | KNN | Regresión iterativa |
|---|---:|---:|---:|
| Edad | 0,87 | 0,84 | **0,78** |
| Ingresos | 0,79 | 0,72 | **0,60** |
| Gasto mensual | 0,79 | 0,70 | **0,59** |
| Altura | **0,81** | 0,85 | 0,88 |
| Puntaje de crédito | **0,78** | 0,81 | 0,87 |
| Demanda | **0,84** | 0,87 | 0,89 |

- Un método más complejo solo ayuda si las variables están relacionadas. Ingresos y gasto lo están (correlación de 0,81); la altura no.
- Rellenar con la media tiene un costo: la variación del puntaje de crédito se encoge un 29 %.
- El gasto falta más en personas de ingresos bajos, así que borrar esas filas sesgaría el análisis.

El detalle está en [`analisis.ipynb`](analisis.ipynb).

```bash
pip install -r requirements.txt
jupyter notebook analisis.ipynb
```

---

*In English: a comparison of four ways to fill missing data, tested by hiding known values and measuring the error.*
