# Threads en Java

## Dos maneres. Dos models de memòria.
 1. Memòria compartida
 2. Memòria no compartida 

# Crear Threads

El codi a executar en paral·lel va situat dins d'una classe que implementa la interficie `Runnable`, que només conté un mètode:

```java
class WillRunCodeInParallel immplements Runnable {
  @Overwrite
  void run() {
}
```

Tanmateix, per a iniciar el codi en paral·lel, no s'ha de cridar directament el mètode `run()`.

El següent codi mostra com crear 2 threads, i executar-los:

```java

```