---
title: Requisiti di sistema
sidebar_position: 1
---
# Requisiti di sistema

NethServer 8 (NS8) può essere distribuito su un singolo nodo o su più nodi. In entrambi i casi viene chiamato "cluster". Un nodo può essere una macchina fisica o virtuale. La distribuzione su soluzioni di virtualizzazione basate su container, come Proxmox LXC, non è supportata.

Requisiti hardware minimi per un'installazione su singolo nodo:

- 2 vCPU/core, architettura x86-64
- 2GB RAM
- 40GB unità a stato solido (SSD)

I requisiti sopra indicati devono essere aumentati per soddisfare le esigenze di utenti, applicazioni e carico.

È possibile aggiungere più nodi successivamente e, quando si aggiunge un nuovo nodo, si raccomanda di utilizzare hardware simile e la stessa distribuzione Linux installata sugli altri nodi, come spiegato nella sezione seguente.

## Distribuzione Linux {#supported-distros-section}

Installare NS8 su una distribuzione Linux server pulita, evitando l'installazione su sistemi desktop o server che eseguono già altri servizi. Se è necessario installare software non fornito da NS8 o dalle sue applicazioni, come uno strumento di monitoraggio o un agente di log o backup, preparare prima un'installazione di test con le applicazioni NS8 richieste e verificare che non vi siano conflitti di porte o risorse. NS8 riserva le porte nell'intervallo `20000-45000` per le applicazioni e le assegna dinamicamente. È possibile utilizzare porte al di sotto di `20000` per software aggiuntivo solo dopo aver verificato che le applicazioni installate non le richiedano già.

