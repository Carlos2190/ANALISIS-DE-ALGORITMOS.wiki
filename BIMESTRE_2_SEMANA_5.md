# Estrategia Divide y Vencerás – Cormen et al. (2022) y Brassard & Bratley (2006)

## Fundamentos

El método **Divide y Vencerás** consiste en abordar problemas complejos dividiéndolos en partes más pequeñas, solucionándolas individualmente y combinando los resultados para obtener la solución final. Esta técnica es muy efectiva para reducir la complejidad computacional y facilitar el análisis de algoritmos.

### Pasos básicos

- **Dividir:** Separar el problema principal en subproblemas que sean más fáciles de resolver.
- **Resolver:** Aplicar recursivamente la solución a cada subproblema.
- **Combinar:** Integrar las soluciones parciales para formar la solución completa.

Este patrón es la base de muchos algoritmos clásicos y modernos, y es especialmente útil en problemas que pueden ser estructurados recursivamente.

---

## Algoritmos destacados

### Merge Sort
- Divide el arreglo en dos mitades.
- Ordena cada mitad usando recursión.
- Fusiona las mitades ordenadas para obtener el resultado final.
- Complejidad temporal: O(n log n)

### Quick Sort
- Selecciona un pivote (aleatorio o fijo).
- Reorganiza los elementos en dos grupos: menores y mayores que el pivote.
- Aplica recursión para ordenar cada grupo.
- Complejidad promedio: O(n log n); peor caso: O(n²)

### Multiplicación de Karatsuba
- Divide cada número en partes iguales.
- Utiliza solo tres multiplicaciones recursivas para calcular el producto.
- Más eficiente que el método tradicional para números grandes.

### Búsqueda Binaria
- Reduce iterativamente el espacio de búsqueda a la mitad.
- Busca un elemento en una lista ordenada.
- Tiempo de ejecución: O(log n)

---

## Comparación con Algoritmos Voraces

| Aspecto                   | Divide y Vencerás                   | Algoritmos Voraces                      |
|---------------------------|------------------------------------|----------------------------------------|
| Enfoque                   | Divide el problema y luego combina | Toma decisiones locales en cada paso   |
| Uso de recursividad       | Sí                                 | No siempre                             |
| Necesidad de combinación  | Obligatoria                        | No siempre                            |
| Ejemplos típicos          | Merge Sort, Karatsuba, Quick Sort  | Dijkstra, Huffman, Kruskal             |
| Garantía de óptimo global | Alta, si se diseña correctamente   | Solo bajo condiciones específicas      |

---

## Reflexión Final

El paradigma **Divide y Vencerás** es una técnica imprescindible para la construcción de algoritmos eficientes. Facilita la resolución de problemas grandes al fragmentarlos y luego unir las soluciones parciales, mejorando notablemente el rendimiento. Su estudio es fundamental para cualquier profesional que desee profundizar en el diseño y análisis algorítmico.

