# Análisis del problema

### Estructura del dataset
El dataset contiene tres subconjuntos principales:
- `train/` → `NORMAL/`, `PNEUMONIA/`
- `val/` → `NORMAL/`, `PNEUMONIA/`
- `test/` → `NORMAL/`, `PNEUMONIA/`

### Cantidad de imágenes por split y clase
- `train/NORMAL`: **1341**
- `train/PNEUMONIA`: **3875**
- `val/NORMAL`: **8**
- `val/PNEUMONIA`: **8**
- `test/NORMAL`: **234**
- `test/PNEUMONIA`: **390**

**Total:** 5856 imágenes (formato `.jpeg`).

### Análisis exploratorio
- Se visualizaron ejemplos de radiografías de tórax para ambas clases.  
- **Distribución de clases:** el conjunto de entrenamiento presenta un **desbalance** importante (PNEUMONIA >> NORMAL).  
- **Resolución:** las imágenes presentan diferentes tamaños, lo que requiere preprocesamiento (ej. `Resize`, `CenterCrop`).  
- **Validación pequeña:** el conjunto de validación tiene muy pocas imágenes (16 en total), lo cual dificulta una evaluación robusta.  

### Posibles retos
- Desbalance de clases que puede sesgar al modelo hacia la clase mayoritaria.  
- Necesidad de normalización y estandarización de tamaños.  
- Variabilidad en la calidad de las imágenes (contraste, iluminación, artefactos).  

