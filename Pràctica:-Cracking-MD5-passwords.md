# Pràctica: Brute-force atack

## Descripció

El mètode per craquejar passwords més senzill és l'anomenat **força bruta**.
Es tracta de provar **totes** les combinacions possibles amb l'esperança que la combinació cercada es trobi aviat.

La fortaleza del password es basa en 2 punts:
 * alt nombre de combinacions
 * temps que es tarda en calcular la versió encriptada
 
Sabem per experiència que es recomana que els passwords continguin
* lletres minúscules i majúscules
* algun numero
* algun simbol permès

Per què? per incrementar el nombre de combinacions.

Si només utilitzem caràcters en minúcules, el nombre total de combinacions seria per a un password de longitud *NN:


 26*..*26 *N* vegades,
 
per tant, $26^N$. Si N=8, tindriem 208.827.064.576 combinacions.
Però, i en qüestió de temps, quant es tardaria en comprovar totes les combinacions?
Doncs si cada combianció tardes, per exemple 1 s, implicaria que es tardaria **6.617** anys.

* si afegim lletres majúscules ... **1.695 milions** d'anys
* si afegim els 10 digits 0-9 ... **6.924 milions** d'anys

Com es pot veure les xifres son astronòmiques, intractables en escala humana.


És un exemple de creixment exponencial (*viral*).

Una de les maneres d'atacar aquest problema és la realització de càlculs en **paral·lel**, a poder ser, de forma **massiva**.
tot i això, la reducció de temps serà només *proporcional* al nombre de nodes (CPUs). (Nota: Els ordinadors quantics ja estant tractant aquest problema i resolent en temps humanament tractable)

Una implementació realística utilitzaria la **computació distribuïda** ja que fan falta milers de nodes.
Però, com a primera aproximació a la tècnica, utilitzarem *threads*.

En aquesta pràctica s'implementarà un programa utilitzant fils.


## Requeriments de la implementació

* Utilitzar un nombre fix de threads: 4.
* La funció d'encriptació/desencriptació és el MessageDigest amb algoritme "MD5".
* La distribució de la càrrega de treball entre threads es fa dividint la primera lletra del password.
   * per exemple: amb 4 threads, el 1r thread va de la a-f, el 2n thread de g-m , i així successivament.

## Informació

[Password cracking](https://en.wikipedia.org/wiki/Password_cracking)