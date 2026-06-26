---

## Tareas Resueltas

### Tarea 1 — Valores faltantes en `city`
Identifica cuántos valores de la columna `city` son inválidos o están ausentes (no pertenecen a las 4 ciudades válidas: *Silvertown, Riverford, Teasdale, Poppleton*). 

* **Salida:** variable `missing_city`

### Tarea 2 — Limpieza de datos
Genera un DataFrame limpio (`clean_data`) aplicando las siguientes reglas:

| Columna | Tratamiento |
| :--- | :--- |
| **`city`** | Valores inválidos/faltantes \(\rightarrow\) `"Unknown"` |
| **`sale_price`** | Eliminar filas con valores nulos |
| **`sale_date`** | Imputar `2023-01-01` si falta |
| **`months_listed`** | Imputar con la media (1 decimal) |
| **`bedrooms`** | Imputar con la media redondeada al entero más cercano |
| **`house_type`** | Estandarizar a `Terraced / Semi-detached / Detached`; imputar con la moda |
| **`area`** | Eliminar texto `sq.m.`; imputar con la media (1 decimal) |

### Tarea 3 — Análisis por número de habitaciones
Tabla agregada (`price_by_rooms`) con el precio promedio y la varianza del precio de venta agrupados por número de dormitorios, redondeados a 1 decimal.

### Tarea 4 — Modelo Base: Regresión Lineal
Entrenamiento con `train.csv` y predicción sobre `validation.csv`. 

* **Salida:** DataFrame `base_result` con columnas `house_id` y `price`

### Tarea 5 — Modelo de Comparación: Gradient Boosting
Entrenamiento con `GradientBoostingRegressor` (150 estimadores, lr=0.1, max_depth=4). 

* **Salida:** DataFrame `compare_result` con columnas `house_id` y `price`

>  **Requisito de aprobación:** Al menos uno de los modelos debe obtener un **RMSE < 30,000** para aprobar el examen.

---


## Tecnologías Utilizadas

- Python 3.9+
- pandas
- numpy
- scikit-learn (`LinearRegression`, `GradientBoostingRegressor`)
- re (expresiones regulares para limpieza de texto)

---

## Cómo Ejecutar

1. Clonar el repositorio:
```bash
   git clone https://github.com/tu-usuario/house-sales-exam.git
   cd house-sales-exam
```

2. Instalar dependencias:
```bash
   pip install pandas numpy scikit-learn jupyter
```

3. Abrir el notebook:
```bash
   jupyter notebook house_sales_exam.ipynb
```

4. Ejecutar todas las celdas en orden (`Kernel > Restart & Run All`).

---

## Resultados

| Modelo | Tipo | RMSE estimado |
|---|---|---|
| `base_result` | Regresión Lineal | — |
| `compare_result` | Gradient Boosting | — |

*Los valores de RMSE son evaluados contra el conjunto de test reservado por el evaluador.*

---

## Notas

- Los valores faltantes no siempre aparecen como `NaN`; pueden ser cadenas vacías, guiones u otros caracteres no estándar.
- La limpieza de `house_type` usa coincidencia por prefijo para capturar variantes tipográficas (`Det.`, `Terr.`, etc.).
- El One-Hot Encoding de validación se alinea exactamente con las columnas de entrenamiento usando `.reindex()` para evitar errores de columnas inexistentes.
