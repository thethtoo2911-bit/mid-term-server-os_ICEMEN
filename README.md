# ICEMEN — Server Operating System Midterm (192-442)

- Group: ICEMEN. Checker group: lab01. No separate course group number has been provided.
- Company / domain: NovaPeak / novapeak.lab.
- Checker group ID: lab01.
- Repository URL: [https://github.com/thethtoo2911-bit/mid-term-server-os_ICEMEN](https://github.com/thethtoo2911-bit/mid-term-server-os_ICEMEN)
- Technical result: **25.0 / 25**, all C1–C11 checks passed in the supplied live recording.

## Members

| Name | Student ID | GitHub username |
| --- | --- | --- |
| Aung Zay Oo | 6705140079 | [6705140079-maker](https://github.com/6705140079-maker) |
| Thet Naing Tun | 6705140062 | [ThetNH](https://github.com/ThetNH) |
| Aung Khant Ko | 6705140063 | [6705140063-wq](https://github.com/6705140063-wq) |
| Thet Htoo San | 6705140080 | [thethtoo2911-bit](https://github.com/thethtoo2911-bit) |
| Nyan Moe Aung | 6705140058 | [NyanMoeAung-6705140058](https://github.com/NyanMoeAung-6705140058) |

Usernames above were supplied by the group. Each member must use their own account to author their commits. Account ownership and repository access have not been independently checked.

## Network and repaired behavior

The client receives 192.168.19.104 by DHCP on namespace client/interface cli0. The network is 192.168.19.0/24, pool 192.168.19.104–192.168.19.144 inclusive, router option 192.168.19.1, domain novapeak.lab, and resolver 192.168.19.10. DNS serves authoritative records: ns1 .10, www .20, mail .30, and api .40. Reverse zone: 19.168.192.in-addr.arpa. ISC DHCP serves lan0. Default/max lease times are 3600/7200 seconds.

Four faults were repaired: an inbound UDP/53 DROP rule, the missing forward-zone file path, api pointing to the gateway address, and DHCP advertising 8.8.8.8. Both zone serials were advanced from 2024010101 to 2024010102. The existing reverse record data, DHCP interface, and BIND query settings were already correct.

## Files

- fixed-configs/: six actual exported service configuration files.
- INCIDENT_LOG.md: observed evidence, reasoning, exact repairs and confirmations.
- session.log: original unmodified recording, including two appended sessions.
- checker_result.txt: actual final checker output.
- AI_CRITIQUE.md: known assistance declaration and evidence-based discussion; completed retrospective ChatGPT–Gemini comparison, including actual Gemini advice, evidence-based verdicts and environment-specific limitations.
- evidence/firewall_evidence.txt and evidence/validation_evidence.txt: readable excerpts from the original session recording.

## Validation

The recording shows named-checkconf -z, both named-checkzone validations, dhcpd -t, service restarts, two active services, client queries and live checker success. Reproduce on the assigned lab with:

```bash
python3 /root/grading/check_lab.py --group lab01 --phase build
```

The supplied checker maximum is 25; the handout assigns working services 50 marks and the whole project 100. The 25/25 result is not a guarantee of the final project mark.

## Recording chronology and limitations

The original log contains a repair session on 26 October 2026 at 06:25:59–06:27:50 UTC (13:25:59–13:27:50 Bangkok), then a verification session at 06:55:49–06:56:49 UTC (13:55:49–13:56:49 Bangkok). The first session progresses from 11/25 to 25/25. The second starts at 25/25 and repeats checks; its repeated firewall deletion reports a missing matching rule because that rule was already removed. Preserve this history unchanged.

The recording uses a shared root prompt, so individual operators cannot be identified from it. Actual member contributions must be established through truthful explanations and GitHub authorship. Repairs were batched before validation, not independently validated after each change. The incident log states this limitation.

The firewall repair is runtime state: restore the six config files alone does not remove an injected DROP rule on a fresh environment. Inspect the firewall and, only if the matching injected rule exists, remove it with iptables -D INPUT -p udp --dport 53 -j DROP. Do not flush other firewall rules.

## Submission status

Technical evidence is included. The five usernames and repository URL are entered. Investigator attribution is group-confirmed in INCIDENT_LOG.md. The actual Gemini response has now been evaluated alongside ChatGPT assistance. Complete and verify individual authored GitHub contributions, reviews and merges before final submission. AI assistance preceded the recorded lab; no independent diagnosis-first chronology is claimed.
