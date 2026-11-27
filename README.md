# proyecto_analizador_NLP
Proyecto de clase donde tenemos que procesar opiniones escritas por clientes para medir el nivel general de satisfacción y detectar las palabras que más se repiten.

## Analizador Básico de Sentimiento y Frecuencia en Reseñas (NLP)

### OBJETIVO DE NEGOCIO
Procesar opiniones escritas por clientes para medir el nivel general de satisfacción y detectar las
palabras que más se repiten

### QUÉ DEBE HACER TU CÓDIGO (GUÍA DE TRABAJO)
 - **Normalizar texto**: Convertir cada reseña a minúsculas, eliminar signos de puntuación (., ,, !, :) y dividir las
frases en palabras sueltas.

 - **Clasificar sentimiento**: Comparar las palabras de cada reseña contra las listas de referencia
(palabras_positivas y palabras_negativas) para etiquetar la opinión como Positiva, Negativa o
Neutra/Mixta.

- **Contar frecuencias**: Construir un diccionario que cuente cuántas veces aparece cada palabra clave en todo
el conjunto de reseñas.