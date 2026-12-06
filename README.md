# Clasificador de Imágenes con MobileNetV2 (3er Parcial)

Proyecto individual de visión por computadora en Google Colab utilizando *transfer learning* con **MobileNetV2** preentrenado en ImageNet sobre un dataset propio.

## Clases elegidas
- `Cascos`
- `Taza`
- `Teclado`

## Número de fotos
- Dataset propio organizado en `dataset/Cascos`, `dataset/Taza` y `dataset/Teclado`, cargado con `image_dataset_from_directory` usando `validation_split=0.2` (80% entrenamiento / 20% validación) y `batch_size=16`.
- En el conjunto de validación evaluado en la matriz de confusión se analizaron **18 imágenes** (10 de `Cascos`, 2 de `Taza` y 6 de `Teclado`). *(Si hiciste una corrida con más fotos o un conteo exacto por carpeta, anótalo aquí).*

## Exactitud final
- **Entrenamiento y validación (8 épocas):** la exactitud de validación alcanzó **1.00 (100%)** desde la época 3 y se mantuvo en **1.00**, mientras que la de entrenamiento llegó a **1.00 (100%)** hacia el final del entrenamiento.
- **Matriz de confusión:** **100% de acierto** en las 18 muestras de validación (10/10 en `Cascos`, 2/2 en `Taza` y 6/6 en `Teclado`).
- **Pruebas con imágenes nuevas:** predicciones correctas con altas confianzas (86% a 100%) en las imágenes de prueba evaluadas.

## Matriz de confusión
<img width="541" height="438" alt="image" src="https://github.com/user-attachments/assets/441ad767-4fe2-47e3-ac81-55caff70b74f" />


## Observaciones y posibles errores
- En la corrida actual no hubo errores en validación ni en las pruebas mostradas, aunque fondos muy cargados o con texturas parecidas al objeto pueden reducir ligeramente el porcentaje de confianza, y un conjunto de validación pequeño hace que la métrica dependa de la partición aleatoria.
