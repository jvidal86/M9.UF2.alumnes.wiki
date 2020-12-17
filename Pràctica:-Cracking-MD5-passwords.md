# Pràctica: Brute-force atack

## Descripció

El mètode per craquejar passwords més senzill és l'anomenat **força bruta**.
Es tracta de provar **totes** les combinacions possibles amb l'esperança que la combinació cercada es trobi aviat.

La fortaleza del password es basa en 2 punts:
 * alt nombre de combinacions
 * temps que es tarda en calcular la versió encriptada
 
Sabem per experiència que es recomana que els passwords continguin
* lletres minúscules i majúscules
* algun número
* algun símbol permès

Per què? per incrementar el nombre de combinacions.

Si només utilitzem caràcters en minúcules, el nombre total de combinacions seria per a un password de longitud *NN:


 26*..*26 *N* vegades,
 
per tant, $26^N$. Si N=8, tindriem 208.827.064.576 combinacions.
Però, i en qüestió de temps, quant es tardaria en comprovar totes les combinacions?
Doncs si cada combianció tardes, per exemple 1 s, implicaria que es tardaria **6.617** anys.

* si afegim lletres majúscules ... **1.695 milions** d'anys
* si afegim els 10 digits 0-9 ... **6.924 milions** d'anys

Com es pot veure les xifres son astronòmiques, intractables en escala humana.


És un exemple de *creixment exponencial* (*viral*).

Una de les maneres d'atacar aquest problema és la realització de càlculs en **paral·lel**, a poder ser, de forma **massiva**.
tot i això, la reducció de temps serà només *proporcional* al nombre de nodes (CPUs). (Nota: Els ordinadors quantics ja estant tractant aquest problema i resolent en temps humanament tractable)

Una implementació realística utilitzaria la **computació distribuïda** ja que fan falta milers de nodes.
Però, com a primera aproximació a la tècnica, utilitzarem *threads*.

En aquesta pràctica s'implementarà un programa utilitzant fils.

## Descripció de la implementació

* EL programa per a craquejar passwords seguirà les següents pautes:

1. L'usuari ha de proveïr un password **original**, o de prova, que serà encriptat en MD5. 
   Aquest resultat encriptat representa el password que el hacker ha obtingut d'una base de dades i pretèn **desencriptar** per tal d'obtenir el password original.
   
   | psw original | MD5 |
   |--------------|-----|
   |1234 | |
   
 2. EL programa ha de realitzar el càlculs en paral·lel, utilitzant *Threads*.
 
 3. Quan un thread trobi la solució, es pot aturar el programa de manera manual. 
   No cal realitzar cap mena d'optimització per aturar la resta de threads.
   
## Requeriments de la implementació

* Utilitzar un nombre fix de threads: 4.
* La funció d'encriptació/desencriptació és el MessageDigest amb algoritme "MD5".
* La distribució de la càrrega de treball entre threads es fa dividint la primera lletra del password.
   * per exemple: amb 4 threads, el 1r thread va de la a-f, el 2n thread de g-m , i així successivament.

## Desenvolupament de la pràctica

Per abodar la complexitat de la pràctica, primer de tot resoldrem un sub-problema més senzill:
 * Identificar quins caràcters inclòure 
 * generar totes les combinacions d'un caràcter
 * calcular el temps que triga cada operació de desencriptació i comprovació amb el password original



### A. Identificar els caràcters que poden formar una contrassenya

1. Consulta els caràcters que podràs utilitzar en el password. Per a això hem de mirar una taula de caràcters UTF-8.
Mira la següent taula: https://www.utf8-chartable.de/unicode-utf8-table.pl?utf8=dec

2. Identifica quins caràcters podrien formar part d'una contrassenya. (símbols, caràcters i xifres)
3. Identifica el bloc de caràcters que pots utilitzar.

### B. Codi inicial: 1 bucle i calcular temps de desencriptació

Provarem un bucle simple, que recorri tots els caràcters possibles que s'han identificat en el pas anteriror.
En java, haureu d'escollir el tipus de dades adequat per a treballar.

Aprofitarem per a calcular el temps que triga en realitzar la comprovació de si la contrassenya proposada i encriptada en MD5, coincideix amb la original encriptada.

