# **Esercitazioni  Creazione Thread**

1. **Creazione di due Thread**:
L'obiettivo è realizzare due classi che estendono la classe Thread, la classe Hi e la classe Hello.
Il metodo "run" di entrambe le classi stampano 10 volte, rispettivamente, "Hi" ed "Hello", ma quando vengono eseguiti i due thread nel main si può notare che le due parole vengono stampate casualmente e non in ordine; e non è detto che un thread termini la sua esecuzione prima dell'inizio dell'altro thread.

2. **Creazione di più Thread con una sola classe**:
L'obiettivo è realizzare una classe che estende la classe Thread, la classe Say. In questa classe si fa passare la variabile "cosaDire", in modo da creare oggetti sempre diversi. Nel main, infatti, si creano 3 oggetti che passano parole diverse, "HI", "Hello" e "Ciao". Questo esercizio mostra che si possono creare più thread con una sola classe.
Tuttavia, l'ordine e il tempo di esecuzione sono comunque indefiniti.

3. **Conflitto tra thread**:
L'obiettivo è realizzare una classe (Inc1000) che estende la classe Thread e che incrementa una variabile  public static "count", quindi di classe, di un'unità per millisecondo, fino ad arrivare a 1000. Si avviano poi due thread di tipo Inc1000 nel main (TestInc1000) e si stampa il valore della variabile count (alla quale possiamo accedere, essendo di classe, tramite il comando nomeDellaClasse.nomeVariabile, quindi "Inc1000.count"). Ci si aspetta che il programma stampi 2000, ma in realtà stampa un valore pari a 0 (o quasi 0): questo perché il main stesso è un thread, che stamperà il risultato prima che gli altri due avviati possano terminare la loro esecuzione (visto che i thread sono indipendenti, il main non aspetta prima di stampare).
Per sopperire a questo problema si modifica il main aggiungendo, dopo aver avviato l'esecuzione dei due thread, il comando join (nomeThread.join). Questo permette ai thread di terminare la loro esecuzione prima che il main possa stampare il risultato. Tuttavia, tale risultato non sarà ancora 2000. Il problema è dato dal fatto che per incrementare una variabile statica il thread deve prelevare la variabile, cambiarne il valore e salvare tale modifica nella memoria; ma durante tale processo il secondo thread può entrare in esecuzione e non permettere al primo thread di terminare la propria azione. Questo causerà un incremento parziale della variabile.
Si modifica quindi ulteriormente il progetto, aggiungendo un metodo nella classe Inc1000 che verrà eseguito nel metodo run del thread e che incrementerà a parte la variabile count. Tale metodo, Inc1(), avrà la caratteristica di essere un metodo Static e Synchronized. La prima aggiunta fa diventare il metodo Inc1() di classe, così che entrambi i thread possano usare lo stesso metodo. La seconda caratteristica, invece, permette al metodo di terminare la propria esecuzione prima di poter passare all'altro thread.
Ora, il risultato della stampa di count sarà finalmente 2000.
