Para desarrollar el  plugin que determine contenido inapropiado para niños basado en vocabulario no apto y apto , se aplico la metodología CRISP-DM de la siguiente manera:

## 1. Comprensión del Negocio:
Definición del objetivo de tu plugin.
 ¿Qué tipo de contenido no apto para niños deseas detectar? 
¿Qué nivel de vocabulario consideras inapropiado para niños?
Identifica los requisitos legales y éticos relacionados con la protección de los niños en línea y el contenido adecuado para su edad.

## 2. Comprensión de los Datos:
Reúne datos de texto que se utilizarán para entrenar y evaluar el modelo. Esto podría incluir corpus de texto etiquetado como apto o no apto para niños.
Examina la calidad de los datos y la distribución del vocabulario no apto en el corpus.

## 3.Preparación de los Datos:
Limpia y preprocesa los datos, eliminando caracteres especiales, palabras comunes que no agregan significado (stopwords) y normalizando el texto (minúsculas, eliminación de acentos, etc.).
Etiqueta los datos según su idoneidad para niños, creando un conjunto de datos de entrenamiento con ejemplos positivos y negativos.

## 4.Modelado:
Selecciona y desarrolla algoritmos de procesamiento de lenguaje natural (NLP) para detectar el vocabulario no apto para niños. Esto podría incluir modelos de aprendizaje automático como clasificadores de texto basados en algoritmos como Naive Bayes, Support Vector Machines (SVM) o redes neuronales recurrentes (RNN).
Dividir los datos en conjuntos de entrenamiento y prueba para entrenar y evaluar el rendimiento del modelo.

## 5.Evaluación:
Evalúar el rendimiento del modelo utilizando métricas relevantes como precisión, exhaustividad y F1-score.
 Realiza ajustes en los hiperparámetros y técnicas de preprocesamiento según sea necesario.
Considera la aplicación de técnicas de validación cruzada para validar la generalización del modelo.

## 6.Despliegue:
Implementa el plugin en el entorno deseado, ya sea como un componente independiente o como parte de una plataforma existente.
Realiza pruebas exhaustivas para garantizar que el plugin funcione según lo esperado y cumpla con los requisitos de seguridad y privacidad.
Proporciona documentación detallada y capacitación sobre el uso del plugin.

### Diagrama de flujo
![image (1)](https://github.com/Jacobo0312/hg-0-ai-assignment/assets/72984810/7383ab1a-2abc-4b48-8fe3-cdf0d26f7d02)

### Diagrama de secuencia
![image (2)](https://github.com/Jacobo0312/hg-0-ai-assignment/assets/72984810/76de5ab3-dd8d-4f95-bcff-1d1b2bcb8c2c)

