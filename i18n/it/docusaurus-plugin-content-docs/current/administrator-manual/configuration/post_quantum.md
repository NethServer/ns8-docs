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
- Sui nodi Rocky Linux 9, [cambia la crypto policy](#rocky-linux-9).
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
| SSH e strumenti di sistema su Rocky Linux 9 | No. Nuovi nodi: in arrivo | [Cambia la crypto policy](#rocky-linux-9) |
| VPN del cluster: directory utenti, Redis, log e metriche tra i nodi | Non ancora | In arrivo: vedi [VPN del cluster](#cluster-vpn) |
| Samba Active Directory, LDAPS (porta 636) | No, e nessuna impostazione lo aggiunge | Usa un certificato RSA 4096 o ECDSA P-384 |
| Connessioni di WebTop ad altri server | No | In arrivo: dentro il cluster usano la VPN o restano sul nodo |

## SSH e strumenti di sistema su Rocky Linux 9 {#rocky-linux-9}

Su Rocky Linux 9 la **crypto policy** stabilisce gli algoritmi di SSH e degli
strumenti di sistema come `dnf`. La policy `DEFAULT` non ha lo scambio di
chiavi post-quantistico, `DEFAULT:PQ` lo aggiunge. Le applicazioni girano in
container e ignorano la policy.

A breve l'installer imposterà `DEFAULT:PQ` sui nuovi nodi con policy `DEFAULT`
o `LEGACY`, e non toccherà le altre policy, come `FUTURE` o `FIPS`. Fino ad
allora, cambia anche i nuovi nodi con i comandi qui sotto.

`DEFAULT:PQ` rifiuta i cifrari CBC di SSH e lo scambio di chiavi SHA-1, che la
policy `LEGACY` di alcune immagini cloud permette: aggiorna i client SSH molto
vecchi. Le chiavi DSA e le chiavi RSA sotto i 2048 bit smettono di funzionare.

Per cambiare un nodo, esegui come `root`:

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
pre-condivisa** può proteggere il traffico registrato.

Il supporto per la chiave pre-condivisa sarà pronto a breve. Questa pagina
spiegherà allora come attivarla sui nodi nuovi ed esistenti.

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
