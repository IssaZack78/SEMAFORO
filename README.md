# SEMAFORO
Correr el código de ejemplo de carreras y hacer una variación con 4 hilos. Que sucede al colocar 4 hilos?

```java
class Corredor extends Thread {
    private String nombre;

    public Corredor(String nombre) {
        this.nombre = nombre;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(nombre + " avanza paso " + i);
            try {
                Thread.sleep((int) (Math.random() * 1000)); // Simula tiempo de avance
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        System.out.println(nombre + " llegó a la meta!");
    }
}

public class Carrera {
    public static void main(String[] args) {
        Corredor c1 = new Corredor("Corredor 1");
        Corredor c2 = new Corredor("Corredor 2");
        Corredor c3 = new Corredor("Corredor 3");
        Corredor c4 = new Corredor("Corredor 4"); // Hilo adicional

        c1.start();
        c2.start();
        c3.start();
        c4.start();
    }
}
```
<img width="1816" height="744" alt="Ejecución de tarea Semaforo" src="https://github.com/user-attachments/assets/de89d949-74df-4c2e-9e2b-e3f383d82726" />
<img width="1814" height="762" alt="Ejecución de tarea Semaforo2" src="https://github.com/user-attachments/assets/19e59cba-d76f-4b77-9d42-61a849a720d0" />

