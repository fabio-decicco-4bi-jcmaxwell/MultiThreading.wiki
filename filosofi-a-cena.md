<h1>filosofi a cena:</h1>
<h2>concetti imparati:</h2>
<h2>WAIT</h2>
Il metodo <b>WAIT</b> fa si che il thread scelto venga sospeso spostato dal monitor e successivamente aggiunto in attesa alla coda di un altro thread .Il thread però rimane in attesa fin quando un altro thread non chiama notify() o notifyAll(),
perciò dopo che i metodi vengono chiamati rimane uno spazio libero dando modo ad un altro thread di inserirsi.