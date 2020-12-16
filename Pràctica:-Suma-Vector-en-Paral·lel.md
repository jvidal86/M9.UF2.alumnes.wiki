# Pràctica

## Suma d'un vector gran amb Threads

## Introducció

Un problema comú en el processament en paral·lel és la repetició d'un càlcul senzill sobre un conjunt de dades molt gran.
Degut a que el problema es pot dividir en *l'espai*, es a dir, fragmentar el problema, i que cada thread resolgui un problema més petit.

El problema que es presenta en aquesta pràctica és la **suma d'un vector**. Aquest vector *v* contindrà **N** valors enters, i per simplificar la pràctica
utilitzarem un *nombre fix de threads*, per exemple, **4**.

Cada thread ha de realitzar la **suma parcial** d'un segment (no solapant) del vector *v*.
Finalment, s'ha de calcular la **suma total** del vector, és a dir, agregar les sumes parcials calculades per cada thread.

Un dels problemes de la resolució de problemes en paral·lel, és la distribució de la càrrega entre els threads.
L'objectiu és obtenir una càrrega el mès uniforme possible, minimitzant les diferències entre threads.
Per exemple:

    * exemple 1: [0 1 2 3 4 5 6 7 8 9 10] entre 3 threads resulta en [0-2] [3-6] [7-10] (3,4,4)
    
    * exemple 2: [0 1 2 3 4 5 6 7 8 9] entre 3 threads resulta en [0-2] [3-5] [6-9] (3,3,4)
    
    * exemple 3: [0 1 2 3 4 5 6 7 8 ] entre 3 threads resulta en [0-2] [3-5] [6-8] (3,3,3)
    
    * exemple 2: [0 1 2 3 4 5 6 7 8 9 10 11] entre 3 threads resulta en [0-3] [4-7] [8-11] (4,4,4)
 
 
A més a més, es comprovarà si paral·lelitzant el codi, obtenim realment un benefici en **temps d'execució**.
En teoria, el temps d'execució en paral·lel haria de ser $T_p = T_s / 4$, però degut a el *overhead* de la creació dels threads,
segurament no obtinguem tan avantatja. Per això, mesurarem el temps d'execució amb un sol thread, i amb 4 threads.


## Desenvolupament

Per simplificar el desevolupament de la pràctica, es presentarà només el model de memòria no compartida.

L'algoritme, en un 1r nivell consisteix en:

1. Inicialitzar el vector (sols 1 vegada. Vigilar no duplicar el vector)
2. Calcular la distribucio de la càrrega: Els índex d'inici i final del vector
3. Crear els threads
4. Passar la informació necessaària a cada thread
5. Llençar els threads
6. Agregar els resultats parcials

L'esquelet incial del programa podria ser el següent:

```java
public class MainSumaVector {
    // Dimensions del problema
    private static int VEC_LENGTH = 300_000_000;
    private static int N_THREADS = 4;

    // Array de dades compartit pels threads
    private static int vector[] = ; //TODO
    
    // Array que recull els resultats parcials de cada threat
    private static long partialRes[] = ; //TODO

    enum MODE {UNS, ASC, RAND};
    
    /** Omple el vector de dades v segons un dels mètodes d'inicialització vàlids a MODE
     * @param tipus mode d'inicialització segons el enum MODE
     * @param v referència al array de les dades
     */
    private  static void inicialitzaVector(MODE tipus, int[] v){
        switch (tipus){
            case UNS:  //TODO codi d'inicialització de v tot a uns
                            break;
            case ASC: //TODO inicialitza v de 1 fins a longitud del vector
                            break;
            case RAND: //TODO generar nombres aleatòris enters dins d'uns rang
                break;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        // Exemples de casos de distribució de la càrrega
        //9: 0-1 2-3 4-5 6--8 (9%4 = 1)
        //10: 0-1 2-3 4--6 7--9 (10 % 4 = 2)


        MODE tipusIni = MODE.ASC;
        inicialitzaVector(tipusIni, vector);

        int resta = VEC_LENGTH % 4;
        //Punts de divisió del vector v
        int _1st = 0;
        int _2nd = ; //TODO
        int _3rd =  ; //TODO
        int _4th =  ; //TODO
        int _5th = VEC_LENGTH-1;

        Thread t1 = new Thread(new SumaVectorParcial( //TODO posar parametres,0));
        Thread t2 = new Thread(new SumaVectorParcial( //TODO ,1));
        Thread t3 = new Thread(new SumaVectorParcial(//TODO ,2));
        Thread t4 = new Thread(new SumaVectorParcial(//TODO ,3));

        long start = System.currentTimeMillis();
        //TODO executar els threads i esperar que acabin tots abans de procedir al còmput final
        long end = System.currentTimeMillis();

        System.out.printf("Temps total: %d ms\n",  (end-start));
        
        //Calcular la suma total final
        long sumaTotal = 0;
        for (int i = 0; i < partialRes.length; i++) {
            sumaTotal += partialRes[i];
        }

        System.out.println("Suma total: " + sumaTotal);

        System.out.print("Resultat teoric: ");
        switch (tipusIni){
            case UNS:
                System.out.println(VEC_LENGTH); break;
            case ASC:
                System.out.println(((long)(VEC_LENGTH-1) * (long)(VEC_LENGTH)) / 2L);break;
            case RAND:
                System.out.println("... no es pot saber! :( ");;
        }
    }
}

class SumaVectorParcial implements Runnable {
    private int i; // index del segment a sumar
    private int iStart; // starting index of partial vector
    private int iEnd; // ending index of partial vector
    private int[]data; //reference to the full vector of data
    private long[]res; //reference to the vector of partial results

    SumaVectorParcial(int iStart, int iEnd, int[]data, long[]res, int i){
        this.i=i;
        this.iStart = iStart;
        this.iEnd = iEnd;
        this.data = data;
        this.res = res;
    }

    @Override
    public void run() {
        long partialSum = 0;
        

        //Emmagatzema al thread principal els resultats parcials
        res[i] = partialSum;

        System.out.printf("partial: [%d-%d] = %d\n", iStart,iEnd,partialSum);
    }
}
```

## Detalls tècnics a tenir en compte

1. Pensar el problema per a un nombre fix de threads
2. Comprovar el resultat de la suma en diversos escenaris
3. Assegurat que cada thread **sàpigui** quina porció del vector ha de calcular
