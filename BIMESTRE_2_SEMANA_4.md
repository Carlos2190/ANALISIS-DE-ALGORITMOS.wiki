# Divide y Vencerás – Cormen et al. (2022) y Brassard & Bratley (2006)

## Fundamento del Método

### Esquema general

1. **Dividir** el problema en subproblemas más simples.
2. **Conquistar** resolviendo recursivamente cada subproblema.
3. **Combinar** las soluciones parciales para formar la solución total.

### Características

- Utiliza recursividad de forma natural.
- Requiere un caso base que detiene la recursión.
- Se analiza típicamente mediante relaciones de recurrencia.
- Mejora el rendimiento frente a algoritmos iterativos ingenuos.

---

## Casos Clásicos

###  Merge Sort
- Descompone el arreglo en mitades.
- Ordena cada mitad de forma recursiva.
- Combina los resultados en un solo arreglo ordenado.
- **Complejidad:** O(n log n)

###  Quick Sort
- Selecciona un pivote aleatorio o fijo.
- Reorganiza los elementos menores y mayores al pivote.
- Aplica recursión a cada parte.
- **Peor caso:** O(n²), pero en promedio **O(n log n)**

### Multiplicación de Karatsuba
- Divide los números en partes.
- Usa una fórmula optimizada con solo 3 multiplicaciones.
- Más rápido que la multiplicación clásica para números grandes.

### Búsqueda Binaria
- Reduce la búsqueda a la mitad en cada iteración.
- Ideal para arreglos ordenados.
- **Complejidad:** O(log n)

---

##  Comparación: Divide y Vencerás vs. Voraces

| Criterio                    | Divide y Vencerás                        | Algoritmos Voraces                      |
|----------------------------|------------------------------------------|-----------------------------------------|
| Estrategia principal       | Divide, resuelve y combina               | Decisiones locales óptimas              |
| Requiere combinación final | ✅ Sí                                     | ❌ No siempre                            |
| Forma de implementación    | Recursiva                                | Iterativa o recursiva simple            |
| Ejemplos típicos           | Merge Sort, Quick Sort, Karatsuba        | Kruskal, Dijkstra, Huffman              |
| Garantiza óptimo global    | ✅ Generalmente sí                        | ⚠️ Solo si cumple condiciones específicas |

---

##  Conclusión

La estrategia de **Divide y Vencerás** permite desarrollar algoritmos altamente eficientes al descomponer problemas complejos en componentes más simples. Al dominar este enfoque, se accede a una amplia gama de soluciones rápidas y escalables, fundamentales tanto en teoría como en práctica.

