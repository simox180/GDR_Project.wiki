# Idea del progetto

## Da dove nasce l’idea

L’ultima lanterna nasce dall’idea di realizzare un piccolo gioco
di ruolo narrativo ambientato nelle miniere di Moria, nell’universo
del Signore degli Anelli.

Ho scelto questa ambientazione per favorire la necessità di dover 
sopravvivere in un ambiente ostile ma allo stesso tempo intrigante,
affascinante e pieno di segreti, raccogliendo oggetti per curarsi,
armi e armature per proteggersi dai nemici.

L’obiettivo del progetto è applicare i concetti della programmazione
a oggetti a un gioco completo ma contenuto, separando le regole
di gioco dalla narrazione e dall’interfaccia grafica, favorendo estendibilità
e chiarezza del codice.

## L’avventura

Il protagonista riprende conoscenza sotto le macerie di Moria.
Per raggiungere l’uscita deve attraversare gallerie e sale in rovina,
raccogliere ciò che può essergli utile e affrontare nemici.

Il primo obbiettivo del viaggio è ritrovare il compagno ferito, con il quale
prosegue verso il ponte di Khazad-dûm, che rappresenta la via di uscita e 
la conclusione di questo viaggio fantasy pieno di ostacoli.

La storia è composta da dieci scene: sette principali e tre
secondarie.
Il percorso principale segue una progressione lineare,
mentre le deviazioni permettono di esplorare altri ambienti
e recuperare risorse, per affrontare meglio equipaggiati e 
preparati le scene successive.

## Esplorazione e scelte

Ogni scena presenta un’immagine, una descrizione e alcune scelte.
Il giocatore può scegliere tra tre diverse tipologie di scelte:

- `Navigazione`: raggiungere un’altra scena;
- `Raccolta`: raccogliere oggetti;
- `Combattimento`: avviare un combattimento con vari nemici.
- (Successivamente potranno essere aggiunte altre tipologie
  come dialoghi o enigmi decifrabili)

Le scelte disponibili sono interconnesse ed alcune richiedono eventi
specifici, come aver già vinto dei combattimenti, ma allo stesso tempo,
essendo una storia lineare, non è possibile tornare indietro nelle scene
principali.

Le scene secondarie sono facoltative, infatti dove previste, possono essere
visitate prima o dopo il combattimento della scena principale.

## Combattimenti e gestione delle risorse

Il gioco prevede tre combattimenti obbligatori a turni, i primi due
contro dei nemici minori di diversa tipologia e l'ultimo contro il boss finale.
Durante il proprio turno, il giocatore può attaccare un avversario
oppure difendersi per ridurre i danni ricevuti fino al turno successivo,
qualunque sia il numero di nemici.
(Sarà possibile anche aggiungere delle abilità, magari in base alla razza
dei combattenti stessi).

Anche i nemici possono attaccare o difendersi e questa scelta va in base
alla probabilità, che cambia in base alla loro salute mancante, in modo da
permettere un comportamento mutevole, senza svilupparne uno più complesso.

L’inventario contiene armi, armature e consumabili:

- `Arma`: aggiunge attacco al personaggio;
- `Armatura`: aggiunge difesa al personaggio;
- `Consumabile curativo`: recupero della salute.

È possibile cambiare equipaggiamento soltanto fuori dai combattimenti
come forma di preparazione e strategia.
I consumabili, invece, possono essere utilizzati solo durante il turno
del giocatore liberamente, avendo ben chiara la salute attuale.

Questa scelta rende importante la gestione delle scorte, perché
le risorse disponibili durante il viaggio sono limitate. Ancor di
più se non si esplorano le scene secondarie, create, per il momento,
appositamente per raccogliere ogni tipo di oggetto in preparazione 
dei combattimenti.

## Interfaccia e salvataggi

L’interfaccia JavaFX permette di leggere la narrazione, selezionare
le scelte, consultare l’inventario e gestire i combattimenti.
Immagini e musica accompagnano le diverse fasi del gioco
(Menù, Combattimento e Narrazione). Le stesse immagini sono state create
rispettando quanto possibile l'universo di LOTR. La musica, in egual modo,
è stata scelta con cura e adattata per favorire un coinvolgimento maggiore,
soprattutto per gli amanti della saga, che spero riconosceranno le tracce.

Musica selezionata:
1) `Menù` -> `Rivendell` (La Compagnia dell'Anello - Gran Burrone)
2) `Narrazione` -> `Khazad-dûm` (La Compagnia dell'Anello - Miniere di Moria)
3) `Combattimento` -> `Uruk-hai Theme` (La Compagnia dell'Anello - Isengard)

Il giocatore può salvare la partita quando è vivo e non si trova
in combattimento. Dal menu principale può poi riprenderla,
recuperando posizione, progressi, salute, inventario ed equipaggiamento.
Il salvataggio è uno strumento, se la partita viene chiusa senza usarlo,
i progressi andranno ovviamente persi. 

---

[Struttura del progetto](Struttura-del-progetto) · [Torna alla Home](Home-Project-Index)