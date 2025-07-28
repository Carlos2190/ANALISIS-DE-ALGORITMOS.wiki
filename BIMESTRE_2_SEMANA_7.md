# Algoritmos Probabilistas – Brassard & Bratley (2006)

## Introducción

Los **algoritmos probabilistas** incorporan el azar en su proceso de cálculo para tomar decisiones. A diferencia de los métodos deterministas, su comportamiento puede variar entre ejecuciones, incluso si los datos de entrada son los mismos.

Según el capítulo 10 de **Brassard & Bratley (2006)**, estos algoritmos ofrecen soluciones eficientes a problemas que, de otra forma, serían demasiado costosos en tiempo o recursos computacionales si se resolvieran de manera tradicional.

---

## Fundamento de los Algoritmos Probabilistas

Los algoritmos probabilistas se fundamentan en la idea de que introducir aleatoriedad puede, paradójicamente, **reducir el tiempo promedio de ejecución** o **simplificar la lógica algorítmica**.

### Clasificación:

- **Monte Carlo:**  
  Devuelven un resultado con alta probabilidad de ser correcto. Suelen tener tiempo de ejecución fijo.  
  ✔️ Precisión controlada  
  ⚠️ Riesgo de error no nulo

- **Las Vegas:**  
  Siempre devuelven el resultado correcto, pero el **tiempo de ejecución es aleatorio**.  
  ✔️ Precisión garantizada  
  ⚠️ No se garantiza eficiencia en todos los casos

---

## Ejemplos del Libro

### Prueba de Primalidad Probabilística

Se basa en elegir **números aleatorios** y verificar propiedades que solo los primos cumplen. Si el número pasa múltiples pruebas, se asume que es primo con alta probabilidad.

- Tipo: **Monte Carlo**
- Uso: Criptografía

### Selección Aleatoria del k-ésimo Elemento

Se elige un pivote al azar y se aplica una lógica similar a QuickSort, reduciendo el conjunto hasta encontrar el elemento deseado.

- Tipo: **Las Vegas**
- Uso: Estadísticas y análisis de grandes volúmenes de datos

---

## Ventajas y Desafíos

| Ventajas                                 | Desafíos                                      |
|------------------------------------------|-----------------------------------------------|
| Resolución de problemas complejos        | Puede ser difícil garantizar consistencia      |
| Reducción del tiempo esperado            | Dependencia de generadores de aleatoriedad     |
| Sencillez en ciertos diseños algorítmicos| Análisis más complejo que en algoritmos clásicos|

---

## Casos de Uso Comunes

- **Pruebas criptográficas de números primos**
- **Simulaciones estadísticas y modelos estocásticos**
- **Compresión de información**
- **Algoritmos evolutivos y aprendizaje automático**
- **Sistemas de búsqueda aproximada**

---

## Diferencias frente a otros algoritmos

| Criterio              | Probabilista                        | Determinista                          |
|-----------------------|--------------------------------------|----------------------------------------|
| Comportamiento        | Basado en azar                      | Totalmente predecible                 |
| Resultado             | Puede variar                        | Siempre el mismo                     |
| Tiempo de ejecución   | Aleatorio o esperado                | Determinado o acotado                |
| Corrección            | Confiable o garantizada (según tipo)| Garantizada siempre                  |

---

## Conclusión

Los algoritmos probabilistas son una herramienta poderosa en la caja de herramientas del diseñador algorítmico moderno. A través de técnicas como Monte Carlo y Las Vegas, permiten **encontrar soluciones rápidas, eficientes y altamente escalables**, incluso cuando el problema es incierto o costoso de abordar con lógica tradicional.

El enfoque presentado por **Brassard & Bratley (2006)** no solo introduce los fundamentos teóricos, sino que también ilustra aplicaciones reales que hoy sustentan áreas como la criptografía y la inteligencia computacional.

---
