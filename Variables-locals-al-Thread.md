# Variables locals al Thread

## Model 1: Memoria compartida
```java
/**
 * Memoria Compartida : Model 1
 * Els diferents Threads tenen access a la memòria de la classe Master
 */
public class MainLocalMem{
    public static void main(String[] args) {
        //Instanciar Threads
        Thread t1 = new MyThread(100);
        Thread t2 = new MyThread(200);
        Thread t3 = new MyThread(300);

        t1.start();t2.start();t3.start();
    }
}

class MyThread extends Thread{
    //Variables local al thread
    private int i;
    private final int lp;

    MyThread(int localParam){
        this.lp = localParam;
    }
    @Override
    public void run() {
        i++;
        System.out.printf("[%d] i = %d lp = %d\n",
                Thread.currentThread().getId(),
                i, lp);

    }
}
```

## Model 2: Memòria individual
```java

```