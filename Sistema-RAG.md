## Objetivo

### 
Integrar un RAG experto en neumonía que responda preguntas en español combinando recuperación semántica (FAISS + embeddings) y un generador (LLM) condicionado solo por el contexto recuperado. El notebook implementa todo el flujo: creación del corpus, troceo, indexación, recuperación, construcción de prompt y generación controlada.

## Datos y pipeline

### 
- Corpus interno: cuatro textos breves sobre neumonía (definición/síntomas, diagnóstico, tratamiento, complicaciones-prevención) incluidos en el notebook.
- Preprocesamiento: normalización, división en chunks con solapamiento y cierre de frases.
- Índices: FAISS IndexFlatIP con vectores normalizados (similitud coseno).
- RAG: retrieve() (top-k), build_context() (límite de contexto), gen_answer() (una frase, “No encontrado” si no hay evidencia).
- Mini-pruebas: tres preguntas ejemplares y conteo de respuestas no vacías por combinación embedding/LLM.

## Modelos de embeddings evaluados
### 
- sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2 (“pm-MiniLM-L12-v2”)
Pros: ligero, rápido, multilingüe, buen zero-shot general.
Contras (en nuestras pruebas): menor recall semántico en consultas clínicas españolas de varias palabras; más sensibilidad a variación léxica.
Motivo de descarte relativo: aunque viable, recuperó menos fragmentos verdaderamente útiles para las preguntas clínicas del set de prueba frente a e5.
- intfloat/multilingual-e5-small (“e5-multilingual-small”)
Pros: entrenado con instrucciones tipo “query/document”, buen desempeño en español, mejor alineación consulta→pasaje; recall y ranking más estables.
Contras: algo más pesado que MiniLM (pero sigue siendo “small”).
Selección final (EMBEDDING): e5-multilingual-small por recuperar con mayor consistencia los pasajes correctos y elevar la tasa de respuestas no vacías en el RAG.

## Modelos LLM evaluados
### 
- google/mt5-small
Pros: multilingüe, muy liviano.
Contras: menor capacidad de seguir instrucciones estilo “responde con una frase y di ‘No encontrado’ si falta evidencia”; mayor propensión a respuestas genéricas.
Motivo de descarte relativo: calidad y control inferiores frente a Flan-T5 en el formato estricto del prompt.
- google/flan-t5-base
Pros: sólido en instruction following, respuestas más enfocadas y fieles al contexto; buen balance calidad/latencia en CPU.
Contras: un poco más pesado que mt5-small.
Selección final (LLM): flan-t5-base por mejor adherencia al prompt y mayor proporción de respuestas correctas y concisas.

## Combinación ganadora y justificación
### 
- Configuración elegida: e5-multilingual-small (embeddings) + flan-t5-base (LLM).
- Por qué: en las mini-pruebas del notebook esta pareja produjo más respuestas no vacías y pertinentes que las alternativas (mejor recall del recuperador y mejor obediencia del generador al formato “una frase / No encontrado”). Además, mantiene tiempos razonables y depende solo de modelos abiertos de Hugging Face.

## Alternativas descartadas y razones breves
### 
- pm-MiniLM-L12-v2 + flan-t5-base: rápido pero con recall inferior; algunas respuestas quedaban en “No encontrado” pese a existir evidencia en el corpus.
- e5-multilingual-small + mt5-small: recupera bien, pero el generador tendía a respuestas más vagas o a romper el formato.
- pm-MiniLM-L12-v2 + mt5-small: la opción más liviana, pero la que peor equilibrio mostró entre recuperación y generación.

## Parámetros recomendados (del notebook)
### 
- k (top-k): 2–5 según longitud del contexto; en el notebook se usa k=2 por límite de prompt.
- Normalización de embeddings: activada (coseno vía producto interno en FAISS).
- Salida del LLM: máx. ~96 new tokens; respuesta en una frase, “No encontrado” si no hay soporte en el contexto.

## Limitaciones y trabajo futuro
### 
- Corpus pequeño: pensado para el laboratorio; al ampliar fuentes, re-entrenar o re-indexar y monitorizar deriva.
- Evaluación: las pruebas son mínimas; añadir gold labels, métricas tipo Accuracy@1 y Strict F1 por pregunta.
- Generador: considerar instruct-LLMs en español más recientes si hay GPU (p. ej., variantes Instruct pequeñas).