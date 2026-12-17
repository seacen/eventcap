# Informativa sulla privacy di EventCap

Il presente documento è una traduzione della versione in lingua cinese. In caso di discordanza, prevale la versione in lingua cinese.

Ultimo aggiornamento: 16 dicembre 2026

Data di entrata in vigore: 16 dicembre 2026

**In sintesi:** EventCap non ci invia nulla. Non gestiamo alcun server per EventCap, e non ci sono account, statistiche di utilizzo né segnalazioni di arresti anomali. EventCap acquisisce l'audio solo dopo che lo hai avviato. L'audio dei relatori e il tuo glossario vanno direttamente dal computer in sala al tuo account Alibaba Cloud Model Studio; tutto il resto rimane sul computer. Il nostro sito web conta le visite, senza cookie (vedi l'articolo 6).

## 1. Chi siamo

EventCap è fornito da Seacen Zhao, sviluppatore individuale («noi»). La presente informativa riguarda l'app EventCap, lo strumento da riga di comando `eventcap` e la skill per agenti che li accompagna (congiuntamente, «EventCap») su Mac e Windows, nonché il sito web eventcap.seacen.dev.

## 2. Informazioni conservate sul tuo computer

EventCap conserva nella propria cartella dei dati (`~/Library/Application Support/EventCap/data/` su Mac, `%APPDATA%\EventCap\data\` su Windows): una registrazione di ogni sessione (puoi disattivare la registrazione prima di iniziare); i registri dei sottotitoli (testo originale, traduzioni, tempi, stato della connessione e consumi); i glossari, che possono contenere nomi di persone e i nomi dei colleghi che hanno confermato le traduzioni; i file del brand, i loghi e i font; le impostazioni; e l'indirizzo del tuo spazio di lavoro.

La tua chiave API viene cifrata dal sistema operativo (Portachiavi su Mac, DPAPI su Windows), e né la riga di comando né gli agenti possono leggerla. Le registrazioni e i registri non sono cifrati separatamente, pertanto imposta una password sul computer.

## 3. Informazioni inviate a Model Studio

Mentre i sottotitoli sono attivi, EventCap invia l'audio e il glossario tramite connessioni cifrate, direttamente dal computer in sala allo spazio di lavoro di Model Studio che hai inserito con la tua chiave API, e riceve il testo originale e le traduzioni. EventCap accetta solo indirizzi di Model Studio. Si connette inoltre una volta quando salvi una chiave API, per verificarla, e invia di nuovo la registrazione di una sessione quando traduci di nuovo quella sessione. EventCap non si connette a nient'altro.

Model Studio tratta queste informazioni in base al tuo contratto con Alibaba Cloud e all'informativa sulla privacy di Alibaba Cloud, e il consumo viene addebitato sul tuo account Model Studio. Noi non riceviamo queste informazioni e non possiamo accedervi. Il servizio di traduzione opera nella regione del tuo spazio di lavoro (ad esempio la regione di Pechino, nella Cina continentale); se il computer in sala si trova in un altro paese o territorio, l'audio e il glossario vengono trasferiti oltre confine.

## 4. Relatori e pubblico

**Prima dell'evento, informa i relatori che il loro intervento verrà registrato, tradotto nel cloud e mostrato sugli schermi in sala, e ottieni i consensi richiesti nel luogo in cui ti trovi** (vedi l'articolo 5 dei [Termini di utilizzo](./TERMS.it.md)).

EventCap usa esclusivamente l'audio di un microfono o di un'interfaccia audio, mai la videocamera. Per acquisire l'audio riprodotto da un Mac, macOS chiede l'autorizzazione «Registrazione schermo e audio di sistema»; EventCap la usa solo per l'audio e non registra lo schermo.

## 5. Altre terze parti

- **Microsoft Store:** la versione per Windows viene installata, aggiornata e concessa in licenza tramite Microsoft Store, secondo l'informativa sulla privacy di Microsoft.
- **GitHub:** quando scarichi EventCap da GitHub o dal nostro sito web, GitHub può registrare il tuo indirizzo IP secondo la propria informativa sulla privacy.
- **Agenti:** EventCap colloca la propria skill nelle cartelle delle skill degli agenti installati sul computer (ad esempio Claude Code o Codex). Quando usi EventCap tramite un agente, l'agente può leggere e modificare i tuoi glossari, i file del brand e i registri delle sessioni, e può inviarli al servizio di modelli che utilizza, secondo le condizioni del relativo fornitore.

## 6. Informazioni che riceviamo

Riceviamo informazioni solo quando:

- **Ci scrivi via email:** riceviamo il tuo indirizzo email e il tuo messaggio e li utilizziamo solo per risponderti.
- **Visiti il nostro sito web:** per capire come viene utilizzato il sito, contiamo le visite sul nostro server. Registriamo le pagine che visiti, il sito da cui provieni, i pulsanti di download su cui fai clic, nonché il tuo browser, dispositivo, lingua e posizione approssimativa. Le statistiche delle visite non utilizzano cookie né conservano il tuo indirizzo IP, e i browser che inviano il segnale Do Not Track (non tracciare) non vengono conteggiati. Il sito imposta un solo cookie, e solo quando cambi lingua, per ricordare la tua scelta; tale cookie non viene utilizzato per le statistiche.

Se nei tuoi confronti si applica la normativa dell'Unione europea o del Regno Unito in materia di protezione dei dati (GDPR), le nostre basi giuridiche sono le seguenti: rispondere alla tua email è necessario per dare seguito alla tua richiesta e risponde al nostro legittimo interesse a rispondere agli utenti; l'uso temporaneo del tuo indirizzo IP mentre il sito trasmette una pagina e la conservazione del cookie della lingua rispondono al nostro legittimo interesse a gestire il sito e a ricordare la lingua che hai scelto; il conteggio delle visite risponde al nostro legittimo interesse a capire come viene utilizzato il sito.

Non vendiamo, non affittiamo e non condividiamo le tue informazioni con nessuno.

## 7. Conservazione e cancellazione

Le registrazioni, i registri dei sottotitoli (che possono contenere nomi reali) e i glossari restano sul tuo computer finché non li elimini; EventCap non elimina mai nulla di propria iniziativa. Quando elimini una sessione in EventCap, la sua registrazione e i suoi registri dei sottotitoli vengono eliminati insieme e non possono essere recuperati. La rimozione dell'app EventCap non elimina la cartella dei dati né la chiave API memorizzata; per rimuovere tutto, vedi [Rimuovere EventCap e i suoi dati](https://eventcap.seacen.dev/docs/uninstall/). Le informazioni già inviate a Model Studio sono disciplinate dalle politiche di Alibaba Cloud. Le statistiche delle visite al sito web sono conservate sul nostro server per 25 mesi.

## 8. I tuoi diritti

Le tue informazioni in EventCap si trovano sul tuo computer, e puoi visualizzarle, copiarle, modificarle ed eliminarle in qualsiasi momento. Per le email che ci invii, puoi chiedere l'accesso, la rettifica o la cancellazione, e ti risponderemo entro 15 giorni lavorativi. Se nei tuoi confronti si applica la normativa dell'Unione europea o del Regno Unito in materia di protezione dei dati, hai inoltre il diritto di chiedere la limitazione del trattamento delle tue informazioni o di opporti a esso, di riceverle in un formato di uso comune e di proporre reclamo all'autorità per la protezione dei dati del luogo in cui vivi.

## 9. Minori

EventCap è realizzato per le organizzazioni che organizzano eventi e non è destinato ai minori di 14 anni.

## 10. Modifiche alla presente informativa

Pubblicheremo le versioni aggiornate sul nostro sito web con le relative date, e pubblicheremo le modifiche rilevanti almeno sette giorni prima della loro entrata in vigore. Prima che EventCap invii informazioni a una nuova destinazione, lo indicheremo nella presente informativa. Non ridurremo i diritti che ti spettano ai sensi della presente informativa senza il tuo consenso esplicito.

## 11. Contatti

- Email: mail@seacen.dev
- Sito web: [eventcap.seacen.dev](https://eventcap.seacen.dev)
