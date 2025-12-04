# Proyecto de Base de Datos Avanzadas y Big Data

## 📋 Descripción del Proyecto

Este proyecto implementa un análisis completo de datos utilizando tecnologías Big Data (Apache Spark) y herramientas de visualización (pandas, matplotlib, seaborn) sobre datasets de datos abiertos del gobierno peruano.

## 🎯 Objetivos del Proyecto

1. **Cargar y procesar** datasets temporales de al menos 3 años (2022-2024)
2. **Limpiar y transformar** datos usando Apache Spark
3. **Realizar análisis descriptivo** con estadísticos y visualizaciones
4. **Analizar tendencias temporales** mediante series de tiempo
5. **Identificar correlaciones** entre variables numéricas
6. **Generar archivos Parquet** optimizados para análisis

## 📊 Requisitos del Dataset

### Criterios Obligatorios:
- ✅ **Fuente**: Portal de Datos Abiertos del Gobierno Peruano (datos.gob.pe)
- ✅ **Temporalidad**: Datos por día/fecha (NO acumulativos)
- ✅ **Antigüedad**: Mínimo 3 años completos (2022, 2023, 2024)
- ✅ **Columnas**: Mínimo 5 columnas numéricas o categóricas relevantes
- ✅ **Formato**: CSV descargable desde portal oficial
- ❌ **Prohibidos**: MIVIVIENDA, COVID-19 (usados en clase)

### Ejemplos de Datasets Apropiados:
- Transporte público (pasajeros por día)
- Registro de delitos (incidentes diarios)
- Calidad del aire (mediciones diarias)
- Exportaciones/Importaciones (transacciones diarias)
- Turismo (visitantes por día)
- Energía eléctrica (consumo diario)

## 🛠️ Tecnologías Utilizadas

- **Apache Spark (PySpark)**: Procesamiento distribuido y limpieza de datos
- **Pandas**: Manipulación de datos y análisis estadístico
- **Matplotlib**: Visualizaciones básicas
- **Seaborn**: Visualizaciones avanzadas y heatmaps
- **Google Colab**: Entorno de ejecución
- **Parquet**: Formato de almacenamiento optimizado

## 📁 Estructura del Proyecto

```
database/
│
├── README.md                          # Este archivo
├── Fase1_Busqueda_Dataset.md          # Guía para seleccionar dataset
├── Fase2_Carga_Lectura_Datos.ipynb    # Carga de datos con Spark
├── Fase3_Limpieza_Datos.ipynb         # Limpieza y transformación
├── Fase4_Analisis_Descriptivo.ipynb   # Estadísticos y distribuciones
├── Fase5_Analisis_Tendencias.ipynb    # Series temporales
├── Fase6_Analisis_Correlacional.ipynb  # Correlaciones y heatmaps
├── Fase7_Generacion_Parquet.ipynb     # Generación de archivos Parquet
├── Plantilla_Informe_Final.md         # Estructura del informe PDF
├── Plantilla_Informe_Medicion.md       # Criterios de evaluación
│
└── data/                              # Carpeta para datasets (crear en Colab)
    ├── original/                      # Datos originales CSV
    ├── parquet_con_atipicos/          # Parquet con outliers
    └── parquet_sin_atipicos/          # Parquet sin outliers
```

## 🚀 Metodología Paso a Paso

### Fase 1: Búsqueda y Selección del Dataset
**Archivo**: `Fase1_Busqueda_Dataset.md`

