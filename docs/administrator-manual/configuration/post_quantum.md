---
title: Post-quantum cryptography
sidebar_position: 9
---

# Post-quantum cryptography {#post-quantum-cryptography}

A quantum computer could one day break the public-key algorithms used today,
like RSA, ECDH and ECDSA. Traffic recorded now could then be decrypted later.
Post-quantum algorithms resist quantum computers. They are standard now:
ML-KEM for key exchange and ML-DSA for signatures.

NethServer 8 moves to post-quantum algorithms step by step:

- it supports them where the software is ready, and uses them only when the
  other side supports them too, so older clients keep working;
- new nodes and new keys get the stronger defaults;
- an update does not change the settings, keys or certificates of existing
  nodes, so nothing stops working: this page explains how to move them when
  you are ready.

:::note

This page does not cover NethVoice: phones and SIP trunks have their own
limits. See the [NethVoice documentation](https://docs.nethvoice.com/).

:::

## Traffic and authentication {#traffic-and-authentication}

Every encrypted connection does two different jobs, with different algorithms:

- **Key exchange** protects the **traffic**. The two sides agree on a secret
  key that encrypts the data. If an attacker records the traffic today and
  breaks the key exchange later with a quantum computer, the attacker can read
  the data. This is why key exchange is the most urgent part.
- **Authentication** proves **who** is on the other side: the certificate of a
  web server, the host key of an SSH server. It uses signatures. To fake a
  signature an attacker needs a quantum computer during the connection, and
  breaking it later is useless: recorded traffic stays safe.

| Job | Protects | Risk from a quantum computer | Post-quantum algorithm | In NethServer 8 |
|---|---|---|---|---|
| Key exchange | Traffic | Recorded traffic decrypted later | ML-KEM (`X25519MLKEM768`) | [Available now](#key-exchange-in-nethserver-8) |
| Authentication | Identity | Someone pretends to be the server | ML-DSA | [Not yet](#post-quantum-certificates) |

A **hybrid** algorithm uses a classic algorithm and a post-quantum one together.
It stays safe as long as one of the two holds. This is why `X25519MLKEM768` is
safe even if X25519 alone is not.

## Recommended algorithms {#recommended-algorithms}

Use these rules when you create keys and certificates, on the cluster and on
the other side of a connection:

| | Use | Interim | Phase out |
|---|---|---|---|
| Key exchange | ML-KEM, as hybrid `X25519MLKEM768` | ECDH P-384, DH 3072 bit or larger | X25519 or P-256 alone, DH groups smaller than 3072 bit |
| Signatures and certificates | ML-DSA | RSA 4096, ECDSA P-384 | ECDSA P-256, Ed25519, RSA 2048, DSA |

For encryption and hashing keep AES-256 and SHA-384 or stronger. Quantum
computers weaken them much less than public-key algorithms.

## Key exchange in NethServer 8 {#key-exchange-in-nethserver-8}

NethServer 8 offers the hybrid key exchange `X25519MLKEM768` in these places:

- **Web interface and web applications**: the Traefik HTTP proxy of each node,
  on port 443, serves the cluster web interface and the web pages of the
  applications. Recent browsers use `X25519MLKEM768`.
- **Mail**: the SMTP (25, 465, 587) and IMAP (143, 993) ports of the
  [Mail](../applications/mail.md) application. Mail clients and other mail
  servers use it if they support it. Mail sent to another server uses it only
  when that server supports it, otherwise a classic key exchange.
- **Connections from applications to other servers**, for example backups:
  applications use `X25519MLKEM768` when the other server supports it.
- **SSH and system tools of the node**: on Debian 13 by default. On Rocky
  Linux 9 with the `DEFAULT:PQ` crypto policy, which the installer sets on new
  nodes: see [SSH and system tools on Rocky Linux 9](#rocky-linux-9).
- **Between cluster nodes**: the cluster VPN needs a preshared key. See
  [Cluster VPN](#cluster-vpn).

### Known gaps {#known-gaps}

These connections still use a classic key exchange:

- **Traffic between nodes without a preshared key**: the user directory
  (LDAP), the cluster database (Redis), logs and metrics travel inside the
  cluster VPN. See [Cluster VPN](#cluster-vpn).
- **Samba Active Directory, LDAPS (port 636)**: the encryption library of the
  Samba [Active Directory](../installation/user_domains.md#active_directory-section)
  has no post-quantum algorithms, and no setting adds them. Use a certificate
  with an RSA 4096 or ECDSA P-384 key. The self-signed certificate of Samba
  already uses RSA 4096.
- **WebTop**: the WebTop web application runs on Java 8. Its connections to
  other servers, like mail, LDAP, remote calendars and cloud storage, use a
  classic key exchange. Connections to mail and LDAP inside the cluster are
  protected by the [cluster VPN](#cluster-vpn) or stay on the node.
- **Some Nethesis services**, like remote support, do not offer the hybrid key
  exchange yet. They will change on the server side: no change is needed on
  the cluster.

## SSH and system tools on Rocky Linux 9 {#rocky-linux-9}

On Rocky Linux and other RHEL 9 distributions, the **crypto policy** sets the
algorithms of SSH and of the system tools that use OpenSSL, like `dnf`, `curl`
and the connection to the subscription service.

The `DEFAULT` policy of Rocky Linux 9 has no post-quantum key exchange. The
`DEFAULT:PQ` policy adds it:

- SSH offers `mlkem768x25519-sha256` first;
- OpenSSL offers `X25519MLKEM768` first.

**New nodes** get `DEFAULT:PQ` from the installer, if the policy is `DEFAULT`
or `LEGACY`. A node with another policy, like `FUTURE` or `FIPS`, is not
changed.

Compared to `DEFAULT`, `DEFAULT:PQ` only adds algorithms: it removes none. Some
cloud provider images use the `LEGACY` policy instead. Compared to `LEGACY`,
`DEFAULT:PQ` refuses the SSH CBC ciphers, the SHA-1 key exchange and the
`ssh-rsa` (SHA-1) signatures, and SHA-1 signatures in TLS. Very old SSH
clients may stop connecting: update them.

Applications run in containers and do not read the crypto policy: they already
use the hybrid key exchange. Debian 13 nodes already offer it: nothing to do.

**Existing nodes** keep their policy: an update does not change it. To change
it, follow these steps on one node at a time, as `root`:

1.  Check the current policy and look for local SSH settings:

    ```bash
    update-crypto-policies --show
    grep -ri -E "kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyaccepted" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
    ```

    The second command must print nothing, or only comments: a local setting
    overrides the policy.

2.  Check the SSH keys that log in to the node:

    ```bash
    ssh-keygen -lf /root/.ssh/authorized_keys
    ```

    RSA keys of 2048 bit or more, ECDSA and Ed25519 keys keep working. DSA keys
    and RSA keys smaller than 2048 bit stop working. If the policy was
    `LEGACY`, also check old clients, scripts and network devices that log in
    over SSH.

3.  Keep an SSH session open until the end. Start a timer that puts back the
    old policy after 15 minutes, in case you lose access:

    ```bash
    OLD=$(update-crypto-policies --show)
    systemd-run --unit=pq-revert --on-active=15min /bin/sh -c "update-crypto-policies --set $OLD && systemctl restart sshd"
    ```

4.  Set the new policy and restart the SSH server:

    ```bash
    update-crypto-policies --set DEFAULT:PQ
    systemctl restart sshd
    ```

5.  From another terminal, open a new SSH session to the node and
    [check the key exchange](#check-key-exchange). Do not close the old session.

6.  Keep the change: stop the timer and reboot the node, so that every service
    reads the new policy:

    ```bash
    systemctl stop pq-revert.timer
    systemctl reboot
    ```

7.  After the reboot, check the policy and look for failed services:

    ```bash
    update-crypto-policies --show
    systemctl --failed
    ```

To go back, set the old policy, for example `DEFAULT`, and reboot the node:

```bash
update-crypto-policies --set DEFAULT
systemctl reboot
```

## SSH keys {#ssh-keys}

The SSH host keys of a node are created by the Linux distribution at
installation, not by NethServer 8. Post-quantum ML-DSA host keys need OpenSSH
10.6 or later, which Rocky Linux 9 and Debian 13 do not ship yet.

The risk is low: to fake a host key an attacker needs a quantum computer
during the connection. The key exchange protects the traffic. For new SSH
login keys, follow the [recommended algorithms](#recommended-algorithms).

## Cluster VPN {#cluster-vpn}

Cluster nodes talk to each other through a WireGuard VPN, with the leader in
the middle. The user directory (LDAP), the cluster database (Redis), logs and
metrics travel inside it.

WireGuard has no post-quantum key exchange. A **preshared key** is mixed into
its key exchange: even with a quantum computer, recorded traffic cannot be
decrypted without it.

- **New nodes**: when a node [joins the cluster](cluster.md#add-node), the
  leader gives it the preshared key of the cluster. The link between the leader
  and the new node uses it. Nothing to do. Before you add a node or
  [promote a node to leader](cluster.md#node-promotion-section), update every
  node to the latest core version.
- **Existing nodes**: they keep working without the preshared key. An update
  does not add it, because both ends of a link must change together. A node
  can't be removed and joined again to get the key: add it by hand, as
  explained in [Add the key to existing nodes](#cluster-vpn-existing-nodes).

### Add the key to existing nodes {#cluster-vpn-existing-nodes}

The VPN is a star: each worker node has one link, to the leader. A link with
the key on one end only stops working. The worker learns that it must use the
key, and the key itself, from its copy of the cluster database, which travels
inside that same link. So the worker must have both in its copy before either
end turns the key on.

:::warning

Follow the steps in the given order, one worker at a time. If one end of a
link uses the key and the other does not, the worker loses the connection to
the leader. It stops receiving tasks and database updates until you repair it
from its public address.

:::

Before you start:

- update every node to the latest core version. A node with an older core
  drops the key after a leader change;
- make sure you can log in with SSH to every node on its public address, not
  through the VPN, to repair a link if needed;
- choose a quiet moment: each worker loses the cluster for a few seconds.

Never print or share the key: do not show the file `/etc/nethserver/wg0.psk`,
and do not paste the output of `wg showconf` in tickets or chats.

1.  On the leader, once: create the cluster key, if the cluster has none, and
    mark the leader itself. Nothing changes on the links yet.

    ```bash
    runagent -m cluster python3 -c 'import os, agent, cluster.vpn; rdb = agent.redis_connect(privileged=True); cluster.vpn.ensure_psk(rdb); rdb.hset("node/" + os.environ["NODE_ID"] + "/vpn", "psk", "1")'
    ```

2.  For each worker, find its node ID, shown in the `Nodes` page. You can also
    run this command on the worker:

    ```bash
    runagent -m cluster printenv NODE_ID
    ```

    In the next steps, replace `N` with that number.

3.  On the leader, mark the worker. Do not run `apply-vpn-routes` yet.

    ```bash
    redis-cli HSET node/N/vpn psk 1
    ```

4.  On the worker, check that its copy of the database has the mark and the
    key:

    ```bash
    runagent -m cluster python3 -c 'import agent; r = agent.redis_connect(use_replica=True, privileged=True); print(r.hget("node/N/vpn", "psk"), r.exists("private/nodes/vpn_psk"))'
    ```

    The output must be `1 1`. If it is not, wait a few seconds and run the
    command again. Do not go on until it prints `1 1`.

5.  On the worker, turn the key on. The link to the leader stops.

    ```bash
    apply-vpn-routes
    ```

6.  On the leader, turn the key on. The link comes back within a few seconds.

    ```bash
    apply-vpn-routes
    ```

7.  Check the link on both nodes. The latest handshake must be a few seconds
    old, and the key must be set:

    ```bash
    wg show wg0 | grep -E 'peer|latest handshake'
    wg show wg0 preshared-keys | awk '{print $1, ($2 == "(none)" ? "no key" : "key set")}'
    ```

    On the worker, also check that the leader answers on its VPN address, for
    example `10.5.4.1`. The leader shows it with `ip -brief address show wg0`.

    ```bash
    ping -c3 10.5.4.1
    ```

Repeat steps 2 to 7 for the next worker. The key is saved in the WireGuard
configuration and stays after a reboot.

If step 6 fails, or the worker stays cut off, log in to the worker on its
public address and remove the key from its only link:

```bash
wg set wg0 peer "$(wg show wg0 peers)" preshared-key /dev/null && wg-quick save wg0
```

The worker is still marked, so it turns the key on again the next time its
routes change. Run step 6 again, or undo all the changes for worker `N`:

1.  On the worker, run the command above.
2.  On the leader, remove the key from the link to the worker, and the mark:

    ```bash
    wg set wg0 peer "$(redis-cli --raw HGET node/N/vpn public_key)" preshared-key /dev/null && wg-quick save wg0
    redis-cli HDEL node/N/vpn psk
    ```

Removing the mark alone does not remove the key from the link.

## Check the key exchange {#check-key-exchange}

From a computer with OpenSSL 3.5 or later, check the key exchange of the web
interface:

```bash
openssl s_client -connect node.example.org:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

The output shows `X25519MLKEM768`. The `-groups` option offers only the hybrid
key exchange: if the server does not support it, the connection fails and the
command prints nothing.

The same command checks the mail ports, for example IMAPS and SMTP submission:

```bash
openssl s_client -connect mail.example.org:993 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect mail.example.org:587 -starttls smtp -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

On a node, run the command without `-groups` against a server the node uses,
to see the key exchange of the node's own connections.

From a computer with OpenSSH 9.9 or later, check the key exchange of SSH:

```bash
ssh -v root@node.example.org true 2>&1 | grep 'kex: algorithm'
```

The output shows `mlkem768x25519-sha256`. A Rocky Linux 9 node with the
`DEFAULT` policy shows `curve25519-sha256`.

## Post-quantum certificates {#post-quantum-certificates}

Certificates with ML-DSA keys are not supported yet. They need:

- a certificate authority that issues them: Let's Encrypt plans to start in
  2027, with no firm date;
- browsers and other clients that accept them;
- support in Traefik, to request and serve them.

NethServer 8 will support them when Let's Encrypt, the browsers and Traefik do.
Until then, use RSA 4096 or ECDSA P-384 certificates. They are a safe interim
choice: a quantum attack on a certificate needs a quantum computer at the time
of the connection, and the traffic itself is already protected by the
post-quantum key exchange. NethServer 8 already follows this rule:

- [Let's Encrypt certificates](certificates.md#lets-encrypt-request-section) are
  requested with an RSA 4096 key;
- the self-signed certificate created at installation uses an RSA 4096 key.

If you [upload a certificate](certificates.md#custom-certificates-section),
choose an RSA 4096 or ECDSA P-384 key. From 15 March 2027, Chrome no longer
trusts certificates issued by a certificate authority with an ECDSA P-256 key.
To see the keys of the certificate chain:

```bash
openssl s_client -connect node.example.org:443 -showcerts </dev/null 2>/dev/null | grep -E '^ *[0-9] s:|a:PKEY'
```

Line `0` is the certificate of the server, the next lines are the certificate
authorities. In the output, `prime256v1` is a P-256 key and `secp384r1` a
P-384 key.
