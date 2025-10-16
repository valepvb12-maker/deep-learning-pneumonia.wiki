1) Entrada
Imágenes médicas en escala de grises, tamaño 224×224×1.

2) Extracción de características (Feature Extraction)
Conv2D + Batch Normalization + ReLU (en 3 bloques):
BN estabiliza el entrenamiento.
ReLU evita el problema de gradiente desvanecido.

MaxPooling (2×2) tras las primeras capas:
(reduce progresivamente dimensiones.
Previene sobreajuste

3) Regularización
Dropout (0.3 en convolucional, 0.5 en densas):
Reduce sobreajuste

4) Global Average Pooling (GAP)
Reduce parámetros frente a Flatten + Dense grande.
Hace más interpretable la contribución de cada filtro convolucional.

5) Clasificador (Fully Connected)
Densas (128 y 64 neuronas, ReLU):
Permiten combinación no lineal de características extraídas.
Densa final (1, Sigmoid):

6)Salida
Clasificación binaria (Normal / Neumonía).
<img width="1024" height="404" alt="CNN" src="https://github.com/user-attachments/assets/fab356dd-47dd-45d6-8511-10e61bcf4b7e" />

