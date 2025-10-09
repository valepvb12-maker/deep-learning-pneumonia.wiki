## Presentación de los desarrolladores
### 
Este proyecto fue realizado por los siguientes estudiantes del pregrado en Ingeniería Biomédica:
- Valentina Padierna Valencia
- Ismael Restrepo Prisco
- Ana Sofia Zapata Valdés
- Leidy Dahiana Espinal Ángel
- Sara Correa


## Descripción general del proyecto:
### 
NeumoVisual es un proyecto enfocado en la aplicación de técnicas de Deep Learning y procesamiento del lenguaje natural (NLP) para el apoyo en el diagnóstico médico, específicamente en la detección de neumonía a partir de imágenes de rayos X de tórax. El trabajo se basa en el uso del conjunto de datos público [Chest X-Ray Pneumonia](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) disponible en Kaggle, el cual contiene radiografías clasificadas entre casos normales y con neumonía.

El desarrollo inicia con una exploración y análisis del dataset, evaluando la estructura de las carpetas, la cantidad de imágenes por clase y los posibles retos asociados, como el desbalance de datos o la variación en la calidad de las imágenes. A partir de esta base, se diseña e implementa una Red Neuronal Convolucional (CNN) capaz de reconocer patrones visuales característicos de la neumonía, optimizando su entrenamiento mediante el ajuste del batch size, la función de pérdida y las métricas de evaluación.

En una segunda fase, se integra un sistema RAG (Retrieval-Augmented Generation), el cual permite a los usuarios realizar preguntas sobre la patología y recibir respuestas fundamentadas. Este componente se desarrolla utilizando distintos modelos de embeddings y de question-answering de Hugging Face, seleccionando finalmente el más adecuado en términos de precisión y coherencia contextual.

El resultado es un sistema que combina visión por computadora y generación de lenguaje natural, demostrando el potencial de la inteligencia artificial en la automatización del análisis médico y en la asistencia inteligente al diagnóstico clínico.