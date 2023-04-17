Perché è necessario compilare il codice?
Un'applicazione ASP.NET Core si programma con un linguaggio come C#, che è un linguaggio "compilato". Vuol dire che prima di poter essere eseguito, il codice che abbiamo scritto sui file .cs deve attraversare una fase di compilazione che lo trasformerà in IL (Intermediate Language), che è un linguaggio byte code di livello più basso e perciò più vicino al codice eseguibile da una CPU. Questo processo di compilazione serve a far incontrare le esigenze degli sviluppatori, che vogliono lavorare con un linguaggio espressivo come C# e le esigenze delle macchine, che riescono a lavorare in maniera tanto più efficiente quanto più sono semplici le istruzioni da elaborare.

Un assembly .dll è portabile su una qualsiasi delle piattaforme supportate da .NET Core. Nel momento in cui viene eseguita l'applicazione, gli assembly sono caricati in memoria e, al bisogno, passano attraverso una nuova fase di compilazione ad opera del compiler JIT (Just-In-Time) che "traduce" in tempo reale le istruzioni dell'Intermediate Language in codice direttamente eseguibile dalla specifica CPU su cui viene eseguito.



La piattaforma di build
Con .NET Core SDK è fornita una piattaforma di build in cui si trova il componente MSBuild che orchestra la compilazione e la pubblicazione del progetto. È in grado di trattare file di diverso tipo:

I file di codice con estensione .cs vengono passati al compilatore di linguaggio C# chiamato Roslyn e l'Intermediate Language risultante è inserito all'interno di uno o più assembly, cioè file .dll che troveremo all'interno della directory bin;

Vengono prodotti anche dei file .json che indicano a .NET Core Runtime qual è la versione di .NET Core usata e da quali altre librerie l'applicazione ASP.NET Core dipende;

In fase di pubblicazione, vengono anche copiati dei file statici come il contenuto della directory wwwroot o il file web.config che agevola la messa in produzione alle spalle del webserver IIS che agirà da reverse proxy (su questo torneremo in futuro).



Per eseguire la compilazione abbiamo a disposizione vari comandi:

dotnet build esegue la compilazione ma non copia i file statici;

dotnet publish esegue sia la compilazione e copia anche i file statici. Questo è il comando da eseguire quando vogliamo preparare tutto il contenuto in una directory che poi andremo a copiare sul server di produzione via FTP o con altra tecnica;

dotnet run scatena implicitamente la build (se necessario), dato che è un requisito per poter eseguire l'applicazione.



Quando un'applicazione è stata compilata, possiamo eseguire il comando dotnet MyCourse.dll per avviarla, dove MyCourse.dll è il percorso dell'assembly che è stato creato a seguito della build. Questo è il comando da eseguire sul server di produzione, dato che lì abbiamo installato .NET Core Runtime, che NON contiene la piattaforma di build e quindi i comandi come dotnet build e dotnet run non funzionerebbero.



Personalizzare la build
Il file .csproj contiene le istruzioni per la piattaforma di build, che così potrà compilare correttamente il progetto. Alcune delle informazioni che riporta sono:

La cosiddetta project SDK che indica alla piattaforma di build come compilare un'applicazione ASP.NET Core, che ha peculiarità diverse da quelle di altri tipi di applicazione;

Il target framework, ovvero la specifica versione di .NET Core che intendiamo usare;

Un elenco di file statici da includere all'atto della pubblicazione, oppure di file di codice da escludere dalla compilazione;

Un elenco di riferimenti a pacchetti NuGet da cui la nostra applicazione dipende.



Il web host
La classe Program, contenuta nel file Program.cs, possiede il metodo Main che è anche detto l'entry point dell'applicazione perché è il primo ad essere invocato al suo avvio. Dal metodo Main viene preparato il web host che è l'insieme dei componenti essenziali che servono all'applicazione a relazionarsi con il mondo esterno. Ad esempio, uno di tali componenti è il web server Kestrel, che permette all'applicazione di ricevere richieste HTTP. I componenti del web host possono essere configurati o sostituiti a piacimento, in base alle specifiche esigenze dell'applicazione che dobbiamo realizzare.

Per la maggior parte degli scenari, la configurazione di default del web host è più che sufficiente. Tuttavia, se vogliamo sbirciare come viene costruito il web host di default, possiamo consultare il codice sorgente di ASP.NET Core nel suo repository GitHub. Ecco un link allo specifico punto in cui viene preparato:

https://github.com/aspnet/MetaPackages/blob/d417aacd7c0eff202f7860fe1e686aa5beeedad7/src/Microsoft.AspNetCore/WebHost.cs#L148

