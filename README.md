# **📡 Desafío Telecom X \- Parte 2: Predicción de Churn de Clientes**

## **🎯 Propósito del Proyecto**

Este proyecto representa la evolución del análisis de datos de Telecom X hacia la **Ciencia de Datos Aplicada**. Tras identificar las tendencias de evasión en la Fase 1, esta segunda etapa tiene como misión construir modelos de **Machine Learning** que permitan a la empresa anticiparse al riesgo de pérdida de clientes.

El objetivo principal es pasar de una postura reactiva a una **proactiva**, identificando qué variables influyen más en el comportamiento de los clientes y determinando perfiles de riesgo para implementar estrategias de retención personalizadas.

## **📂 Estructura y Organización**

El repositorio está organizado para garantizar la reproducibilidad del experimento:

* **TelecomX\_Modelado.ipynb**: Notebook principal que contiene el pipeline de Ciencia de Datos (Preparación, Modelado y Evaluación).  
* **datos\_tratados.csv**: Insumo de datos limpios proveniente de la Fase 1\.  
* **TelecomX\_diccionario.md**: Referencia técnica de las 21 variables del ecosistema de Telecom X.  
* **informe\_final\_telecom\_x.md**: Documento con conclusiones estratégicas y recomendaciones para la gerencia.

## **🧠 Metodología de Ciencia de Datos**

Siguiendo un enfoque riguroso, el flujo de trabajo implementado fue:

1. **Preparación Adicional:** Eliminación de variables irrelevantes (ej. customerID) y tratamiento de registros con etiquetas de Churn inválidas.  
2. **Análisis de Clases:** Evaluación del desbalanceo (73% Retenidos / 27% Evasión).  
3. **Ingeniería de Características:** Codificación de variables categóricas para su procesamiento matemático.  
4. **Análisis de Correlación:** Identificación de factores con mayor peso estadístico sobre la variable objetivo.  
5. **Modelado:** Entrenamiento y comparación de modelos de **Regresión Logística** y **Random Forest**.  
6. **Evaluación:** Uso de matrices de confusión y métricas F1-Score para validar la eficacia del modelo en la detección de evasión.

## **📈 Insights y Resultados Clave**

El modelo de Random Forest permitió identificar los principales impulsores del Churn:

* **Variables Críticas:** El **Tipo de Contrato** (Mes a mes), la **Permanencia** (tenure) y los **Cargos Mensuales** son los predictores más potentes.  
* **Desempeño:** El modelo alcanza una precisión global del **80%**, permitiendo identificar correctamente a una gran proporción de clientes en riesgo antes de que abandonen la empresa.

## **🚀 Instrucciones de Ejecución**

Para ejecutar este proyecto en su entorno local o en **Google Colab**, siga estos pasos:

1. **Clonar el repositorio:**  
   git clone \[URL\_DE\_SU\_REPOSITORIO\]

2. **Instalar dependencias:**  
   Asegúrese de contar con las siguientes librerías de Python:  
   pip install pandas matplotlib seaborn scikit-learn

3. **Cargar los datos:**  
   Ubique el archivo TelecomX\_Data.json o datos\_tratados.csv en el directorio raíz.  
4. **Ejecutar el Notebook:**  
   Siga el orden secuencial de las celdas para asegurar que el entrenamiento del modelo cuente con todos los datos procesados.

*Proyecto desarrollado como parte del programa Alura/One por el Analista de Datos y Científico de Datos asignado.*