NS8 è compatibile con [Rocky Linux](https://rockylinux.org/) 9 e distribuzioni derivate da RHEL 9, come AlmaLinux o CentOS Stream 9, così come con [Debian](https://www.debian.org/) 13.

Mescolare distribuzioni o versioni di distribuzioni diverse tra i nodi del cluster è consentito temporaneamente — ad esempio durante la migrazione a una nuova distribuzione o l'aggiornamento a una nuova major release — ma le discrepanze a lungo termine possono causare problemi di aggiornamento imprevedibili a causa dei diversi cicli di rilascio e devono essere evitate.

* Puoi trovare supporto volontario nel forum pubblico della comunità NethServer per tutte le distribuzioni compatibili.

* La [subscription Nethesis](../about/subscription.md#subscription-section) (incluso il piano "Enterprise") è disponibile solo per **Rocky Linux 9**.

Leggi la sezione [Aggiornamenti del sistema operativo](../../tutorial/os_updates.md#neth-mirror) per mantenere aggiornata la distribuzione Linux e per saperne di più sui repository DNF gestiti da Nethesis, che sono abilitati di default su Rocky Linux.

## Spazio di swap {#swap-reqs}

Configura una partizione di swap o un file di swap. Nella maggior parte degli ambienti, **4 GB di spazio di swap** offrono un buon equilibrio tra prestazioni e utilizzo delle risorse. La decisione di allocare più spazio dipende dal carico di lavoro della memoria del sistema.

L'[immagine preconfigurata di Rocky Linux](../installation/install.md#install_image-section) fornisce già un file di swap da 4 GB, `/swapfile`, configurato come predefinito.

Per espandere lo spazio di swap disponibile, consulta il capitolo 15 della documentazione ufficiale di RHEL 9, [Getting started with swap](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/getting-started-with-swap_managing-storage-devices#recommended-system-swap-space_getting-started-with-swap). Quel capitolo indica la dimensione di swap corretta e illustra procedure passo passo per file di swap, partizioni e volumi LVM. Si applica anche ai sistemi Debian. I suoi esempi di file di swap usano lo stesso nome `/swapfile` predefinito di NS8: quando aggiungi un altro file di swap, scegli un nome diverso per evitare di sovrascriverlo.

## Disco e partizioni {#disk-partitions}

Le prestazioni del disco dipendono dal carico del sistema, ma l'architettura di NS8 genera un elevato carico I/O grazie al suo design basato su container. Il disco principale deve essere abbastanza veloce da sostenerlo: usa un'unità a stato solido (SSD) di classe enterprise. Un sintomo tipico di un disco sottovalutato è il timeout nell'avvio dei servizi.

NS8 non ha requisiti speciali di partizionamento. L'[immagine preconfigurata](../installation/install.md#install_image-section) viene fornita con una singola partizione root che copre tutti i dati. Se lo desideri, `/home` può essere montata su un disco separato con gli stessi requisiti di velocità: per impostazione predefinita i dati delle applicazioni vengono salvati lì, quindi una partizione `/home` dedicata separa i dati dell'applicazione dal sistema operativo. È anche possibile aggiungere in un secondo momento un percorso home alternativo, come descritto in [Collegare un disco per le nuove applicazioni](../../tutorial/disk_usage.md#alt-home-section).

Le applicazioni che archiviano grandi quantità di dati possono essere configurate per usare un volume aggiuntivo come descritto in [Configurare volumi aggiuntivi](software_center.md#additional-volumes-section). Per i volumi aggiuntivi, i dischi meccanici e i dispositivi iSCSI sono scelte appropriate.

I filesystem locali supportati sono XFS ed EXT4. Anche iSCSI e i dispositivi di rete a blocchi equivalenti sono adatti, perché si presentano come dispositivi a blocchi che possono essere formattati localmente. NFS non è supportato: gestisce il filesystem in remoto e non gestisce il mapping degli ID utente richiesto dalle applicazioni containerizzate.

## Indirizzo IP statico {#static-ip-reqs}

È necessaria una connessione internet funzionante per l'installazione, la configurazione e l'aggiornamento del nodo. È richiesta anche in presenza di una [subscription](../about/subscription.md) attiva.

Assegna un indirizzo IP statico al nodo. DHCP e qualsiasi altro protocollo di rilevamento IP dinamico non sono consentiti.

## Risoluzione dei nomi {#resolv-conf}

Il risolutore dei nomi del nodo deve essere configurato per utilizzare server DNS che non siano forniti direttamente da NS8. Questo è necessario perché il file `/etc/resolv.conf` viene ereditato dai container delle applicazioni, i quali potrebbero utilizzare configurazioni di rete private che possono entrare in conflitto con il servizio DNS del nodo stesso.

Il file `/etc/resolv.conf` dovrebbe contenere una o più righe `nameserver` che specificano gli indirizzi IP dei server DNS disponibili per il nodo. Questi server possono trovarsi nella stessa LAN o su Internet pubblico. Se il file è gestito da strumenti come `NetworkManager` o `cloud-init`, non modificarlo direttamente. Segui invece le linee guida di configurazione fornite da tali strumenti.

Evitare le seguenti configurazioni:

- Non utilizzare `nameserver 127.0.0.1` o qualsiasi indirizzo IP assegnato al nodo stesso. Se la distribuzione Linux ha installato un servizio di risoluzione DNS locale, fare riferimento alla sua documentazione per disabilitarlo o rimuoverlo.
- Non utilizzare alcuna applicazione NS8 che fornisca un servizio DNS come risolutore dei nomi del nodo, ad esempio Samba Active Directory o DNSMasq. Questo potrebbe causare loop nella risoluzione dei nomi o impedire gli aggiornamenti del nodo.
- Non mescolare server DNS appartenenti a ambiti di rete diversi, ad esempio, `1.1.1.1` (pubblico, Cloudflare) e `192.168.1.1` (privato). Questo potrebbe portare a risultati incoerenti nelle query DNS.

I container delle applicazioni ricevono una copia del file `/etc/resolv.conf` quando si avviano e non vedono le modifiche successive. Dopo aver cambiato i server DNS del nodo, [riavvia](modules.md#restart-application) le applicazioni che li usano. Per esempio, riavvia [Mail](../applications/mail.md#mail-outbound-connections), perché Postfix e Dovecot usano i server DNS del nodo.

## Sincronizzazione dell'orario {#time-sync}

L'orologio del nodo deve essere mantenuto sincronizzato con una fonte di
orario affidabile. Un orario errato impedisce la validazione dei certificati
TLS, il rilascio dei certificati Let's Encrypt, il funzionamento di protocolli
di autenticazione come Kerberos e il corretto ordinamento di log e backup.

Le distribuzioni Linux supportate attivano un client NTP in modo predefinito:
`chronyd` su Rocky Linux e sulle altre derivate di RHEL 9, e
`systemd-timesyncd` su Debian. Senza ulteriore configurazione usano il pool
NTP pubblico della distribuzione, per esempio `2.rocky.pool.ntp.org` o
`debian.pool.ntp.org`, oppure i server NTP annunciati dal DHCP. Mantenere
attivo il client NTP e verificare che il nodo raggiunga i server NTP pubblici
sulla porta UDP 123. Se la rete li blocca, configurare il client NTP per usare
un server NTP locale.

Per verificare lo stato della sincronizzazione, eseguire:

```
timedatectl
```

L'output deve contenere `System clock synchronized: yes` e
`NTP service: active`.

## Configurazione DNS {#dns-reqs}

Per garantire che i client di rete possano connettersi al nodo, il suo fully qualified domain name (FQDN) deve risolversi in un indirizzo IP instradabile tramite DNS. Registra l'FQDN con un record DNS di tipo A per gli indirizzi IPv4 e di tipo AAAA per gli indirizzi IPv6.

Una configurazione corretta di FQDN e DNS è essenziale affinché la crittografia TLS funzioni correttamente. Una volta connessi al nodo, i client di rete verificano il certificato TLS rispetto all'FQDN fornito.

Per soddisfare questi requisiti, segui questi passaggi:

1.  **Determina il tuo provider DNS**: In base allo scopo del tuo nodo, il DNS può essere fornito da un servizio internet pubblico, da un dispositivo di rete privato o da una combinazione di entrambi. Consulta e comprendi la documentazione del provider DNS scelto.
2.  **Registra l'FQDN**: Scegli l'FQDN per il tuo nodo e registralo nel DNS con il suo indirizzo IP pubblico. Un FQDN è composto da un prefisso hostname (una singola parola) e un suffisso di dominio DNS. Ad esempio, se l'hostname è `jupiter` e il suffisso di dominio è `example.org`, l'FQDN risultante sarà `jupiter.example.org`.

## Requisiti del nodo worker {#worker-node-reqs}

Un nodo worker ha requisiti specifici per l'installazione e la configurazione.

Durante la procedura di join, il nodo worker si connette al leader al seguente URL:

    https://<leader_fqdn>/cluster-admin/

Stabilisce inoltre una connessione VPN WireGuard con il leader utilizzando la porta UDP predefinita 55820.

Assicurarsi che siano soddisfatti i seguenti requisiti:

1.  Il nodo worker deve risolvere l'FQDN del leader all'indirizzo raggiungibile corretto.
2.  Il server HTTPS (porta TCP 443) a quell'indirizzo deve gestire la richiesta API.
3.  La porta UDP della VPN (predefinita 55820) non deve essere bloccata da alcun dispositivo di rete.

## Requisiti del servizio SSH {#ssh-service-reqs}

Un servizio SSH in esecuzione non è strettamente richiesto da NS8, a meno che non sia attiva una [subscription](../about/subscription.md). In tal caso, `sshd` deve essere in ascolto sulla porta TCP standard 22 per integrarsi correttamente con il servizio di supporto remoto.

Se desideri modificare la porta pubblica SSH, configura un reindirizzamento di porta senza alterare la configurazione della porta di ascolto di `sshd`. Consulta [Gestire il reindirizzamento della porta SSH](../configuration/firewall.md#ssh-redirection) per le istruzioni.

## Connettività di rete esterna {#external-services}

Un nodo NethServer 8 (NS8) richiede connettività di rete in uscita verso una serie di servizi esterni per funzionare correttamente. Questi servizi sono utilizzati per aggiornamenti di sistema, distribuzione delle applicazioni, operazioni del cluster, gestione delle subscription, backup, supporto e rilascio di certificati TLS.

| Scopo | Nome host | Porta | Protocollo | Note |
|----|----|----|----|----|
| Risoluzione dei nomi | \<Indirizzo del server dei nomi\> | 53 | UDP/TCP | Indirizzo IP del server DNS primario e, opzionalmente, secondario |
| Sincronizzazione dell'orario | \<Indirizzo del server NTP\> | 123 | UDP | Pool NTP pubblico della distribuzione Linux, oppure un server NTP locale. Vedi [Sincronizzazione dell'orario](#time-sync) |
| VPN del cluster e comunicazione tra nodi | \<Indirizzo del nodo leader\> | 55820 | UDP | Traffico VPN tra nodi e del cluster |
| API del leader amministratore del cluster | \<Indirizzo del nodo leader\> | 443 | HTTPS | Aggiunta di un nuovo worker al cluster |
| Risoluzione dei mirror dei repository OS e NS8 | mirrorlist.nethserver.org | 80 | HTTP | Utilizzato per risolvere i mirror di Rocky Linux e NS8 |
| Repository DNF di Rocky Linux | u4.nethesis.it, u5.nethesis.it | 443 | HTTPS | Mirror gestito da Nethesis dei repository BaseOS e AppStream |
| Rilascio dei certificati TLS | acme-v02.api.letsencrypt.org | 443 | HTTPS | Endpoint ACME v2 di Let's Encrypt |
| Repository core e aggiornamenti di NS8 | distfeed.nethserver.org | 443 | HTTPS | Aggiornamenti e patch del core |
| Repository delle applicazioni della community | forge.nethserver.org | 443 | HTTPS | Moduli opzionali della community |
| Registro delle immagini dei container | ghcr.io | 443 | HTTPS | Immagini ufficiali delle applicazioni e dei container di NS8 |
| Registro delle immagini dei container | docker.io | 443 | HTTPS | Immagini di container di terze parti |
| Registro delle immagini dei container | quay.io | 443 | HTTPS | Immagini di container di terze parti |
| Servizio di phone-home del cluster | phonehome.nethserver.org | 443 | HTTPS | Registrazione del cluster e metadati |

<p class="table-caption">Servizi ed endpoint esterni richiesti da NS8</p>

| Scopo | Nome host | Porta | Protocollo | Note |
|----|----|----|----|----|
| Validazione delle subscription e feed | subscription.nethserver.com | 443 | HTTPS | Aggiornamenti e patch del core per la subscription |
| Servizio subscription Community | my.nethserver.com | 443 | HTTPS | Registrazione, inventario, heartbeat |
| Portale subscription per rivenditori | my.nethesis.it | 443 | HTTPS | Portale e servizi della subscription |
| Servizio subscription Enterprise | proxy.my.nethesis.it | 443 | HTTPS | Registrazione, inventario, heartbeat, backup del cluster, allarmi |
| Peer VPN di supporto | sos.nethesis.it | 1194 | UDP | VPN di supporto remoto (opzionale) |
| Peer VPN di supporto | sos.nethesis.it | 443 | TCP | VPN di supporto remoto (opzionale) |
| Servizio di backup cloud | backupd.nethesis.it | 443 | HTTPS | Backup off-site della configurazione del cluster, solo subscription Community |
| Cloud Log Manager | nar.nethesis.it | 443 | HTTPS | Archiviazione e gestione cloud per i log di sicurezza (opzionale) |

<p class="table-caption">Endpoint utilizzati dal nodo leader del cluster con una subscription attiva</p>

Note

- Tutte le connessioni elencate sono avviate dal nodo NS8.
- Bloccare l'accesso a questi servizi può impedire aggiornamenti, installazione di applicazioni, backup, formazione del cluster o validazione delle subscription.
- Potrebbero essere necessarie connessioni in uscita aggiuntive per funzionalità specifiche, come le notifiche email e i percorsi HTTP, e per le applicazioni installate, a seconda della loro configurazione e dei servizi upstream.

## Endpoint di telemetria di terze parti {#third-party-telemetry}

Alcuni componenti di NS8 sono sviluppati da terze parti e contattano i server del loro produttore, per inviare statistiche di utilizzo anonime o per controllare se esistono nuove versioni. Queste connessioni non sono necessarie al funzionamento di NS8. NS8 ne lascia deliberatamente attive alcune, come previsto dalle impostazioni predefinite dei produttori, e disattiva le altre:

- Loki, usato per la [persistenza dei log](../configuration/log_server.md#logs-persistence-section), e Grafana, usato per le [dashboard Grafana](../configuration/metrics.md#grafana_access-section), sono sviluppati da Grafana Labs e inviano statistiche di utilizzo anonime. I controlli degli aggiornamenti di Grafana e la telemetria del raccoglitore dei log sono disattivati.
- Traefik, il proxy che gestisce le [route HTTP](../configuration/proxy.md), è sviluppato da Traefik Labs e controlla una volta al giorno se esistono nuove versioni: quando esiste una nuova versione, Traefik scrive un avviso nel suo log. Le sue statistiche di utilizzo anonime sono disattivate. Alcune applicazioni, come Loki e NethSecurity controller, eseguono una propria copia interna di Traefik: in queste copie il controllo è disattivato.

| Scopo | Nome host | Porta | Protocollo | Note |
|----|----|----|----|----|
| Statistiche di utilizzo di Loki | stats.grafana.org | 443 | HTTPS | Inviate da ogni istanza di Loki |
| Statistiche di utilizzo di Grafana | stats.grafana.org | 443 | HTTPS | Inviate solo se le dashboard Grafana sono attive |
| Controllo nuove versioni di Traefik | update.traefik.io | 443 | HTTPS | Inviato una volta al giorno dall'istanza di Traefik di ogni nodo |

<p class="table-caption">Endpoint di telemetria di terze parti dei componenti di NS8</p>

Se un filtro DNS, come Pi-hole, blocca `stats.grafana.org`, le richieste fallite possono generare un numero elevato di query DNS. Per disattivare la telemetria, segui le istruzioni dei moduli [Loki](https://github.com/NethServer/ns8-loki#disable-telemetry) e [Metrics](https://github.com/NethServer/ns8-metrics#disable-telemetry).

Se `update.traefik.io` non è raggiungibile, Traefik scrive solo un avviso nel suo log una volta al giorno. Per disattivare il controllo, segui le istruzioni del modulo [Traefik](https://github.com/NethServer/ns8-traefik#disable-telemetry).

## Requisiti del browser web

Per accedere all'interfaccia web di amministrazione del cluster, è necessario disporre di una versione aggiornata del browser Firefox, Chrome o Chromium come client web.