# Security Policy

## Two important notes

### 1. The bundled offensive-security tools
Thakhin OS ships a Kali/Parrot-style toolkit (nmap, Metasploit, aircrack-ng, sqlmap,
BloodHound, etc.). These are provided for **authorized penetration testing, CTF
competitions, security research, and education only**. Using them against systems you do
not own or have explicit written permission to test is illegal — and, in the words of the
Chairman, a "digital တာဇံ" act. Use responsibly and within the law.

### 2. Reporting a vulnerability *in Thakhin OS itself*
If you discover a security issue in the Thakhin OS build configuration, hooks, or default
settings (for example, an insecure default, a leaked credential, or a hook that weakens
the system):

- **Do not** open a public issue for it.
- Report it privately via GitHub's **"Report a vulnerability"** (Security Advisories) on
  this repository, or through the contact channels on **https://winkokolatt.me**.
- Please include: the ISO edition (amd64/arm64) and version, steps to reproduce, and the
  impact.

We aim to acknowledge reports within a few days and to address confirmed issues in a
timely follow-up release.

## Supported versions

| Version | Supported |
|---|---|
| 1.0 (Thakin Gyi) | ✅ |

## Known default credentials

The **live session** uses `thakhin` / `thakhin` (root also `thakhin`) so the live desktop
is reachable — this is intentional for a live/installer image. The **installed** system
uses the account you create in the Calamares installer; change/secure it as normal.
