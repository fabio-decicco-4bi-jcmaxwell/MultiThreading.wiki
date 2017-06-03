<h1>filosofi a cena:</h1>
<h2>concetti imparati:</h2>
<h2>WAIT</h2>
Il metodo <b>WAIT</b> fa si che il thread scelto venga sospeso spostato dal monitor e successivamente aggiunto in attesa alla coda di un altro thread .Il thread però rimane in attesa fin quando non viene chiamato notify() o notifyAll(),
perciò dopo che i metodi vengono chiamati rimane uno spazio libero dando modo ad un thread di inserirsi.
Esempio nel codice :

public synchronized void aspettaFORCHETTE() { <br>
try { wait();  <br>
} catch (InterruptedException ex) {  <br>
Logger.getLogger(Tavola.class.getName()).log(Level.SEVERE, null, ex);  <br>
} 
} 


<h2>ENUM</h2>
 Enum è una variabile che acquisisce solamente un certo numero di dati e valori.

Esempio:

public enum Azione {  <br>
PENSA(0),  <br>
 vuolePRENDEREforchette(1),  <br>
 ASPETTAforchette (2),  <br>
 MANGIA (3),  <br>
 seNEandatoVIA (4);  <br>
 } 
<h2>NOTIFY e NOTIFYALL </h2>
Tutti e due i comandi richiamano  Thread in stato di  wait()  , avvisando che può rientrare per completare la sua azione, l'unica differenza è che <b>NOTIFYALL</b> richiama tutti i Thread in attesa mettendoli in coda, mentre <b>NOTIFY</b> prende un solo thread.<br>
<b>Esempio notify:</b> <br>
 public synchronized void NotifyThread() { <br>
notify(); <br>
} 
<br>
<b>Esempio notifyall:</b> <br>
public synchronized void posaFORCHETTE (int Sinistra) { <br>
int Destra = Sinistra + 1; <br>
if (Destra == posti) { <br>
Destra = 0; <br>
} <br>
forchetta[Sinistra] = true;<br> 
forchetta[Destra] = true; <br>
notifyAll(); <br>
} 
} 
