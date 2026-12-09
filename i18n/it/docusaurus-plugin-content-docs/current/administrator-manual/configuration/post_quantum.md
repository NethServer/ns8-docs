---
title: Crittografia post-quantistica
sidebar_position: 9
---

# Crittografia post-quantistica {#post-quantum-cryptography}

Un computer quantistico potrebbe un giorno rompere gli algoritmi a chiave
pubblica usati oggi, come RSA, ECDH ed ECDSA. Il traffico registrato oggi
potrebbe allora essere decifrato in seguito. Gli algoritmi post-quantistici
resistono ai computer quantistici. Ora sono standard: ML-KEM per lo scambio di
chiavi e ML-DSA per le firme.

NethServer 8 passa agli algoritmi post-quantistici un passo alla volta:

- li supporta dove il software è pronto, e li usa solo quando li supporta anche
  l'altra parte, così i client più vecchi continuano a funzionare;
- i nuovi nodi e le nuove chiavi ricevono le impostazioni predefinite più
  robuste;
- un aggiornamento non cambia le impostazioni, le chiavi o i certificati dei
  nodi esistenti, quindi niente smette di funzionare: questa pagina spiega come
  aggiornarli quando sei pronto.

:::note

Questa pagina non tratta NethVoice: telefoni e trunk SIP hanno limiti propri.
Vedi la [documentazione di NethVoice](https://docs.nethvoice.com/).

:::

## Traffico e autenticazione {#traffic-and-authentication}

Ogni connessione cifrata svolge due compiti diversi, con algoritmi diversi:

- Lo **scambio di chiavi** protegge il **traffico**. Le due parti concordano
  una chiave segreta che cifra i dati. Se un attaccante registra il traffico
  oggi e rompe lo scambio di chiavi in seguito con un computer quantistico, può
  leggere i dati. Per questo lo scambio di chiavi è la parte più urgente.
- L'**autenticazione** dimostra **chi** c'è dall'altra parte: il certificato di
  un server web, la chiave host di un server SSH. Usa le firme. Per falsificare
  una firma un attaccante deve avere un computer quantistico durante la
  connessione, e romperla dopo non serve: il traffico registrato resta al
  sicuro.

| Compito | Protegge | Rischio da un computer quantistico | Algoritmo post-quantistico | In NethServer 8 |
|---|---|---|---|---|
| Scambio di chiavi | Traffico | Traffico registrato decifrato in seguito | ML-KEM (`X25519MLKEM768`) | [Disponibile ora](#key-exchange-in-nethserver-8) |
| Autenticazione | Identità | Qualcuno si spaccia per il server | ML-DSA | [Non ancora](#post-quantum-certificates) |

Un algoritmo **ibrido** usa insieme un algoritmo classico e uno
post-quantistico. Resta sicuro finché almeno uno dei due regge. Per questo
`X25519MLKEM768` è sicuro anche se X25519 da solo non lo è.

## Algoritmi consigliati {#recommended-algorithms}

Segui queste regole quando crei chiavi e certificati, sul cluster e dall'altra
parte della connessione:

| | Usa | Provvisorio | Da abbandonare |
|---|---|---|---|
| Scambio di chiavi | ML-KEM, come ibrido `X25519MLKEM768` | ECDH P-384, DH da 3072 bit o più | X25519 o P-256 da soli, gruppi DH sotto i 3072 bit |
| Firme e certificati | ML-DSA | RSA 4096, ECDSA P-384 | ECDSA P-256, Ed25519, RSA 2048, DSA |

Per cifratura e hash mantieni AES-256 e SHA-384 o superiori. I computer
quantistici li indeboliscono molto meno degli algoritmi a chiave pubblica.

## Scambio di chiavi in NethServer 8 {#key-exchange-in-nethserver-8}

NethServer 8 offre lo scambio di chiavi ibrido `X25519MLKEM768` in questi
punti:

- **Interfaccia web e applicazioni web**: il proxy HTTP Traefik di ogni nodo,
  sulla porta 443, serve l'interfaccia web del cluster e le pagine web delle
  applicazioni. I browser recenti usano `X25519MLKEM768`.
- **Posta**: le porte SMTP (25, 465, 587) e IMAP (143, 993) dell'applicazione
  [Mail](../applications/mail.md). I client di posta e gli altri server di
  posta lo usano se lo supportano. La posta inviata a un altro server lo usa
  solo se quel server lo supporta, altrimenti usa uno scambio di chiavi
  classico.
- **Connessioni dalle applicazioni ad altri server**, per esempio i backup: le
  applicazioni usano `X25519MLKEM768` quando l'altro server lo supporta.
- **SSH e strumenti di sistema del nodo**: su Debian 13 in modo predefinito. Su
  Rocky Linux 9 con la crypto policy `DEFAULT:PQ`, che l'installer imposta sui
  nuovi nodi: vedi [SSH e strumenti di sistema su Rocky Linux 9](#rocky-linux-9).
- **Tra i nodi del cluster**: la VPN del cluster richiede una chiave
  pre-condivisa. Vedi [VPN del cluster](#cluster-vpn).

### Limiti noti {#known-gaps}

Queste connessioni usano ancora uno scambio di chiavi classico:

- **Traffico tra nodi senza chiave pre-condivisa**: la directory utenti (LDAP),
  il database del cluster (Redis), i log e le metriche viaggiano dentro la VPN
  del cluster. Vedi [VPN del cluster](#cluster-vpn).
- **Samba Active Directory, LDAPS (porta 636)**: la libreria di cifratura di
  Samba [Active Directory](../installation/user_domains.md#active_directory-section)
  non ha algoritmi post-quantistici, e nessuna impostazione li aggiunge. Usa un
  certificato con chiave RSA 4096 o ECDSA P-384. Il certificato autofirmato di
  Samba usa già RSA 4096.
- **WebTop**: l'applicazione web di WebTop gira su Java 8. Le sue connessioni
  ad altri server, come posta, LDAP, calendari remoti e archivi cloud, usano
  uno scambio di chiavi classico. Le connessioni a posta e LDAP dentro il
  cluster sono protette dalla [VPN del cluster](#cluster-vpn) o restano sul
  nodo.
- **Alcuni servizi Nethesis**, come l'assistenza remota, non offrono ancora lo
  scambio di chiavi ibrido. Cambieranno lato server: non serve nessuna modifica
  sul cluster.

## SSH e strumenti di sistema su Rocky Linux 9 {#rocky-linux-9}

Su Rocky Linux e sulle altre distribuzioni RHEL 9, la **crypto policy**
stabilisce gli algoritmi di SSH e degli strumenti di sistema che usano OpenSSL,
come `dnf`, `curl` e la connessione al servizio di subscription.

La policy `DEFAULT` di Rocky Linux 9 non ha lo scambio di chiavi
post-quantistico. La policy `DEFAULT:PQ` lo aggiunge:

- SSH offre per primo `mlkem768x25519-sha256`;
- OpenSSL offre per primo `X25519MLKEM768`.

I **nuovi nodi** ricevono `DEFAULT:PQ` dall'installer, se la policy è `DEFAULT`
o `LEGACY`. Un nodo con un'altra policy, come `FUTURE` o `FIPS`, non viene
modificato.

Rispetto a `DEFAULT`, `DEFAULT:PQ` aggiunge solo algoritmi: non ne toglie
nessuno. Alcune immagini dei cloud provider usano invece la policy `LEGACY`.
Rispetto a `LEGACY`, `DEFAULT:PQ` rifiuta i cifrari CBC di SSH, lo scambio di
chiavi SHA-1, le firme `ssh-rsa` (SHA-1) e le firme SHA-1 in TLS. I client SSH
molto vecchi potrebbero non riuscire più a connettersi: aggiornali.

Le applicazioni girano in container e non leggono la crypto policy: usano già
lo scambio di chiavi ibrido. I nodi Debian 13 lo offrono già: non c'è niente da
fare.

I **nodi esistenti** mantengono la loro policy: un aggiornamento non la
cambia. Per cambiarla, segui questi passi su un nodo alla volta, come `root`:

1.  Controlla la policy attuale e cerca impostazioni SSH locali:

    ```bash
    update-crypto-policies --show
    grep -ri -E "kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyaccepted" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
    ```

    Il secondo comando non deve stampare niente, o solo commenti: un'impostazione
    locale prevale sulla policy.

2.  Controlla le chiavi SSH che accedono al nodo:

    ```bash
    ssh-keygen -lf /root/.ssh/authorized_keys
    ```

    Le chiavi RSA da 2048 bit o più, ECDSA ed Ed25519 continuano a funzionare.
    Le chiavi DSA e le chiavi RSA sotto i 2048 bit smettono di funzionare. Se la
    policy era `LEGACY`, controlla anche vecchi client, script e apparati di rete
    che accedono via SSH.

3.  Tieni aperta una sessione SSH fino alla fine. Avvia un timer che rimette la
    vecchia policy dopo 15 minuti, nel caso tu perda l'accesso:

    ```bash
    OLD=$(update-crypto-policies --show)
    systemd-run --unit=pq-revert --on-active=15min /bin/sh -c "update-crypto-policies --set $OLD && systemctl restart sshd"
    ```

4.  Imposta la nuova policy e riavvia il server SSH:

    ```bash
    update-crypto-policies --set DEFAULT:PQ
    systemctl restart sshd
    ```

5.  Da un altro terminale, apri una nuova sessione SSH verso il nodo e
    [verifica lo scambio di chiavi](#check-key-exchange). Non chiudere la
    vecchia sessione.

6.  Conferma la modifica: ferma il timer e riavvia il nodo, così ogni servizio
    legge la nuova policy:

    ```bash
    systemctl stop pq-revert.timer
    systemctl reboot
    ```

7.  Dopo il riavvio, controlla la policy e cerca servizi in errore:

    ```bash
    update-crypto-policies --show
    systemctl --failed
    ```

Per tornare indietro, imposta la vecchia policy, per esempio `DEFAULT`, e
riavvia il nodo:

```bash
update-crypto-policies --set DEFAULT
systemctl reboot
```

## Chiavi SSH {#ssh-keys}

Le chiavi host SSH di un nodo sono create dalla distribuzione Linux durante
l'installazione, non da NethServer 8. Le chiavi host post-quantistiche ML-DSA
richiedono OpenSSH 10.6 o successivo, che Rocky Linux 9 e Debian 13 non
forniscono ancora.

Il rischio è basso: per falsificare una chiave host un attaccante deve avere un
computer quantistico durante la connessione. Lo scambio di chiavi protegge il
traffico. Per le nuove chiavi SSH di accesso, segui gli
[algoritmi consigliati](#recommended-algorithms).

## VPN del cluster {#cluster-vpn}

I nodi del cluster comunicano tra loro attraverso una VPN WireGuard, con il
leader al centro. Dentro la VPN viaggiano la directory utenti (LDAP), il
database del cluster (Redis), i log e le metriche.

WireGuard non ha uno scambio di chiavi post-quantistico. Una **chiave
pre-condivisa** viene mescolata nel suo scambio di chiavi: anche con un
computer quantistico, il traffico registrato non si può decifrare senza di
essa.

- **Nuovi nodi**: quando un nodo [entra nel cluster](cluster.md#add-node), il
  leader gli dà la chiave pre-condivisa del cluster. Il collegamento tra il
  leader e il nuovo nodo la usa. Non c'è niente da fare. Prima di aggiungere un
  nodo o di [promuovere un nodo a leader](cluster.md#node-promotion-section),
  aggiorna ogni nodo all'ultima versione del core.
- **Nodi esistenti**: continuano a funzionare senza la chiave pre-condivisa. Un
  aggiornamento non la aggiunge, perché entrambi gli estremi di un collegamento
  devono cambiare insieme. Un nodo non può essere rimosso e aggiunto di nuovo
  per ottenere la chiave: aggiungila a mano, come spiegato in
  [Aggiungere la chiave ai nodi esistenti](#cluster-vpn-existing-nodes).

### Aggiungere la chiave ai nodi esistenti {#cluster-vpn-existing-nodes}

La VPN è a stella: ogni nodo worker ha un solo collegamento, verso il leader.
Un collegamento con la chiave su un solo estremo smette di funzionare. Il
worker scopre che deve usare la chiave, e la chiave stessa, dalla sua copia del
database del cluster, che viaggia dentro quello stesso collegamento. Quindi il
worker deve averle entrambe nella sua copia prima che uno dei due estremi
attivi la chiave.

:::warning

Segui i passi nell'ordine indicato, un worker alla volta. Se un estremo del
collegamento usa la chiave e l'altro no, il worker perde la connessione con il
leader. Smette di ricevere task e aggiornamenti del database finché non lo
ripari dal suo indirizzo pubblico.

:::

Prima di iniziare:

- aggiorna ogni nodo all'ultima versione del core. Un nodo con un core più
  vecchio perde la chiave dopo un cambio di leader;
- verifica di poter accedere in SSH a ogni nodo dal suo indirizzo pubblico, non
  attraverso la VPN, per riparare un collegamento se serve;
- scegli un momento tranquillo: ogni worker perde il cluster per qualche
  secondo.

Non mostrare né condividere mai la chiave: non mostrare il file
`/etc/nethserver/wg0.psk` e non incollare l'output di `wg showconf` in ticket o
chat.

1.  Sul leader, una volta sola: crea la chiave del cluster, se il cluster non ne
    ha una, e marca il leader stesso. Per ora i collegamenti non cambiano.

    ```bash
    runagent -m cluster python3 -c 'import os, agent, cluster.vpn; rdb = agent.redis_connect(privileged=True); cluster.vpn.ensure_psk(rdb); rdb.hset("node/" + os.environ["NODE_ID"] + "/vpn", "psk", "1")'
    ```

2.  Per ogni worker, trova il suo ID nodo, mostrato nella pagina `Nodes`. Puoi
    anche eseguire questo comando sul worker:

    ```bash
    runagent -m cluster printenv NODE_ID
    ```

    Nei passi successivi, sostituisci `N` con quel numero.

3.  Sul leader, marca il worker. Non eseguire ancora `apply-vpn-routes`.

    ```bash
    redis-cli HSET node/N/vpn psk 1
    ```

4.  Sul worker, verifica che la sua copia del database abbia il marcatore e la
    chiave:

    ```bash
    runagent -m cluster python3 -c 'import agent; r = agent.redis_connect(use_replica=True, privileged=True); print(r.hget("node/N/vpn", "psk"), r.exists("private/nodes/vpn_psk"))'
    ```

    L'output deve essere `1 1`. Se non lo è, aspetta qualche secondo ed esegui di
    nuovo il comando. Non andare avanti finché non stampa `1 1`.

5.  Sul worker, attiva la chiave. Il collegamento con il leader si ferma.

    ```bash
    apply-vpn-routes
    ```

6.  Sul leader, attiva la chiave. Il collegamento torna entro pochi secondi.

    ```bash
    apply-vpn-routes
    ```

7.  Verifica il collegamento su entrambi i nodi. L'ultimo handshake deve essere
    di pochi secondi fa, e la chiave deve essere impostata:

    ```bash
    wg show wg0 | grep -E 'peer|latest handshake'
    wg show wg0 preshared-keys | awk '{print $1, ($2 == "(none)" ? "no key" : "key set")}'
    ```

    Sul worker, verifica anche che il leader risponda sul suo indirizzo VPN, per
    esempio `10.5.4.1`. Il leader lo mostra con `ip -brief address show wg0`.

    ```bash
    ping -c3 10.5.4.1
    ```

Ripeti i passi da 2 a 7 per il worker successivo. La chiave è salvata nella
configurazione di WireGuard e resta dopo un riavvio.

Se il passo 6 fallisce, o il worker resta isolato, accedi al worker dal suo
indirizzo pubblico e togli la chiave dal suo unico collegamento:

```bash
wg set wg0 peer "$(wg show wg0 peers)" preshared-key /dev/null && wg-quick save wg0
```

Il worker resta marcato, quindi riattiva la chiave la prossima volta che le sue
rotte cambiano. Esegui di nuovo il passo 6, oppure annulla tutte le modifiche
per il worker `N`:

1.  Sul worker, esegui il comando qui sopra.
2.  Sul leader, togli la chiave dal collegamento con il worker, e il marcatore:

    ```bash
    wg set wg0 peer "$(redis-cli --raw HGET node/N/vpn public_key)" preshared-key /dev/null && wg-quick save wg0
    redis-cli HDEL node/N/vpn psk
    ```

Togliere solo il marcatore non toglie la chiave dal collegamento.

## Verificare lo scambio di chiavi {#check-key-exchange}

Da un computer con OpenSSL 3.5 o successivo, verifica lo scambio di chiavi
dell'interfaccia web:

```bash
openssl s_client -connect node.example.org:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

L'output mostra `X25519MLKEM768`. L'opzione `-groups` offre solo lo scambio di
chiavi ibrido: se il server non lo supporta, la connessione fallisce e il
comando non stampa niente.

Lo stesso comando verifica le porte della posta, per esempio IMAPS e SMTP
submission:

```bash
openssl s_client -connect mail.example.org:993 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect mail.example.org:587 -starttls smtp -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

Su un nodo, esegui il comando senza `-groups` verso un server che il nodo usa,
per vedere lo scambio di chiavi delle connessioni del nodo stesso.

Da un computer con OpenSSH 9.9 o successivo, verifica lo scambio di chiavi di
SSH:

```bash
ssh -v root@node.example.org true 2>&1 | grep 'kex: algorithm'
```

L'output mostra `mlkem768x25519-sha256`. Un nodo Rocky Linux 9 con la policy
`DEFAULT` mostra `curve25519-sha256`.

## Certificati post-quantistici {#post-quantum-certificates}

I certificati con chiavi ML-DSA non sono ancora supportati. Richiedono:

- un'autorità di certificazione che li rilasci: Let's Encrypt prevede di
  iniziare nel 2027, senza una data certa;
- browser e altri client che li accettino;
- il supporto in Traefik, per richiederli e servirli.

NethServer 8 li supporterà quando lo faranno Let's Encrypt, i browser e
Traefik. Fino ad allora, usa certificati RSA 4096 o ECDSA P-384. Sono una
scelta provvisoria sicura: un attacco quantistico a un certificato richiede un
computer quantistico al momento della connessione, e il traffico è già protetto
dallo scambio di chiavi post-quantistico. NethServer 8 segue già questa regola:

- i [certificati Let's Encrypt](certificates.md#lets-encrypt-request-section)
  sono richiesti con una chiave RSA 4096;
- il certificato autofirmato creato durante l'installazione usa una chiave RSA
  4096.

Se [carichi un certificato](certificates.md#custom-certificates-section),
scegli una chiave RSA 4096 o ECDSA P-384. Dal 15 marzo 2027 Chrome non si fida
più dei certificati rilasciati da un'autorità di certificazione con chiave
ECDSA P-256. Per vedere le chiavi della catena di certificati:

```bash
openssl s_client -connect node.example.org:443 -showcerts </dev/null 2>/dev/null | grep -E '^ *[0-9] s:|a:PKEY'
```

La riga `0` è il certificato del server, le righe successive sono le autorità
di certificazione. Nell'output, `prime256v1` è una chiave P-256 e `secp384r1`
una chiave P-384.
