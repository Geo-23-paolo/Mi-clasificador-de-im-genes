# Clasificador de Imágenes con MobileNetV2 (3er Parcial)

Proyecto individual de visión por computadora en Google Colab utilizando *transfer learning* con **MobileNetV2** preentrenado en ImageNet sobre un dataset propio.

## Clases elegidas
- `Cascos`
- `Taza`
- `Teclado`

## Número de fotos
- Dataset propio organizado en `dataset/Cascos`, `dataset/Taza` y `dataset/Teclado`, cargado con `image_dataset_from_directory` usando `validation_split=0.2` (80% entrenamiento / 20% validación) y `batch_size=16`.
- En el conjunto de validación evaluado en la matriz de confusión se analizaron **18 imágenes** (10 de `Cascos`, 2 de `Taza` y 6 de `Teclado`).

## Exactitud final
- **Entrenamiento y validación (8 épocas):** la exactitud de validación alcanzó **1.00 (100%)** desde la época 3 y se mantuvo en **1.00**, mientras que la de entrenamiento llegó a **1.00 (100%)** hacia el final del entrenamiento.
- **Matriz de confusión:** **100% de acierto** en las 18 muestras de validación (10/10 en `Cascos`, 2/2 en `Taza` y 6/6 en `Teclado`).
- **Pruebas con imágenes nuevas:** predicciones correctas con altas confianzas (86% a 100%) en las imágenes de prueba evaluadas.

## Gráfica de exactitud y matriz de confusión
<img width="547" height="435" alt="image" src="https://github.com/user-attachments/assets/027802b9-c1ea-45ec-a2f8-ff55551d486f" />


<img width="541" height="438" alt="image" src="https://github.com/user-attachments/assets/92b5fd3f-7df3-47cc-ae62-63cbb9b5065b" />


## Ejemplos de resultados por clase

### Teclado
<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/017da624-6cf5-4ad4-a2dd-30567a96817e" />


### Cascos
<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/c655b767-0c80-4c3b-9d0f-54ba6c464449" />

### Taza
<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/c644f8bf-503d-4e6d-b3ef-7ff9a63774bc" />


## Observaciones y posibles errores
- En la corrida actual no hubo errores en validación ni en las pruebas mostradas, aunque fondos muy cargados o con texturas parecidas al objeto pueden reducir ligeramente el porcentaje de confianza, y un conjunto de validación pequeño hace que la métrica dependa de la partición aleatoria.
