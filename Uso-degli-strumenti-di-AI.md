# Utilizzo degli strumenti AI

Per lo sviluppo di **L'ultima lanterna** ho utilizzato principalmente ChatGPT come 'Progetto' e la modalità Work principalmente per tre macro utilizzi.

- Prendere decisioni progettuali e definire il modo migliore di assegnare responsabilità sempre prima di scrivere il codice, quasi come progettare tramite UML.
- Debugging e analisi errori in tempo reale dopo la scrittura di ogni metodo (molto utile per evitare errori in casi specifici e soprattutto per inserire tutti i controlli dei parametri, in molti casi anche suggerimenti di utilizzo di librerie con funzioni più all'avanguardia).
- Suggerimenti di piccoli pezzi di codice per il layout grafico in JavaFX, soprattutto per l' FXML e il CSS, molto meccanici e non intuibili.

## 1. Progettazione e revisione del codice

L'AI è stata molto utile al fine di valutare alcune decisioni progettuali, confrontando soluzioni alternative e individuando possibili miglioramenti, molto spesso prima di iniziare a scrivere il codice stesso. Ciò ha evitato la scrittura "alla cieca", che normalmente viene effettuata tramite UML.

**Esempi principali:**

- Utilizzo di record e interfaccia `Scelta` anziché adottare il Command Pattern.

Inizialmente, sapendo che l'astrazione delle classi serve a condividere la forma e le interfacce a condividere invece comportamento, ho optato ad accomunare le scelte tramite una classe astratta, che mi avrebbe portato a implementare il comportamento all'interno delle scelte stesse. Dopo aver discusso questa soluzione, ho ritenuto invece fosse molto meglio non dare questa responsabilità a Scelta ma usare un pattern matching per differenziare il comportamento. All'interno di ogni tipo di scelta ho lasciato solo il dato necessario alla sua esecuzione, come l'id di una scena per la navigazione, l'id di un incontro o l'id di un oggetto, e la soluzione migliore per rappresentare dati è un record.

- Revisione del codice e aiuto alla progettazione secondo i principi SOLID.

L'utilizzo migliore dell'AI è stato poter avere un secondo parere durante la progettazione prima di scrivere il codice. Anche se tende a sovraingegnerizzare i programmi, utilizzarla mi ha spesso chiarito dubbi sull'assegnazione delle responsabilità, creando per esempio altre classi invece di appesantire quelle principali o per esempio creare interfacce o classi astratte per garantire l'estendibilità in modo più organizzato, senza esagerare creandole per ogni piccolo comportamento o classe.

- Individuazione di controlli e casi limite.

Dopo aver scritto un tot metodi, ho voluto sottoporli all'AI per accertarmi che non mancassero determinati controlli ed evitare comportamenti nascosti non desiderati e di dover ritornarci più tardi. Anche questo mi ha aiutato, in entrambe le direzioni, ovvero sia di non metterli, che di duplicarli non rispettando il principio DRY.

## 2. Apprendimento di nuovi concetti

Uno degli utilizzi più importanti è stato anche quello di fornire esempi di utilizzo di librerie e strumenti che non avevo mai usato, come per esempio le funzioni lambda, le CallBack e Gson.

**Esempi principali:**

- **Lambda e `Function<T, R>`:** creazione degli incontri tramite funzioni memorizzate in una mappa.
- **Callback, `Runnable` e `Consumer<T>`:** comunicazione tra controller senza introdurre dipendenze dirette.
- **Method reference:** utilizzo di espressioni come `this::mostraGioco`.
- **JavaFX:** funzionamento dei componenti grafici, degli eventi e dei controller FXML.

## 3. Supporto alla realizzazione della GUI

Questa è stata la parte in cui ho utilizzato maggiormente **ChatGPT Work**, sia per comprendere JavaFX sia per implementare alcune soluzioni grafiche che altrimenti mi avrebbero portato via moltissimo tempo e mi avrebbero costretto a studiare CSS e FXML.

**Esempi principali:**

- Confronto tra diverse idee per il layout del gioco.
- Organizzazione delle schermate attraverso FXML e CSS.
- Utilizzo di `StackPane`, `VBox`, `GridPane` e altri componenti.
- Gestione dei pannelli sovrapposti di inventario e combattimento.
- Aggiornamento dinamico delle scene narrative.

L'idea grafica era già chiara da quando ho iniziato a implementare la logica del gioco, ma non avendo mai usato JavaFX e i vari tipi di Node, l'AI ha avuto un utilità importante nello spiegarmi il ruolo di ogni Node e contenitore di Nodes, compreso la definizione dello stile in CSS, per quanto base, e come usare i bottoni per richiamare i metodi e associare i nodi con gli id dei campi annotati con @FXML.

## 4. Persistenza, test e debugging

Utile anche per approfondire alcune API Java e verificare il comportamento del progetto.

**Esempi principali:**

- Utilizzo di Gson e gestione dei file JSON.
- Separazione tra `Partita` e `StatoPartita`.
- Supporto alla realizzazione dei test JUnit tramite Codex.
- Analisi degli errori di Gradle e JavaFX.

---

[Idea del progetto](Idea-del-progetto) ·
[Struttura del progetto](Struttura-del-progetto) ·
[Torna alla Home](Home-Project-Index)