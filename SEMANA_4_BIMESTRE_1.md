# 3. Notación Asintótica (Brassard & Bratley, 2006)

## Introducción
La notación asintótica es una herramienta fundamental en el análisis de algoritmos, utilizada para categorizar su eficiencia en términos de tiempo y espacio en función del tamaño de la entrada. Permite describir el comportamiento de un algoritmo cuando el tamaño de entrada tiende a infinito.

## Tipos de Notación Asintótica
Se presentan las principales notaciones utilizadas en el análisis de algoritmos:

### 1. Notación **Big O**
   - Representa el peor caso de complejidad en términos de tiempo o espacio.
   - Se utiliza para proporcionar un límite superior en el comportamiento del algoritmo.
   - Ejemplo: \( O(n) \), \( O(n^2) \)

### 2. Notación **Theta (Θ)**
   - Describe tanto el límite superior como el inferior del tiempo de ejecución.
   - Indica que el algoritmo tiene un rendimiento promedio y predecible independientemente del tamaño de la entrada.
   - Ejemplo: \( Θ(n) \) indica que el tiempo de ejecución crecerá linealmente con el tamaño de la entrada.

### 3. Notación **Omega (Ω)**
   - Proporciona un límite inferior para el tiempo de ejecución.
   - Se utiliza para describir el mejor caso del algoritmo.
   - Ejemplo: \( Ω(n) \) significa que el algoritmo no puede ser más rápido que lineal en el mejor de los casos.

## Importancia de la Notación Asintótica
La notación asintótica permite a los desarrolladores y analistas de algoritmos:
- Comparar la eficiencia de diferentes algoritmos.
- Predecir el rendimiento a medida que el tamaño de la entrada aumenta.
- Tomar decisiones informadas sobre qué algoritmos utilizar en función de sus características y requisitos.

## Ejemplos Prácticos
Se proporcionan ejemplos concretos de algoritmos y su análisis utilizando notación asintótica. Esto ayuda a ilustrar cómo se aplican estas notaciones en la práctica.

## Conclusión
Entender la notación asintótica es esencial para analizar la eficiencia de algoritmos y hacer elecciones informadas en el diseño y selección de algoritmos en los procesos de programación y desarrollo de software.