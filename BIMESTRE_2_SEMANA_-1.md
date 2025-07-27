# 📘 Lectura: Algoritmos Voraces – Brassard & Bratley (2006)

## 🧠 Introducción

Los **algoritmos voraces (greedy algorithms)** son una estrategia de diseño algorítmico utilizada para resolver problemas de optimización. Su característica principal es tomar decisiones que parecen óptimas en el momento actual, sin reconsiderar decisiones pasadas ni explorar futuras posibilidades.

Esta estrategia se estudia ampliamente en el **Capítulo 6 del libro de Brassard y Bratley (2006)**, donde se presentan tanto los fundamentos teóricos como aplicaciones clásicas.

---

## ⚙️ Fundamento de los Algoritmos Voraces

Un algoritmo voraz sigue este enfoque:

1. Selecciona la mejor opción local disponible en cada paso.
2. Espera que estas elecciones locales lleven a una solución global óptima.
3. No reconsidera decisiones previamente tomadas.

### Requisitos para que funcionen correctamente:
- **Propiedad de subestructura óptima:** Una solución óptima al problema contiene soluciones óptimas a subproblemas.
- **Propiedad de elección voraz:** La elección localmente óptima conduce a una solución global óptima.

---

## 📌 Ejemplos Clásicos del Libro

1. **Problema de la mochila fraccionaria (Fractional Knapsack):**
   - Se puede tomar fracciones de objetos.
   - Se ordenan por valor/peso y se toma lo que más conviene.
   - Estrategia voraz da solución óptima.

2. **Cambio de monedas (Coin Changing Problem):**
   - Se escoge la moneda más grande que quepa.
   - Solo funciona si el sistema de monedas es canónico.

3. **Árbol de expansión mínima (Minimum Spanning Tree):**
   - Algoritmo de **Kruskal** y **Prim**.
   - Seleccionan aristas de menor peso sin formar ciclos.

4. **Códigos Huffman:**
   - Construcción de árboles binarios óptimos para compresión de datos.
   - Algoritmo voraz basado en frecuencias mínimas.

---

## 💡 Ventajas y Desventajas

| Ventajas                            | Desventajas                                     |
|-------------------------------------|--------------------------------------------------|
| Fácil de implementar                | No garantiza solución óptima en todos los casos |
| Eficiente en tiempo                 | Puede requerir demostración rigurosa de corrección |
| Funciona bien con problemas específicos | No explora múltiples soluciones como DP o BT    |

---

## 📘 Recomendación de Lectura Complementaria

- Brassard, G., & Bratley, P. (2006). **Fundamentals of Algorithmics**. Prentice Hall.
  - Capítulo 6: *Greedy Algorithms*.
  - Presenta teoría, pseudocódigo, y ejercicios.
  - Ideal para estudiantes de algoritmos intermedios.

---

## 🧪 Aplicaciones Prácticas

- Diseño de redes (MST)
- Compresión de datos (Huffman)
- Planificación de tareas
- Selección de actividades

---

## 📝 Notas Personales

> Este capítulo ayuda a comprender cuándo un enfoque voraz es suficiente y cuándo se necesita recurrir a estrategias más completas como la programación dinámica o el backtracking.

---

## 🔗 Recursos Adicionales

- [Video explicativo de Algoritmos Voraces (YouTube)](https://www.youtube.com/watch?v=ARf9TL3hdFw)
- [Greedy Algorithms en GeeksforGeeks](https://www.geeksforgeeks.org/greedy-algorithms/)

---

## ✅ Conclusión

Los algoritmos voraces son una herramienta poderosa en el diseño algorítmico. Cuando se aplican en el contexto adecuado, pueden ofrecer soluciones eficientes y elegantes. Sin embargo, es crucial identificar si el problema tiene las propiedades necesarias para que la estrategia voraz funcione correctamente.

---

