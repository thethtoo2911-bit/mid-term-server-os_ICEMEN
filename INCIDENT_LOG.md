# Incident Log

Group: ICEMEN. Members: Aung Zay Oo (6705140079), Thet Naing Tun (6705140062), Aung Khant Ko (6705140063), Thet Htoo San (6705140080), Nyan Moe Aung (6705140058).
Company / domain: NovaPeak / novapeak.lab. Checker ID: lab01.

Evidence: original session.log and checker_result.txt. Excerpts below are transcribed from actual recorded output; terminal control sequences and repeated prompt text are omitted for readability. The original recording is unchanged. The first recorded session begins with 11/25 and ends after repairs at 25/25. The second appended session verifies the already repaired state. Commands were applied in a batch, then validated together; the final confirmations establish combined recovery, not isolated per-change experiments. AI preparation preceded this live work.

The group has supplied investigator attribution below. This is a group declaration, not identity evidence extracted from the shared root@ubuntu prompt. Repository commit authorship must be verified separately; uploading a file does not establish earlier discovery.


---

## Group-Confirmed Investigators and Supporting Roles

The group provided the following component-based investigator attribution. Fault numbering below follows the incident headings. These names are group-confirmed; the recording itself uses a shared root account. GitHub accounts identify intended authors, not completed commit activity.

| Incident | Component | Group-confirmed investigator | Student ID | GitHub account |
| --- | --- | --- | --- | --- |
| Fault 1 | Inbound UDP DNS firewall DROP | Thet Htoo San | 6705140080 | thethtoo2911-bit |
| Fault 2 | Missing forward-zone file path | Thet Htoo San | 6705140080 | thethtoo2911-bit |
| Fault 3 | Incorrect api A record | Thet Naing Tun | 6705140062 | ThetNH |
| Fault 4 | DHCP advertises public DNS | Aung Khant Ko | 6705140063 | 6705140063-wq |
| Supporting verification | BIND query settings and recorded reachability review | Aung Zay Oo | 6705140079 | 6705140079-maker |
| Final verification | Client resolution and checker review | Nyan Moe Aung | 6705140058 | NyanMoeAung-6705140058 |

BIND query settings, reverse record data and lan0 interface selection were already correct; reviewing/exporting them is not an additional repaired fault. The reference to nft in the previous table is omitted because the recorded diagnostic commands use iptables.

---

## Fault 1: Firewall drops inbound UDP DNS

- **Symptom (what we observed):**

Both client and localhost UDP DNS queries timed out. An active named service alone did not prove that DNS packets could reach it.
```text
;; communications error to 192.168.19.10#53: timed out
;; no servers could be reached
;; communications error to 127.0.0.1#53: timed out
```

- **Hypothesis (what we suspected and why):** An INPUT rule dropping all UDP destination-port 53 traffic could block both paths. Timeouts alone are not proof of a firewall fault, so the rule listing was inspected.

- **Proof (the command that confirmed the cause):**

```bash
iptables -L INPUT -n -v --line-numbers
```
```text
Chain INPUT (policy ACCEPT 167 packets, 21974 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1        4   324 DROP       17   --  *      *       0.0.0.0/0            0.0.0.0/0            udp dpt:53
```

- **Fix (what we changed):**

```bash
iptables -D INPUT -p udp --dport 53 -j DROP
```
Only the matching injected rule was removed. No firewall flush was used.

- **Confirmation (output showing it now works):**

In the second recorded session, INPUT had no listed rules and the client SOA query returned status NOERROR with flags qr aa rd. C1 passed. Repeating the deletion later produced `iptables: Bad rule (does a matching rule exist in that chain?).` This was a repeated deletion of an already absent rule, not a newly discovered failure. The later checker remained 25/25. No before/after TCP comparison was recorded.

- **Found/proved by:** Thet Htoo San (6705140080; GitHub: thethtoo2911-bit), as confirmed by the group. The shared root recording does not independently identify the operator.

---

## Fault 2: Forward zone references a nonexistent file

- **Symptom (what we observed):**

C4 reported named-checkconf -z FAILED while the zone file itself passed named-checkzone. This suggested a declaration/loading problem rather than merely invalid record syntax.

- **Hypothesis (what we suspected and why):** The configured master file path could differ from the actual existing zone file.

- **Proof (the command that confirmed the cause):**

```bash
named-checkconf -z
grep -n file /etc/bind/named.conf.local
ls -l /etc/bind/
```
```text
zone novapeak.lab/IN: loading from master file /etc/bind/db.MISSING failed: file not found
zone novapeak.lab/IN: not loaded due to errors.
_default/novapeak.lab/IN: file not found
3:      file "/etc/bind/db.MISSING";
8:      file "/etc/bind/db.novapeak.lab.rev";
```
The directory listing showed db.novapeak.lab existed and was owned by bind:bind.

- **Fix (what we changed):**

