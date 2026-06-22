# 1ACC0235-TP-TF-2026-01

Repositorio del Trabajo Parcial y Trabajo Final del curso **1ACC0235 - Procesamiento de Imágenes** de la Universidad Peruana de Ciencias Aplicadas, ciclo **2026-01**.
Consideraciones adicionales
Repositorio GitHub: 1ACC0235-TP-TF-2026-01
Carpetas:
• data
• code
README debe contemplar:
• Objetivo del trabajo
• Nombre de los alumnos participantes
• Breve descripción del dataset
• Conclusiones
• Licencia
## Objetivo del trabajo

El objetivo del proyecto es desarrollar una solución de clasificación automática de residuos sólidos reciclables mediante técnicas de procesamiento de imágenes y aprendizaje automático. Para ello, se trabaja con imágenes de residuos organizadas en distintas categorías y se comparan dos enfoques de modelización:

* Un modelo clásico basado en extracción manual de características visuales y clasificación con SVM.
* Un modelo basado en redes profundas utilizando transferencia de aprendizaje con MobileNetV2.

El propósito principal es evaluar qué enfoque obtiene mejor rendimiento al clasificar residuos como cartón, vidrio, metal, papel, plástico y basura general.

## Integrantes

* Gustavo Antonio Perez Rojas - U202421876
* Jesús Andrés Millones Espinoza - U20211B598
* Jairo Luis Orihuela Paredes - U202319900

## Estructura del repositorio

```text
1ACC0235-TP-TF-2026-01/
│
├── data/
│   └── Dataset utilizado para el análisis y modelización
│
├── code/
│   └── Notebooks y código fuente del proyecto
│
├── README.md
└── LICENSE
```

## Dataset

El proyecto utiliza el dataset **Garbage Classification Data**, disponible en Kaggle. Este conjunto de datos contiene imágenes de residuos sólidos organizadas en seis clases:

| Clase     | Cantidad de imágenes |
| --------- | -------------------: |
| Cardboard |                  403 |
| Glass     |                  501 |
| Metal     |                  410 |
| Paper     |                  594 |
| Plastic   |                  482 |
| Trash     |                  137 |

En total, se trabajó con **2527 imágenes**. Todas las imágenes presentan dimensiones uniformes de **512 × 384 píxeles** y tres canales de color. El dataset fue utilizado para una tarea de clasificación supervisada, donde cada imagen pertenece a una categoría según el tipo de residuo representado.

## Modelización

Se desarrollaron y compararon dos enfoques principales:

### Modelo clásico

El modelo clásico utilizó características visuales extraídas manualmente, tales como:

* Promedios de canales RGB.
* Promedios de canales CMY.
* Promedios de canales HSI.
* Brillo promedio.
* Contraste.
* Densidad de bordes mediante Canny.
* Varianza de Laplaciano.

Estas características fueron utilizadas para entrenar un clasificador **SVM con kernel RBF**.

### Modelo profundo

El modelo profundo se basó en **MobileNetV2** mediante transferencia de aprendizaje. Se probaron dos variantes:

* MobileNetV2 con la base convolucional congelada.
* MobileNetV2 con fine-tuning ligero en las últimas capas.

Las imágenes fueron redimensionadas a **192 × 256 píxeles**, manteniendo la proporción original del dataset y reduciendo el consumo de memoria durante el entrenamiento.

## Resultados principales

| Modelo                          | Tipo            | Accuracy test |
| ------------------------------- | --------------- | ------------: |
| MobileNetV2 Fine-Tuning 192x256 | Modelo profundo |        0.8316 |
| MobileNetV2 Frozen 192x256      | Modelo profundo |        0.7816 |
| SVM RBF C100 Gamma Scale        | Modelo clásico  |        0.7079 |

El mejor modelo del proyecto fue **MobileNetV2 con fine-tuning ligero**, alcanzando un **accuracy en test de 0.8316**.

## Conclusiones

El proyecto permitió comprobar que las técnicas clásicas de procesamiento de imágenes pueden aportar información útil para clasificar residuos sólidos, especialmente en clases con características visuales más marcadas como **cardboard** y **paper**. Sin embargo, el modelo clásico presentó limitaciones frente a clases visualmente similares como **glass**, **plastic** y **metal**, donde existen transparencias, brillos y formas parecidas.

El modelo profundo basado en **MobileNetV2** obtuvo mejores resultados que el modelo clásico. En particular, la versión con **fine-tuning ligero** logró el mejor desempeño, ya que pudo adaptarse mejor a los patrones visuales del dataset. Aun así, el problema no queda completamente resuelto debido al desbalance de clases, especialmente en la categoría **trash**, y a la similitud visual entre algunas clases.

Como trabajo futuro, se podría probar arquitecturas más potentes como **ResNet** o **EfficientNet**, aplicar técnicas de balanceo de clases y revisar posibles duplicados o etiquetas ambiguas dentro del dataset.

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Para más detalles, revisar el archivo `LICENSE`.
