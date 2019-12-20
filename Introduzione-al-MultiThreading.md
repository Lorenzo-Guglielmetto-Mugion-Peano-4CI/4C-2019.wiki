# **Esercitazioni  Creazione Thread**

1. **Creazione di due Thread**:
L'obiettivo è realizzare due classi che estendono la classe Thread, la classe Hi e la classe Hello.
Il metodo "run" di entrambe le classi stampano 10 volte, rispettivamente, "Hi" ed "Hello", ma quando vengono eseguiti i due thread nel main si può notare che le due parole vengono stampate casualmente e non in ordine; e non è detto che un thread termini la sua esecuzione prima dell'inizio dell'altro thread.

2. **Creazione di più Thread con una sola classe**:
L'obiettivo è realizzare una classe che estende la classe Thread, la classe Say. In questa classe si fa passare la variabile "cosaDire", in modo da creare oggetti sempre diversi. Nel main, infatti, si creano 3 oggetti che passano parole diverse, "HI", "Hello" e "Ciao". Questo esercizio mostra che si possono creare più thread con una sola classe.
Tuttavia, l'ordine e il tempo di esecuzione sono comunque indefiniti.