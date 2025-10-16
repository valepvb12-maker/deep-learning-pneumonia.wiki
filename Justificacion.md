La arquitectura propuesta se basa en el diseño modular de arquitecturas clásicas de redes neuronales convolucionales (LeNet, VGG, AlexNet), que han demostrado eficacia en tareas de clasificación de imágenes. Sin embargo, se realizaron ajustes específicos para el problema de detección de neumonía en radiografías de tórax

Se incorporó Batch Normalization y Dropout, técnicas modernas no presentes en LeNet/VGG originales, para mejorar la generalización.

Se optó por un Global Average Pooling en lugar de Flatten, reduciendo drásticamente el número de parámetros y adaptando el modelo a un dataset médico limitado.