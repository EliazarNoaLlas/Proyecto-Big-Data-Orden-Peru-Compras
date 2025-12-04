# 📊 Documentación del Dataset: Órdenes de Servicio - Perú Compras

## 📋 Tabla de Contenidos

1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Descripción del Dataset](#descripción-del-dataset)
3. [Estructura de Archivos](#estructura-de-archivos)
4. [Diccionario de Datos](#diccionario-de-datos)
5. [Formato de Datos](#formato-de-datos)
6. [Ejemplos de Uso](#ejemplos-de-uso)
7. [Pipeline de Extracción](#pipeline-de-extracción)
8. [Metadatos](#metadatos)

---

## 🎯 Resumen Ejecutivo

Este dataset contiene información sobre las **Órdenes de Servicio** generadas en el Módulo de Catálogos Electrónicos de Acuerdos Marco de la **Central de Compras Públicas – Perú Compras**.

### Características Principales

- **Fuente**: Plataforma Web del Módulo de Catálogos Electrónicos de Acuerdos Marco
- **Período**: 2022 - 2025 (datos mensuales)
- **Formato**: Archivos CSV delimitados por punto y coma (`;`)
- **Encoding**: UTF-8 / Latin-1
- **Actualización**: Mensual

### Alcance del Dataset

El dataset incluye información sobre:
- Órdenes de servicio de emisión de boletos aéreos
- Proveedores y entidades públicas
- Estados y fechas de las órdenes
- Montos totales de compra
- Enlaces a documentos PDF publicados

---

## 📖 Descripción del Dataset

### Propósito

Este dataset permite analizar:
- Patrones de compra pública de servicios aéreos
- Relaciones entre entidades y proveedores
- Estados y flujos de las órdenes de servicio
- Volúmenes y montos de transacciones
- Tendencias temporales en las compras públicas

### Fuente de Datos

**Central de Compras Públicas – Perú Compras**
- Módulo: Catálogos Electrónicos de Acuerdos Marco
- Plataforma: https://www.catalogos.perucompras.gob.pe/

### Cobertura Temporal

- **Año 2022**: 12 archivos mensuales (enero - diciembre)
- **Año 2023**: 12 archivos mensuales (enero - diciembre)
- **Año 2024**: 12 archivos mensuales (enero - diciembre)
- **Año 2025**: Archivos mensuales disponibles hasta la fecha actual

---

## 📁 Estructura de Archivos

```
orden_servicios/
├── servicios2022/
│   ├── ReportePCServicios202201.csv  (Enero 2022)
│   ├── ReportePCServicios202202.csv  (Febrero 2022)
│   ├── ReportePCServicios202203.csv  (Marzo 2022)
│   └── ... (12 archivos)
├── servicios2023/
│   ├── ReportePCServicios202301.csv
│   └── ... (12 archivos)
├── servicios2024/
│   └── ... (12 archivos)
├── servicios2025/
│   └── ... (archivos disponibles)
├── output/                    # Resultados del pipeline
│   ├── 2022/
│   ├── 2023/
│   ├── 2024/
│   └── 2025/
├── pdfs/                      # PDFs descargados
│   ├── 2022/
│   ├── 2023/
│   ├── 2024/
│   └── 2025/
└── logs/                      # Logs de procesamiento
```

### Convención de Nombres

- **Formato**: `ReportePCServicios{YYYY}{MM}.csv`
- **Ejemplo**: `ReportePCServicios202201.csv` = Enero 2022
- **Delimitador**: Punto y coma (`;`)
- **Encoding**: UTF-8 (con fallback a Latin-1)

---

## 📚 Diccionario de Datos

### Tabla: Órdenes de Servicio

| Campo | Descripción | Tipo | Tamaño | Formato/Notas |
|-------|-------------|------|--------|---------------|
| **FECHA_PROCESO** | Fecha en que se generó la información | Datetime | 19 | `DD/MM/YYYY HH:MM:SS` |
| **RUC_PROVEEDOR** | RUC del proveedor | Numérico | 11 | Número de identificación fiscal |
| **PROVEEDOR** | Razón social del proveedor | Alfanumérico | 255 | Nombre legal de la empresa |
| **RUC_ENTIDAD** | RUC de la entidad pública | Numérico | 11 | Número de identificación fiscal |
| **ENTIDAD** | Razón social de la entidad | Alfanumérico | 255 | Nombre de la institución pública |
| **ORDEN_ELECTRÓNICA** | Código de la orden de servicio | Alfanumérico | 100 | Formato: `ORDEN_DE_SERVICIO-{N}-{AÑO}` |
| **ORDEN_ELECTRÓNICA_GENERADA** | URL de descarga de la orden | Alfanumérico | 255 | Link al PDF generado por el sistema |
| **ESTADO_ORDEN_ELECTRÓNICA** | Estado actual de la orden | Alfanumérico | 200 | Ej: "PAGADA", "ENTREGADA", "CONFORME" |
| **FECHA_ÚLTIMO_ESTADO** | Fecha del último cambio de estado | Datetime | 19 | `DD/MM/YYYY HH:MM:SS` |
| **TOTAL** | Monto total de la compra | Numérico | 18 | Soles (PEN) con 2 decimales |
| **ORDEN_PUBLICADA** | URL del PDF publicado por la entidad | Alfanumérico | 255 | Link al PDF oficial (puede estar vacío) |
| **ACUERDO_MARCO** | Acuerdo Marco de referencia | Alfanumérico | 255 | Código y descripción del acuerdo |

---

## 🔍 Descripción Detallada de Campos

### FECHA_PROCESO
- **Tipo**: Fecha y hora
- **Formato**: `DD/MM/YYYY HH:MM:SS`
- **Ejemplo**: `12/05/2022 15:55`
- **Descripción**: Indica cuándo se procesó y generó el registro en el sistema

### RUC_PROVEEDOR
- **Tipo**: Número de 11 dígitos
- **Ejemplo**: `20341841357`
- **Descripción**: Registro Único de Contribuyente del proveedor de servicios
- **Validación**: Debe tener exactamente 11 dígitos

### PROVEEDOR
- **Tipo**: Texto
- **Ejemplo**: `LATAM AIRLINES PERU S.A.`
- **Descripción**: Nombre legal completo de la empresa proveedora
- **Nota**: Puede contener caracteres especiales y acentos

### RUC_ENTIDAD
- **Tipo**: Número de 11 dígitos
- **Ejemplo**: `20131366885`
- **Descripción**: RUC de la entidad pública que realiza la compra
- **Validación**: Debe tener exactamente 11 dígitos

### ENTIDAD
- **Tipo**: Texto
- **Ejemplo**: `INTENDENCIA NACIONAL DE BOMBEROS DEL PERÚ O INBP`
- **Descripción**: Nombre completo de la institución pública
- **Nota**: Puede incluir siglas o abreviaciones

### ORDEN_ELECTRÓNICA
- **Tipo**: Código alfanumérico
- **Formato**: `ORDEN_DE_SERVICIO-{NÚMERO}-{AÑO}`
- **Ejemplo**: `ORDEN_DE_SERVICIO-1-2022`
- **Descripción**: Identificador único de la orden de servicio en el sistema

### ORDEN_ELECTRÓNICA_GENERADA
- **Tipo**: URL
- **Formato**: `https://www.catalogos.perucompras.gob.pe/ConsultaOrdenesPub/exportOrdenServicioBA?N_OrdenServicio={ID}`
- **Ejemplo**: `https://www.catalogos.perucompras.gob.pe/ConsultaOrdenesPub/exportOrdenServicioBA?N_OrdenServicio=45618`
- **Descripción**: Enlace para descargar el PDF de la orden generada por el sistema
- **Nota**: Este enlace siempre está disponible

### ESTADO_ORDEN_ELECTRÓNICA
- **Tipo**: Texto
- **Valores comunes**:
  - `PAGADA`
  - `ENTREGADA C/CONFORMIDAD RETRASADA`
  - `CONFORME C/PAGO RETRASADO`
  - `EN PROCESO`
  - `ANULADA`
- **Descripción**: Estado actual del flujo de la orden de servicio

### FECHA_ÚLTIMO_ESTADO
- **Tipo**: Fecha y hora
- **Formato**: `DD/MM/YYYY HH:MM:SS`
- **Ejemplo**: `11/01/2022`
- **Descripción**: Fecha en que se registró el último cambio de estado

### TOTAL
- **Tipo**: Decimal
- **Formato**: Número con 2 decimales
- **Unidad**: Soles (PEN)
- **Ejemplo**: `524.02`, `1855.59`
- **Descripción**: Monto total de la orden de servicio
- **Nota**: Incluye todos los conceptos y servicios

### ORDEN_PUBLICADA
- **Tipo**: URL (opcional)
- **Formato**: `https://saeusceprod01.blob.core.windows.net/contproveedor/Documentos/FormatoBoletos/Ordenes/{ID}.pdf`
- **Ejemplo**: `https://saeusceprod01.blob.core.windows.net/contproveedor/Documentos/FormatoBoletos/Ordenes/45619.pdf`
- **Descripción**: Enlace al PDF oficial publicado por la entidad
- **Nota**: Este campo puede estar vacío si la entidad no ha publicado el documento

### ACUERDO_MARCO
- **Tipo**: Texto
- **Formato**: `{CÓDIGO} {DESCRIPCIÓN}`
- **Ejemplo**: `IM-CE-2020-15 EMISIÓN DE BOLETOS AÉREOS`
- **Descripción**: Identificación del acuerdo marco bajo el cual se emitió la orden
- **Nota**: Todos los registros en este dataset corresponden a acuerdos de emisión de boletos aéreos

---

## 📊 Formato de Datos

### Estructura del CSV

```csv
FECHA_PROCESO;RUC_PROVEEDOR;PROVEEDOR;RUC_ENTIDAD;ENTIDAD;ORDEN_ELECTRÓNICA;ORDEN_ELECTRÓNICA_GENERADA;ESTADO_ORDEN_ELECTRÓNICA;FECHA_ÚLTIMO_ESTADO;TOTAL;ORDEN_PUBLICADA;ACUERDO_MARCO
12/05/2022 15:55;20341841357;LATAM AIRLINES PERU S.A.;20131366885;INTENDENCIA NACIONAL DE BOMBEROS DEL PERÚ O INBP;ORDEN_DE_SERVICIO-1-2022;https://www.catalogos.perucompras.gob.pe/ConsultaOrdenesPub/exportOrdenServicioBA?N_OrdenServicio=45618;ENTREGADA C/CONFORMIDAD RETRASADA;11/01/2022;524.02;;IM-CE-2020-15 EMISIÓN DE BOLETOS AÉREOS
```

### Características Técnicas

- **Delimitador**: Punto y coma (`;`)
- **Encoding**: UTF-8 (con soporte para Latin-1 como fallback)
- **Separador decimal**: Punto (`.`)
- **Formato de fecha**: `DD/MM/YYYY HH:MM:SS`
- **Campos opcionales**: `ORDEN_PUBLICADA` puede estar vacío

### Ejemplo de Registro

```python
{
    "FECHA_PROCESO": "12/05/2022 15:55",
    "RUC_PROVEEDOR": "20341841357",
    "PROVEEDOR": "LATAM AIRLINES PERU S.A.",
    "RUC_ENTIDAD": "20131366885",
    "ENTIDAD": "INTENDENCIA NACIONAL DE BOMBEROS DEL PERÚ O INBP",
    "ORDEN_ELECTRÓNICA": "ORDEN_DE_SERVICIO-1-2022",
    "ORDEN_ELECTRÓNICA_GENERADA": "https://www.catalogos.perucompras.gob.pe/ConsultaOrdenesPub/exportOrdenServicioBA?N_OrdenServicio=45618",
    "ESTADO_ORDEN_ELECTRÓNICA": "ENTREGADA C/CONFORMIDAD RETRASADA",
    "FECHA_ÚLTIMO_ESTADO": "11/01/2022",
    "TOTAL": 524.02,
    "ORDEN_PUBLICADA": "",
    "ACUERDO_MARCO": "IM-CE-2020-15 EMISIÓN DE BOLETOS AÉREOS"
}
```

---

## 💻 Ejemplos de Uso

### Cargar un Archivo Mensual

```python
import pandas as pd

# Cargar archivo de enero 2022
df = pd.read_csv(
    'servicios2022/ReportePCServicios202201.csv',
    sep=';',
    encoding='utf-8'
)

print(f"Total de registros: {len(df)}")
print(df.head())
```

### Cargar Todos los Archivos de un Año

```python
import pandas as pd
from pathlib import Path

# Cargar todos los CSV de 2022
csv_dir = Path('servicios2022')
dfs = []

for csv_file in sorted(csv_dir.glob('*.csv')):
    df = pd.read_csv(csv_file, sep=';', encoding='utf-8')
    dfs.append(df)
    print(f"Cargado: {csv_file.name} ({len(df)} registros)")

# Combinar todos los DataFrames
df_completo = pd.concat(dfs, ignore_index=True)
print(f"\nTotal de registros combinados: {len(df_completo)}")
```

### Análisis Básico

```python
# Estadísticas básicas
print(f"Total de órdenes: {len(df)}")
print(f"Total en soles: {df['TOTAL'].sum():,.2f}")
print(f"Promedio por orden: {df['TOTAL'].mean():,.2f}")

# Top 5 entidades por volumen
top_entidades = df.groupby('ENTIDAD')['TOTAL'].sum().sort_values(ascending=False).head(5)
print("\nTop 5 entidades por monto:")
print(top_entidades)

# Distribución de estados
estados = df['ESTADO_ORDEN_ELECTRÓNICA'].value_counts()
print("\nDistribución de estados:")
print(estados)
```

### Filtrar Registros con PDF Disponible

```python
# Filtrar solo registros con PDF publicado
df_con_pdf = df[df['ORDEN_PUBLICADA'].notna() & (df['ORDEN_PUBLICADA'] != '')]
print(f"Registros con PDF disponible: {len(df_con_pdf)}")
print(f"Porcentaje: {len(df_con_pdf)/len(df)*100:.2f}%")
```

---

## 🔄 Pipeline de Extracción

### Descripción

El pipeline `extraccion_pdf.py` permite:
1. **Descargar PDFs** desde las URLs de `ORDEN_PUBLICADA`
2. **Extraer texto** de los PDFs descargados
3. **Estructurar datos** usando LLM (OpenAI/Gemini)
4. **Generar CSV** con información completa extraída

### Datos Extraídos del PDF

Además de los datos del CSV original, el pipeline extrae:

#### Información de la Entidad
- RUC
- Razón social
- Fecha de formalización

#### Información del Proveedor
- RUC
- Razón social
- Domicilio fiscal
- Ubigeo
- Representante legal
- Correo electrónico
- Teléfono

#### Datos Bancarios
- Banco
- Número de cuenta
- CCI (Código de Cuenta Interbancario)

#### Detalle de Boletos
- Número de item
- Tipo de operación
- Número de boleto
- Tramo (ruta)
- Pasajero
- Fecha de operación
- Precio unitario

#### Totales
- Importe total en soles

### Ejecutar el Pipeline

```bash
# Prueba con 5 registros
python extraccion_pdf.py

# Procesar un año completo
python -c "from extraccion_pdf import DataExtractionPipeline; p = DataExtractionPipeline(); p.run(years=[2022])"
```

### Archivos de Salida

El pipeline genera:
- `output/{año}/ordenes_completas_{año}.csv` - Datos estructurados completos
- `pdfs/{año}/orden_{id}.pdf` - PDFs descargados
- `logs/pipeline_{timestamp}.log` - Log de ejecución

---

## 📈 Metadatos

### Estadísticas del Dataset

| Año | Archivos | Registros Aproximados | Período |
|-----|----------|----------------------|---------|
| 2022 | 12 | ~9,000 - 10,000 | Enero - Diciembre |
| 2023 | 12 | ~10,000 - 12,000 | Enero - Diciembre |
| 2024 | 12 | ~10,000 - 12,000 | Enero - Diciembre |
| 2025 | Variable | Variable | En curso |

### Calidad de Datos

#### Completitud
- **Campos obligatorios**: Generalmente completos (>95%)
- **ORDEN_PUBLICADA**: Variable (50-70% de registros tienen PDF)
- **Fechas**: Completas en todos los registros

#### Consistencia
- **Formatos de fecha**: Consistentes (`DD/MM/YYYY`)
- **RUCs**: Validación de 11 dígitos
- **Montos**: Formato decimal consistente

#### Validez
- **URLs**: Verificables mediante descarga
- **Estados**: Valores predefinidos del sistema
- **Códigos de orden**: Únicos por año

### Limitaciones Conocidas

1. **PDFs no disponibles**: Algunas URLs pueden estar rotas o expiradas
2. **Encoding**: Algunos archivos pueden requerir Latin-1 en lugar de UTF-8
3. **Caracteres especiales**: Nombres de entidades pueden tener problemas de encoding
4. **Actualización**: Los datos se actualizan mensualmente con cierto retraso

---

## 🔗 Referencias

- **Perú Compras**: https://www.perucompras.gob.pe/
- **Catálogos Electrónicos**: https://www.catalogos.perucompras.gob.pe/
- **Documentación oficial**: Ver `Diccionario_de_Datos_Servicios.pdf`

---

## 📝 Notas Adicionales

### Acuerdos Marco

Todos los registros en este dataset corresponden al acuerdo:
- **Código**: `IM-CE-2020-15`
- **Descripción**: `EMISIÓN DE BOLETOS AÉREOS`
- **Proveedor principal**: LATAM AIRLINES PERU S.A.

### Estados de Orden

Los estados más comunes son:
- **PAGADA**: Orden completada y pagada
- **ENTREGADA**: Servicio entregado, pendiente conformidad
- **CONFORME**: Servicio conforme, pendiente pago
- **EN PROCESO**: Orden en trámite

### URLs de PDFs

Existen dos tipos de URLs:
1. **ORDEN_ELECTRÓNICA_GENERADA**: PDF generado por el sistema (siempre disponible)
2. **ORDEN_PUBLICADA**: PDF publicado por la entidad (puede estar vacío)

---

## 📞 Soporte

Para preguntas o problemas con el dataset:
1. Revisar los logs en `logs/`
2. Consultar `CONFIGURACION.md` para configuración del pipeline
3. Verificar la documentación oficial de Perú Compras

---

**Última actualización**: Diciembre 2024  
**Versión del dataset**: 1.0  
**Mantenido por**: Sistema de Procesamiento Automático

