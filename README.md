# Deserción universitaria: análisis exploratorio con Google Colab

## Descripción del proyecto

Trabajo académico de la Unidad I,II Y III del curso Ciencia de Datos e Inteligencia Artificial Aplicada.
La investigación analiza la deserción universitaria mediante técnicas de preparación de datos, análisis exploratorio, aprendizaje automático, redes neuronales e interpretabilidad de modelos predictivos.
El trabajo se desarrolló utilizando Python y Google Colab, con énfasis en la reproducibilidad y la documentación de los resultados.

## Integrantes

- Juan Carlos Santos Prado
- María del Pilar Anacleto Pinedo
- Lucy Emilia Torres Carrera

## Base de datos

**Fuente:** UCI Machine Learning Repository.

**Conjunto de datos:** Predict Students' Dropout and Academic Success.

**Observaciones:** 4424 estudiantes.

**Variables:** 37 originales y 2 indicadores derivados.

**DOI:** https://doi.org/10.24432/C5MC89

## técnicas de interpretabilidad para explicar las predicciones de Elastic Net:

SHAP: importancia global de las características y explicación individual mediante gráficos de resumen, barras y waterfall.

LIME: explicación local de un estudiante, con evaluación de fidelidad en escala de log-odds.

Análisis contrafactual: evaluación de cambios hipotéticos en las características del estudiante y su efecto sobre la clasificación predictiva.

Los resultados destacaron la contribución del desempeño académico del primer semestre y la situación de pago de matrícula.

Estas explicaciones describen el comportamiento del modelo y no representan relaciones causales.

Archivos del repositorio

El repositorio contiene el cuaderno actualizado de las unidades I, II y III en formato .ipynb, su versión HTML, el diccionario de datos, los archivos procesados, el registro de decisiones y el archivo requirements.txt.

Reproducibilidad

Entorno utilizado: Google Colab.

Lenguaje: Python 3.13.18.

Semilla aleatoria principal: 42.

Validación: validación cruzada de cinco particiones para los modelos tradicionales y conjunto de prueba independiente.

Para instalar las dependencias registradas:

pip install -r requirements.txt

El cuaderno contiene los procedimientos de preparación de datos, modelamiento, evaluación e interpretabilidad.

Disponibilidad de datos y código

Repositorio del proyecto:

https://github.com/tigre71agro-ctrl/Desercion-universitaria-Colab

Fuente de datos original:

https://doi.org/10.24432/C5MC89

DOI de Zenodo del proyecto: https://doi.org/10.5281/zenodo.25075750

## Licencias

El código del proyecto se distribuye bajo licencia MIT, conforme a la licencia del repositorio.

El conjunto de datos original conserva su licencia CC BY 4.0 y requiere el reconocimiento de su fuente.

Consideraciones éticas

El modelo tiene fines académicos y de investigación. Sus predicciones no deben utilizarse como único criterio para adoptar decisiones que afecten la continuidad educativa de los estudiantes.

La aplicación en otras instituciones requiere validación externa y evaluación de posibles diferencias de desempeño entre grupos.
Contenido del proyecto

El repositorio reúne el cuaderno de Python, el dataset procesado, el diccionario de datos, el registro de decisiones metodológicas y el informe HTML con las tablas, gráficos y conclusiones del análisis exploratorio.


El código del proyecto se distribuye bajo licencia MIT. El conjunto de datos original conserva su licencia CC BY 4.0 y requiere el reconocimiento de su fuente.
