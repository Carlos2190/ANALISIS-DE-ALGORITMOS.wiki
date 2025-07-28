# Algoritmos Voraces – Brassard & Bratley (2006)

## Subtema: 6.4 Grafos – Caminos Mínimos

---

## Introducción

En el contexto de grafos ponderados, el **problema de caminos mínimos** consiste en encontrar la ruta de menor costo entre un vértice fuente y los demás vértices del grafo. El capítulo **6.4 del libro de Brassard & Bratley (2006)** aborda este problema utilizando un enfoque voraz, siendo el algoritmo de **Dijkstra** el principal protagonista.

Este subtema demuestra que, bajo ciertas condiciones (como pesos positivos), un algoritmo voraz puede producir una solución óptima en estructuras complejas como los grafos dirigidos.

---

## Fundamento del Subtema

### Definición del problema

Dado un grafo **G = (V, E)** con pesos positivos en las aristas, se desea encontrar el **camino más corto desde un vértice fuente `s` hacia todos los demás vértices**.

### Estrategia voraz

El algoritmo de Dijkstra se basa en:
- Escoger el vértice **no visitado con menor distancia** conocida desde la fuente.
- **Actualizar** las distancias mínimas hacia sus vecinos si se encuentra un camino más corto.
- Repetir este proceso hasta haber visitado todos los nodos.

### Justificación

Este algoritmo se apoya en:
- **Subestructura óptima:** el camino más corto hacia un nodo incluye caminos más cortos hacia los nodos anteriores.
- **Elección voraz:** se garantiza que el nodo con menor distancia al ser
