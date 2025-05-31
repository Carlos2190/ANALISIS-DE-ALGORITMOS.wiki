# 1. Conoce el coste y espacio de un algoritmo ejecutado bajo diversos escenarios

### Introducción
Al analizar un algoritmo, es fundamental comprender tanto su coste en términos de tiempo como su uso de espacio en diferentes condiciones de entrada (caso mejor, caso promedio y peor). Esto ayuda a prever su rendimiento en escenarios reales y a optimizar su implementación.

### Coste en diferentes escenarios
- **Caso mejor:** Condición que minimiza el tiempo de ejecución.
- **Caso promedio:** Tiempo esperado considerando una distribución de entradas.
- **Caso peor:** La situación que maximiza el consumo de recursos, siendo crítico para garantizar límites.

### Espacio
- Evalúa la cantidad de memoria requerida durante la ejecución.
- Importante en dispositivos con recursos limitados.

---

## 2. Caracterización de los tiempos de ejecución

### 2.2. Notación Omega (Ω)

- Describe el límite inferior del tiempo de ejecución en el peor de los casos.
- Significa que **el algoritmo no puede ser más rápido que** cierta cantidad para todos los casos grandes.
- Ejemplo: Si un algoritmo tiene una complejidad Ω(n), entonces no puede completar en menos de una cantidad proporcional a `n`.

### 2.3. Notación Theta (Θ)

- Describe la complejidad exacta asintótica, en el sentido de "por encima y por debajo".
- Indica que el tiempo de ejecución está acotado superior e inferiormente por funciones proporcionales a la misma función, en escenarios grandes.
- Ejemplo: Si un algoritmo tiene Θ(n log n), su coste crece proporcionalmente a `n log n`.

### 2.4. Notación asintótica condicional

- Es una extensión que describe condiciones bajo las cuales ciertas funciones de complejidad se cumplen.
- Se usa para expresar que la complejidad de un algoritmo puede variar según las propiedades de la entrada o ciertas condiciones.
- Ejemplo: "El algoritmo tiene complejidad Θ(n^2) en el peor caso, pero Θ(n) en el mejor caso para ciertos datos".

### Ejemplo práctico

Supongamos que tenemos un algoritmo de búsqueda en una lista desordenada:

- **Caso peor:** La clave buscada está en la última posición o no está en la lista, por lo que hay que recorrer toda la lista.
  
  - Tiempo: O(n)
  - Notación Omega: Ω(n) (mínimo en el peor caso)
  - Notación Theta: Θ(n) (exactitud en el peor caso)
  
- **Caso mejor:** La clave está en la primera posición.
  
  - Tiempo: O(1)
  - Notación Omega: Ω(1)
  - Notación Theta: Θ(1)
  
- **Caso promedio:** La clave se encuentra en alguna posición media, en promedio recorrería la mitad de la lista, por lo que:

  - Tiempo esperado: O(n)
  - Notación Omega: Ω(1)
  - Notación Theta: Θ(n)