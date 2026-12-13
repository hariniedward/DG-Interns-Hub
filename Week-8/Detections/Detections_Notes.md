# Week 8 Detections: closing the gaps found in Task 4

Intern: Harini E | DG/15/OCT/CYBER/040

Task 4 showed two real gaps in my Week 3 and Week 4 setup. Task 5 closed each one with a new rule.

| File | Tool | Gap it closes | MITRE ATT&CK |
|---|---|---|---|
| `snort_rule_1000005.rules` | Snort 3.12.2.0 on ubuntu-lab | The old SSH rule (1000002) fired on any SSH connection, so it could not tell a brute force from a normal login | T1110.001 Password Guessing |
| `splunk_alert_encoded_powershell.spl` | Splunk Enterprise | Sysmon logged the encoded PowerShell command, but no search or alert watched for it | T1059.001 PowerShell, T1027 Obfuscated Files or Information |

## Rule 1: Snort SSH brute-force pattern (sid 1000005)

```
alert tcp any any -> $HOME_NET 22 ( msg:"SSH Brute Force Attempt - 5+ connections in 10s"; detection_filter:track by_src, count 5, seconds 10; sid:1000005; rev:1; )
```

- **Logic:** counts connections to port 22 from one source address and alerts at 5 or more in 10 seconds.
- **Validation:** I reran the Hydra attack and the rule produced matching alerts from the attacker's source address. My first check showed zero matches because Snort 3 writes to `~/alert_fast.txt`, not `/var/log/snort/alert_fast.txt`. I was reading a stale file.
- **Limit:** a busy normal interactive SSH session can also trip it, so it is not a brute-force-only signature.

## Rule 2: Splunk alert for encoded PowerShell

```
index=* EventCode=1 Image="*powershell.exe" (CommandLine="* -e *" OR CommandLine="* -enc *" OR CommandLine="* -encodedcommand *")
```

- **Alert name:** Encoded PowerShell Execution Detected
- **Schedule:** every 5 minutes. **Trigger:** number of results greater than 0.
- **Validation:** run as a plain search, it returned the exact Sysmon Event ID 1 from my Task 4 Atomic test (T1059.001-17). I then saved it as a scheduled alert, and Splunk confirmed "Alert has been saved".
- **Limit:** it matches the encoded-command switches in the command line, so an attacker who avoids those switches would not be caught by this rule alone.
