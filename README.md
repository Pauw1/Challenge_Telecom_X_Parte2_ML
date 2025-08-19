# Challenge_Telecom_X_Parte2_ML
Challenge N°3 de Especialización en Data Sience 2025 - Grupo 8 del Programa ONE con Alura Latam

# 📊 Telecom X Parte 2: Predicción de la Cancelación (Churn)  

## 🚀 Propósito del análisis  
Este proyecto corresponde a la **segunda parte del Challenge de Data Science 2025 (Programa ONE con Alura Latam)**.  

El objetivo principal es **predecir la cancelación de clientes (churn)** en la empresa ficticia **Telecom X**, a partir de variables relevantes que describen sus características y comportamientos.  

La misión incluye:  
- Preparar los datos para el modelado (tratamiento, codificación y normalización).  
- Realizar análisis exploratorio y correlacional.  
- Entrenar y evaluar modelos de clasificación.  
- Interpretar los resultados y destacar los principales factores que influyen en el churn.  

---

## 📂 Estructura del proyecto  
- **`PR_TelecomX_2.ipynb`** → Notebook principal con el preprocesamiento, EDA y modelado.  
- **`datos_tratados.csv`** → Conjunto de datos procesados, listo para entrenamiento.  
- **`/visualizaciones`** → Carpeta sugerida para almacenar gráficos generados durante el análisis exploratorio.  

---

## 🛠️ Preparación de los datos  

1. **Clasificación de variables:**  
   - **Categóricas**: tipo_internet, método_pago, servicios contratados, contrato, etc.  
   - **Numéricas**: meses_en_empresa, cargos_mensuales, cargos_totales, cuentas_diarias.  

2. **Tratamiento aplicado:**  
   - Eliminación de `id_cliente` (variable irrelevante para el modelo).  
   - Codificación de variables categóricas (one-hot encoding).  
   - Normalización de variables numéricas cuando fue necesario.  

3. **División de los datos:**  
   - Separación en **entrenamiento (train)** y **prueba (test)**.  
   - Consideración del **desbalance de clases** en la variable `abandono` mediante ajuste de pesos en los modelos.  

4. **Modelización y decisiones clave:**  
   - Se probaron **dos o más algoritmos de clasificación** (ej: Regresión Logística, Árboles de Decisión, Random Forest).  
   - Selección de métricas adecuadas (accuracy, precisión, recall, F1-score, matriz de confusión).  
   - Evaluación de **importancia de variables** para explicar qué factores influyen más en la cancelación.  

---

## 📈 Ejemplos de gráficos e insights  

Durante el análisis exploratorio de datos (EDA) se generaron gráficos que permitieron obtener insights relevantes:  
- **Distribución del churn:** muestra un desbalance entre clientes que cancelan y los que permanecen.  
- **Histogramas y KDE:** evidencian diferencias en la distribución de cargos mensuales y duración en la empresa.  
- **Boxplots:** señalan que clientes con contratos más cortos y cargos altos tienden a cancelar más.  
- **Matriz de correlación:** permitió identificar relaciones entre variables numéricas y la variable objetivo.  

---

## ⚙️ Instrucciones para ejecutar el notebook  

1. Clonar o descargar este repositorio en tu máquina local.  
2. Asegurarse de tener el archivo **`datos_tratados.csv`** en la misma carpeta que el notebook.  
3. Abrir **`PR_TelecomX_2.ipynb`** en **Jupyter Notebook** o **Google Colab**.  
4. Instalar las librerías necesarias:  

```bash
pip install pandas numpy matplotlib seaborn scikit-learn

## Autora: Paulina Rojas
