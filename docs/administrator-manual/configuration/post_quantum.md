---
title: Post-quantum cryptography
sidebar_position: 9
---

# Post-quantum cryptography {#post-quantum-cryptography}

NethServer 8 encrypts the traffic of its web pages, mail, applications and
nodes, so that nobody can read it. Today's encryption is safe, but a powerful
**quantum computer**, which may exist in the future, could break it. Someone
could record encrypted traffic today and decrypt it years later.

**Post-quantum cryptography** is a new kind of encryption that resists quantum
computers. NethServer 8 already uses it in many places. It uses it only when
the other side (a browser, a mail client, another server) supports it too, so
old clients keep working as before. Updates do not change the settings of
existing nodes: this page explains what to change by hand.

:::tip In short

- Keep NethServer 8 and its applications up to date.
- On existing Rocky Linux 9 nodes, [change the crypto policy](#rocky-linux-9).
- On existing clusters, [add the key to the cluster VPN](#cluster-vpn-existing-nodes).
- When you create keys and certificates, use RSA 4096 or ECDSA P-384.

:::

## What matters now {#what-matters-now}

- **Key exchange** protects the traffic. It is the urgent part: recorded
  traffic can be decrypted later. The post-quantum key exchange is available
  now. It is a hybrid: `X25519MLKEM768`, or `mlkem768x25519-sha256` in SSH. It
  stays safe as long as one of its two algorithms holds.
- **Authentication** proves who is on the other side, with certificates and
  SSH host keys. A fake needs a quantum computer during the connection, so
  recorded traffic stays safe. Post-quantum certificates and SSH host keys
  (ML-DSA) are not available yet.

As general advice, when you create keys and certificates, use RSA 4096 or
ECDSA P-384. Avoid ECDSA P-256, Ed25519, RSA 2048 and DSA.

## Status in NethServer 8 {#status}

| Connection | Post-quantum key exchange | What to do |
|---|---|---|
| Web interface and web applications (port 443) | Yes | Nothing |
| Mail: SMTP and IMAP | Yes, when the client or the other server supports it | Nothing |
| Applications that connect to other servers, like backups and imapsync | Yes, when the other server supports it | Nothing |
| Chat: ejabberd (ports 5222, 5223, 5269, 5280, 5443) | Yes, when the client or the other server supports it | Nothing |
| SSH and system tools on Debian 13 | Yes | Nothing |
| SSH and system tools on Rocky Linux 9 | New nodes: yes. Existing nodes: no | [Change the crypto policy](#rocky-linux-9) |
| Cluster VPN: user directory, Redis, logs and metrics between nodes | New nodes: yes. Existing nodes: no | [Add the VPN key](#cluster-vpn-existing-nodes) |
| Samba Active Directory, LDAPS (port 636) | No, and no setting adds it | Use an RSA 4096 or ECDSA P-384 certificate |
| WebTop connections to other servers | No | Nothing: inside the cluster they use the VPN or stay on the node |

## SSH and system tools on Rocky Linux 9 {#rocky-linux-9}

On Rocky Linux 9 the **crypto policy** sets the algorithms of SSH and of system
tools like `dnf`. The `DEFAULT` policy has no post-quantum key exchange,
`DEFAULT:PQ` adds it. Applications run in containers and ignore the policy.

The installer sets `DEFAULT:PQ` on new nodes whose policy is `DEFAULT` or
`LEGACY`, and leaves other policies, like `FUTURE` or `FIPS`, alone.

`DEFAULT:PQ` refuses the SSH CBC ciphers and the SHA-1 key exchange, which the
`LEGACY` policy of some cloud images allows: update very old SSH clients. DSA
keys and RSA keys smaller than 2048 bits stop working.

To change an existing node, run as `root`:

```bash
update-crypto-policies --set DEFAULT:PQ
systemctl restart sshd
```

SSH uses the new policy at once: open sessions stay open. Other services read
the new policy when they start again: reboot the node at a good moment, for
example in a maintenance window. Then
[check the key exchange](#check-key-exchange).

To go back, set the old policy, for example `DEFAULT`, and reboot:

```bash
update-crypto-policies --set DEFAULT
systemctl reboot
```

## Cluster VPN {#cluster-vpn}

Nodes talk through a WireGuard VPN, with the leader in the middle. WireGuard
has no post-quantum key exchange, but a **preshared key** protects the
recorded traffic.

A node that [joins the cluster](cluster.md#add-node) gets the key
automatically. Before you add a node or
[promote a node to leader](cluster.md#node-promotion-section), update the core
of the cluster.

Existing nodes keep working without the key. A node can't be removed and
joined again, so turn the key on with the command below.

### Add the key to existing nodes {#cluster-vpn-existing-nodes}

One command on the leader turns the key on for every node at the same time:
you do not need to go one worker at a time.

:::warning

Before you start:

- update the core of every node: go to `Software Center`, open the three-dots
  menu, select `Core applications` and click **Update core**;
- every node must be on;
- no NethServer 7 node must be connected for a
  [migration](../../tutorial/migration.md): it can't use the key and loses its
  VPN link. Complete the migration first;
- choose a quiet moment: the VPN can stop for a few seconds.

:::

1.  On the leader, run this command. It prints nothing.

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

2.  Wait about 30 seconds, then run `wg show wg0` on the leader. It lists one
    `peer` for each worker, with its VPN address in `allowed ips`, for example
    `10.5.4.2/32`. Each peer must show `preshared key: (hidden)` and a
    `latest handshake` a few seconds old.

The key stays after a reboot.

## Check the key exchange {#check-key-exchange}

From a computer with OpenSSL 3.5 or later, check the web interface and the mail
ports. The output must show `X25519MLKEM768`. If it shows nothing, the server
does not support it.

```bash
openssl s_client -connect node.example.org:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect mail.example.org:993 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect mail.example.org:587 -starttls smtp -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

From a computer with OpenSSH 9.9 or later, check SSH. The output must show
`mlkem768x25519-sha256`, not `curve25519-sha256`.

```bash
ssh -v root@node.example.org true 2>&1 | grep 'kex: algorithm'
```

## Post-quantum certificates {#post-quantum-certificates}

Post-quantum (ML-DSA) certificates wait for Let's Encrypt, which plans them for
2027, for browsers and for Traefik. Until then, NethServer 8 uses RSA 4096 keys
for Let's Encrypt certificates and for its self-signed certificate. If you
[upload a certificate](certificates.md#custom-certificates-section), use an
RSA 4096 or ECDSA P-384 key: from 15 March 2027 Chrome no longer trusts
certificates issued by a certificate authority with an ECDSA P-256 key.