Un esquelet de codi inicial seria com el següent (falten algunes peces de codi):

 ```java
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.Arrays;

public class Main {

    public static final byte START = ; //TODO primer caràcter
    public static final byte END = ; //TODO últim caràcter

    public static void main(String[] args) throws NoSuchAlgorithmException {
        //Contrassenya original
        byte [] psd = {'2','2','2','3'};

        //Contrassenya original encriptada en MD5
        MessageDigest md = ;//TODO obtenir la instància de encriptació en MD5
        byte[] psd_MD5  = md.digest(psd);

        // Inici del bucle per generar totes les combinacions
        // inicialment només 1 caracter igual a les 4 posicions
        byte[] psd_prova = new byte[4];
        byte[] res;

        //Inici del cronometratge de totes les combinacions
        long start = System.; //TODO mesurar el temps en nanosegons

        for (byte c = START; c < END; c++) {
            psd_prova[0] = c; // repeteix el mateix caracter a les 4 posicions
            psd_prova[1] = c;
            psd_prova[2] = c;
            psd_prova[3] = c;

            //Comprovar si hem trobar la contrassenya original
            //Ara en aquesta prova NO es trobarà!!!
            res = md.digest(psd_prova);

            if(Arrays.equals( , ) ){ //comparar arrays
                System.out.println("trobat: " + Arrays.toString(psd_prova));
            }
        }

        //Fi del cronometatge
        long end = System.; //TODO

        //El temps d'una operació es el temps total / nombre de caracters provats
        //Temps en microsegons per a que sigui més llegible
        System.out.printf("Temps de crackeig: %d us \n", (end-start)/ 1_000 );
        System.out.printf("Temps de crackeig una combinació: %f us \n", ((double)(end-start))/(END-START+1)/1_000);

        System.exit(0); //Sortida OK
    }
}
```

### C. Càlculs teòrics per veure com escala el problema
Un cop hagis obtingut el temps que triga en comprovar una combinació de, utilitzarem el WolframAlpha per a veure quant tardaria per diferents longituds de contrassenyes

1. Obtenir el temps de crackeig d'una combinació (T)
2. Provarem primer d'obtenir el temps **teòric** per a 4 digits, o N son el nombre de digits possibles:
        
        Entra a WolframAlpha: N^4 * T microseconds to hours
        
        
       
![wolframAlpha](https://github.com/jvidal86/M9.UF2.alumnes/blob/master/wolframAlpha_md5_resized.png)
  
  

### D. Ampliar el codi per a generar les combinacions de 4 caràcters

Ara toca generar les combinacions per a 4 caràcters. Necessitarà 4 bucles embrincats (*nested*).

Pots calcular el temps que tarda en generar totes les combinacions i 
comprovar si el temps **real** d'execució correspon al **teòric** calculat en la secció anterior.

### E. Paral·lelitzar el codi (Threads)

Un cop tenim el codi per a un sol thread, es pot pensar en adaptar-lo per a ser executat en paral·lel utilitzant threads.

```java
class MD5CrackingThread extends Thread {
    /**
     * Initializes the range of UTF-8 simbols for the first password character,
     * which is used to split the threads.
     *
     * @param start first character of the subset to test
     * @param end last character of the subset to test
     * @param password byte array with original password
     */
    MD5CrackingThread(char start, char end, byte[] password){
        //TODO write initializacion
        
    }
    /**
     * Runs de brute-force algorithm for 4-symbol password
     *  where the 1st symbol range is split over through the threads.
     *
     *  Time complexity is exponential. in 1 thread 16s for 94^4 combinations
     */
    @Override
    public void run() {
        
        // First outer loop only runs from firs_cahr to last_char, a subset of the full UTF-8 chars
        outerloop:
        for(){ //partial range !!!
            for(){ //full range
                for(){ //full range
                    for(){ //full range
                        if( Arrays.equals(currentMD5, MD5_PWD) == true) {
                            System.out.println("FOUND: " + (char)c1 + (char)c2 + (char)c3 + (char)c4);
                            break outerloop; //exit ALL for loops
                        }
                    }
                }
            }
        }
    }
}
```


## Entrega

1. El codi funcionant, i ben escrit, polit, disseny descendent i ben comentat i documentat.

2. Respondre a les qüestions teòriques planejades. Ben escrites i amb bona expressió.

3. Demostra que el codi funciona

4. Pots augmentar i crackejar un password més llarg? Coincideix el temps d'execució teoric amb el real?

## Informació Adicional

[Password cracking](https://en.wikipedia.org/wiki/Password_cracking)