# Struttura del progetto

Il progetto è suddiviso in package che separano personaggi e oggetti,
combattimento, narrazione, configurazione, gestione dei file e
interfaccia grafica.

Questa organizzazione rispetta i principi SOLID e CLEAN CODE, favorendo estendibilità,
modifiche e leggibilità da parte di terzi.
Le classi Java si trovano nel package principale `it.unicam.cs.mpgc.rpg123058`
come specificato dai requisiti.

## Modello di Dominio

Contiene gli elementi fondamentali del gioco: personaggi, oggetti
e inventario.

La classe astratta `Personaggio` raccoglie le caratteristiche comuni,
come nome, salute, attacco e difesa di base, e le operazioni per ricevere
danni e recuperare salute.

Da questa derivano:

- `Giocatore`, che possiede inventario ed equipaggiamento;
- `Nemico`, che può lasciare un oggetto come bottino.

La classe astratta `Oggetto` rappresenta la base per gli oggetti:

- `Arma`: aumenta l’attacco;
- `Armatura`: aumenta la difesa;
- `Consumabile`: definisce le operazioni per verificare e applicare
  l’utilizzo di un consumabile;
- `ConsumabileCurativo`: realizza un consumabile che recupera salute.
- (Sarà possibile aggiungere diversi tipi di consumabili successivamente,
  per esempio che aumentano l'attacco o la difesa).

`Inventario` gestisce l’inserimento e la rimozione degli oggetti.
Le quantità sono rappresentate attraverso `VoceInventario`, che
associa un oggetto al numero di esemplari presenti.

Il giocatore dispone di uno slot per l’arma e uno per l’armatura.
Gli oggetti equipaggiati sono separati da quelli nell’inventario.

## Combattimento

La classe `Combattimento` coordina uno scontro tra il giocatore e
i nemici. Controlla la validità delle azioni, applica attacchi e difesa,
gestisce l’utilizzo dei consumabili e determina l’esito dello scontro.

L’enum `StatoCombattimento` distingue tre situazioni:

- `IN_CORSO`.
- `VITTORIA`.
- `SCONFITTA`.

Alcune responsabilità sono affidate a componenti separati,
ricevuti attraverso il costruttore (come una Dependency Injection
tramite costruttore, utilizzata soprattutto in JavaFX per i controller).

### CalcolatoreDanno

L’interfaccia `CalcolatoreDanno` definisce il calcolo del danno
tra attaccante e bersaglio, che per i nemici sarà ovviamente il
protagonista, invece nel turno del giocatore sarà possibile sceglierlo.

`CalcolatoreDannoBase` utilizza la differenza tra attacco e difesa,
impedendo che il risultato sia negativo. La riduzione dovuta
all’azione di difesa viene invece applicata da `Combattimento`.

### GestoreTurni

L’interfaccia `GestoreTurni` permette di ottenere il partecipante
corrente e avanzare al turno successivo.

`GestoreTurniSequenziale` segue l’ordine dei partecipanti,
saltando quelli sconfitti.
Con la possibilità di cambiare il sistema di turni successivamente, magari
in base alla velocità dei personaggi, che a sua volta potrà cambiare in base 
all'azione o effetto di oggetti per esempio.

### StrategiaNemico

L’interfaccia `StrategiaNemico` definisce come scegliere l’azione
di un nemico.

`StrategiaNemicoBase` sceglie con una probabilità specifica tra attacco e difesa,
modificandola in base alla salute residua.
Le azioni sono rappresentate dall’enum `AzioneNemico`.

Le interfacce permettono di introdurre formule di danno, ordini
dei turni e strategie differenti senza riscrivere la gestione
generale del combattimento.

## ModelloNarrativo

La classe `Partita` coordina il percorso del giocatore nella storia.
Conserva la scena corrente, gli eventi completati e l’eventuale
combattimento attivo.

Gestisce l’esecuzione delle scelte, delega le azioni di combattimento
e, alla vittoria, assegna il bottino e registra il completamento
dell’incontro.

Espone inoltre le operazioni utilizzate dall’interfaccia grafica
e permette di esportare lo stato necessario al salvataggio.

E' stata pensata e modificata nel corso della progettazione, in modo
tale da essere come un punto di accesso unico alla struttura interna del
gioco, proprio per rispettare i principi SOLID.

### Scelta

L’interfaccia `Scelta` rappresenta una scelta narrativa attraverso
un identificativo e un testo.

Questa scelta progettuale è stata ponderata attentamente, perchè invece
di usare una classe astratta per accomunare solamente id e testo, è stato
scelto un contratto (interfaccia), in modo tale da poter utilizzare i record,
che essendo già delle sotto-classi Java non posso essere estesi da classi
custom create da noi, e sono stati utilizzati come contenitori di informazioni,
sia comuni che specifiche.
L'altra opzione andava invece verso il design pattern Command, ma ho voluto lasciare
la responsabilità di eseguire le scelte a `Partita`.

Le tre tipologie di scelta:

- `SceltaNavigazione`: indica la scena da raggiungere;
- `SceltaRaccolta`: indica l’oggetto da raccogliere;
- `SceltaCombattimento`: indica l’incontro da avviare.

### Scena

`Scena` contiene identificativo, titolo, descrizione, percorso
dell’immagine e opzioni disponibili.

Il record `OpzioneScena` associa una scelta a due insiemi di eventi:

- eventi richiesti, che devono essere stati completati;
- eventi esclusi, che non devono essere stati completati.

Questo meccanismo permette, per esempio, di sbloccare un passaggio
dopo una vittoria o impedire di raccogliere più volte lo stesso oggetto.

## Configurazione

Questo package prepara gli elementi necessari per avviare
o ripristinare una partita.

- `CatalogoOggetti` associa gli identificativi agli oggetti disponibili.
- `CatalogoIncontri` associa gli identificativi alle funzioni che
  creano i combattimenti, generando nuovi nemici per ciascun incontro.
- `ConfigurazionePartita` crea il giocatore iniziale, carica le scene
  e collega cataloghi e componenti del combattimento.

`ConfigurazionePartita` gestisce anche la ricostruzione di una partita
salvata, ripristinando salute, inventario, equipaggiamento e progressi.

La configurazione è separata dalle regole di gioco, così la creazione
dei componenti rimane concentrata in un punto riconoscibile.

## Persistenza

Contiene `CaricatoreScene`, responsabile della lettura delle
definizioni narrative dai file JSON attraverso Gson (invece che Jackson,
per usare ciò che è stato spiegato a lezione).

Il caricatore interpreta i dati e costruisce `Scena`, `OpzioneScena`
e le diverse tipologie di scelta, verificando la struttura e
i campi previsti.

Le scene sono definite nei file, quindi testi, immagini associate
e collegamenti possono essere modificati senza riscrivere
le classi che gestiscono la narrazione.

## Salvataggio

Il salvataggio conserva lo stato della partita separatamente
dalla definizione del mondo.

Sono presenti due record:

- `StatoPartita`: versione del formato, scena corrente, eventi
  completati e stato del giocatore;
- `StatoGiocatore`: nome, salute, inventario con identificativi
  e quantità, identificativi degli equipaggiamenti.

`GestoreSalvataggi` legge e scrive questi dati in formato JSON
attraverso Gson. Non esegue azioni di gioco: la ricostruzione
della partita è affidata a `ConfigurazionePartita`.

La scrittura avviene prima su un file temporaneo, seguito da
uno spostamento atomico verso il file di salvataggio, in modo tale
da non perdere il salvataggio se ci fosse un errore di scrittura.

Non viene serializzata direttamente `Partita`, perché conterrebbe
molti dettagli inutili da salvare, come i cataloghi e le scene che 
fanno parte delle responsabilità di altre classi.

## GUI

Contiene l’interfaccia JavaFX e i controller delle schermate.

- `ApplicazioneFX`: avvia l’interfaccia e coordina il passaggio
  tra menu e partita.
- `MenuController`: gestisce nuova partita, caricamento e uscita.
- `GiocoController`: aggiorna la scena narrativa, presenta le
  scelte e coordina i pannelli di inventario e combattimento.
- `InventarioController`: mostra oggetti, quantità, proprietà
  ed equipaggiamento e gestisce i relativi pulsanti.
- `CombattimentoController`: presenta i partecipanti e le loro
  statistiche, gestisce i comandi del giocatore e avvia i turni
  dei nemici.

I controller traducono le interazioni dell’utente in chiamate
al modello e aggiornano la visualizzazione.

### GestoreMusicaFX

`GestoreMusica` gestisce la riproduzione e il cambio della musica
attraverso JavaFX MediaPlayer.

L’enum `Traccia` identifica le musiche del menu, della narrazione
e del combattimento.

## Risorse e test

La cartella `app/src/main/resources` contiene le risorse
utilizzate dall’applicazione:

- file JSON delle scene;
- immagini;
- file FXML che definiscono le schermate;
- fogli CSS per l’aspetto grafico;
- tracce musicali.

I test JUnit si trovano in `app/src/test/java` e verificano
il dominio, i combattimenti, la narrazione, il caricamento delle
scene e il salvataggio e ripristino delle partite.

La cartella `app/src/test/resources` contiene i file utilizzati
dai test, inclusi JSON preparati per verificare dati validi
e situazioni di errore (cioè le fixtures).

Gradle gestisce le dipendenze, la compilazione, l’esecuzione
dei test e l’avvio dell’applicazione.

---

[Idea del progetto](Idea-del-progetto) ·
[Uso degli strumenti di AI](Uso-degli-strumenti-di-AI) ·
[Torna alla Home](Home-Project-Index)