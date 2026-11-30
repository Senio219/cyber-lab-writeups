Remediating and Verifying the vsftpd Backdoor Fix

**Goal:** Remediate the vsftpd 2.3.4 backdoor identified and exploited in write-ups #2 and #4, then verify the fix with both a manual scan and a formal Nessus rescan.

**Setup:** Same lab environment — Metasploitable 2 (10.10.10.4) on the isolated LabNet (10.10.10.0/24).

**Investigation:** The vsftpd service wasn't running as a standalone daemon or managed by a standard init script. It was being spawned on-demand by `xinetd` whenever a connection hit port 21:

```
ls /etc/xinetd.d/
cat /etc/xinetd.d/vsftpd
```

This confirmed `disable = no` in `/etc/xinetd.d/vsftpd` — xinetd was launching the backdoored vsftpd binary on every incoming FTP connection.

**Remediation:** Since vsftpd 2.3.4 is a permanently tampered build with no available patch, the correct fix is to disable the service entirely rather than attempt to patch it:

```
sudo nano /etc/xinetd.d/vsftpd
# changed: disable = no  →  disable = yes

sudo /etc/init.d/xinetd reload
```

**Verification, step one — manual scan:**

```
nmap -p 21 10.10.10.4
```

Result: `21/tcp closed ftp` (previously `open`).

**Verification, step two — formal Nessus rescan:**


https://github.com/Senio219/cyber-lab-writeups/blob/c0fc4797af70f1edc86a64ccc4ba4be76d371121/Screenshot%202026-11-29%20183853.png


Re-ran the same Nessus scan used in write-up #4. Searching the results for "vsftpd" and "21" returned zero findings, confirming the Critical backdoor finding was resolved.

**One finding that correctly remained:** "Bind Shell Backdoor Detection" (port 1524/tcp) still appeared after remediation. Investigating the port confirmed this is Metasploitable's separate, independent "ingreslock" backdoor — unrelated to vsftpd — which was never part of this remediation and would need its own fix.

**What I learned:** A vulnerability isn't "fixed" until it's re-verified, not just patched. I also learned to distinguish between two separate findings that can look similar at a glance (both are "shell backdoors" on Metasploitable) but have different root causes and different remediations — closing one service doesn't touch the other, and assuming a scan result should go to zero across the board would have been the wrong conclusion here.
