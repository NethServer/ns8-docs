---
title: Crittografia post-quantistica
sidebar_position: 9
---

# Crittografia post-quantistica {#post-quantum-cryptography}

Un futuro computer quantistico potrebbe rompere gli algoritmi a chiave pubblica
usati oggi, come RSA ed ECDH. Il traffico registrato oggi potrebbe allora
essere decifrato. Gli algoritmi post-quantistici resistono a questo attacco.

NethServer 8 li usa dove il software è pronto, e solo quando li supporta anche
l'altra parte, così i client vecchi continuano a funzionare. Gli aggiornamenti
non cambiano i nodi esistenti: questa pagina spiega cosa cambiare a mano.

:::note

Questa pagina non tratta NethVoice. Vedi la
[documentazione di NethVoice](https://docs.nethvoice.com/).

:::

## Cosa conta oggi {#what-matters-now}

- Lo **scambio di chiavi** protegge il traffico. È la parte urgente: il
  traffico registrato può essere decifrato in seguito. Lo scambio di chiavi
  post-quantistico è disponibile ora. È ibrido: `X25519MLKEM768`, o
  `mlkem768x25519-sha256` in SSH. Resta sicuro finché regge almeno uno dei suoi
  due algoritmi.
- L'**autenticazione** dimostra chi c'è dall'altra parte, con i certificati e
  le chiavi host SSH. Per falsificarla serve un computer quantistico durante la
  connessione, quindi il traffico registrato resta al sicuro. Certificati e
  chiavi host SSH post-quantistici (ML-DSA) non sono ancora disponibili.

Quando crei chiavi e certificati, usa RSA 4096 o ECDSA P-384. Evita ECDSA
P-256, Ed25519, RSA 2048 e DSA.

## Stato in NethServer 8 {#status}

| Connessione | Scambio di chiavi post-quantistico | Cosa fare |
|---|---|---|
| Interfaccia web e applicazioni web (porta 443) | Sì | Niente |
| Posta: SMTP e IMAP | Sì, quando il client o l'altro server lo supporta | Niente |
| Applicazioni che si collegano ad altri server, come i backup | Sì, quando l'altro server lo supporta | Niente |
| SSH e strumenti di sistema su Debian 13 | Sì | Niente |
| SSH e strumenti di sistema su Rocky Linux 9 | Nuovi nodi: sì. Nodi esistenti: no | [Cambia la crypto policy](#rocky-linux-9) |
| VPN del cluster: directory utenti, Redis, log e metriche tra i nodi | Nuovi nodi: sì. Nodi esistenti: no | [Aggiungi la chiave VPN](#cluster-vpn-existing-nodes) |
| Samba Active Directory, LDAPS (porta 636) | No, e nessuna impostazione lo aggiunge | Usa un certificato RSA 4096 o ECDSA P-384 |
| Connessioni di WebTop ad altri server (Java 8) | No | Niente: dentro il cluster usano la VPN o restano sul nodo |

## SSH e strumenti di sistema su Rocky Linux 9 {#rocky-linux-9}

Su Rocky Linux 9 la **crypto policy** stabilisce gli algoritmi di SSH e degli
strumenti di sistema come `dnf`. La policy `DEFAULT` non ha lo scambio di
chiavi post-quantistico, `DEFAULT:PQ` lo aggiunge. Le applicazioni girano in
container e ignorano la policy.

L'installer imposta `DEFAULT:PQ` sui nuovi nodi con policy `DEFAULT` o
`LEGACY`. Non tocca le altre policy, come `FUTURE` o `FIPS`.

`DEFAULT:PQ` rifiuta i cifrari CBC di SSH e lo scambio di chiavi SHA-1, che la
policy `LEGACY` di alcune immagini cloud permette: aggiorna i client SSH molto
vecchi. Le chiavi DSA e le chiavi RSA sotto i 2048 bit smettono di funzionare.

Per cambiare un nodo esistente, esegui questi passi come `root`, un nodo alla
volta:

1.  Controlla la policy attuale e le chiavi SSH che accedono. Il comando `grep`
    non deve stampare niente: un'impostazione SSH locale prevale sulla policy.

    ```bash
    update-crypto-policies --show
    grep -ri -E "kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyaccepted" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
    ssh-keygen -lf /root/.ssh/authorized_keys
    ```

2.  Tieni aperta la sessione SSH. Avvia un timer che rimette la vecchia policy
    dopo 15 minuti, nel caso tu perda l'accesso, poi imposta la nuova policy:

    ```bash
    OLD=$(update-crypto-policies --show)
    systemd-run --unit=pq-revert --on-active=15min /bin/sh -c "update-crypto-policies --set $OLD && systemctl restart sshd"
    update-crypto-policies --set DEFAULT:PQ
    systemctl restart sshd
    ```

3.  Da un secondo terminale, apri una nuova sessione SSH e
    [verifica lo scambio di chiavi](#check-key-exchange).

4.  Se funziona, ferma il timer e riavvia, così ogni servizio legge la nuova
    policy. Dopo il riavvio, `systemctl --failed` non deve elencare niente.

    ```bash
    systemctl stop pq-revert.timer
    systemctl reboot
    ```

Per tornare indietro, imposta la vecchia policy, per esempio `DEFAULT`, e
riavvia:

```bash
update-crypto-policies --set DEFAULT
systemctl reboot
```

## VPN del cluster {#cluster-vpn}

I nodi comunicano attraverso una VPN WireGuard, con il leader al centro.
WireGuard non ha uno scambio di chiavi post-quantistico, ma una **chiave
pre-condivisa** protegge il traffico registrato.

Un nodo che [entra nel cluster](cluster.md#add-node) riceve la chiave in
automatico. Prima di aggiungere un nodo o di
[promuovere un nodo a leader](cluster.md#node-promotion-section), aggiorna il
core del cluster.

I nodi esistenti continuano a funzionare senza la chiave. Un nodo non può
essere rimosso e aggiunto di nuovo, quindi attiva la chiave con il comando qui
sotto.

### Aggiungere la chiave ai nodi esistenti {#cluster-vpn-existing-nodes}

Un solo comando sul leader attiva la chiave su tutti i nodi nello stesso
momento: non serve procedere un worker alla volta.

:::warning

Prima di iniziare:

<!-- TODO(ns8-core#1441): check the core release that includes the cluster VPN key before merging -->
<!-- NOTE(ns8-core#1441): the command turns the key on for every node, also for nodes that are off or on an older core, which then need the recovery below. If the core one day skips those nodes and lists them, drop the recovery and say "run the command again when the node is back" -->

- ogni nodo deve avere la release che include la chiave della VPN del cluster.
  Vai in `Software Center`, apri il menu a tre punti, seleziona
  `Core applications` e clicca su **Update core**: aggiorna tutti i nodi. La
  stessa pagina mostra la versione del core di ogni nodo;
- verifica che ogni nodo sia acceso. Un nodo con un core più vecchio, o spento,
  perde il leader e non torna da solo: vedi il ripristino qui sotto;
- verifica di poter accedere in SSH a ogni nodo dal suo indirizzo pubblico, per
  riparare un nodo se serve;
- scegli un momento tranquillo: la VPN può fermarsi per qualche secondo.

Non mostrare né condividere mai la chiave: non mostrare il file
`/etc/nethserver/wg0.psk` e non incollare l'output di `wg showconf` in ticket o
chat.

:::

1.  Sul leader, esegui questo comando. Non stampa niente.

    ```bash
    runagent -m cluster python3 - <<'EOF'
    import json, time, agent, cluster.vpn
    rdb = agent.redis_connect(privileged=True)
    cluster.vpn.ensure_psk(rdb)
    for vpn_key in rdb.scan_iter('node/*/vpn'):
        rdb.hset(vpn_key, 'psk', '1')
    time.sleep(5)  # let the workers' Redis copies catch up
    rdb.publish('cluster/event/vpn-changed', json.dumps({}))
    EOF
    ```

2.  Aspetta circa 30 secondi, poi verifica sul leader. Ogni riga inizia con
    l'indirizzo VPN di un worker, per esempio `10.5.4.2/32`. Ogni worker deve
    mostrare `key set` e un handshake di pochi secondi fa:

    ```bash
    wg show wg0 dump | awk -v now="$(date +%s)" 'NR > 1 {print $4, ($2 == "(none)" ? "no key" : "key set"), "handshake", ($5 == 0 ? "never" : (now - $5) "s ago")}'
    ```

La chiave resta dopo un riavvio.

Se un worker resta isolato, per esempio perché era spento durante la modifica,
la sua copia del database del cluster è vecchia. Lascialo connettere una volta
senza la chiave:

1.  Sul worker, stampa la sua chiave pubblica VPN:

    ```bash
    wg show wg0 public-key
    ```

2.  Sul leader, togli la chiave solo per quel worker. Sostituisci `WORKER_KEY`
    con l'output del passo 1:

    ```bash
    wg set wg0 peer WORKER_KEY preshared-key /dev/null
    ```

3.  Sul worker, aspetta circa 30 secondi, poi esegui `apply-vpn-routes`.
4.  Sul leader, esegui `apply-vpn-routes`.

Se il collegamento ancora non torna, annulla la modifica per tutto il cluster:

1.  Sul leader:

    ```bash
    runagent -m cluster python3 -c 'import agent; r = agent.redis_connect(privileged=True); [r.hdel(k, "psk") for k in r.scan_iter("node/*/vpn")]'
    for peer in $(wg show wg0 peers); do wg set wg0 peer "$peer" preshared-key /dev/null; done
    wg-quick save wg0
    ```

2.  Su ogni worker, dal suo indirizzo pubblico:

    ```bash
    wg set wg0 peer "$(wg show wg0 peers)" preshared-key /dev/null && wg-quick save wg0
    ```

Esegui entrambe le parti. Il comando del worker da solo dura solo fino al
prossimo aggiornamento delle rotte, perché il worker è ancora marcato per usare
la chiave. La chiave resta salvata: viene usata di nuovo se la riattivi.

## Verificare lo scambio di chiavi {#check-key-exchange}

Da un computer con OpenSSL 3.5 o successivo, verifica l'interfaccia web e le
porte della posta. L'output deve mostrare `X25519MLKEM768`. Se non mostra
niente, il server non lo supporta.

```bash
openssl s_client -connect node.example.org:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect mail.example.org:993 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect mail.example.org:587 -starttls smtp -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

Da un computer con OpenSSH 9.9 o successivo, verifica SSH. L'output deve
mostrare `mlkem768x25519-sha256`, non `curve25519-sha256`.

```bash
ssh -v root@node.example.org true 2>&1 | grep 'kex: algorithm'
```

## Certificati post-quantistici {#post-quantum-certificates}

I certificati post-quantistici (ML-DSA) aspettano Let's Encrypt, che li prevede
per il 2027, i browser e Traefik. Fino ad allora, NethServer 8 usa chiavi RSA
4096 per i certificati Let's Encrypt e per il suo certificato autofirmato. Se
[carichi un certificato](certificates.md#custom-certificates-section), usa una
chiave RSA 4096 o ECDSA P-384: dal 15 marzo 2027 Chrome non si fida più dei
certificati rilasciati da un'autorità di certificazione con chiave ECDSA P-256.
