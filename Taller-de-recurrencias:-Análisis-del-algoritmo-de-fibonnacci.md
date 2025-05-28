# Taller 2

## Los objetivos del Taller 2 son los siguientes:
* Codificar el algoritmo de Fibonacci
* Identificar las recurrencias
* Obtener la ecuación general
* Demostrar
```java
public class FibonacciIterativo {
    public static int fibonacci(int n) {
        if (n <= 1) return n;
        int a = 0, b = 1, temp;
        for (int i = 2; i <= n; i++) {
            temp = a + b;
            a = b;
            b = temp;
        }
        return b;
    }

    public static void main(String[] args) {
        int n = 10;
        System.out.println("Fibonacci de " + n + " es: " + fibonacci(n));
    }
}
```



![Imagen de WhatsApp 2025-05-27 a las 23 33 01_60f2b93b](https://github.com/user-attachments/assets/e4845cb5-738b-4f20-8464-efdd0e2024a0)
![2](https://github.com/user-attachments/assets/87a441a8-46c1-41ff-ac2b-9625aa142626)




