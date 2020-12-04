# Threads en Java

## Dos maneres. Dos models de memòria.
 1. Memòria compartida
 2. Memòria no compartida 

# Crear Threads

El codi a executar en paral·lel va situat dins d'una classe que implementa la interficie `Runnable`, que només conté un mètode:

```java
class WillRunCodeInParallel implements Runnable {
  @Overwrite
  void run() {
}
```

Tanmateix, per a iniciar el codi en paral·lel, no s'ha de cridar directament el mètode `run()`.

El següent codi mostra com crear 2 threads, i executar-los:

```java
public class Threads001  {
    public static void main(String[] args) {
        Thread t1 = new Thread(new MyThread());
        
        t1.setName("First Thread");
        
        t1.start();
        
        t1.join();

        System.out.println("End of Main thread");
    }
}

class MyThread implements Runnable {

    @Override
    public void run() {
        System.out.println("Beginning of Thread");
        for (int i = 0; i < ; i++) {
            
        }
        System.out.println("End of thread " + Thread.currentThread().getName() 
                + " with id = " + Thread.currentThread().getId());
    }
}
```