1. Acceder a [datos.gob.pe](https://www.datos.gob.pe/)
2. Buscar datasets con datos temporales diarios
3. Verificar que tenga al menos 3 años de datos
4. Validar que NO sea acumulativo
5. Descargar archivos CSV por año
6. Documentar fuente y características

### Fase 2: Carga y Lectura de Datos
**Archivo**: `Fase2_Carga_Lectura_Datos.ipynb`

1. Montar Google Drive en Colab
2. Instalar/configurar PySpark
3. Cargar archivos CSV por año usando Spark
4. Unir todos los años en un único DataFrame
5. Explorar estructura inicial (schema, registros, columnas)
6. Mostrar primeras filas y estadísticos básicos

### Fase 3: Limpieza de Datos
**Archivo**: `Fase3_Limpieza_Datos.ipynb`

1. **Análisis de calidad**:
   - Identificar valores nulos
   - Detectar duplicados
   - Verificar tipos de datos

2. **Transformaciones**:
   - Convertir columna fecha a tipo Date
   - Corregir tipos de datos (numéricos, categóricos)
   - Normalizar nombres de columnas
   - Recategorizar variables categóricas

3. **Detección de outliers**:
   - Identificar valores atípicos (IQR, Z-score)
   - Documentar criterios de detección

4. **Limpieza**:
   - Tratar valores nulos (eliminar o imputar)
   - Eliminar duplicados
   - Corregir valores erróneos

### Fase 4: Análisis Descriptivo
**Archivo**: `Fase4_Analisis_Descriptivo.ipynb`

1. **Estadísticos descriptivos**:
   - Media, mediana, moda
   - Desviación estándar, varianza
   - Mínimo, máximo, cuartiles
   - Coeficiente de variación

2. **Visualizaciones**:
   - Histogramas de variables numéricas
   - Boxplots para detectar outliers
   - Gráficos de barras para categóricas
   - Distribuciones de frecuencia

3. **Interpretación**:
   - Patrones iniciales detectados
   - Características principales del dataset

### Fase 5: Análisis de Tendencias
**Archivo**: `Fase5_Analisis_Tendencias.ipynb`

1. **Preparación temporal**:
   - Agrupar por año, mes, trimestre
   - Calcular agregaciones (suma, promedio, conteo)

2. **Visualizaciones temporales**:
   - Gráficos lineales de evolución
   - Tendencias por año
   - Comparación mensual/trimestral
   - Suavizado con rolling mean (opcional)

3. **Interpretación**:
   - Identificar tendencias crecientes/decrecientes
   - Estacionalidad
   - Puntos de inflexión

### Fase 6: Análisis Correlacional
**Archivo**: `Fase6_Analisis_Correlacional.ipynb`

1. **Matriz de correlación**:
   - Calcular Pearson (variables normales)
   - Calcular Spearman (variables no normales)
   - Justificar elección del método

2. **Visualización**:
   - Heatmap de correlaciones
   - Identificar correlaciones fuertes (>0.7 o <-0.7)
   - Identificar correlaciones moderadas (0.4-0.7)

3. **Interpretación**:
   - Relaciones significativas entre variables
   - Variables independientes
   - Posibles causas de correlaciones

### Fase 7: Generación de Archivos Parquet
**Archivo**: `Fase7_Generacion_Parquet.ipynb`

1. **Parquet con atípicos**:
   - DataFrame limpio pero con outliers
   - Guardar en formato Parquet
   - Verificar integridad

2. **Parquet sin atípicos**:
   - Eliminar outliers identificados
   - Guardar en formato Parquet
   - Verificar integridad

3. **Validación**:
   - Comparar tamaños de archivos
   - Verificar número de registros
   - Validar schema

## 📝 Entregables del Proyecto

### Obligatorios:
1. ✅ **Informe Final (PDF)**: Según plantilla proporcionada
2. ✅ **Informe de Medición**: Competencia de Indagación
3. ✅ **Notebooks ejecutados**: Todas las celdas con output
4. ✅ **Dataset original**: Archivo CSV del portal
5. ✅ **Parquet con atípicos**: DataFrame limpio con outliers
6. ✅ **Parquet sin atípicos**: DataFrame limpio sin outliers

### Estructura del Informe Final:
- Resumen y Abstract
- Introducción (motivación, problema, objetivos)
- Marco teórico Big Data
- Metodología
- Análisis de resultados
- Conclusiones y recomendaciones
- Referencias bibliográficas
- Anexos

## ⚠️ Penalizaciones

- ❌ Sin informe PDF → Calificación = 0
- ❌ Sin notebooks ejecutados → Calificación = 0
- ❌ Sin Parquet con atípicos → -3 puntos
- ❌ Sin Parquet sin atípicos → -3 puntos
- ❌ Usar MIVIVIENDA o COVID-19 → Calificación = 0
- ❌ Inasistencia a presentación → 0 puntos individual

## 📚 Referencias Útiles

- [Portal de Datos Abiertos Perú](https://www.datos.gob.pe/)
- [Documentación PySpark](https://spark.apache.org/docs/latest/api/python/)
- [Documentación Pandas](https://pandas.pydata.org/docs/)
- [Documentación Seaborn](https://seaborn.pydata.org/)

## 👥 Autores

[Completar con nombres de los integrantes del grupo]

---

**Curso**: Base de Datos Avanzadas y Big Data  
**Docente**: Mg. Ing. Pérez Vigil, Jorge  
**Año**: 2025-2

