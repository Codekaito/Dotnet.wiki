Diventiamo pratici con Visual Studio Code
Visual Studio Code è un editor snello e adeguato a chiunque perché è di facile utilizzo e installabile su ogni piattaforma. All'avvio del programma troviamo una pagina di benvenuto che riepiloga:

le varie risorse utili per imparare a usarlo;

un elenco degli ultimi progetti aperti.

Per aprire un nuovo progetto, clicchiamo il menu File > Open Folder..., oppure premiamo i tasti Ctrl+K e subito dopo Ctrl+O (questo è quel che si chiama un "accordo"). Infine selezioniamo la directory principale del progetto ASP.NET Core, ovvero quella in cui si trova il file .csproj.

All'apertura di un qualsiasi file C#, se abbiamo già installato l'estensione C#, ci verrà proposto di creare la configurazione necessaria per avviare e debuggare l'applicazione con Visual Studio Code. Accettando, verrà creata una sottodirectory .vscode che contiene tutta la configurazione di build e avvio del progetto corrente. L'applicazione può essere così avviata in debug con il tasto F5.



La UI di Visual Studio Code
L'interfaccia grafica di Visual Studio Code si compone, sul lato sinistro, di una barra verticale con 5 bottoni per l'accesso ai seguenti pannelli:

Explorer: elenca tutta la gerarchia di file contenuti nella directory che abbiamo aperto;

Search: permette di cercare una stringa di testo in tutti i file, eventualmente usando le espressioni regolari;

Source Control: permette di vedere quali file sono stati modificati dall'ultimo commit e di compiere altre operazioni legate al sistema di controllo di versione che stiamo usando, come GIT, che vedremo molto presto;

Debug: contiene svariati riquadri che sono di supporto durante il debug dell'applcazione;

Extensions: da qui si installano le estensioni che aggiungono funzionalità e supporto ad altri linguaggi in Visual Studio Code.

Alcune estensioni potrebbero aggiungere nuovi bottoni alla barra verticale, e questa è una dimostrazione che l'intera interfaccia di Visual Studio Code è facilmente estendibile e personalizzabile in base a varie esigenze.



Richiamare rapidamente ogni funzionalità dell'editor
Visual Studio Code possiede una Command Palette, che consiste di una casella di testo polivalente che è richiamabile con varie scorciatoie da tastiera. In base alla scorciatoia usata, la Command Palette offre funzionalità diverse:

Con F1 si predispone alla ricerca ed esecuzione di uno dei comandi disponibili in Visual Studio Code. Alcuni di questi comandi sono anche richiamabili dai menu (ad esempio: impostazione del tema per cambiare i colori e lo stile dell'interfaccia);

Con Ctrl+P permette di cercare e aprire file in base al nome;

Con Ctrl+T si attiva la ricerca per simbolo in tutta l'applicazione. Un simbolo è un elemento nel codice sorgente che possiede un nome, come ad esempio una classe, un metodo, una proprietà, un campo privato, una costante, un'enumerazione, un'interfaccia e così via;

Con Ctrl+Shift+O si cerca tra i simboli locali, ovvero definiti nel file di codice C# attualmente aperto;

Con Ctrl+G si può saltare alla riga indicata del file attualmente aperto.



Navigare il codice
Per essere più produttivi e meno stanchi a fine giornata, è importante conoscere alcune scorciatoie da tastiera per navigare il codice più facilmente.

Con F12 saltiamo al file in cui è definito il simbolo su cui si trova il cursore;

Con Alt+F12 si visualizza la definizione del simbolo all'interno dei una finestrella popup (definita "peek" window);

Con Shift+F12 si visualizzano tutti i riferimenti al simbolo sui cui si trova il cursore, cioè tutti i punti in cui quel simbolo viene usato;

Con Alt+→ o Alt+← spostiamo il cursore avanti o indietro lungo tutte le posizioni in cui si era trovato. Quindi è un ottimo modo per spostarsi tra due o più file a cui stiamo lavorando.



Debuggare l'applicazione
Grazie all'uso di un debugger fornito con l'estensione C#, possiamo inserirci nel processo dotnet e interrompere la sua esecuzione in un punto preciso. Questo ci dà tutto il tempo per ispezionare il valore che hanno assunto le variabili in quel contesto e determinare se è quello atteso.

Con F5 avviamo l'applicazione in debug;

Con F9 aggiungiamo o rimuoviamo un punto di interruzione (breakpoint) in corrispondenza della riga in cui ci troviamo. I breakpoint possono essere impostati anche cliccando lo spazio bianco alla sinistra del numero di pagina;

Quando l'esecuzione si interrompe, premiamo F5 per riprenderla, oppure F10 per avanzare passo passo. Con F11 entriamo nella definiziona di un metodo;

Con Shift+F5 riavviamo l'applicazione dopo aver apportato una modifica al codice sorgente. Infatti, è necessario riavviare l'applicazione, almeno quando si usa Visual Studio Code.



Nel pannello Debug troviamo vari riquadri utili ad ispezionare lo stato dell'applicazione quando è ferma ad un breakpoint;

Variables elenca tutte le variabili in-scope, cioè accessibili nel contesto della riga di codice sui cui è si è fermata l'esecuzione;

Watch ci permette di aggiungere espressioni arbitrarie che verranno valutate al volo;

Call-stack mostra la gerarchia di chiamate (quale metodo ha chiamato il metodo che ha invocato il nostro metodo);

Breakpoints elenca tutti i breakpoint impostati nell'applicazione.

Imparare a usare bene il debugger è la chiave per scovare e risolvere i bug nella maniera più rapida possibile.