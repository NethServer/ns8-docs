---
title: Mail
---
# Mail

L'applicazione Mail è suddivisa in quattro parti principali:

- [Postfix](https://www.postfix.org), un server SMTP per inviare e ricevere messaggi di posta.
- [Dovecot](https://www.dovecot.org), un server IMAP e POP3 per leggere la posta elettronica, con il linguaggio Sieve per organizzarla.
- [Rspamd](https://rspamd.com), un filtro antispam, antivirus e blocco degli allegati.
- [ClamAV](http://www.clamav.net), un motore antivirus.

I vantaggi sono:

- completa autonomia nella gestione della posta elettronica
- evitare problemi dovuti al provider di connettività Internet
- possibilità di tracciare il percorso dei messaggi per individuare gli errori
- scansione antivirus e antispam ottimizzata

:::note

Software Center impedisce di installare più di un'applicazione Mail sullo stesso nodo. Tuttavia, altri pacchetti o applicazioni che occupano le stesse porte TCP — come Exim o Postfix installati dalla distribuzione Linux — possono comunque impedire l'avvio di Mail. Assicurati che nessun altro servizio stia usando le sue porte prima di installarla.

:::

Altre applicazioni possono integrarsi con Mail. Per esempio:

- [WebTop](webtop.md) groupware.
- [Roundcube](roundcube.md) client webmail.
- [Imapsync](imapsync.md) pianifica recuperi periodici o migra email da server IMAP esterni alle caselle di posta locali degli utenti.
- [Piler](piler.md) archivia qualsiasi messaggio inviato o ricevuto da Mail tramite il protocollo SMTP.

## Configurazione

Mail richiede almeno un [dominio utenti](../installation/user_domains.md) già configurato.

La prima procedura guidata di configurazione richiederà le seguenti informazioni:

- `Mail server hostname`: inserisci il nome del server di posta; deve essere lo stesso nome configurato nel tuo [record DNS MX](https://en.wikipedia.org/wiki/MX_record).
- `Primary mail domain`: inserisci il dominio di posta, come `nethserver.org`; potrai aggiungere altri domini in seguito.

Quindi seleziona il dominio utenti da collegare al server di posta. Verrà creato un indirizzo email per ogni utente del dominio selezionato.

## Domini {#email_domains}

Mail può gestire un numero illimitato di domini di posta, configurabili dalla pagina `Domains`.

:::note

L'eliminazione di un dominio non cancella alcuna email esistente; tutti i messaggi ricevuti in precedenza vengono conservati.

:::

Per aggiungere un nuovo dominio, fai clic sul pulsante **Create domain** e inserisci il nome del dominio, ad esempio `mymail.org`, nel campo `Name`.

Puoi definire gli indirizzi email del dominio ereditando nomi utenti e gruppi dal dominio utenti LDAP usando le seguenti opzioni:

- `Add user addresses from user domain`
- `Add group addresses from user domain`

Se l'opzione corrispondente è abilitata, i nomi di utenti e gruppi vengono trattati come indirizzi email validi. Nel raro caso in cui un utente e un gruppo abbiano lo stesso nome, i messaggi in ingresso indirizzati a quel nome vengono sempre consegnati ai membri del gruppo.

Analogamente, l'opzione `Add alias addresses from user domain` tratta l'attributo LDAP `mail` di ogni utente del dominio utenti come un indirizzo email valido per il dominio. A differenza delle due opzioni precedenti, questo flag non è legato a un singolo nome di utente o gruppo: se lo stesso valore di indirizzo è impostato nell'attributo `mail` di più utenti, i messaggi inviati a quell'indirizzo vengono recapitati a tutti loro.

Gli indirizzi email aggiuntivi per il dominio possono essere configurati anche come spiegato nella sezione [Indirizzi](#email_addresses). Quando un indirizzo corrisponde sia a una voce nella pagina `Addresses` sia a uno derivato da un nome di utente o gruppo, oppure dall'attributo LDAP `mail` di un utente, la voce esplicita nella pagina `Addresses` ha sempre la priorità — per i dettagli vedi [Priorità di risoluzione degli indirizzi](#email_addresses-priority).

Nella sezione `Advanced`, l'opzione `Accept unknown recipients` controlla come gestire i messaggi indirizzati a destinatari non definiti all'interno del dominio. Per impostazione predefinita, questi messaggi vengono rifiutati. In alcuni scenari, però, ad esempio durante la migrazione di un dominio di posta, può essere utile accettarli e recapitarli in modo silenzioso a una casella catch-all. Questo comportamento può essere abilitato attivando l'opzione `Accept unknown recipients`.

### Firma DKIM

DomainKeys Identified Mail ([DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail)) convalida l'identità dell'MTA mittente aggiungendo una firma crittografica alle intestazioni MIME del messaggio.

Nella pagina `Domains`, fai clic sul menu a tre punti della scheda del dominio e seleziona `Configure DKIM` per abilitare o disabilitare la firma DKIM dei messaggi. Per impostazione predefinita, la firma DKIM è abilitata per ogni dominio e il valore della chiave viene mostrato sia in formato grezzo sia nel formato "zone file" compatibile con Bind.

Le intestazioni della firma DKIM vengono aggiunte solo ai messaggi inviati tramite le porte TCP 587 (submission) e 465 (smtps) quando l'intestazione "From" corrisponde a uno dei domini configurati.

Perché DKIM funzioni correttamente, assicurati che il DNS pubblico sia configurato come segue, usando le istruzioni fornite dal tuo provider DNS:

1.  Aggiungi un record TXT con la chiave `default._domainKey` al tuo servizio DNS pubblico.
2.  Copia il testo della chiave fornito e incollalo nel campo dati (RDATA) del record DNS.

Per proteggerti ulteriormente dalla falsificazione del dominio di posta, valuta l'aggiunta di record DNS per [DMARC](https://en.wikipedia.org/wiki/DMARC) (Domain-based Message Authentication, Reporting, and Conformance) e [SPF](https://en.wikipedia.org/wiki/Sender_Policy_Framework) (Sender Policy Framework).

## Caselle di posta {#mail-mailboxes-settings}

L'elenco delle caselle di posta è mostrato nella pagina `Mailboxes`. Esistono due tipi di caselle di posta: utenti e pubbliche.

### Casella di posta utente

Ogni utente ha una casella di posta personale. Abilita l'opzione `Add user addresses from user domain` in [Domini](#email_domains) per rendere valido come indirizzo email, per il recapito dei messaggi, qualsiasi nome utente nel formato *\<username\>@\<domain\>*.

Per disabilitare una casella di posta, seleziona la voce `Disable` dal menu a tre punti della riga corrispondente. Per i suoi effetti vedi [Caselle di posta disabilitate](#mail-disabled-mailboxes).

Fai clic sulla voce `Edit` del menu a tre punti per configurare le seguenti opzioni:

- `Forward messages`: inoltra i messaggi ad altri indirizzi email (vedi sotto)
- `Custom mailbox quota`: sostituisce la quota configurata nelle [Impostazioni](#mail_settings-section)
- `Custom spam retention`: sostituisce la retention configurata nelle [Impostazioni](#mail_settings-section)

Dopo aver abilitato l'interruttore `Forward messages`, i messaggi non vengono recapitati nella casella di posta dell'utente. Vengono invece inviati agli indirizzi elencati in `Forward addresses`. Questo elenco può includere utenti e gruppi locali, oltre a indirizzi esterni. Se vuoi comunque mantenere una copia locale, abilita `Keep a copy of messages on this server`.

Mail riscrive l'indirizzo del mittente nella busta SMTP di qualsiasi messaggio il cui dominio del mittente non sia uno dei domini locali di Mail, applicando una trasformazione Sender Rewriting Scheme (SRS) nella forma `SRS0=...@<local-domain>`. Questo avviene indipendentemente dal fatto che il messaggio venga poi effettivamente inoltrato, ed evita che i messaggi inoltrati vengano respinti dai controlli sulla sender policy (SPF) del destinatario.

Questa riscrittura cambia solo il mittente nascosto della busta, mai gli intestatari visibili `From`, `Subject` o il corpo del messaggio, quindi in genere è invisibile agli utenti e la firma DKIM resta valida. Vale comunque la pena conoscerlo in alcuni casi particolari, per esempio se il messaggio viene anche archiviato tramite [Piler](piler.md), oppure se una regola Sieve filtra in base al mittente della busta anziché all'intestazione `From`.

Se in seguito arriva un messaggio di bounce o una notifica di stato di consegna (DSN) indirizzata all'indirizzo riscritto, Mail la verifica e la traduce nuovamente nel mittente originale, in modo che gli errori di consegna raggiungano il mittente originale.

Se è configurata una [regola di relay predefinita](#relay-rules-section) (uno smarthost), questa riscrittura viene invece saltata automaticamente: un'installazione che inoltra tutta la posta in uscita attraverso un altro server tipicamente non è un vero server di posta pubblico con consegna diretta, e il mittente riscritto verrebbe altrimenti respinto dallo smarthost stesso.

### Caselle di posta disabilitate {#mail-disabled-mailboxes}

Disabilita la casella di posta degli account utente che non hanno bisogno della posta, come gli account di dispositivi e servizi. Una casella di posta disabilitata non riceve messaggi, e il suo utente non può accedervi:

- I messaggi inviati all'indirizzo del suo nome utente, o all'indirizzo nel suo attributo LDAP `mail`, sono gestiti come messaggi a un indirizzo che non esiste: vengono rifiutati, o recapitati alla casella catch-all del dominio se `Accept unknown recipients` è abilitato (vedi [Domini](#email_domains)).
- Gli indirizzi dei gruppi la escludono. Un gruppo i cui membri hanno tutti la casella di posta disabilitata è gestito come un indirizzo che non esiste.
- Un indirizzo della pagina [Indirizzi](#email_addresses) o un catch-all può ancora averla tra le sue destinazioni: le altre destinazioni ricevono il messaggio, mentre la copia per la casella disabilitata viene scartata, senza avvisare il mittente.
- Le sue impostazioni di `Forward messages` sono ignorate.
- Il suo utente non può accedere con IMAP, POP3 o SMTP. Gli [utenti master](#mail-master-users-settings) possono ancora accedere al suo contenuto.

Il contenuto della casella di posta viene mantenuto. Per abilitare di nuovo la casella di posta, seleziona la voce `Enable` dal menu a tre punti: come per la disabilitazione, la modifica si applica subito.

Una casella di posta disabilitata non equivale a un account utente disabilitato. Per bloccare l'accesso di una persona che lascia l'organizzazione, disabilita invece il suo account nel dominio utente (vedi [Utenti e gruppi](../installation/user_domains.md#user_groups-section)): la sua casella di posta continua a ricevere i messaggi e ad applicare le impostazioni di inoltro, così un amministratore può accedervi o inoltrarli.

### Casella di posta pubblica

Le caselle di posta pubbliche possono essere condivise tra gruppi di utenti. Il pulsante **Create public mailbox** consente di creare una nuova casella di posta pubblica e definire uno o più gruppi e utenti proprietari. Le caselle di posta pubbliche possono essere create anche da qualsiasi client IMAP che supporti l'estensione del protocollo IMAP ACL (RFC 4314).

Quando viene creata una nuova casella di posta pubblica, il server di posta aggiunge automaticamente un nuovo indirizzo wildcard valido per tutti i domini di posta esistenti, a meno che il nome della casella contenga spazi o altri caratteri non validi in un indirizzo.

La casella di posta pubblica `postmaster` viene creata automaticamente. Per impostazione predefinita riceve la posta inviata all'indirizzo `postmaster` di ogni dominio di posta. Riceve anche gli avvisi del server di posta stesso sui messaggi che non è stato possibile consegnare per problemi di risorse o software, come un disco pieno o un dominio utenti non raggiungibile.

:::warning
Gli avvisi del server di posta possono contenere dati riservati della sessione SMTP fallita. Concedi l'accesso alla casella di posta pubblica `postmaster` solo agli amministratori.
:::

### Ripristinare una cartella della casella di posta da un backup {#mailbox-selective-restore}

Se l'applicazione ha una o più destinazioni di backup configurate e almeno un backup è già stato eseguito, puoi cercare e ripristinare una cartella della casella di posta da una precedente istantanea di backup di una specifica casella utente o pubblica.

:::warning

La procedura non calcola lo spazio su disco richiesto per il ripristino. Assicurati che ci sia spazio su disco sufficiente prima di procedere.

:::

1.  Vai all'applicazione Mail e apri la pagina Mailboxes. Scegli la scheda `User mailboxes` oppure `Public mailboxes` per visualizzare l'elenco delle caselle di posta. Dal menu a tre punti della casella desiderata, seleziona `Restore folder`.

2.  Seleziona la destinazione di backup da cui ripristinare la cartella. Il caricamento delle destinazioni remote può richiedere un po' di tempo.

3.  Scegli la data dell'istantanea di backup da ripristinare. Le istantanee sono elencate dalla più recente alla più vecchia.

4.  Seleziona una cartella dall'elenco oppure inizia a digitare il nome per filtrare la lista.

    Premi **Restore** per avviare il processo di ripristino.

La cartella selezionata verrà ripristinata in una sottocartella della casella di posta chiamata "Restored folder". Se la sottocartella esiste già, verrà rimossa prima del ripristino.

Se la quota della casella di posta viene superata durante il processo di ripristino, verrà impostata su illimitata.

## Indirizzi {#email_addresses}

Puoi creare un numero illimitato di indirizzi email dalla pagina `Addresses`, con una priorità più alta rispetto agli indirizzi email ereditati implicitamente dalla configurazione dei [Domini](#email_domains).

Ogni indirizzo email è associato a una o più destinazioni. Una destinazione può essere di uno dei seguenti tipi:

- casella di posta utente
- casella di posta pubblica
- indirizzo email esterno

Un indirizzo email può essere specifico per un dominio di posta oppure generico per tutti i domini di posta configurati. In quest'ultimo caso, lo chiamiamo "indirizzo wildcard". Per esempio:

- Sono configurati due domini, *mydomain.net* e *example.com*
- Un indirizzo email specifico *goofy* per il dominio *example.com* corrisponde a *goofy@example.com*.
- Un indirizzo email wildcard *info* è associato a tutti i domini: equivale sia a *info@mydomain.net* sia a *info@example.com*.

A volte un'azienda vieta le comunicazioni dall'esterno dell'organizzazione usando indirizzi email personali. Per cambiare la *visibilità* di un indirizzo, fai clic sul menu a tre punti e seleziona l'azione rapida `Set as internal`, oppure seleziona `Edit` e abilita la casella `Internal` nella sezione `Advanced`.

Quando un indirizzo è *internal*, non può ricevere messaggi dall'esterno, ma può comunque essere usato come indirizzo del mittente per i messaggi in uscita, anche verso destinatari esterni. Un indirizzo *internal* può comunque ricevere messaggi da altri utenti autenticati del sistema, e da [indirizzi IP fidati](#mail-relay-settings).

Un indirizzo derivato dall'attributo LDAP `mail` di un utente non ha alcun controllo *internal*. Per esempio, supponi che il dominio `example.com` abbia abilitato `Add alias addresses from user domain`, e che l'attributo `mail` dell'utente `mrossi` sia impostato su `sales@example.com`: questo indirizzo accetta sempre messaggi dall'esterno, senza alcun modo per limitarlo. Per renderlo internal, crea in questa pagina un indirizzo esplicito `sales` per il dominio `example.com`, con `mrossi` come destinazione, e abilita su di esso la casella `Internal`: questa voce esplicita ha la priorità su quella derivata da LDAP sia per la consegna sia per il controllo *internal*.

### Priorità di risoluzione degli indirizzi {#email_addresses-priority}

Un indirizzo email può essere definito in più modi contemporaneamente: come voce esplicita in questa pagina (specifica per un dominio, oppure wildcard valida per tutti i domini), oppure derivato implicitamente da una delle opzioni di [Domini](#email_domains) che ereditano i nomi dal dominio utenti — `Add user addresses from user domain`, `Add group addresses from user domain` e `Add alias addresses from user domain` (che trasforma l'attributo LDAP `mail` di un utente in un indirizzo). Quando lo stesso valore di indirizzo proviene da più di una di queste fonti, tutte le voci corrispondenti vengono elencate in questa pagina come righe separate, ma solo una di esse viene effettivamente usata per recapitare un messaggio, secondo il seguente ordine di priorità, dal più alto al più basso:

1.  Un indirizzo specifico per dominio, come configurato in questa pagina.
2.  Un indirizzo wildcard, come configurato in questa pagina.
3.  Un indirizzo di gruppo, derivato dal flag `Add group addresses from user domain`.
4.  Un indirizzo utente, derivato dal flag `Add user addresses from user domain`.
5.  Un indirizzo derivato dall'attributo LDAP `mail` di un utente, tramite il flag `Add alias addresses from user domain`.

Solo le destinazioni della voce con priorità più alta ricevono effettivamente il messaggio; le voci con lo stesso indirizzo ma priorità inferiore vengono ignorate ai fini della consegna, anche se restano visibili in questa pagina.

Il controllo *internal* viene valutato indipendentemente da questo ordine di priorità: viene verificato direttamente sull'indirizzo del destinatario in arrivo, prima che venga risolto nelle destinazioni effettive, quindi non segue necessariamente la voce che alla fine consegna il messaggio.

## Filtro {#email_filter}

Tutti i messaggi email in transito sono sottoposti a un elenco di controlli che rientrano in due categorie principali, descritte nelle sezioni seguenti:

- Antivirus
- Antispam

Le [regole di bypass](#bypass-rules) possono escludere i messaggi da entrambi i tipi di controllo.

Vai alla pagina `Filter` per modificarne le impostazioni.

### Antivirus {#anti-virus}

Il componente antivirus ClamAV individua i messaggi email che contengono virus. I messaggi infetti vengono scartati. I messaggi che corrispondono a una [regola di bypass](#bypass-rules) non vengono analizzati. Il database delle firme dei virus viene controllato ogni ora per gli aggiornamenti.

Il database predefinito delle firme ufficiali di ClamAV è normalmente disabilitato perché consuma molta memoria. Se vuoi usarlo, seleziona la casella `Enable ClamAV official signatures`.

Le firme non ufficiali di ClamAV sono invece sempre attive. Puoi scegliere il livello di valutazione delle firme tra *Low*, *Medium* e *High*. Tieni presente che livelli più alti possono portare a falsi positivi indesiderati e quindi bloccare anche messaggi legittimi.

Gli aggiornamenti delle firme vengono scaricati da siti di terze parti che distribuiscono firme per ClamAV; vedi [Connessioni in uscita di Mail](#mail-outbound-connections).

### Antispam {#antispam-section}

Il componente antispam Rspamd analizza le email rilevando e classificando i [messaggi spam](https://en.wikipedia.org/wiki/Spamming) usando criteri euristici, regole predefinite e valutazioni statistiche del contenuto dei messaggi.

Il filtro può anche controllare se il server mittente è elencato in una o più block list basate su DNS (o [DNSBL](https://en.wikipedia.org/wiki/Domain_Name_System_blocklist)). A ogni regola è associato un punteggio. Il controllo genera query DNS in uscita verso server DNS di terze parti; vedi [Connessioni in uscita di Mail](#mail-outbound-connections).

Rspamd non usa i server DNS configurati sul nodo. Invia le sue query DNS a un resolver ricorsivo Unbound locale, che risolve ogni nome percorrendo la gerarchia DNS, dai root server fino ai server autorevoli della zona. Anche altri controlli si basano sul DNS, come la ricerca dei record MX del dominio mittente.

:::warning

Per un corretto filtraggio dello spam, altri dispositivi di rete, come i firewall, non devono bloccare né redirigere le query DNS in uscita del resolver Unbound. Se le ricerche DNS falliscono, i risultati dei controlli basati sul DNS sono errati. Per esempio, Rspamd aggiunge il simbolo `MX_MISSING` quando la ricerca MX del dominio mittente fallisce, anche se il dominio ha record MX validi, e alza il punteggio di spam di messaggi legittimi.

:::

I filtri statistici (o [bayesiani](https://en.wikipedia.org/wiki/Naive_Bayes_spam_filtering)) sono regole speciali che evolvono e si adattano rapidamente analizzando i messaggi contrassegnati come **spam** o **ham**.

Il punteggio spam totale raccolto al termine dell'analisi consente al server di decidere cosa fare con un messaggio.

Le soglie del punteggio spam possono essere configurate nella sezione `Antispam` della pagina `Filter`.

- `Spam flag threshold` determina il valore di punteggio oltre il quale un messaggio viene contrassegnato come spam. Quando un messaggio ha il flag spam attivo, l'azione di consegna conseguente dipende dalle impostazioni generali delle [caselle di posta](#mail-mailboxes-settings).
- `Deny message spam threshold` regola invece il punteggio considerato troppo alto per accettare un messaggio. Se il punteggio supera questo valore, il filtro rifiuta completamente il messaggio.
- Nella sezione `Advanced` è possibile abilitare `Greylist threshold`. Quando il punteggio del messaggio supera questo limite, il filtro chiede al mittente di ritentare la consegna più tardi. Il metodo antispam *Greylist* presuppone che gli spammer non gradiscano i nuovi tentativi di consegna. È disabilitato per impostazione predefinita perché introduce ritardi di consegna anche per i mittenti legittimi.

Per visualizzare i dettagli dei messaggi, accedere alle impostazioni avanzate o controllare l'attività recente di Rspamd, consulta [Interfaccia web di Rspamd](#rspamd-web-interface).

I filtri statistici bayesiani possono poi essere addestrati con qualsiasi client IMAP semplicemente spostando un messaggio dentro e fuori dalla cartella Junk. Come prerequisito, la cartella Junk deve essere abilitata, come spiegato in [Caselle di posta](#mail-mailboxes-settings).

- Spostando un messaggio nella cartella Junk, i filtri imparano che è spam e assegneranno un punteggio più alto a messaggi simili.
- Al contrario, togliendo un messaggio da Junk, i filtri imparano che è ham: la volta successiva verrà assegnato un punteggio più basso.

Tutti gli utenti possono addestrare i filtri usando questa tecnica.

:::note

È buona abitudine controllare spesso la cartella Junk per non perdere email riconosciute erroneamente come spam.

:::

L'addestramento del filtro bayesiano si applica a tutti gli utenti del sistema, non solo all'utente che ha contrassegnato un'email come spam o ham.

È importante capire come funzionano davvero i test bayesiani:

- Non contrassegnano automaticamente i messaggi come spam se contengono un determinato oggetto o indirizzo del mittente. Raccolgono solo caratteristiche specifiche del messaggio.

- Un messaggio può essere contrassegnato una sola volta. Se lo stesso messaggio viene contrassegnato più volte, non cambia nulla perché i test dinamici sono già stati addestrati da quel messaggio.

- Il filtro bayesiano **non è attivo finché non ha ricevuto informazioni sufficienti. Questo include un minimo di 200 spam E 200 ham (falsi positivi).**

  Man mano che il sistema riceve queste informazioni, l'avanzamento dell'addestramento del filtro bayesiano può essere monitorato dall'interfaccia web di Rspamd.

### Regole di bypass {#bypass-rules}

Le regole di bypass sono una soluzione temporanea per casi eccezionali, per ricevere messaggi che altrimenti il filtro rifiuterebbe, per esempio perché il server di posta del mittente è configurato in modo errato. Un messaggio che corrisponde a una regola di bypass salta sia i controlli antivirus sia quelli antispam.

Se una regola di bypass serve a lungo, è il sintomo che c'è qualcos'altro da correggere, per esempio i record SPF, DKIM o DMARC del mittente, oppure le soglie antispam. Rimuovi ogni regola appena il problema è risolto.

Apri la pagina `Bypass rules` dalla pagina `Filter` per definire un insieme di regole basate sui seguenti criteri:

- indirizzo IP o rete del mittente (formato CIDR)
- indirizzo email completo del mittente
- dominio email del mittente (corrispondenza esatta)
- indirizzo email completo del destinatario
- dominio email del destinatario (corrispondenza esatta)

:::warning

Un messaggio che corrisponde a una regola di bypass viene consegnato anche se contiene un virus. Usa le regole di bypass con moderazione, solo temporaneamente e solo in casi eccezionali.

:::

Le regole basate su indirizzo e dominio del mittente corrispondono sia all'*envelope sender address* sia all'indirizzo nell'intestazione "From" del messaggio. I due indirizzi sono diversi, per esempio, quando un servizio di newsletter o una mailing list invia un messaggio per conto del mittente. Le regole del destinatario corrispondono agli indirizzi dei destinatari della busta SMTP.

Entrambi gli indirizzi del mittente sono facili da falsificare: chiunque può inviare un messaggio che sembra provenire da un mittente presente in una regola di bypass. Aggiungi solo mittenti di cui ti fidi, e preferisci gli indirizzi email completi ai domini interi. Non aggiungere mai i tuoi domini di posta, né i domini dei provider email pubblici.

Per trovare l'envelope sender address di un messaggio, o per verificare quale regola gli è stata applicata (simboli che iniziano con `BYPASS_`), consulta la scheda **History** dell'[interfaccia web di Rspamd](#rspamd-web-interface).

### Interfaccia web di Rspamd {#rspamd-web-interface}

L'interfaccia web di Rspamd può essere aperta facendo clic sul pulsante **Open Rspamd** nell'angolo in alto a destra della pagina Filter oppure visitando `https://<yourIP>/rspamd` o `https://<yourFQDN>/rspamd`. Per accedere ti serviranno le credenziali di cluster-admin.

Fornisce accesso alle configurazioni avanzate e a una panoramica di Rspamd, per esempio alla scheda **Scan/Learn** per addestrare Rspamd oppure alla scheda **History** per visualizzare e analizzare le email in ingresso.

La scheda **Configuration** contiene degli elenchi nella parte inferiore. Qui puoi configurare il rifiuto delle email.

Per rifiutare email da specifici indirizzi email mittenti, devi configurare l'elenco `/var/lib/rspamd/block_sender.map`, per esempio aggiungendo `user@domain.tld`.

Per rifiutare email in base al dominio, aggiungi per esempio `domain.tld` all'elenco `/var/lib/rspamd/block_sender_domain.map`.

Per rifiutare email in base al dominio di primo livello o al suffisso del dominio, puoi aggiungere `.tld` oppure `.domain.tld` all'elenco `/var/lib/rspamd/block_sender_domain_suffix.map`.

A differenza delle regole di bypass, questi elenchi corrispondono solo all'envelope sender address, non all'intestazione "From".

Non modificare gli altri elenchi, perché sono preconfigurati.

## Coda

La pagina `Queue` mostra lo stato della coda di posta di Postfix. In condizioni normali la coda dovrebbe essere vuota, perché i messaggi vengono scambiati immediatamente tra i server di posta.

Se la coda di posta contiene alcuni messaggi, prova a fare clic sul pulsante **Refresh** per controllare rapidamente se la condizione è temporanea.

In alternativa, avvia subito un nuovo tentativo di consegna con il pulsante **Resend all**, oppure rimuovi tutti i messaggi dalla coda con **Delete all**.

Le stesse azioni possono essere eseguite selettivamente per ogni messaggio in coda, dal relativo menu a tre punti. Puoi ispezionare il motivo del ritardo del messaggio, l'ID della coda, l'orario di arrivo, la dimensione, il mittente e i destinatari con l'azione `See details`.

:::tip

Il valore `Message ID` può essere usato per cercare il messaggio sia nell'[interfaccia web di Rspamd](#antispam-section) sia nei [log di sistema](../configuration/log_server.md).

:::

Se il motivo del ritardo non viene risolto e il messaggio non viene eliminato, il messaggio viene restituito al mittente dopo un intervallo di tempo configurabile. Fai clic sul pulsante **Settings** per modificarlo. Vedi [Impostazioni della coda](#queue-settings-section) per i dettagli.

## Log delle azioni IMAP {#imap-actions-logging}

Ogni azione IMAP eseguita su una casella di posta (copia, spostamento, eliminazione di un messaggio, modifica dei flag, ecc.) viene registrata automaticamente da Dovecot, senza bisogno di alcuna configurazione.

:::note

In NethServer 7, questo comportamento doveva essere abilitato manualmente e i log venivano scritti in `/var/log/maillog`. In NethServer 8, il log delle azioni IMAP è attivo per impostazione predefinita e i record vengono inviati al journal di systemd, insieme a tutti gli altri log delle applicazioni.

:::

Una tipica riga di log ha questo aspetto:

    Jul 16 13:14:55 ns8n5 dovecot[800053]: imap(giacomo)<292043><M5jYwLNWqL0FWtKZ>: copy from junkmail: box=Trash, uid=150402, msgid=<fMTVu1SvzxtvoELljucuFKu5Wt2ETy7SPfkwWtWlQ@localhost>, from=Su <9srwu0x@top.hulsingcrm.com>, subject=Re: Vsol PON/Wireless CPE Manufacturer & FTTX Solution Provider, flags=(\Seen)

I campi hanno il seguente significato:

- `imap(<user>)`: il proprietario della casella di posta che esegue l'azione.
- `<pid>`: l'ID del processo della sessione IMAP.
- `<session-id>`: un identificativo univoco della sessione IMAP.
- `<action>`: l'azione eseguita, per esempio `copy`, `move`, `expunge`, `mailbox_delete`, `save`, oppure una modifica dei flag.
- `box`: la cartella della casella di posta coinvolta (cartella di origine per le azioni `copy`/`move`).
- `uid`: l'UID del messaggio all'interno della casella di posta.
- `msgid`: l'intestazione message-id dell'email.
- `from`: l'indirizzo del mittente del messaggio.
- `subject`: l'oggetto del messaggio.
- `flags`: i flag IMAP attualmente impostati sul messaggio (per esempio `\Seen`, `\Answered`, `\Deleted`).

Questi record possono essere cercati e visualizzati come qualsiasi altro log delle applicazioni, vedi [log di sistema](../configuration/log_server.md).

## Relay {#relay-rules-section}

Quando un messaggio viene ricevuto da un altro server di posta (MTA) o da un client di posta (MUA), Postfix determina se e come inoltrarlo verso la destinazione finale. Questa decisione si basa tipicamente sull'autorizzazione al relay e sul suffisso di dominio dell'indirizzo del destinatario.

- Se il dominio è gestito da Postfix, cioè è elencato in [Domini](#email_domains), il messaggio viene consegnato localmente.
- In caso contrario, se il dominio è esterno e l'autorizzazione al relay è valida, il server di destinazione, detto anche server "next-hop", viene risolto tramite una query DNS MX.

La pagina `Relay` consente di configurare un insieme di regole che sostituisce la risoluzione del dominio esterno basata su DNS.

Per configurare l'autorizzazione al relay basata su IP, vedi [Impostazioni del relay](#mail-relay-settings).

### Priorità delle regole

Le regole di relay possono essere di tre tipi:

1.  Regola destinatario.
2.  Regola mittente.
3.  Regola predefinita. È consentita una sola regola predefinita.

L'ordine di valutazione delle regole è Destinatario, Mittente, Predefinita: viene applicata la prima regola corrispondente. Una corrispondenza si verifica in base al mittente o al destinatario del messaggio, oppure se è definita una regola predefinita, che corrisponde a qualsiasi mittente e destinatario.

Le corrispondenze di mittente e destinatario possono essere un match esatto dell'indirizzo email completo oppure solo del suffisso di dominio. Nell'ordine di valutazione delle regole, la corrispondenza esatta viene valutata prima di quella sul suffisso di dominio.

### Gestione delle regole

Fai clic sul pulsante **Add relay rule** per definire una regola Mittente o Destinatario. Specifica il tipo di regola e il valore oggetto, mittente o destinatario, quindi compila i campi rimanenti:

- **Hostname**, il nome o l'indirizzo IP del server verso cui il messaggio viene inoltrato se la regola corrisponde.
- **Port**, il numero di porta TCP usato dal server.
- **Authentication**. Se il server richiede autenticazione SMTP, inserisci qui le credenziali necessarie.
- **TLS**. Abilita questa opzione se il server richiede la cifratura TLS o STARTTLS. È consigliato abilitarla per cifrare sia le credenziali sia i dati durante le connessioni SMTP.

**Set default rule** definisce una regola che corrisponde se nessuna delle altre regole corrisponde, oppure se non è definita alcuna regola. Questo tipo di regola viene usato per configurare uno [smarthost](https://en.wikipedia.org/wiki/Smart_host), cioè un server di posta al quale vengono inoltrati i messaggi destinati a domini esterni.

Quando viene creata o modificata una regola Predefinita o Destinatario, le regole esistenti dello stesso tipo con la stessa combinazione Hostname e Port vengono aggiornate automaticamente. Le nuove impostazioni TLS e Authentication vengono applicate in modo collettivo a queste regole. Questo garantisce che i messaggi inviati tramite un determinato Hostname e Port usino credenziali coerenti e preferenze TLS uniformi, indipendentemente dall'indirizzo di destinazione.

Una volta creata, una regola può essere modificata, disabilitata o eliminata dal menu a tre punti. Quando una regola viene modificata, il tipo di regola e il soggetto non possono essere cambiati: in quel caso eliminala e ricreala.

Vedi anche [Impostazioni del relay](#mail-relay-settings) per altre configurazioni sull'inoltro dei messaggi verso altri server di posta. Nella pagina `Relay`, il pulsante **Settings** porta a quelle impostazioni.

## Impostazioni {#mail_settings-section}

Le impostazioni dell'applicazione sono suddivise e accessibili nelle schede descritte dalle sezioni seguenti.

### Impostazioni generali {#mail-general-settings}

I seguenti valori vengono impostati al momento della prima configurazione dell'applicazione. Non dovrebbero essere cambiati in produzione:

- `Mail server hostname` configura il modo in cui l'MTA si identifica verso gli altri MTA. Per ricevere correttamente i messaggi email, usa questo nome host per configurare i seguenti record DNS:
  - record `A`, che risolve il nome host del server Mail nell'indirizzo IP pubblico e statico del server.
  - record `PTR`, che risolve l'indirizzo IP nel nome host del server Mail.
  - record `MX`, uno per ogni dominio di posta gestito dall'applicazione Mail.
  - record `TXT`, come specificato da DKIM, SPF e DMARC.
- `User domain` seleziona un database LDAP con utenti, gruppi e password. Se il DB viene cambiato, le caselle di posta esistenti non vengono rimosse. Una casella di posta è ancora accessibile se lo stesso nome utente è presente sia nel vecchio sia nel nuovo database.

### Caselle di posta

Nella scheda `Mailboxes` puoi configurare la `Default mail quota`.

Se la quota generale delle caselle di posta è abilitata, la pagina `Mailboxes` riepiloga l'utilizzo della quota per ogni utente. Questo riepilogo viene aggiornato quando un utente accede o quando un messaggio viene consegnato.

Nella sezione `Shared mailboxes`, `Shared seen` seleziona se il flag IMAP *seen* è condiviso o meno con gli altri utenti. In generale, il flag *seen* viene usato per indicare se un messaggio è stato letto oppure no. In una casella condivisa, ogni utente può accedere allo stesso messaggio.

- Se gli utenti che accedono alla casella condivisa preferiscono sapere se un'email è già stata letta da qualcun altro, imposta `Shared seen` su `enabled` (predefinito).
- Se gli utenti che accedono alla casella condivisa non sono interessati a sapere se un messaggio è già stato letto da qualcun altro, imposta `Shared seen` su `disabled`.

I messaggi contrassegnati come **spam** (vedi [Filtro](#email_filter)) possono essere spostati automaticamente nella cartella `Junk` abilitando l'opzione `Move spam to junk folder`. I messaggi spam possono essere rimossi automaticamente dopo un certo periodo di tempo. Puoi configurarlo con l'opzione `Default spam retention`.

### Utenti master {#mail-master-users-settings}

Nella scheda `Master users`, puoi configurare un utente che può impersonare un altro utente, ottenendo pieni diritti sul contenuto di qualsiasi casella di posta e sui permessi delle cartelle.

Le credenziali accettate dal server IMAP sono:

- nome utente del master user, per esempio `master`
- password del master user

Per esempio, per accedere come `john` con password del master user `secr3t`, usa le seguenti credenziali:

- nome utente: `john*master`
- password: `secr3t`

### Impostazioni della coda {#queue-settings-section}

Il parametro `Maximal queue lifetime` definisce per quante ore un messaggio può rimanere nella coda di posta prima di essere restituito al mittente.

Il valore predefinito, 120 ore (5 giorni), è il tempo di ritentativo suggerito da RFC 5321. Potresti impostare valori più bassi per avvisare prima il mittente se si verifica un errore. Per esempio, se il server di posta remoto rifiuta un messaggio perché il nostro indirizzo IP è presente in una block list pubblica, il mittente verrà avvisato dopo 5 giorni: potrebbe essere considerato troppo tardi.

### Impostazioni del relay {#mail-relay-settings}

Questa sezione controlla la configurazione dell'applicazione Mail per scenari speciali, descritti nelle sezioni seguenti.

#### Relay basato su IP

Alcuni vecchi client di posta, come gli scanner, che offrono funzionalità software limitate, potrebbero non supportare l'autenticazione SMTP o la cifratura. In questo caso è possibile autorizzare il relay dei messaggi verso domini esterni in base al loro indirizzo IP invece del consueto controllo delle credenziali.

Elenca gli indirizzi IP di tali dispositivi nel campo `Allow relay from these IP addresses`. L'indirizzo può essere in formato IPv4 o IPv6. La policy basata su IP può essere estesa a un'intera rete specificandola in formato CIDR.

Per esempio, un valore del campo può essere:

    192.168.12.42
    10.77.4.0/24

L'indirizzo IP *192.168.12.42* (per esempio uno scanner documentale) e i client della sottorete *10.77.4.0/24* possono inviare messaggi email senza fornire autenticazione SMTP.

#### Corrispondenza mittente/login

Per evitare l'uso non autorizzato degli indirizzi email e la falsificazione dell'indirizzo del mittente all'interno dell'organizzazione, abilita l'opzione `Enforce sender/login match`.

Se l'opzione è abilitata, l'indirizzo del mittente di un messaggio deve corrispondere al nome di login usato dal client di posta per connettersi al server di posta. Cerca il nome di login nella pagina [Indirizzi](#email_addresses) per vedere quali indirizzi può usare.

Per esempio, con questa opzione abilitata, se l'utente `john` ha l'indirizzo email `john.doe@example.org`, non può scrivere un messaggio con un indirizzo mittente diverso, come `sarah.smith@example.org`.

Se l'opzione è disabilitata, come nella configurazione predefinita di Mail, un client di posta autenticato può inviare messaggi usando qualsiasi indirizzo mittente; quindi, tornando all'esempio, `john` potrebbe scrivere il messaggio anche come `sarah.smith@example.org`.

:::warning

Se decidi di abilitare questa opzione, considera che le caselle di posta pubbliche e gli indirizzi di gruppo LDAP non vengono valutati per la corrispondenza login/indirizzo.

:::

#### Archivio mail {#mail-archive-section}

L'opzione `Always BCC` controlla una funzionalità spesso richiesta dalle soluzioni di archiviazione della posta.

L'acronimo BCC significa Blind Carbon Copy. Quando l'opzione è abilitata, inserisci un valore nel campo `Always BCC address`: questo indirizzo riceverà una copia nascosta di qualsiasi messaggio email inviato o ricevuto dal server Mail.

:::tip

Creare una copia nascosta di messaggi email privati è una funzionalità sensibile dal punto di vista della privacy. Assicurati che il suo uso sia conforme alle leggi sulla privacy, ai regolamenti e alle policy aziendali del tuo paese.

:::

L'applicazione [Piler](piler.md) può configurare automaticamente questo campo con il valore appropriato, come `archive@piler1` o simile. In questo caso, cambiare l'indirizzo potrebbe impedire a Piler di archiviare i nuovi messaggi.

## Configurazione dei client {#email_clients}

Le seguenti porte TCP, che usano TLS implicito come raccomandato da RFC 8314, dovrebbero essere usate:

- 993 imaps
- 995 pop3s
- 465 submissions

La porta TCP 25 è riservata ai trasferimenti di posta tra server MTA; i client non devono usarla.

L'autenticazione supporta le seguenti varianti:

- LOGIN
- PLAIN

Le seguenti porte TCP sono ancora disponibili per ambienti legacy che si affidano a STARTTLS:

- 143 imap
- 110 pop3
- 587 submission

:::note

Quando una casella di posta viene creata, esistono solo le cartelle `Inbox`, `Trash` e `Junk`. Le cartelle `Drafts` e `Sent` vengono create automaticamente solo al primo login da Roundcube o WebTop.

Se un client IMAP di terze parti viene configurato prima del primo login da Roundcube o WebTop, potrebbe creare le proprie cartelle `Drafts`/`Sent` utilizzando nomi localizzati (es. `Bozze`/`Elementi inviati` in italiano). Queste non vengono riconosciute come equivalenti alle cartelle standard, quindi un successivo login da webmail può creare cartelle `Drafts`/`Sent` duplicate. Per evitare ciò, accedere a Roundcube o WebTop almeno una volta prima di configurare qualsiasi altro client IMAP.

:::

Fai riferimento all'applicazione [Webtop](webtop.md#email_autoconfig) per l'implementazione dei protocolli di configurazione automatica come Autodiscover e Autoconfig.

## Connessioni in uscita di Mail {#mail-outbound-connections}

L'applicazione Mail genera traffico SMTP in uscita verso altri server di posta, oltre a traffico DNS, HTTPS e RSYNC per i controlli antispam e antivirus.

| Scopo | Nome host | Porta | Protocollo | Note |
|----|----|----|----|----|
| Sessione SMTP | \<any\> | 25 | SMTP | Connessione in uscita verso l'MTA remoto |
| Query DNS | \<any\> | 53 | DNS | Query DNS ricorsive del resolver locale di Rspamd (Unbound), dai root server ai server autorevoli |
| Query DQS | \<any\> | 53 | DNS | Query DNS del servizio Spamhaus Data Query Service |
| Aggiornamenti DB di ClamAV | database.clamav.net, sigs.interserver.net, cdn.rfxn.com, signatures.malware.expert, lists.malwarepatrol.net, www.sanesecurity.com, www.securiteinfo.com, urlhaus.abuse.ch, raw.githubusercontent.com | 443 | HTTPS | Scarica firme ufficiali e non ufficiali di ClamAV |
| Aggiornamenti DB di ClamAV | rsync.sanesecurity.net | 873 | RSYNC | Scarica firme ufficiali e non ufficiali di ClamAV |

Riepilogo delle connessioni in uscita di Mail

Note

- Rspamd invia tutte le sue query DNS, comprese le query DNSBL e DQS, a un resolver ricorsivo Unbound locale. Unbound non le inoltra ai server DNS configurati sul nodo: interroga direttamente la gerarchia DNS, partendo dai root server fino ai server autorevoli di ogni zona. Consenti il traffico DNS in uscita (porta 53, UDP e TCP) verso qualsiasi destinazione e assicurati che altri dispositivi di rete non lo blocchino né lo redirigano, altrimenti il filtraggio dello spam non è accurato; vedi [Antispam](#antispam-section).

- Postfix e Dovecot non usano Unbound: risolvono i nomi con i server DNS configurati sul nodo, per esempio per trovare i record MX dei domini destinatari. Dopo aver cambiato questi server DNS, riavvia l'applicazione Mail; vedi [Risoluzione dei nomi](../installation/system_requirements.md#resolv-conf).

- L'elenco completo dei nomi host è stato estratto dal codice sorgente di [clamav-unofficial-sigs](https://github.com/extremeshok/clamav-unofficial-sigs).

- Ottieni l'elenco completo dei server DNSBL/DQS con questo comando sul nodo in cui è installata Mail:

      runagent -m mail1 podman exec rspamd rspamadm configdump rbl | grep "rbl = "
