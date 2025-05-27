**NOTA BENE:** Questa pagina non è ancora completa.

# Introduzione
Questo repository viene utilizzato per l'esame di **Laboratorio di Ingegneria del Software** del corso di laurea in Programmazione e Gestione dei Sistemi Informatici (anno 2023/2024).

Durante il corso, partendo dal primo commit di questo repository, installeremo il framework PHP Symfony, e costuiremo una piccola applicazione per consultare e inserire previsioni del tempo. Nel farlo vedremo quali sono i componenti di Symfony che si occupano delle varie funzionalità che utilizzeremo, li installeremo, li configureremo e li utilizzeremo per realizzare il sito. Mentre costruiremo l'applicazione, presteremo attenzione ai *design pattern* impiegati da Symfony e ne utilizzeremo alcuni anche noi, discutendo di volta in volta del loro scopo e funzionamento.

# Programma
Il programma tentativo del corso è il seguente. Potrebbe subire variazioni a seconda del tempo speso a lezione sui vari argomenti.

- Elementi di Docker (Dockerfile  e docker-compose.yml) e di configurazione di PHP (php.ini)
- Composer come strumento per la gestione di dipendenze e come autoloader.
- Struttura delle directory di un progetto basato su Symfony, file di configurazione e ambienti di esecuzione.
- Installazione e configurazione di **PHPStan** e **PHP-cs-fixer** per l'analisi statica il linting dei sorgenti.
- Pattern **Model-View-Controller**: I controller, le rotte, i parametri, il matching delle rotte.
- Pattern **Model-View-Controller**: La vista. Twig, ereditarietà e inclusione di template. Sintassi `{{ }}`, `{% %}`, `{# #}`, `if`, `for`. Traduzione e il filtro `trans`. Struttura tradizione a tre livelli per i template.
- Pattern **Model-View-Controller**: I modelli. Creazione di modelli come semplici oggetti PHP (POPO), proprietà obbligatorie e facoltative, metodo costruttore e istanziazione di entità "valide". Installazione e configurazione di **Doctrine**, aggiunta degli attributi Doctrine (`Entity`, `Table`, `Id`, `GeneratedValue`, `Column`) ai modelli. Relazioni dirette e inverse (attributi `OneToOne`, `OneToMany`, `ManyToOne`, `ManyToMany`, `JoinColumn`). Gestione delle migrazioni. Generazione di dati di prova con le fixture. Utilizzo dei **Value Object** per imporre la consistenza dei dati. Utilizzo del **Repository pattern** per l'astrazione dell'accesso al Database. Repository predefiniti e metodi magici. Repository personalizzati e `QueryBuilder` per la costruzione parametrica delle query. Paginazione. Utilizzo dell'`EntityManagerInterface` per la gestione delle entità, 
problema delle N+1 query.
- La console di Symfony: definizione di comandi, argomenti e opzioni, gestione di input e output.
- Ricezione di input dall'esterno: definizione di form e il **Composite** pattern. Vincoli e validatori, applicazioni delle regole di validazione. Il pattern **Data Transfer Object**.
- Principi **SOLID**, il container di iniezione delle dipendenze, definizione di servizi.
- Il testing del software: la piramide dei test. **PHPUnit** e i test unitari. Oggetti **test doubles** e mocking. Test di integrazione e funzionali. Gestione del database e delle dipendenze esterne.
- Autenticazione e autorizzazione: il firewall, i permessi e la gestione degli utenti.

# Struttura delle lezioni
Le lezioni sono di tipo laboratorio. Gli studenti sono incoraggiati ad utilizzare il loro computer per programmare insieme all'insegnante, installando pacchetti e scrivendo codice. Lavoreremo su questo repository, partendo da un primo commit fornito dall'insegnante contenente solo un ambiente di sviluppo composto da un container con PHP 8.3 + Apache e un database PostgreSQL.

I primi minuti di ogni lezione (tranne la prima, per ovvie ragioni), faremo un breve ripasso dei punti toccati la volta precedente: la partecipazione attiva degli studenti è incoraggiata da qualche domanda sugli argomenti della lezione precedente. In seguito, uno studente volontario (o involontario) presenterà il suo svolgimento degli eventuali esercizi lasciati durante la lezione precedente, o li svolgerà con l'aiuto dei suoi colleghi e dell'insegnante.