```bash
sed -i 's#db.MISSING#db.novapeak.lab#' /etc/bind/named.conf.local
```
After the repair batch, named was restarted together with DHCP.

- **Confirmation (output showing it now works):**

```text
zone novapeak.lab/IN: loaded serial 2024010102
zone 19.168.192.in-addr.arpa/IN: loaded serial 2024010102
```
Both named-checkzone commands returned OK. The later client SOA query returned NOERROR with the aa flag; checker C4 and C1 passed.

- **Found/proved by:** Thet Htoo San (6705140080; GitHub: thethtoo2911-bit), as confirmed by the group. The shared root recording does not independently identify the operator.

---

## Fault 3: api A record contains the gateway address

- **Symptom (what we observed):**

Client forward queries failed before repair, so no successful pre-repair wire answer of .1 was captured. The incorrect configured record was proved directly.

- **Hypothesis (what we suspected and why):** The api record used .1, the assigned gateway option, instead of the expected application address .40 reported by the checker.

- **Proof (the command that confirmed the cause):**

```bash
grep -n api /etc/bind/db.novapeak.lab
```
```text
7:api IN A 192.168.19.1
```
The baseline C2 message expected api at 192.168.19.40 but received no answer because other DNS faults also blocked lookup.

- **Fix (what we changed):**

```bash
sed -i 's/^api .*/api IN A 192.168.19.40/' /etc/bind/db.novapeak.lab
sed -i 's/2024010101/2024010102/' /etc/bind/db.novapeak.lab /etc/bind/db.novapeak.lab.rev
```
Both serials advanced; the reverse record data was already correct and was not repaired.

- **Confirmation (output showing it now works):**

```bash
ip netns exec client dig @192.168.19.10 api.novapeak.lab +short
```
```text
192.168.19.40
```
C2 reported all four A records correct. The final exported forward zone contains the corrected api record.

- **Found/proved by:** Thet Naing Tun (6705140062; GitHub: ThetNH), as confirmed by the group. The shared root recording does not independently identify the operator.

---

## Fault 4: DHCP advertises public DNS instead of company DNS

- **Symptom (what we observed):**

The client obtained 192.168.19.104, but the baseline checker reported:
```text
C9   DHCP advertises 8.8.8.8, expected the company DNS 192.168.19.10 -- this is the integration the whole project is about
C11  using the leased resolver 8.8.8.8, www did not resolve to 192.168.19.20 (got nothing).
```
The latter line is an excerpt; the original full diagnostic is preserved in session.log.

- **Hypothesis (what we suspected and why):** DHCP leasing worked, but its DNS option directed clients away from the authoritative local server. Correct records alone would not fix the resolver learned through DHCP.

- **Proof (the command that confirmed the cause):**

```bash
grep -n domain-name-servers /etc/dhcp/dhcpd.conf
cat /etc/default/isc-dhcp-server
```
```text
8:      option domain-name-servers 8.8.8.8;
INTERFACESv4="lan0"
INTERFACESv6=""
```
C6–C8 and C10 already passed. This supported a resolver-option fault rather than a broken pool or interface selection.

- **Fix (what we changed):**

```bash
sed -i 's/8.8.8.8/192.168.19.10/' /etc/dhcp/dhcpd.conf
dhcpd -t -cf /etc/dhcp/dhcpd.conf
systemctl restart named isc-dhcp-server
systemctl is-active named isc-dhcp-server
```
The validation printed no syntax error; the service query returned active twice.

- **Confirmation (output showing it now works):**

```text
[   3/3 ] C6   client obtained a lease: 192.168.19.104
[   3/3 ] C9   DHCP advertises the company DNS (192.168.19.10)
[   3/3 ] C11  client resolves www via the leased resolver
```
The checker renewed the client lease and verified the advertised resolver and end-to-end lookup. The actual exported configuration agrees.

- **Found/proved by:** Aung Khant Ko (6705140063; GitHub: 6705140063-wq), as confirmed by the group. The shared root recording does not independently identify the operator.

## Final verification

```text
  [   2/2 ] C4   named-checkconf -z clean; named-checkzone clean
  [   2/2 ] C5   dhcpd -t clean; service running
  [   2/2 ] C1   named is authoritative for novapeak.lab and reachable from the client.
  [ 3.0/3 ] C2   all four A records correct
  [   2/2 ] C3   reverse lookup of 192.168.19.10 returns ns1.
  [   3/3 ] C6   client obtained a lease: 192.168.19.104
  [ 2.0/2 ] C7   pool+netmask correct
  [   2/2 ] C8   gateway advertised correctly
  [   3/3 ] C9   DHCP advertises the company DNS (192.168.19.10)
  [   1/1 ] C10  company domain advertised
  [   3/3 ] C11  client resolves www via the leased resolver
  --------------------------------------------------
  TOTAL: 25.0 / 25
```

The reverse lookup also returned ns1.novapeak.lab. Both named and isc-dhcp-server reported active. The successful technical outcome does not establish the manual incident-log or AI-critique marks.
