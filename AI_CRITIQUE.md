# AI Usage and Critique

Group: ICEMEN. Members: Aung Zay Oo (6705140079), Thet Naing Tun (6705140062), Aung Khant Ko (6705140063), Thet Htoo San (6705140080), Nyan Moe Aung (6705140058).

## Part 3a: Declaration (required)

| AI tool | What we used it for |
| --- | --- |
| ChatGPT | Source/archive inspection; proposed repair and diagnostic commands; assistance reviewing actual lab outputs and exporting files; drafting and revising documentation; evaluating the actual Gemini response against the recording and supplied grader source. The precise underlying ChatGPT model label was not supplied. |
| Google Gemini, identified in the group-supplied reply as Gemini 3 Pro | Diagnosed the supplied pre-repair observations, proposed minimal fixes and verification commands for four faults, and discussed assumptions and misleading shortcuts. The response explicitly states it executed no commands. The group supplied the response for comparison on 26 October 2026; the exact original interaction time and model identity were not independently verified. |

These are the two main tools confirmed by the group. The earlier draft's unverified Claude attribution is not used as evidence for this comparison. If any additional tool was actually used, that use must also be declared.

## Part 3b: Confirm you diagnosed first

AI-assisted source inspection and fault identification preceded the recorded live diagnosis. We cannot claim that our initial diagnosis was entirely independent or that the assignment's diagnosis-first sequence was fully preserved. This is disclosed rather than retroactively changed. The comparison with the actual Gemini reply was completed after the recorded lab evidence was available.

The recording contains a repair session on 26 October 2026, 06:25:59–06:27:50 UTC, followed by a verification session at 06:55:49–06:56:49 UTC. The first progresses from 11/25 to 25/25; the second begins with the repaired state. Repairs were batched before combined verification. The instructor must assess the chronology against the assignment requirement; a later comparison cannot erase earlier AI assistance.

## Part 3c: Putting the AIs to the test

### Inputs and comparison method

ChatGPT initially received the scenario archive and handout and later the actual lab outputs and exported recording. Gemini received a description of the same pre-repair faults, not access to a live server. Thus this is an evidence-based retrospective comparison, not a blinded experiment with identical initial context. Gemini's prompt explicitly stated the required domain, DNS address, api address, lan0 binding and client namespace, and these observations:

1. Client and localhost UDP DNS timeouts.
2. An INPUT DROP rule for UDP destination port 53.
3. named-checkconf -z reports db.MISSING while db.novapeak.lab exists.
4. api maps to 192.168.19.1 rather than the required .40.
5. DHCP leases .104 but advertises 8.8.8.8; company names do not resolve.
6. Both services are active.

The prompt requested likely causes, supporting evidence, minimal repairs, verification and uncertainty. Since the faults were substantially disclosed in these inputs, identifying all four is not evidence that either tool independently discovered hidden live faults. The evaluation instead asks whether its repair and verification advice fits the actual environment.

### Fault-by-fault comparison

| Fault (in our words) | We found it? | AI #1: ChatGPT | AI #2: Gemini 3 Pro, as identified in supplied reply | Was each AI actually right? |
| --- | --- | --- | --- | --- |
| INPUT rule drops UDP DNS | Confirmed by live timeouts and a DROP rule with packet counters, after AI preparation | Identified the injected rule and recommended deleting only the matching rule | Recommended iptables -D INPUT -p udp --dport 53 -j DROP; warned against flushing rules and relying on localhost alone | Both correct on the minimal repair. The later INPUT listing has no rule rows, client SOA returns NOERROR with aa, and C1 passes. Gemini's broad assertion about timeouts is qualified below. |
| Forward-zone declaration points to db.MISSING | Confirmed by named-checkconf and the actual file listing | Recommended pointing the declaration to db.novapeak.lab | Recommended correcting the full file path and checking loading and permissions | Both correct on the path. named-checkconf changes from missing-file failure to successful load; C4 and authoritative C1 pass. Gemini's example restarts before showing validation, which we would reverse. |
| api contains gateway .1 instead of app .40 | Confirmed by actual grep output; no pre-repair successful wire answer was captured | Recommended api .40 and advancing SOA serial | Recommended api .40, advancing serial and reloading; supplied a sed substitution | Both correct on required data. The actual client returns .40 and C2 passes. Gemini's GNU sed expression was checked separately on a disposable input line and produced api IN A 192.168.19.40; this was not a live lab repair. Its code does not itself implement the stated serial increment. |
| DHCP advertises 8.8.8.8 | Confirmed by configuration and baseline C9/C11; the lease itself already works | Recommended company DNS .10, restarting DHCP and rechecking through the supplied checker | Recommended DNS .10, DHCP validation/restart, lease renewal with dhclient and resolver-file/default-query checks | Both correctly identify the resolver option. Actual C6, C9 and C11 pass after repair. Gemini's verification is only partly suitable here: the supplied grader uses dhcpcd and explicitly accounts for namespace resolver-file limitations. Its proposed dhclient commands were not run in the evidence. |

### Incorrect, incomplete or potentially misleading advice