Al termine di ogni lezione, la branch master verrà aggiornata per permettere ad eventuali assenti di recuperare quanto fatto in aula.

# Modalità d'esame
L'esame consiste in un progetto individuale di un'applicazione simile a quella vista a lezione. A meno di evidenti irregolarità con la prova pratica, non sarà richiesta una prova orale in cui presentare il progetto.
Al termine della correzione, saranno pubblicati sul sito delle Segreterie On Line le valutazioni degli elaborati degli studenti promossi e potrà essere accettato o rifiutato l'esito dell'esame.

# Iscrizione all'esame
Le iscrizioni agli appelli d'esame iniziano e terminano rispettivamente circa 30 giorni e 7 giorni prima della data dell'esame indicata sul sito delle Segreterie On Line.
Ogni studente dovrà concordare con l'insegnante (subito prima o subito dopo l'iscrizione all'appello di esame) i dettagli del progetto da sviluppare e comunicare il proprio username github per consentire la predisposizione del repository dove caricare il codice. A meno di richieste specifiche dagli studenti, il progetto sarà un'applicazione simile a quella vista a lezione.

# Progetto d'esame
Il progetto d'esame deve essere nella forma di un repository git (su GitHub) completo di history dei commit. Non sarà ritenuta valida una cartella semplice o un repository con una history composta da una manciata di commit. Lo scopo di questa richiesta è solo di verificare che sia stato svolto lavoro nel corso del tempo, non preso un progetto da altrove e incollato in un repository git. Verrà valutato solo il codice attualmente presente nella `HEAD` della branch `master` (o `main`), codice rimosso o modificato nei commit precedenti non sarà considerato. Gli studenti potranno avviare il loro progetto a partire da un repository contenente un ambiente equivalente a quello che si è costruito a lezione, con tutti i pacchetti Composer già installati, messo a disposizione dall'insegnante al termine delle lezioni a [questo indirizzo](https://github.com/RBastianini/labingsoft-seed).

# Consegna del progetto
Una volta concordato il progetto e comunicato il proprio username github, verrà predisposto un repository privato su (opzionalmente a partire dal repository base fornito dall'insegnante, di cui al paragrafo precedente) e saranno assegnati permessi di scrittura all'username dello studente.
La data dell'appello così come mostrata sul sito delle Segreterie On Line sarà considerata la data entro la quale il progetto deve essere consegnato. Intorno alle 18:00 (ora di Roma) della data di appello, verranno rimossi i permessi di scrittura e quanto presente nel repository sarà considerato per la valutazione. Nel caso in cui il progetto non sia stato caricato in tempo, sarà possibile presentare lo stesso al successivo appello utile (previa iscrizione).

## Valutazione del progetto

### Preparazione dell'ambiente per la valutazione
Per poter procedere con la valutazione, il progetto sarà inizializzato con i seguenti passaggi:
1. Clone del repository;
2. Avvio dell'ambiente di sviluppo `make start`;
3. Esecuzione della shell nel container `make shell`;
4. Installazione delle dipendenze `composer install`;
5. Applicazione delle migrazioni `bin/console doctrine:migrations:migrate`;
6. Applicazione delle fixture `bin/console doctrine:fixtures:load`.
7. Esecuzione del browser su localhost:8080.

Nel caso fossero necessari passaggi diversi o aggiuntivi rispetto a quanto appena illustrato, gli studenti sono tenuti a indicarli dettagliatamente in un file `README.md` nella directory principale del proprio progetto.

### Linter e analisi statica
Il primo passaggio della valutazione dell'esame sarà la verifica automatica del codice tramite l'esecuzione di `PHPStan` e `PHP-cs-fixer`. Il repository "seed" contiene già questi due strumenti, configurati come visto a lezione.

È consentito apportare modifiche minori alla configurazione dei due strumenti (ad esempio disattivare le  **Yoda conditions** o modificare le regole di indentazione del codice), ma non è consentito disattivare il linting, cambiare l'insieme di regole con uno meno stringente, abbassare la severità di **PHPStan**, ignorare interi file o cartelle, o altre modifiche che riducano l'efficacia degli strumenti.

### Testing manuale
Il secondo passaggio consisterà nell'interagire con l'applicazione tramite browser, per verificare che la stessa risponda ai requisiti concordati, controllando che l'applicazione consenta di svolgere le azioni prestabilite (esempio: creazione di entità, modifica o rimozione di entità) e non consenta di svolgere invece azioni illegittime (esempio: è impossibile creare entità con determinate caratteristiche che la farebbero risultare invalida per i requisiti del progetto). Per quanto errori di validazione siano preferibili, quando possibile, è sufficiente che l'applicazione termini con un errore fatale, piuttosto che consentire azioni illegittime.

Allo scopo di eseguire agilmente la seconda fase di verifica, è necessario che l'applicazione sia visualizzabile correttamente su un browser moderno (Firefox o Chrome). La grafica dell'applicazione non sarà oggetto di valutazione, ma dovrà essere possibile accedere alle varie sezioni dell'applicazione tramite link presenti nelle varie pagine.

Durante questa fase, sarà utilizzato il profiler di Symfony per controllare la gestione del **N+1 Query problem**.

### Analisi del database
Verranno controllati i modelli, le migrazioni, e le fixtures. Sarà oggetto di valutazione:
- la consistenza della struttura dei nomi delle tabelle e delle colonne;
- la rispondenza della struttura e dei vincoli del database ai requisiti di funzionamento del progetto (vincoli di referenzialità, unicità).

Non sarà valutata la velocità di esecuzione delle query né la presenza, assenza o bontà degli indici.
Anche se sconsigliato in un ambiente di produzione, per l'esame non sarà considerato un errore l'utilizzo di colonne di tipo intero come identificativo per le entità.

### Analisi del sorgente
Verranno considerati:
- la suddivisione del codice in classi e metodi semplici e coesi, similmente a quanto visto a lezione;
- l'organizzazione delle classi nel namespace (e nel filesystem);
- la scrittura di codice testabile (utilizzo di dipendenze e di constructor injection);
- l'utilizzo di DTO e Form;
- la possibilità o impossibilità di creare entità e value object (se utilizzati) in stato invalido o di portarli in stato invalido dopo la creazione, tramite l'invocazione di metodi pubblici definiti sugli stessi;
- la struttura dei template twig (estensione ed eventuale suddivisione in parziali) e l'utilizzo del traduttore e di stringhe di traduzione;
- l'utlizzo di Entity Repository;
- l'impiego della paginazione, se necessaria.

Non sarà richiesto:
- di scrivere comandi da console;
- di gestire autenticazione o autorizzazione;
- che l'applicazione sia tradotta in più lingue.

È consentito, ma non dovrebbe essere necessario, scaricare altri pacchetti o bundle tramite composer, a meno che questi non forniscano interamente una funzionalità che sarebbe oggetto di esame (ad esempio, l'utilizzo di [EasyAdmin](https://github.com/EasyCorp/EasyAdminBundle) non è consentito in sede di esame). Se si è in dubbio, contattare l'insegnante.

La suddivisione del codice di gestione dei form in `Intent` (o `Command` o altro nome affine) e `IntentHandler` (o `CommandHandler` o altro nome affine), come vista a lezione, è facoltativa.

### Analisi dei test
Saranno eseguiti i test con `vendor/bin/phpunit` e saranno analizzati i loro sorgenti, prestando attenzione a:
- separazione dei test in cartelle a seconda del tipo (unitario, integrazione);
- presenza di un adeguato numero di test unitari e di integrazione;
  Come detto a lezione, non c'è una percentuale di test coverage "esatta" da raggiungere. Al solo fine di dare una misura per aiutare ad orientarsi, una coverage intorno al 50% sarà considerata sufficiente.
- assenza di test duplicati o ridondanti;
- chiarezza del nome dei metodi di test;
- utilizzo corretto dei mock e delle spie.

Non è richiesto scrivere test funzionali né test end-to-end. Non è richiesto scrivere test per modelli o Value Object, a meno che non abbiano codice "importante" (ad esempio per imporre e mantenere regole di dominio). Non è richiesto testare i controller.

### Commenti
Nel caso gli studenti lo ritengano necessario, perché hanno speso del tempo a ragionare su un certo passaggio, o perché sentono che l'implementazione sia sufficientemente intricata da richiederlo, o magari per giustificare una scelta implementativa, possono inserire commenti (in Italiano o Inglese) a corredo del codice.

# Comunicazioni con gli studenti
In aggiunta all'indirizzo email dove è possibile contattare insegnante, è presente un gruppo telegram dove vengono condivisi eventuali aggiornamenti sul calendario delle lezioni e degli esami, porzioni di codice e link a risorse utilizzate durante le lezioni.