# Linux-Privilege-Escalation

## Disclaimer
For educational purposes only. Conducted in an isolated, authorized lab.
Do not test systems you do not own or have explicit written permission to test.

<h1>Overview</h1>

<p>This project documents the identification and exploitation of a misconfigured sudoers file on a Linux system, followed by a defensive analysis of how to remediate the vulnerability. Starting as a low-privilege user, full root access was achieved using a GTFOBins technique.</p>

<h1>Methodology</h1>

<p>1. Enumeration</p>
The first step after gaining initial access is to check what the current user can run with elevated privileges. We can see three binaries, which are find, less, and nano. They are permitted to run as root without a password. All three are known GTFObin vectors. 

<h2>Exploitation</h2>

<p> Using the find gtfobins technique to spawn a root shell via its -exec flag. Now we have root access. </p>
<img width="984" height="378" alt="2" src="https://github.com/user-attachments/assets/04b8d2be-7ef3-452d-b0d6-47c4ec2fe46f" />
<img width="1270" height="315" alt="1" src="https://github.com/user-attachments/assets/0d195c25-1f79-4744-9522-8f637531f9e7" />

<h1>Why does this work?</h1>

<p>The find binary supports an -exec flag that runs an arbitrary command for each result. When find is allowed to run as root via sudo, any command passed to -exec also runs as root — including spawning a shell. The -quit flag exits after the first match, giving a clean shell immediately. The same technique applies to less and nano, which were also misconfigured in this environment:</p>

<h1>The Way You Can Fix This Exploit</h1>

<p>Fix 1: Remove NOPASSWD</p>
Require a password for any sudo command 
<p>Change this: user ALL=(ALL) NOPASSWD: /usr/bin/find </p>
<p>To this: user ALL=(ALL) /usr/bin/find</p>

<p>Fix 2: Remove dangerous binaries from sudoers entirely.</p>
Any binary capable of spawning a shell should not be in sudoers unless strictly necessary. 
<p>Binaries to audit: find, less, nano, vim, python, perl, ruby, awk . </p>

<h1>Key Takeaways</h1>
<p>sudo -l is one of the first commands run during post-exploitation enumeration</p>
<p>GTFObins (gtfobins.github.io) is the go-to reference for sudo escape techniques</p>
<p>Any binary that can spawn a shell is a privilege escalation risk if misconfigured in sudoers</p>
<p>Principle of least privilege — users should only have the sudo permissions they genuinely need</p>
