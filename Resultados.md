
<img width="871" height="306" alt="image" src="https://github.com/user-attachments/assets/e56ec508-7da6-4edc-893a-f83a77d03292" />

Acurracy: 
El modelo acertó en el 83 % de las predicciones totales, tanto normales como con neumonía, de las 624 imágenes del conjunto de prueba, aproximadamente 520 fueron clasificadas correctamente y unas 104 se confundieron la mayoría de los errores provienen de confundir imágenes normales como neumonía (falsos positivos).
Precisión:
NORMAL: 0.8218 → de cada 100 imágenes que el modelo dijo que eran normales, 82 realmente lo eran.

PNEUMONIA: 0.8389 → de cada 100 imágenes que el modelo marcó como neumonía, 84 realmente estaban enfermas.

En resumen: el modelo tiene un buen desempeño general y generaliza correctamente.

Sensibilidad:
NORMAL: 0.709 → solo 71 % de las radiografías realmente normales fueron reconocidas como normales; el resto se confundió con neumonía.

PNEUMONIA: 0.9077 → el modelo detectó el 91 % de los casos reales de neumonía.

Esto muestra que el modelo prioriza no dejar pasar casos de neumonía, lo cual es bueno clínicamente, aunque a costa de algunos falsos positivos.
F1-score:
NORMAL: 0.7615

PNEUMONIA: 0.872

Promedio (macro): 0.8167

El F1 más alto en PNEUMONIA (0.87) indica que el modelo está más optimizado para detectar neumonías que para identificar imágenes normales, lo cual tiene sentido clínico: es mejor detectar de más que pasar una neumonía desapercibida.


<img width="627" height="486" alt="image" src="https://github.com/user-attachments/assets/d61a60a2-f251-4ed7-ae70-b18ac6567b97" />

TP (354): neumonías correctamente detectadas por el modelo.
TN (166): radiografías normales correctamente identificadas.
FP (68): radiografías normales que el modelo confundió como neumonía (falsas alarmas).
FN (36): neumonías que el modelo no detectó (errores más críticos en un entorno clínico).

La matriz de confusión evidencia que el modelo posee un buen equilibrio entre sensibilidad y especificidad. De las 624 radiografías analizadas, clasificó correctamente 520 (83.3 %). Se observa un excelente desempeño en la detección de neumonías (354 verdaderos positivos frente a solo 36 falsos negativos), lo cual es clínicamente relevante, ya que minimiza el riesgo de pasar por alto casos reales de la enfermedad. No obstante, se identifican 68 falsos positivos correspondientes a radiografías normales que el modelo clasificó erróneamente como neumonía, lo que sugiere que podría mejorarse la discriminación de casos sanos mediante un ajuste del umbral de decisión o estrategias de balanceo de clases.

<img width="563" height="480" alt="image" src="https://github.com/user-attachments/assets/08c27cdc-e66d-479e-b59e-0b0cf8f7374f" />

La curva ROC confirma que el modelo tiene un rendimiento excelente (AUC = 0.907), lo que valida lo que ya mostraban tus métricas:
Alta sensibilidad (recall = 0.908)
Buen balance entre precisión y recall (F1 = 0.872)
El modelo distingue correctamente la mayoría de los casos de neumonía con un margen de error bajo, siendo adecuado para aplicaciones médicas de apoyo diagnóstico.

<img width="546" height="482" alt="image" src="https://github.com/user-attachments/assets/4153df41-c99b-4c9e-b0ae-93d078fc8e88" />

AP = 0.944 confirma un modelo altamente confiable, especialmente para la clase PNEUMONIA.
Comparado con la curva ROC (AUC = 0.907), esta métrica resalta aún más su capacidad en contextos desbalanceados, donde la clase positiva (neumonía) es prioritaria.
