# Algoritmos Probabilistas – Brassard & Bratley (2006)

## Introducción

Los **algoritmos probabilistas** son aquellos que emplean el azar como parte de su lógica de decisión. A diferencia de los algoritmos deterministas, estos pueden ofrecer distintas salidas o comportamientos aún con los mismos datos de entrada, dependiendo de las elecciones aleatorias realizadas durante la ejecución.

En el capítulo 10 del libro **Brassard & Bratley (2006)**, se analiza esta clase de algoritmos como una forma eficiente y poderosa de resolver ciertos problemas complejos donde los métodos deterministas serían más costosos o impracticables.

---

## Fundamento de los Algoritmos Probabilistas

Los algoritmos probabilistas se apoyan en **generadores de números aleatorios** y en principios de **teoría de la probabilidad**. Su análisis se realiza en términos de **probabilidad de éxito, error esperado o tiempo promedio**.

### Tipos principales:

1. **Algoritmos de Monte Carlo:**
   - Siempre se ejecutan en tiempo acotado.
   - Pueden dar una respuesta incorrecta con baja probabilidad.
   - Ejemplo: Prueba de primalidad probabilística.

2. **Algoritmos de Las Vegas:**
   - Siempre dan una respuesta correcta.
   - El tiempo de ejecución es una variable aleatoria.
   - Ejemplo: Algoritmo de selección aleatoria para encontrar el k-ésimo menor.

---

## Ejemplos del Libro

1. **Pruebas de primalidad (Monte Carlo):**
   - En lugar de verificar todos los posibles divisores, el algoritmo elige bases aleatorias y prueba propiedades que solo los primos cumplen.
   - Puede identificar un número como primo con alta confianza, aunque con pequeño margen de error.

2. **Selección aleatoria (Las Vegas):**
   - Se elige un pivote al azar (como en QuickSort).
   - Se descarta parte de los datos según el resultado.
   - Se repite hasta encontrar el elemento buscado.
   - Siempre correcto, pero su tiempo varía con cada ejecución.

---

## Ventajas y Desventajas

| Ventajas                                        | Desventajas                                     |
|-------------------------------------------------|--------------------------------------------------|
| Rápidos y eficientes para grandes entradas      | Introducen incertidumbre                        |
| Útiles en problemas donde los deterministas fallan| Puede ser difícil garantizar tiempo de ejecución|
| Simples de implementar en muchos casos          | Requieren análisis probabilístico riguroso      |

---

## Aplicaciones Prácticas

- Criptografía moderna
- Simulación y modelado estadístico
- Compresión y transmisión de datos
- Biología computacional
- Procesamiento de señales

---

## Comparación con Algoritmos Deterministas

| Característica       | Determinista                         | Probabilista                        |
|----------------------|---------------------------------------|-------------------------------------|
| Respuesta            | Siempre igual                         | Puede variar                        |
| Tiempo de ejecución  | Fijo (o predecible)                   | Aleatorio (esperanza conocida)      |
| Garantía de corrección | Sí                                   | Depende del tipo (Monte Carlo/Las Vegas) |
| Usado cuando         | El problema es estructurado y claro   | El problema es complejo o ineficiente de resolver exactamente |

---

## Conclusión

El capítulo 10 de **Brassard & Bratley (2006)** destaca que los algoritmos probabilistas no solo son herramientas teóricas, sino que tienen una enorme aplicabilidad práctica. Su eficiencia, simplicidad y capacidad para enfrentar problemas complejos los hacen indispensables en la era moderna de la informática, especialmente en áreas como la criptografía y la inteligencia artificial.

Comprender la diferencia entre los tipos de algoritmos probabilistas y saber cuándo usarlos es una habilidad clave para cualquier desarrollador de algoritmos avanzados.

---
