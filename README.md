# Detección de anomalías en compresores de aire mediante aprendizaje no supervisado

## Información académica

- Universidad Andrés Bello
- Magíster en Ciencia de Datos e Inteligencia Artificial
- Asignatura: MCDI504 - Machine Learning
- Autor: Alexander Sepúlveda Ormazábal

## Descripción del proyecto

El proyecto aborda la detección de comportamientos anómalos
en las variables operacionales de un compresor de aire del
Metro de Oporto, Portugal, mediante técnicas de aprendizaje
no supervisado y bajo la metodología KDD.

## Pregunta de investigación

¿Qué patrones de comportamiento anómalo, si los hay, pueden
identificarse en las variables operacionales del compresor de
aire del Metro de Oporto mediante técnicas de aprendizaje
no supervisado?

## Objetivo general

Identificar patrones de comportamiento anómalo en las variables
operacionales del compresor de aire del Metro de Oporto mediante
técnicas de aprendizaje no supervisado, con el propósito de
contribuir al mantenimiento predictivo.

## Objetivos específicos

1. Caracterizar el comportamiento de las variables operacionales
   del compresor mediante estadística descriptiva.
2. Identificar relaciones entre las variables de los sensores
   que permitan distinguir patrones de funcionamiento.
3. Detectar comportamientos anómalos mediante técnicas de
   aprendizaje no supervisado que puedan aportar información
   para el mantenimiento predictivo.

## Dataset

- Nombre: MetroPT-3 Dataset
- Fuente: UCI Machine Learning Repository
- DOI: https://doi.org/10.24432/C5VW3R

El conjunto de datos debe descargarse desde la fuente original,
descomprimirse y almacenarse en la siguiente ubicación:

`data/raw/MetroPT3(AirCompressor).csv`

## Estructura del proyecto

- data/raw: datos originales.
- data/processed: datos procesados.
- notebooks: notebooks de análisis y desarrollo.
- src: código fuente reutilizable.
- reports/figures: gráficos y visualizaciones.
- reports/informe: documentación e informe académico.

## Configuración del entorno

### Clonar el repositorio

```bash
git clone https://github.com/alexander-seor/mcdi504-metropt3.git
cd mcdi504-metropt3
```

### Crear el entorno virtual

```powershell
python -m venv .venv
```

### Activar el entorno virtual en Windows

```powershell
.venv\Scripts\activate
```

### Instalar las dependencias

```powershell
python -m pip install -r requirements.txt
```

## Estado del proyecto

En desarrollo. Fase 1: definición del problema y
selección del enfoque de aprendizaje.