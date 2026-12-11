El conversor rural

Joc fet amb MakeCode Arcade per a l'activitat del conversor rural. Es pot jugar aquí: pauguimera.github.io/prova2

De què va

Al poble no hi ha botigues ni caixers, així que la gent fa trueque. El meu avi té un tros de bosc i fa servir la llenya com a moneda per comprar coses al mercat.

En el joc portes un pagès que es mou pel mapa amb les fletxes. Si et poses sobre l'arbre i prems A, guanyes 5 kg de llenya i l'arbre surt en un altre lloc. Quan en tens prou, vas a la botiga (dalt a l'esquerra), prems A i pots comprar.

Al mercat tries el producte, dius quanta quantitat en vols i el joc et diu quanta llenya costa. Si en tens prou, se't resta; si no, t'avisa. Amb l'opció 6 surts del joc.

Preus

Una gallina val 6 kg de llenya, una cabra 5 kg i un cavall 12 kg. Un kg i mig de patates costa 2 kg de llenya, i una dotzena d'ous, 3 kg. Per exemple, 3 gallines costen 18 kg. Els resultats s'arrodoneixen a dos decimals.

Errors que controla

El joc no deixa triar opcions del menú que no existeixen, com el 0, el 9 o el 2.5. Tampoc accepta quantitats de zero o negatives, ni animals o ous amb decimals (res de mitja gallina). Les patates sí que poden tenir decimals perquè van en kg. Si intentes comprar sense tenir prou llenya, t'avisa i et diu quant costa.

Com està fet el codi

Al principi (on start) es prepara el mapa, el pagès, la botiga, l'arbre, el comptador de llenya i la llista de preus. La funció on_a_pressed() decideix què fer quan prems A: tallar l'arbre, obrir el mercat o res. La funció obrir_mercat() és el menú principal, que demana una opció i comprova que sigui vàlida. Finalment, comprar(posicio) demana la quantitat, la comprova, calcula el cost i fa la compra.

La llista preus guarda quanta llenya val una unitat de cada producte, i el cost es calcula multiplicant la quantitat pel preu.
