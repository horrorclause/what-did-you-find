# What did you find?

A recon helper for penetration testers and CTF players. Paste Nmap output and it shows:

- what the host probably is (for example a Windows Domain Controller or a Linux web server)
- where to start, in order
- a card for each open service: what it is, why it matters, the first commands to run (with the target filled in), and links to the matching notes on [ViceIntel.pro](https://viceintelpro.gitbook.io/viceintelpro/)
- gaps in the scan (no full port scan, no versions, no UDP) and names to add to `/etc/hosts`
- `searchsploit` searches for every version Nmap found

It reads normal Nmap output, greppable (`-oG`) and XML (`-oX`) output, and the open-port lines from RustScan, masscan and `nmap -v`.

**Use it:** https://horrorclause.github.io/what-did-you-find/

## Privacy

Everything runs in your browser. Nothing you paste is saved or sent anywhere: the page is a single static HTML file with no server, no analytics and no tracking.

## How it works

`index.html` holds everything. The rules live in the `DEF` list in the script: each entry maps ports, service names and Nmap script output to an explanation, commands and links. Adding a service means adding one entry.

Suggestions come from simple rules, so they can miss things. Only test systems you have written permission to test.
