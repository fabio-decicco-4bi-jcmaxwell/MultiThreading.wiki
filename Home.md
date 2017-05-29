# Grazie a questo esercizio, svolgendolo ho imparato:
## 
* cos'è un Thread;
* come creare e dichiarare un Thread;
* come bloccare un {thread thread.interrupt()};
* come generare numeri casuali;
* notazione @Override;

# Cosa è un thread:
<h2>  * Un thread è un singolo flusso sequenziale di istruzioni all’interno di un programma.

* Si possono utilizzare più threads all’interno di un singolo programma; essi eseguiranno allo stesso tempo ma eseguono tasks differenti
<br>
* Alcuni si riferiscono ai threads come “processo leggero”, eseguito all’interno di un contesto di un programma completo; utilizza le risorse allocate per il programma e l’ambiente del programma, tuttavia , come un flusso di controllo sequenziale, un thread deve ritagliarsi alcune delle sue risorse all’interno del programma in esecuzione. Esso deve quindi avere il suo stack di esecuzione e un program counter.</h2>

# Come creare e dichiarare un thread:
<h2> 
<br>
 Un programma diventa multithreaded se il singolo thread costruisce e avvia un secondo thread di esecuzione; Ogni thread può attivare (start) un qualsiasi numero di Threads.

In Java i threads sono oggetti, e vi sono 2 modi per creare un thread:
<br>
Implementare l’interfaccia Runnable (e passare questo nel costruttore di un Thread),

Estendere java.lang.Thread (che implementa Runnable).
<br>
<b>oppure</b>
<br>
 implementare con Runnable, oggetto che può essere eseguito all’interno di un suo thread semplicemente fornendolo come argomento ad un costruttore della classe Thread.
Quando viene implementata l’interfaccia Runnable, si deve fornire il metodo run() (l’unico) per indicare il lavoro da svolgere; tale metodo solitamente ha natura privata, ma essendo parte di un’interfaccia è di fatto pubblico, e questo potrebbe non essere accettabile.</h2>

# Come bloccare un thread:

<h2>per far capire al programma che il thread dovrebbe essere interrotto ho usato thread.interrupt().
<br>
inoltre ho usato anche timeUnit.MILLISECONDS.sleep() che ferma temporanemente il thread.</h2>

# Generazione numeri casuali:

<h2> per eseguire la funzione che permettesse la generazione di numeri casuali ho importato java.util.Random</h2>


# Spiegazione @Override

<h2>serve per sovrascrivere un metodo già preso da una classe o implementato da un interfaccia</h2>

# synchronized
 <h2>un thread alla volta può eseguire il codice e modificare le variabili interne alla classe, grazie a ciò quindi non si creano collisioni.</h2>

# monitor
<h2>Il monitor nasce per gestire correttamente l'accesso alle risorse condivise senza disguidi.</h2>

![](https://github.com/fabio-decicco-4bi-jcmaxwell/MultiThreading/blob/master/Foto1.JPG)
<h2>i threads grazie a synchronized non vanno in conflitto</h2>

![](https://github.com/fabio-decicco-4bi-jcmaxwell/MultiThreading/blob/master/Foto2.JPG)
<h2>i threads senza il metodo synchronized vanno in conflitto e non riescono a calcolare il risultato </h2>
