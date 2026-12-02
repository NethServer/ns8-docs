---
title: Mail
---
# Mail

The Mail application is split into four main parts:

- [Postfix](https://www.postfix.org), an SMTP server for sending and receiving mail messages.
- [Dovecot](https://www.dovecot.org), an IMAP and POP3 server to read email, with Sieve language to organize it.
- [Rspamd](https://rspamd.com), an antispam filter, antivirus and attachments blocker.
- [ClamAV](http://www.clamav.net), an antivirus engine.

Benefits are:

- complete autonomy in electronic mail management
- avoid problems due to the Internet Service Provider
- ability to track the route of messages in order to detect errors
- optimized antivirus and antispam scan

:::note

The Software Center prevents you from installing more than one Mail application on the same node. However, other packages or applications binding the same TCP ports — such as Exim or Postfix installed by the Linux distribution — can still make Mail fail to start. Make sure no other service is using its ports before installing it.

:::

Other applications can integrate with Mail. For example:

- [WebTop](webtop.md) groupware.
- [Roundcube](roundcube.md) web mail client.
- [Imapsync](imapsync.md) schedules periodical fetch jobs or migrates emails from external IMAP servers to local user mailboxes.
- [Piler](piler.md) archives any message sent or received by Mail with the SMTP protocol.

## Configuration

Mail requires at least one [user domain](../installation/user_domains.md) already configured.

The first configuration wizard will require the following information:

- `Mail server hostname`: insert the mail server name, this should be the same name configured inside your [MX DNS record](https://en.wikipedia.org/wiki/MX_record).
- `Primary mail domain`: insert the mail domain, like `nethserver.org`; you will be able to add more domains later.

Then, select the user domain to be connected to the mail server. An email address will be created for every user in the selected domain.

## Domains {#email_domains}

Mail can handle an unlimited number of mail domains, which are configurable from the `Domains` page.

:::note

Deleting a domain does not delete any existing emails; all previously received messages are preserved.

:::

To add a new domain, click the **Create domain** button and enter the domain name, such as `mymail.org`, in the `Name` field.

You can define the domain’s email addresses by inheriting user and group names from the LDAP user domain using the following options:

- `Add user addresses from user domain`
- `Add group addresses from user domain`

If the corresponding option is enabled, user and group names are treated as valid email addresses. In the rare case where a user and a group share the same name, incoming messages addressed to that name are always delivered to the group members.

Similarly, the `Add alias addresses from user domain` option treats the LDAP `mail` attribute of every user in the user domain as a valid email address for the domain. Unlike the two options above, this flag is not tied to a single user or group name: if the same address value is set on the `mail` attribute of several users, messages sent to it are delivered to all of them.

Additional email addresses for the domain can also be configured, as explained in section [Addresses](#email_addresses). When an address matches both an entry on the `Addresses` page and one derived from a user or group name, or from a user's LDAP `mail` attribute, the explicit entry on the `Addresses` page always takes priority — see [Address resolution priority](#email_addresses-priority) for details.

Under the `Advanced` section, the `Accept unknown recipients` switch controls how to handle messages addressed to undefined recipients within the domain. By default, such messages are rejected. However, in some scenarios—such as during a mail domain migration—it may be useful to accept these messages and deliver them silently to a catch-all mailbox. This behavior can be enabled by turning on the `Accept unknown recipients` option.

### DKIM signature

DomainKeys Identified Mail ([DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail)) validates the identity of the sending MTA by adding a cryptographic signature to the message's MIME headers.

In the `Domains` page, click the three-dots menu on the domain card and select `Configure DKIM` to enable or disable the DKIM signature for messages. By default, DKIM signing is enabled for every domain, and the key value is displayed in both raw and Bind-compatible "zone file" formats.

DKIM signature headers are added only to messages sent through TCP ports 587 (submission) and 465 (smtps) when the "From" header matches one of the configured domains.

For DKIM to function correctly, ensure your public DNS is configured as follows, using the instructions provided by your DNS provider:

1.  Add a TXT record with the key `default._domainKey` to your public DNS service.
2.  Copy the key text provided and paste it into the DNS record data (RDATA) field.

To further protect against mail domain spoofing, consider adding DNS records for [DMARC](https://en.wikipedia.org/wiki/DMARC) (Domain-based Message Authentication, Reporting, and Conformance) and [SPF](https://en.wikipedia.org/wiki/Sender_Policy_Framework) (Sender Policy Framework).

## Mailboxes {#mail-mailboxes-settings}

The list of mailboxes is shown on the `Mailboxes` page. There are two types of mailboxes: users and public mailboxes.

### User mailbox

Each user has a personal mailbox. Enable the `Add user addresses from user domain` option under [Domains](#email_domains) to make any user name in the form *\<username\>@\<domain\>* a valid email address for delivering messages into it.

To disable a mailbox, select the `Disable` item from the three-dots menu on the mailbox line. See [Disabled mailboxes](#mail-disabled-mailboxes) for its effects.

Click the `Edit` item from the three-dots menu to set up the following options:

- `Forward messages`: forward messages to other email addresses (see below)
- `Custom mailbox quota`: override the quota configured from the [Settings](#mail_settings-section)
- `Custom spam retention`: override the retention configured from the [Settings](#mail_settings-section)

After enabling the `Forward messages` switch, messages are not delivered to the user's mailbox. They are sent to the `Forward addresses` list. This list can include both local users and groups, and external addresses. If you still want a local mailbox copy, enable `Keep a copy of messages on this server`.

Mail rewrites the SMTP envelope sender address of any message whose sender domain is not one of the Mail local domains, applying a Sender Rewriting Scheme (SRS) transformation in the form `SRS0=...@<local-domain>`. This happens whether or not the message ends up being forwarded, and keeps forwarded messages from being rejected by the destination's sender policy (SPF) checks.

This rewrite changes only the hidden envelope sender, never the visible `From`, `Subject`, or body of the message, so it is generally invisible to users and DKIM signing is preserved. It is still worth knowing about in corner cases, for example if the message is also archived through [Piler](piler.md), or if a Sieve rule filters on the envelope sender rather than on the `From` header.

If a bounce or delivery status notification is later sent back to the rewritten address, Mail verifies it and translates it back to the original sender, so delivery failures reach the original sender.

If a [default relay rule](#relay-rules-section) (a smarthost) is configured, this rewriting is automatically skipped instead: a deployment that relays all outgoing mail through another server is typically not a real, directly-delivering public mail server, and the rewritten sender would otherwise be rejected by the smarthost itself.

### Disabled mailboxes {#mail-disabled-mailboxes}

Disable the mailbox of the user accounts that do not need mail, such as the accounts of devices and services. A disabled mailbox gets no messages, and its user cannot access it:

- Messages sent to its user name address, or to the address in its LDAP `mail` attribute, are handled like messages to an address that does not exist: they are rejected, or delivered to the domain catch-all if `Accept unknown recipients` is enabled (see [Domains](#email_domains)).
- Group addresses skip it. A group whose members all have a disabled mailbox is handled like an address that does not exist.
- An address of the [Addresses](#email_addresses) page or a catch-all can still have it among its destinations: the other destinations receive the message, while the copy for the disabled mailbox is dropped, without notifying the sender.
- Its `Forward messages` settings are ignored.
- Its user cannot log in with IMAP, POP3 or SMTP. [Master users](#mail-master-users-settings) can still access its contents.

The mailbox contents are kept. To enable the mailbox again, select the `Enable` item from the three-dots menu: like disabling, the change applies at once.

A disabled mailbox is not the same as a disabled user account. To block the access of a person who leaves the organization, disable their account in the user domain instead (see [User and groups](../installation/user_domains.md#user_groups-section)): their mailbox still receives messages and applies its forward settings, so an administrator can access or forward them.

### Public mailbox

Public mailboxes can be shared among groups of users. The **Create public mailbox** button allows creating a new public mailbox and defining one or more owning groups and users. Public mailboxes can also be created by any IMAP client supporting IMAP ACL protocol extension (RFC 4314).

When a new public mailbox is created, the mail server will automatically add a new wildcard address valid for all existing mail domains, unless the mailbox name contains spaces or other characters not valid in an address.

The `postmaster` public mailbox is created automatically. By default it receives the mail sent to the `postmaster` address of every mail domain. It also receives the notices of the mail server itself about mail that could not be delivered because of resource or software problems, such as a full disk or an unreachable user domain.

:::warning
Mail server notices can contain sensitive data of the failed SMTP session. Grant access to the `postmaster` public mailbox only to administrators.
:::

### Restore a mailbox folder from a backup {#mailbox-selective-restore}

If the application has one or more backup destinations configured and a backup has already been executed, you can search for and restore a mailbox folder from a past backup snapshot of a specific user or public mailbox.

:::warning

The procedure does not calculate the disk space usage required for the restore. Ensure sufficient disk space is available before proceeding.

:::

1.  Navigate to the Mail application and open the Mailboxes page. Choose the `User mailboxes` or `Public mailboxes` tab to view a list of mailboxes. From the three-dots menu of the desired mailbox, select `Restore folder`.

2.  Select the backup destination from which to restore the folder. Loading remote destinations may take some time.

3.  Choose the date of the backup snapshot to restore. Snapshots are listed from newest to oldest.

4.  Select a folder from the list or start typing its name to filter the list.

    Press **Restore** to begin the restore process.

The selected folder will be restored into a subfolder of the mailbox named "Restored folder". If the subfolder already exists, it will be removed before restoring.

If the mailbox quota is exceeded during the restore process, it will be set to unlimited.

## Addresses {#email_addresses}

You can create an unlimited number of email addresses from the `Addresses` page, with a higher priority over email addresses implicitly inherited from the [Domains](#email_domains) configuration.

Each mail address is associated with one or more destinations. A destination can be of the following types:

- user mailbox
- public mailbox
- external email address

A mail address can be specific to one mail domain, or generic to all configured mail domains. In the latter case, we call it a "wildcard address". For example:

- Two domains are configured, *mydomain.net* and *example.com*
- A specific email address *goofy* for domain *example.com* corresponds to *goofy@example.com*.
- A wildcard email address *info* is bound to all domains: it is equivalent to both *info@mydomain.net* and *info@example.com*.

Sometimes a company forbids communications from outside the organization using personal email addresses. To change the *visibility* of an address, click on the three-dots menu and select the `Set as internal` action shortcut, or select `Edit` and enable the `Internal` check box under the `Advanced` section.

When an address is *internal* it cannot receive messages from the outside, but it can still be used as the sender address of outgoing messages, including messages sent to external recipients. An *internal* address can still receive messages from other authenticated users of the system, and from [trusted IP addresses](#mail-relay-settings).

An address derived from a user's LDAP `mail` attribute has no *internal* check at all. For example, suppose domain `example.com` has `Add alias addresses from user domain` enabled, and user `mrossi`'s `mail` attribute is set to `sales@example.com`: this address always accepts messages from outside, with no way to restrict it. To make it internal, create an explicit address `sales` for domain `example.com` on this page, with `mrossi` as destination, and enable the `Internal` check box on it: this explicit entry takes priority over the LDAP-derived one for both delivery and the *internal* check.

### Address resolution priority {#email_addresses-priority}

An email address may be defined in more than one way at the same time: as an explicit entry on this page (specific to a domain, or a wildcard valid for all domains), or implicitly derived from one of the [Domains](#email_domains) options that inherit names from the user domain — `Add user addresses from user domain`, `Add group addresses from user domain`, and `Add alias addresses from user domain` (which turns a user's LDAP `mail` attribute into an address). When the same address value comes from more than one of these sources, all matching entries are listed on this page as separate rows, but only one of them is actually used to deliver a message, following this priority order, from highest to lowest:

1.  A domain-specific address, as configured on this page.
2.  A wildcard address, as configured on this page.
3.  A group address, derived from the `Add group addresses from user domain` flag.
4.  A user address, derived from the `Add user addresses from user domain` flag.
5.  An address derived from a user's LDAP `mail` attribute, via the `Add alias addresses from user domain` flag.

Only the destinations of the highest-priority entry actually receive the message; entries with the same address but lower priority are ignored for delivery, even though they remain visible on this page.

The *internal* check is evaluated independently of this priority order: it is checked directly against the incoming recipient address before any of it is resolved to actual destinations, so it does not necessarily follow the entry that ends up delivering the message.

## Filter {#email_filter}

All transiting email messages are subjected to a list of checks that fall into two main categories, described in the following sections:

- Antivirus
- Antispam

[Bypass rules](#bypass-rules) can exclude messages from both kinds of checks.

Navigate to the `Filter` page to adjust their settings.

### Antivirus {#anti-virus}

The ClamAV antivirus component finds email messages containing viruses. Infected messages are discarded. Messages that match a [bypass rule](#bypass-rules) are not scanned. The virus signature database is checked for updates every hour.

The default ClamAV signatures database is normally disabled because it consumes a large amount of memory. Select the `Enable ClamAV official signatures` checkbox if desired.

ClamAV unofficial signatures are always active instead. It is possible to choose the desired signature rating level among *Low*, *Medium*, *High*. Bear in mind that higher ratings may lead to unwanted false positive matches, therefore good messages can be blocked.

Signature updates are fetched from third-party ClamAV signature sites; see [Mail outbound connections](#mail-outbound-connections).

### Antispam {#antispam-section}

The antispam component Rspamd analyzes emails by detecting and classifying [spam messages](https://en.wikipedia.org/wiki/Spamming) using heuristic criteria, predetermined rules and statistical evaluations of the content of messages.

The filter can also check if the sending server is listed in one or more DNS-based block lists (or [DNSBL](https://en.wikipedia.org/wiki/Domain_Name_System_blocklist)). A score is associated with each rule. The check generates outbound DNS queries to third-party DNS servers; see [Mail outbound connections](#mail-outbound-connections).

Rspamd does not use the DNS servers configured on the node. It sends its DNS queries to a local Unbound recursive resolver, which resolves each name by walking the DNS hierarchy, from the root servers down to the authoritative servers of the zone. Other checks rely on DNS too, such as the lookup of the sender domain's MX records.

:::warning

For correct spam filtering, other network devices, such as firewalls, must not block or redirect the outbound DNS queries of the Unbound resolver. If DNS lookups fail, the results of the DNS-based checks are wrong. For example, Rspamd adds the `MX_MISSING` symbol when the MX lookup of the sender domain fails, even if the domain has valid MX records, and raises the spam score of legitimate messages.

:::

Statistical (or [Bayesian](https://en.wikipedia.org/wiki/Naive_Bayes_spam_filtering)) filters, are special rules that evolve and quickly adapt analyzing messages marked as **spam** or **ham**.

Total spam score collected at the end of the analysis allows the server to decide what to do with a message.

The spam score thresholds can be configured under the `Antispam` section of the `Filter` page.

- `Spam flag threshold` determines the score value where a message is marked as spam. When a message has the spam flag set the consequent delivery action depends on the general settings of [mailboxes](#mail-mailboxes-settings).
- `Deny message spam threshold` instead regulates the score that is considered too high to accept a message. If the score exceeds this value, the filter rejects the message completely.
- Under the `Advanced` section it is possible to enable the `Greylist threshold`. When the message score exceeds this limit the filter asks the sender to try again the message delivery at later time. The *Greylist* spam-fighting method assumes that spammers dislike delivery retries. It is disabled by default because it introduces delivery delays also for legitimate senders.

To view message details, access advanced settings, or review recent Rspamd activity, see [Rspamd web interface](#rspamd-web-interface).

The Bayesian statistical filters can then be trained with any IMAP client by simply moving a message in and out of the Junk folder. As a prerequisite, the Junk folder must be enabled, as explained in [Mailboxes](#mail-mailboxes-settings).

- By *putting a message into the Junk folder*, the filters learn it is spam and will assign an higher score to similar messages.
- On the contrary, by *getting a message out of Junk*, the filters learn it is ham: next time a lower score will be assigned.

All users can train the filters using this technique.

:::note

It is a good habit to frequently check the Junk folder in order not to lose email wrongly recognized as spam.

:::

The bayesian filter training applies to all users on the system, not only the user that marked an email as spam or ham.

It is important to understand how the Bayesian tests really work:

- It does not outright flag messages as spam if they contain a specific subject, or sender address. It is only collecting specific characteristics of the message.

- A message can only be flagged one time. If the same message is flagged multiple times, it will not affect anything as the dynamic tests have already been trained by that message.

- The Bayesian filter **is not active until it has received enough information. This includes a minimum of 200 spams AND 200 hams (false positives).**

  As the system receives that information, the progress of bayesian filter training can be monitored from the Rspamd web UI.

### Bypass rules {#bypass-rules}

Bypass rules are a temporary workaround for exceptional cases, to receive messages that the filter would otherwise reject, for example because the sender's mail server is misconfigured. A message that matches a bypass rule skips both the antivirus and the antispam checks.

Needing a bypass rule for a long time is a symptom that something else needs fixing, for example the sender's SPF, DKIM or DMARC records, or the spam thresholds. Remove each rule as soon as the problem is solved.

Open the `Bypass rules` page from the `Filter` page to define a set of rules based on the following criteria:

- Sender IP address or network (CIDR format).
- Complete sender email address.
- Sender email domain (exact match).
- Complete recipient email address.
- Recipient email domain (exact match).

:::warning

A message that matches a bypass rule is delivered even if it contains a virus. Use bypass rules sparingly, temporarily, and only in exceptional cases.

:::

Sender address and domain rules match both the *envelope sender address* and the address in the message's "From" header. The two addresses differ, for example, when a newsletter service or a mailing list sends a message on behalf of the sender. Recipient rules match the envelope recipient addresses.

Both sender addresses are easy to forge: anybody can send a message that appears to come from a sender listed in a bypass rule. Add only senders you trust, and prefer complete email addresses to whole domains. Never add your own mail domains, or the domains of public email providers.

To find the envelope sender address of a message, or to check which rule matched it (symbols starting with `BYPASS_`), see the **History** tab of the [Rspamd web interface](#rspamd-web-interface).

### Rspamd web interface {#rspamd-web-interface}

The Rspamd web interface can be opened by clicking the **Open Rspamd** button in the top-right corner of the Filter page or by browsing to `https://<yourIP>/rspamd` or `https://<yourFQDN>/rspamd`. You will need your cluster-admin credentials to log in.

It provides access to the advanced configurations and overviews of Rspamd, for example the **Scan/Learn** tab to train Rspamd or the **History** tab to view and analyze incoming emails.

The **Configuration** tab contains lists at the bottom. Rejecting emails can be configured here.

To reject emails by specific sender email addresses, the `/var/lib/rspamd/block_sender.map` list needs to be configured, for example to add `user@domain.tld`.

To reject emails by domain, add for example `domain.tld` to the `/var/lib/rspamd/block_sender_domain.map` list.

To reject emails by top-level domain or domain suffix, `.tld` or `.domain.tld` may be added to the `/var/lib/rspamd/block_sender_domain_suffix.map` list.

Unlike bypass rules, these lists match only the envelope sender address, not the "From" header.

Do not modify the other lists, as they are preconfigured.

## Queue

The `Queue` page shows the status of the Postfix mail queue. Under normal conditions the queue should be empty because messages are immediately exchanged between mail servers.

If the mail queue contains some messages, try to click the **Refresh** button to quickly check if the condition is temporary.

As alternative, trigger an immediate new delivery attempt with the button **Resend all**, or remove all messages from the queue with **Delete all**.

The same actions can be selectively executed for each message in the queue, from its three-dots menu. The message delay reason, queue ID, arrival time, size, sender, and recipients can be inspected with the `See details` action.

:::tip

The `Message ID` value can be used to search the message in both [Rspamd web interface](#antispam-section) and [System logs](../configuration/log_server.md).

:::

If the delay reason is not resolved, and the message is not deleted, the message is returned to the sender after a configurable amount of time. Click the **Settings** button to modify it. See [Queue settings](#queue-settings-section) for details.

## IMAP actions logging {#imap-actions-logging}

Every IMAP action performed by a mailbox (message copy, move, delete, flag change, etc.) is automatically logged by Dovecot, with no configuration required.

:::note

In NethServer 7, this behavior had to be enabled manually and log records were written to `/var/log/maillog`. In NethServer 8, IMAP action logging is active by default and records are sent to the systemd journal, alongside all other application logs.

:::

A typical log line looks like this:

    Jul 16 13:14:55 ns8n5 dovecot[800053]: imap(giacomo)<292043><M5jYwLNWqL0FWtKZ>: copy from junkmail: box=Trash, uid=150402, msgid=<fMTVu1SvzxtvoELljucuFKu5Wt2ETy7SPfkwWtWlQ@localhost>, from=Su <9srwu0x@top.hulsingcrm.com>, subject=Re: Vsol PON/Wireless CPE Manufacturer & FTTX Solution Provider, flags=(\Seen)

The fields have the following meaning:

- `imap(<user>)`: the mailbox owner performing the action.
- `<pid>`: the process ID of the IMAP session.
- `<session-id>`: a unique identifier of the IMAP session.
- `<action>`: the action performed, e.g. `copy`, `move`, `expunge`, `mailbox_delete`, `save`, or a flag change.
- `box`: the mailbox folder involved (source folder for `copy`/`move` actions).
- `uid`: the message UID within the mailbox.
- `msgid`: the message-id header of the email.
- `from`: the sender address of the message.
- `subject`: the message subject.
- `flags`: the IMAP flags currently set on the message (e.g. `\Seen`, `\Answered`, `\Deleted`).

These records can be searched and viewed like any other application log, see [System logs](../configuration/log_server.md).

## Relay {#relay-rules-section}

When a message is received from another mail server (MTA), or from a mail user agent (MUA), Postfix determines if and how to relay it towards its final destination. This decision is typically based on relay authorization and the domain suffix of the recipient address.

- If the domain is handled by Postfix (i.e. it is listed in [Domains](#email_domains)) the message is delivered locally.
- Otherwise, if the domain is external and relay authorization is valid, the destination server (also known as the "next-hop" server) is resolved using an MX DNS query.

The `Relay` page allows to configure a set of rules that overrides the external domain resolution based on DNS.

To configure IP-based relay authorization, see [Relay settings](#mail-relay-settings).

### Rules priority

Relay rules can be of three types:

1.  Recipient rule.
2.  Sender rule.
3.  Default rule. Only one default rule is allowed.

The rules evaluation order is Recipient, Sender, Default: the first matching rule is applied. A match occurs based on the message sender or recipient, or if a default rule (that one matching any sender and recipient) is defined.

Sender and Recipient matches can be an exact correspondence of the full email address, or match only the domain suffix. In the rules evaluation order, exact match is evaluated before the domain suffix match.

### Managing rules

Click on button **Add relay rule** to define a Sender or a Recipient rule. Specify the rule type and subject value (sender or recipient), then fill the remaining fields:

- **Hostname**, the name or IP address of the server where the message is relayed if the rule match.
- **Port**, the TCP port number used by the server.
- **Authentication**. If the server requires SMTP authentication provide the necessary credentials here.
- **TLS**. Enable this switch if the server expects TLS or STARTTLS encryption. It is recommended to enable it to encrypt both credentials and data during SMTP connections.

The **Set default rule** defines a rule that matches if none of the remaining rules do, or if no rule is defined at all. This type of rule is used to configure a [smarthost](https://en.wikipedia.org/wiki/Smart_host), a mail server where mail messages for external domains is relayed.

When a Default or Recipient rule is created or modified, existing rules of the same type with the same Hostname and Port combination are updated automatically. The new TLS and Authentication settings are applied collectively to these rules. This ensures that messages sent through a given Hostname and Port use consistent credentials and TLS preferences, regardless of the destination address.

Once created, a rule can be edited, disabled or deleted from the three-dots menu. When a rule is edited, the rule type and subject cannot be changed: delete it instead.

See also [Relay settings](#mail-relay-settings) for other configurations about the relay of messages towards other mail servers. In the `Relay` page, the **Settings** button leads to them.

## Settings {#mail_settings-section}

Application settings are split up and accessible under the cards described by the following sections.

### General settings {#mail-general-settings}

The following values are set at application first configuration time. They should not be changed in production:

- `Mail server hostname` configures how the MTA identifies itself with other MTAs. To successfully receive email messages, use this host name to configure the following DNS records:
  - `A` record, resolving the Mail server hostname to the public and static IP address of the server.
  - `PTR` record, resolving back the IP address to the Mail server hostname.
  - `MX` records, one for each mail domain handled by the Mail application.
  - `TXT` records, as specified by DKIM, SPF and DMARC.
- `User domain` selects a LDAP database with user, groups and passwords. If the DB is changed existing mailboxes are not removed! A mailbox is still accessible if the same user name is present in both the old and the new database.

### Mailboxes

Under the `Mailboxes` card you can configure the `Default mail quota`.

If the general mailbox quota is enabled, the `Mailboxes` page summarizes the quota usage for each user. This summary is updated when a user logs in or a message is delivered.

Under the `Shared mailboxes` section, `Shared seen` selects if the IMAP *seen* flag is shared or not with other users. In general, the *seen* flag is used to mark if a message has been read or not. In a shared mailbox, each user can access the same message.

- If users accessing the shared mailbox prefer to know if a mail has already been read by someone else, set `Shared seen` to `enabled` (default).
- If users accessing the shared mailbox are not interested if a message has been already read by someone else, set `Shared seen` to `disabled`.

Messages marked as **spam** (see [Filter](#email_filter)) can be automatically moved into the `Junk` folder by enabling the option `Move spam to junk folder`. Spam messages can be expunged automatically after a period of time. You can configure it from the `Default spam retention` option.

### Master users {#mail-master-users-settings}

Under the `Master users` card, you can setup a user that can impersonate another user, gaining full rights to any mailbox contents and folder permissions.

Credentials are accepted by the IMAP server:

- user name of the master user, e.g. `master`
- master user password

For instance, to access as `john` with root password `secr3t`, use the following credentials:

- user name: `john*master`
- password: `secr3t`

### Queue settings {#queue-settings-section}

The `Maximal queue lifetime` parameter defines how many hours a message can remain in the mail queue before it is returned to the sender.

The default value, 120 hours (5 days), is the retry time suggested by RFC 5321. Lower values might be set to warn the sender early if some error occurs. For example, if the remote mail server refuses a message because our IP address is in a public block list, the message sender will be notified after 5 days: it might be considered too late.

### Relay settings {#mail-relay-settings}

This section controls the Mail application configuration for special scenarios, described in the following sections.

#### IP-based relay

Some old mail clients, like scanners, which provide limited software capabilities, might not support SMTP authentication or encryption: in this case it is possible to authorize the relay of messages to external domains by looking at their IP address instead of the usual credentials check.

List the IP address of such devices in the `Allow relay from these IP addresses` field. The address can be in IPv4 or IPv6 format. The IP based policy can be spread to a whole network, specifying it in CIDR format.

For example, a value for the field can be

    192.168.12.42
    10.77.4.0/24

The IP address *192.168.12.42* (e.g. a document scanner) and the clients in the network subnet *10.77.4.0/24* can send mail messages without providing SMTP authentication.

#### Sender/login correspondence

To avoid the unauthorized use of email addresses and the sender address spoofing within the organization, enable the `Enforce sender/login match` switch.

If the switch is enabled the sender address of a message must correspond to the login name used by the mail client to connect with the mail server. Search the login name in the [Addresses](#email_addresses) page to see what are the addresses it can use.

For example, with that switch enabled, if user `john` has email address `john.doe@example.org` he cannot write an email message with a different sender address, like `sarah.smith@example.org`.

If the switch is disabled, as per default Mail configuration, an authenticated mail client is allowed to send messages using any sender address, so back to our example `john` could write the message also as `sarah.smith@example.org`.

:::warning

If you decide to enable the switch consider that public mailboxes and LDAP group addresses are not evaluated for the login/address correspondence.

:::

#### Mail archive {#mail-archive-section}

The `Always BCC` switch controls a feature often required by mail archiving solutions.

The acronym BCC stands for Blind Carbon Copy. When the switch is enabled, enter a value in the `Always BCC address` field: this address will receive a hidden copy of any email message sent or received by the Mail server.

:::tip

Making a hidden copy of private email messages is a privacy-sensitive feature. Ensure its use complies with your country's privacy laws, regulations, and company policies.

:::

The [Piler application](piler.md) can automatically configure this field with the appropriate value, such as `archive@piler1` or similar. In this case, changing the address might prevent Piler from archiving new messages.

## Client configuration {#email_clients}

The following TCP ports, using implicit TLS as recommended by RFC 8314, should be used:

- 993 imaps
- 995 pop3s
- 465 submissions

TCP port 25 is reserved for mail transfers between MTA servers; clients must not use it.

Authentication supports the following variants:

- LOGIN
- PLAIN

The following TCP ports are still available for legacy environments relying on STARTTLS:

- 143 imap
- 110 pop3
- 587 submission

:::note

When a mailbox is created, only the `Inbox`, `Trash`, and `Junk` folders exist. The `Drafts` and `Sent` folders are created automatically only at the first login into Roundcube or WebTop.

If a third-party IMAP client is configured before the first Roundcube or WebTop login, it may create its own `Drafts`/`Sent` folders using localized names (e.g. `Brouillons`/`Éléments envoyés` in French). These are not recognized as equivalent to the standard folders, so a later webmail login can create duplicate `Drafts`/`Sent` folders alongside them. To avoid this, log into Roundcube or WebTop at least once before configuring any other IMAP client.

:::

Refer to the [Webtop application](webtop.md#email_autoconfig) for the implementation of automatic configuration protocols like Autodiscover and Autoconfig.

## Mail outbound connections {#mail-outbound-connections}

The Mail application generates outbound SMTP traffic towards other mail servers, as well as DNS, HTTPS, and RSYNC traffic for antispam and antivirus checks.

| Purpose | Host name | Port | Protocol | Notes |
|----|----|----|----|----|
| SMTP session | \<any\> | 25 | SMTP | Outbound connection to remote MTA |
| DNS queries | \<any\> | 53 | DNS | Recursive DNS queries of the Rspamd local resolver (Unbound), from root servers to authoritative servers |
| DQS queries | \<any\> | 53 | DNS | Spamhaus Data Query Service DNS queries |
| ClamAV DB updates | database.clamav.net, sigs.interserver.net, cdn.rfxn.com, signatures.malware.expert, lists.malwarepatrol.net, www.sanesecurity.com, www.securiteinfo.com, urlhaus.abuse.ch, raw.githubusercontent.com | 443 | HTTPS | Fetch official and unofficial ClamAV signatures |
| ClamAV DB updates | rsync.sanesecurity.net | 873 | RSYNC | Fetch official and unofficial ClamAV signatures |

Summary of Mail outbound connections

Notes

- Rspamd sends all its DNS queries, including DNSBL and DQS queries, to a local Unbound recursive resolver. Unbound does not forward them to the DNS servers configured on the node: it queries the DNS hierarchy directly, starting from the root servers down to the authoritative servers of each zone. Allow outbound DNS traffic (port 53, UDP and TCP) to any destination, and make sure other network devices do not block or redirect it, otherwise spam filtering is not accurate; see [Antispam](#antispam-section).

- Postfix and Dovecot do not use Unbound: they resolve names with the DNS servers configured on the node, for example to find the MX records of recipient domains. After you change those DNS servers, restart the Mail application; see [Name resolution](../installation/system_requirements.md#resolv-conf).

- The complete list of host names has been extracted from the [clamav-unofficial-sigs](https://github.com/extremeshok/clamav-unofficial-sigs) source code.

- Obtain a complete list of DNSBL/DQS servers with this command on the node where Mail is installed:

      runagent -m mail1 podman exec rspamd rspamadm configdump rbl | grep "rbl = "
