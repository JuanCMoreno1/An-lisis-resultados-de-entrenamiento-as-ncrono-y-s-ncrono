<p align="center">
  <img src="https://cdn-icons-png.flaticon.com/512/2103/2103633.png" width="120" alt="Neural Network Logo" />
</p>

<h1 align="center">Análisis de Entrenamiento Síncrono vs Asíncrono</h1>

<p align="center">
  Comparación experimental del comportamiento de una red neuronal bajo esquemas de actualización síncrona y asíncrona.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue.svg" />
  <img src="https://img.shields.io/badge/Deep%20Learning-Experimental-orange.svg" />
  <img src="https://img.shields.io/badge/Status-Academic%20Project-success.svg" />
  <img src="https://img.shields.io/badge/License-Academic-lightgrey.svg" />
</p>

---

##  Description

Este proyecto realiza un análisis comparativo del entrenamiento de una red neuronal bajo dos enfoques:

-  **Entrenamiento Síncrono**
-  **Entrenamiento Asíncrono**

Se evalúan métricas como:

- Tiempo de entrenamiento
- Evolución de la función de pérdida (Loss)
- Precisión del modelo
- Estabilidad de convergencia

El objetivo es analizar el impacto del esquema de actualización de gradientes en el desempeño del modelo.

---

##  Conceptual Overview

###  Synchronous Training
- Actualización simultánea de parámetros.
- Mayor estabilidad.
- Posible retraso por nodos lentos.

###  Asynchronous Training
- Actualizaciones independientes.
- Mayor velocidad potencial.
- Posible uso de gradientes desactualizados (*stale gradients*).

---

## 📂 Project Structure
── .ipynb_checkpoint/
── .vscode/
── Buffer/64-10-25-3/
── Sync/
── async/
── venv/
── .gitignore

## El análisis experimental muestra diferencias en:
- Comportamiento de convergencia
- Velocidad de entrenamiento
- Estabilidad del loss
- Precisión final
Las gráficas generadas permiten visualizar el impacto de cada esquema de entrenamiento.

## Conclusiones
- El entrenamiento síncrono ofrece mayor estabilidad.
- El entrenamiento asíncrono puede reducir tiempos.
- La elección depende del entorno distribuido y los recursos disponibles.

## Author
Juan Camilo Moreno Rojas
Systems Engineering Student