**1. Earlier AI-assisted localhost claim — contradicted by actual output.** The draft incident log implied localhost DNS worked before the repair. The first recording shows both localhost and client UDP queries timed out. The INPUT rule was not interface-limited. The corrected log retains both actual timeouts. This is a concrete example of source-based advice needing verification; it is not attributed to Gemini.

**2. Gemini's timeout explanation — too categorical without the rule evidence.** Gemini associates a timeout with silently discarded packets rather than an application refusal. That is a useful clue, but timeout alone cannot prove a firewall DROP: missing connectivity, no reply or other reachability faults can also time out. Here the actual INPUT rule and counter plus the later successful UDP reply support the firewall diagnosis. Its statement that localhost-only listening may cause a client REFUSED answer also needs qualification: no listener at that address may produce a transport error/no DNS answer, while a BIND allow-query denial can produce DNS REFUSED.

**3. Gemini's DHCP client commands — not established for this image.** Its proposed dhclient -r/renew commands assume that executable is installed. The supplied scenario setup installs dhcpcd-base, and check_lab.py drives dhcpcd on cli0, dumps its lease with -U and applies the leased address/route to the namespace. The recording contains successful execution of the checker, not dhclient. We therefore classify the renewal requirement as correct, but the proposed executable as an unverified environment assumption rather than a tested failure.

**4. Gemini's namespace resolv.conf test — not sufficient in this lab.** A network namespace does not automatically provide an independent resolver file. The supplied grader comments explain that this namespace has no dedicated /etc/resolv.conf unless arranged separately, so the grader explicitly queries the resolver read from the real lease. Therefore ip netns exec client cat /etc/resolv.conf is not guaranteed to show that lease's resolver, and a default dig invocation can test the host/shared resolver instead. We rely on C6 for a real lease, C9 for its advertised DNS and C11 for a query using that leased DNS. We do not claim that short-name resolution or a DHCP-managed per-namespace resolver file was verified, since the recorded evidence does not establish those additional properties.

**5. Gemini's api instructions — serial bump omitted from executable example.** Its prose requires increasing the SOA serial, but its displayed sed command changes only the A record before reload. The actual recording includes an explicit serial replacement from 2024010101 to 2024010102. The GNU sed replacement syntax itself was tested on disposable text and worked; it is not labeled incorrect merely because the backreference is visually dense.

**6. Validation order.** Gemini's zone-path example restarts named before presenting named-checkconf/named-checkzone as verification. A better sequence is edit, validate, then reload/restart. The recorded lab validated the repaired configurations before restarting both services. Permissions advice was useful as a conditional check, but the recorded zone files were already bind:bind and readable; no permissions fault was found.

**7. Useful qualifications that were not tested as additional requirements.** Gemini appropriately distinguishes direct @server queries from automatic resolver selection, notes that existing leases need renewal, warns against broad firewall changes and identifies possible TCP/listen/query-policy dependencies. No live TCP comparison, persistence change, symlink workaround, UFW change or bare short-name test appears in our evidence. We do not claim to have executed or disproved those suggestions. The default BIND recursion warning in an authoritative SOA reply is consistent with recursion no and does not invalidate the authoritative local answer.

### Verification evidence

- session.log: original baseline 11/25, both DNS timeouts, UDP/53 DROP counter, missing-zone path, wrong api record, wrong DHCP resolver, actual repair commands and subsequent validations.
- checker_result.txt: original final 25/25, including C1 authority/reachability, C2 four A records, C3 reverse lookup, C6 genuine lease, C9 advertised company DNS and C11 resolution through the leased resolver.
- fixed-configs/: actual exported final configuration values.
- Supplied instructor check_lab.py and setup.sh: environment-specific evidence for dhcpcd and resolver behavior. These instructor tools were read for evaluation, not modified or submitted as our work.
- The group-supplied Gemini reply: actual advice evaluated above. Neither AI executed the live commands in this report; the group did.

## Part 3d: Verdict

**Where human verification improved on AI advice.** Real output corrected the unsupported pre-repair localhost-success statement and distinguished a running service from a working client path. Inspection of the supplied checker also exposed Gemini's generic dhclient/resolv.conf assumptions. The group could verify the real lease and resolver rather than infer success from a DNS file or a direct query. These are evidence-based corrections, not a claim that our earlier diagnosis was independent of AI.

**Where the tools helped.** ChatGPT organized the source-supported four-fault plan and the submission/evidence workflow. Gemini independently supplied a response to the stated observations that agreed on the four main repairs, advocated narrow changes, highlighted permissions and lease-renewal assumptions, and correctly warned that localhost success alone is insufficient. Its strongest benefit was making assumptions explicit; its weakest part was treating generic client resolver behavior as if it necessarily matched this namespace-based image.

**What we learned.** AI can propose technically plausible repairs without seeing a server, but its command choices and success criteria still require environment-specific checks. We retained the observed failures, original recording, actual corrected configuration and 25/25 outcome instead of replacing them with ideal expected output. The successful technical result supports the four repairs; it does not prove untested TCP, persistence or short-name behavior, guarantee the project grade, or satisfy the original diagnosis-first chronology retroactively. We now use AI advice as hypotheses to evaluate against the actual lab, with transparent attribution and limitations.
