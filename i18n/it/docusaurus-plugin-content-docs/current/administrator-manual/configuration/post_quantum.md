---
title: Crittografia post-quantistica
sidebar_position: 9
---

# Crittografia post-quantistica {#post-quantum-cryptography}

NethServer 8 cifra il traffico delle sue pagine web, della posta, delle
applicazioni e tra i nodi, così che nessuno possa leggerlo. La cifratura di
oggi è sicura, ma un potente **computer quantistico**, che potrebbe esistere in
futuro, potrebbe romperla. Qualcuno potrebbe registrare oggi il traffico
cifrato e decifrarlo anni dopo.

La **crittografia post-quantistica** è un nuovo tipo di cifratura che resiste
ai computer quantistici. NethServer 8 la usa già in molti punti. La usa solo
quando la supporta anche l'altra parte (un browser, un client di posta, un
altro server), così i client vecchi continuano a funzionare come prima. Gli
aggiornamenti non cambiano le impostazioni dei nodi esistenti: questa pagina
spiega cosa cambiare a mano.

:::tip In breve

- Mantieni aggiornati NethServer 8 e le sue applicazioni.
- Sui nodi Rocky Linux 9 esistenti, [cambia la crypto policy](#rocky-linux-9).
- Sui cluster esistenti, [aggiungi la chiave alla VPN del cluster](#cluster-vpn-existing-nodes).
- Quando crei chiavi e certificati, usa RSA 4096 o ECDSA P-384.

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

Come consiglio generale, quando crei chiavi e certificati, usa RSA 4096 o
ECDSA P-384. Evita ECDSA P-256, Ed25519, RSA 2048 e DSA.

## Stato in NethServer 8 {#status}

| Connessione | Scambio di chiavi post-quantistico | Cosa fare |
|---|---|---|
| Interfaccia web e applicazioni web (porta 443) | Sì | Niente |
| Posta: SMTP e IMAP | Sì, quando il client o l'altro server lo supporta | Niente |
| Applicazioni che si collegano ad altri server, come i backup e imapsync | Sì, quando l'altro server lo supporta | Niente |
| Chat: ejabberd (porte 5222, 5223, 5269, 5280, 5443) | Sì, quando il client o l'altro server lo supporta | Niente |
| SSH e strumenti di sistema su Debian 13 | Sì | Niente |
| SSH e strumenti di sistema su Rocky Linux 9 | Nuovi nodi: sì. Nodi esistenti: no | [Cambia la crypto policy](#rocky-linux-9) |
| VPN del cluster: directory utenti, Redis, log e metriche tra i nodi | Nuovi nodi: sì. Nodi esistenti: no | [Aggiungi la chiave VPN](#cluster-vpn-existing-nodes) |
| Samba Active Directory, LDAPS (porta 636) | No, e nessuna impostazione lo aggiunge | Usa un certificato RSA 4096 o ECDSA P-384 |
| Connessioni di WebTop ad altri server | No | Niente: dentro il cluster usano la VPN o restano sul nodo |

## SSH e strumenti di sistema su Rocky Linux 9 {#rocky-linux-9}

Su Rocky Linux 9 la **crypto policy** stabilisce gli algoritmi di SSH e degli
strumenti di sistema come `dnf`. La policy `DEFAULT` non ha lo scambio di
chiavi post-quantistico, `DEFAULT:PQ` lo aggiunge. Le applicazioni girano in
container e ignorano la policy.

L'installer imposta `DEFAULT:PQ` sui nuovi nodi con policy `DEFAULT` o
`LEGACY`, e non tocca le altre policy, come `FUTURE` o `FIPS`.

`DEFAULT:PQ` rifiuta i cifrari CBC di SSH e lo scambio di chiavi SHA-1, che la
policy `LEGACY` di alcune immagini cloud permette: aggiorna i client SSH molto
vecchi. Le chiavi DSA e le chiavi RSA sotto i 2048 bit smettono di funzionare.

Per cambiare un nodo esistente, esegui come `root`:

```bash
update-crypto-policies --set DEFAULT:PQ
systemctl restart sshd
```

SSH usa subito la nuova policy: le sessioni aperte restano aperte. Gli altri
servizi leggono la nuova policy quando ripartono: riavvia il nodo in un momento
adatto, per esempio in una finestra di manutenzione. Poi
[verifica lo scambio di chiavi](#check-key-exchange).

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

- aggiorna il core di ogni nodo: vai in `Software Center`, apri il menu a tre
  punti, seleziona `Core applications` e clicca su **Update core**;
- ogni nodo deve essere acceso;
- nessun nodo NethServer 7 deve essere collegato per una
  [migrazione](../../tutorial/migration.md): non può usare la chiave e perde il
  collegamento VPN. Completa prima la migrazione;
- scegli un momento tranquillo: la VPN può fermarsi per qualche secondo.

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

2.  Aspetta circa 30 secondi, poi esegui `wg show wg0` sul leader. Elenca un
    `peer` per ogni worker, con il suo indirizzo VPN in `allowed ips`, per
    esempio `10.5.4.2/32`. Ogni peer deve mostrare `preshared key: (hidden)` e
    un `latest handshake` di pochi secondi fa.

La chiave resta dopo un riavvio.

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