Si può notare che al suo interno vengono configurati:

Il web server Kestrel e l'integrazione con IIS;

La definizione delle fonti di configurazione (che vedremo in seguito);

Il logging su console;

Il service provider (che vedremo in seguito).



I middleware
La classe Startup, definita all'interno del file Startup.cs, viene anch'essa coinvolta durante la costruzione del web host. Questa classe possiede un metodo Configure da cui indichiamo quali middleware usare nell'applicazione.

I middleware sono componenti che offrono una propri funzionalità specifica e sono chiamati a gestire le richieste HTTP in ingresso. Sono disposti l'uno dopo l'altro in una serie ordinata che è anche chiamata "pipeline". Ogni middleware ha facoltà di:

Interagire con l'oggetto HttpContext che rappresenta il contesto di esecuzione corrente. Questo oggetto può essere usato dal middleware per leggere le informazioni passate con la richiesta, per aggiungervi informazioni arbitrarie o riscriverla del tutto;

Quando ha terminato il suo lavoro, il middleware può cedere la gestione della richiesta al middleware successivo, oppure impedire che questo avvenga. Quindi, non è detto che ogni richiesta venga gestita da tutti i middleware presenti nella serie;

Produrre una risposta per il client o riscrivere o integrare la risposta prodotta in precedenza da un altro middleware.

L'ordine in cui usiamo i middleware è importante: il primo middleware della serie sarà il primo a gestire la richiesta, ma anche l'ultimo a poter intervenire sulla risposta che viene inviata all'utente.

Ogni middleware offre una funzionalità specifica come ad esempio:

Intercettare gli errori (ad esempio invocando app.UseDeveloperExceptionPage());

Servire file statici (invocando app.UseStaticFiles());

Loggare le richieste;

Autenticare e autorizzare l'utente;

Fare routing o riscrivere l'url della richiesta;

Comprimere le risposte con l'algoritmo Gzip, in modo che richiedano meno banda;

Regolare l'accesso all'applicazione in base all'indirizzo IP di provenienza;

... e così via.

Come regola generale, possiamo dire che ogni funzionalità applicativa deve essere aggiunta con un middleware.



Contenuti statici e la directory wwwroot
Se vogliamo che l'applicazione sia in grado di fornire file statici, dovremo aggiungere l'apposito middleware invocando app.UseStaticFiles() dal metodo Configure della classe Startup. Ogni file statico, come un'immagine jpg, un foglio di stile .css o un file di codice .js, deve essere posizionato all'interno di wwwroot o di una delle sue sottodirectory. Infatti, qualsiasi cosa si trovi all'esterno di wwwroot non sarà visualizzabile nel browser o comunque scaricabile mediante richiesta web. Perciò ogni file riservato, come un database Sqlite o un file di log dovrà essere posto al di fuori di wwwroot.



Intercettare gli errori
Allo stesso modo, se vogliamo intercettare gli errori e visualizzarli in una pagina informativa, dovremo aggiungere anche in questo caso un apposito middleware con app.UseDeveloperExceptionPage(). Questo middleware è consigliato solo in ambiente di sviluppo, dato che divulga informazioni sul nostro codice sorgente. Per questo motivo, è importante aggiungerlo in maniera condizionale grazie a un if nel metodo Configure della classe Startup.

if(env.IsDevelopment())
{
  app.UseDeveloperExceptionPage();
}


Impostare il nome dell'ambiente nel file launchSettings.json
Il nome dell'ambiente può essere controllato dal file Properties/launchSettings.json che si trova nel progetto. Impostare opportunamente il nome dell'ambiente ci può permettere di configurare l'applicazione e i suoi middleware in maniera leggermente diversa per assecondare le varie esigenze. Il nome dell'ambiente può essere impostato arbitrariamente ma, di solito, quelli usati sono i seguenti:

Development lo usiamo mentre stiamo sviluppando l'applicazione sul nostro PC o Mac;

Staging lo usiamo durante una fase di test che si svolge subito prima di entrare in produzione. L'applicazione si trova su un server quanto più simile a quello di produzione, per verificare se funziona bene in condizioni diverse da quelle del PC in cui è stata sviluppata;

Production lo usiamo quando l'applicazione è in produzione e viene eseguita sul server, in modo che sia accessibile dai suoi utenti.

Impostare gli indirizzi di avvio dell'applicazione
Per default, un'applicazione ASP.NET Core è raggiungibile dagli indirizzi http://localhost:5000 e https://localhost:5001 ma possiamo ridefinire questi indirizzi dal file Properties/launchSettings.json.