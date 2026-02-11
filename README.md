# ICD_Act3
# 📊 Taller 3 – Análisis Integrado de Datos (ICD)

**Maestría en Ciencia de los Datos – Universidad EAFIT**  
**Curso:** Introducción a la Ciencia de los Datos  
**Autores:** Andrés Felipe Velasco Hernández, Juan Miguel Gomez Alzate  
**Periodo:** 2026-1  

---

## 🧭 Descripción del proyecto

Este repositorio contiene el desarrollo del **Taller 3 de ICD**, implementado en el notebook
`ICD_Act3.ipynb`. El objetivo del proyecto es integrar técnicas de **análisis geoespacial,
procesamiento de señales, análisis de series de tiempo y teoría de grafos** para soportar la
toma de decisiones operativas en un contexto energético y agroclimático.

El trabajo sigue explícitamente la metodología **CRISP-DM**, avanzando de forma progresiva
desde la exploración de los datos hasta el modelado y la formulación de recomendaciones de
negocio, con evidencia cuantitativa y visual.

---

## 📁 Estructura del repositorio

- `ICD_Act3.ipynb`  
  Notebook de análisis exploratorio, modelado y generación de figuras.
  Contiene todo el respaldo computacional del proyecto.

- `Informe_Act_3_ICD.pdf`  
  Informe técnico final, estructurado bajo CRISP-DM, con resultados,
  interpretación y recomendaciones de negocio.

- `README.md`  
  Descripción general del proyecto y guía de navegación del repositorio.


---

## 🧩 Contenido del notebook

El notebook está organizado en secciones claramente delimitadas, que reflejan el avance
progresivo del análisis.

---

### 0. Importe de archivos
- Carga y validación de datasets agroclimáticos y energéticos.
- Separación entre señales limpias (`*_clean`) y señales con ruido (`*_noise`).

---

### 1. Fase 1 – Data Understanding y Geo-Visualización

#### 1.1 Exploración Geo-Temporal
- Visualización espacial de NDVI y humedad relativa.
- Evaluación visual de patrones geográficos.
- Análisis de proximidad espacial (vecino más cercano, DBSCAN).

**Resultado:**  
No se identifican clusters espaciales dominantes; la distribución es aproximadamente
aleatoria.

#### 1.2 Análisis de Estacionariedad y Windowing
- Evaluación preliminar de estabilidad temporal.
- Preparación de señales para análisis posterior.

---

### 2. Procesamiento de Señales y Filtrado

#### 2.1 Análisis Espectral (FFT) y Espectrogramas
- Identificación de componentes de frecuencia dominantes.
- Diagnóstico de ruido de alta frecuencia.

#### 2.2 Filtrado y reconstrucción
- Aplicación de filtro Butterworth paso bajo sobre la señal `Agro_3`.
- Reconstrucción de la señal filtrada.
- Evaluación cuantitativa mediante RMSE contra la señal limpia.

**Resultado:**  
El filtrado reduce el error de reconstrucción y mejora la estabilidad de la señal,
habilitándola para modelado predictivo.

---

### 3. Análisis de Grafos y Topología de Red
- Construcción de un grafo dirigido a partir de `Source_Node → Target_Node`.
- Cálculo de métricas:
  - in-degree
  - out-degree
  - total degree
  - betweenness centrality
- Visualización estructural de la red.

**Resultado:**  
La betweenness es prácticamente nula para la mayoría de los nodos; sin embargo, el
**out-degree** permite identificar nodos con alta carga operativa, destacándose el nodo
**119** como cuello de botella operativo.

---

### 4. Modelado y Toma de Decisiones (CRISP-DM)

Esta sección corresponde a la **Fase 4 de CRISP-DM**, donde los resultados analíticos se
traducen en respuestas a preguntas de negocio concretas.

---

#### 4.1 Causalidad y Redes
- Test de Causalidad de Granger entre:
  - `Ener_10` (Factor de Potencia)
  - `Ener_9` (Voltaje)

**Resultado:**  
Existe causalidad unidireccional `Ener_10 → Ener_9`, lo que sugiere que perturbaciones en la
eficiencia eléctrica anteceden cambios en el voltaje y pueden amplificarse a través de nodos
con alta carga operativa.

---

#### 4.2 Optimización Geo-Agrónoma
- Filtrado de ruido en coordenadas GPS (`agro_noise`).
- Integración de NDVI y varianza del viento (`Agro_10`) como proxy de pendiente.

**Resultado:**  
Los sensores con menor NDVI se concentran en zonas de alta pendiente. Se recomienda priorizar
infraestructura de retención y control hídrico (terrazas, drenajes, riego localizado) en lugar
de aumentar el volumen total de agua.

---

#### 4.3 Analítica Predictiva
- Ajuste de modelos ARIMAX para la demanda (`Ener_1`):
  - Modelo base: Temperatura
  - Modelo extendido: Temperatura + Centralidad del nodo
- Comparación mediante criterio AIC.

**Resultado:**  
La inclusión de la centralidad del nodo no mejora el AIC. La información estructural no aporta
valor predictivo adicional en este contexto.

---

## 🎯 Problema de negocio: La Falla del Nodo 214

El briefing del reto plantea que, al superar un umbral crítico del Precio Spot (`Ener_2`), se
interrumpe el flujo hacia ciertos nodos y se observa una anomalía térmica.

En el notebook se:
- Definen umbrales críticos de `Ener_2` (percentiles p90 y p95).
- Evalúa empíricamente la conectividad bajo regímenes de precio alto y no alto.

**Conclusión:**  
No se observa una interrupción sistemática del flujo al superar el umbral de `Ener_2`. El
precio spot actúa como **indicador contextual de riesgo**, pero no como causa directa de
fallos estructurales, lo que justifica su uso combinado con métricas eléctricas y de red.

## 📄 Informe técnico (PDF)

El archivo `Informe_Act_3_ICD.pdf` corresponde al **informe técnico final**, elaborado a partir
de los resultados obtenidos en el notebook `ICD_Act3.ipynb`.

El informe:
- Presenta los hallazgos siguiendo la metodología **CRISP-DM**
- Integra figuras y tablas exportadas desde el notebook
- Responde explícitamente al **problema de negocio planteado** (Falla del Nodo 214)
- Traduce los resultados analíticos en **recomendaciones operativas**

El notebook actúa como respaldo computacional del informe, mientras que el PDF está diseñado
para comunicación ejecutiva y evaluación académica.

---

## 📌 Conclusiones generales

- La información espacial no aporta valor decisional dominante.
- El filtrado de señales es crítico antes del modelado.
- La carga operativa (out-degree) es más relevante que la betweenness para gestión del riesgo.
- Los modelos predictivos deben mantenerse parsimoniosos si no hay mejora en criterios de
  información.

---

