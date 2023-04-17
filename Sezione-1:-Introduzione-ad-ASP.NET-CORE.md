Riepilogo della sezione
Un framework moderno
ASP.NET Core è un nuovo framework realizzato da Microsoft per costruire applicazioni web moderne e sfruttare tutto il potenziale di internet per offrire i nostri servizi e prodotti digitali.

Le caratteristiche pecualiari di ASP.NET Core sono:

È completamente gratuito e open-source;

È un nuovo framework ma è costruito con l'esperienza ventennale di Microsoft e arricchito grazie al feedback e ai contributi della community;

Consente facilmente di scrivere applicazioni conformi alla normative europee, come il GDPR e la normativa sui cookie;

È cloud-ready, cioè è costruito per rendere semplice la transizione da un server on-premise (situato in azienda) verso un servizio cloud, che può garantire migliore scalabilità e disponibilità;

La sua modularità lo rende un framework estremamente snello e performante. Siamo noi, in qualità di sviluppatori, a decidere in maniera puntuale come comporre la nostra applicazione, in modo da ottenere un valido compromesso tra prestazioni e funzionalità;

 Usa degli accorgimenti che ci permettono di costruire applicazioni sicure per default;

  Essendo multipiattaforma, possiamo programmare un'applicazione ASP.NET Core da Linux, macOS o Linux sfruttando un editor come Visual Studio Code.



Cosa possiamo fare con ASP.NET Core?
ASP.NET Core permette principalmente di realizzare due tipi di applicazioni web:

  Web UI: cioè siti web di consultazione e/o gestione dati che saranno accessibili da un browser. Queste comprendono le webapp altamente interattive e costruite con framework javascript come Angular e Vue.js. In questo caso gli utenti sono PERSONE;

 Web API: cioè servizi web REST che agevolano l'integrazione con altri sistemi esterni o che sono accedute da app mobile, sviluppate da noi o da terze parti. In questo caso gli utenti sono altre APPLICAZIONI.



Come iniziare
Per iniziare a costruire una nuova applicazione, dobbiamo scaricare .NET Core SDK che otteniamo dal seguente indirizzo: https://www.microsoft.com/net/download

.NET Core SDK è disponibile per tutte le principali piattaforme, per architetture x86, x86-64 e ARM32. Scrivendo un'applicazione una sola volta, possiamo farla funzionare senza modifiche su tutte le piattaforme supportate. Possiamo usarlo per costruire applicazioni console, IoT, e ovviamente web con ASP.NET Core.

Con .NET Core SDK vengono forniti:

 Il .NET Core Runtime che include tutti i componenti necessari ad eseguire applicazioni, gli oggetti e i tipi base, il gargabe collector, il JIT compiler e i binding specifici che gli consentono di dialogare a basso livello con la piattaforma in cui è installato;

 Gli strumenti di creazione e gestione di progetti, tutti accessibili da un unico comando dotnet.

.NET Core è disponibile anche nell'edizione Runtime che è priva degli strumenti di creazione e gestione ed è pensata per essere installata nel server in cui l'applicazione verrà resa disponibile a tutti i nostri utenti.

Varie versioni di .NET Core SDK possono essere installate senza nessun problema. Le varie versioni coesisteranno all'interno del sistema e in qualsiasi momento potremo scegliere di usare una qualsiasi delle versioni installate.

ASP.NET Core si programma in C#, che è il linguaggio che gode di un pieno supporto. Anche VB.NET e F# sono supportati, ma in maniera abbastanza limitata.

Creare ed eseguire la prima applicazione
Il comando dotnet è il punto di ingresso a tutte le funzionalità di gestione del progetto. Per creare una nuova applicazione, apriamo il prompt dei comandi (anche chiamato 'terminale' su Linux e macOS), creiamo una directory vuota, posizioniamoci in essa e infine eseguiamo:

dotnet new web

In questo modo verrà creata una nuova applicazione partendo da un template minimale. Per avviare l'applicazione eseguiamo:

dotnet run

L'applicazione verrà avviata su due indirizzi:

http://localhost:5000

https://localhost:5001

Copiamo uno dei due e incolliamolo nella barra degli indirizzi del nostro browser preferito per visualizzare l'output prodotto dall'applicazione.