# Zoth Arsenal

Python manifest generator and shell installer organizing pentesting, OSINT, and AI red-team suites for ZothOS.

## What It Does

- Generates 13 categorized JSON tool manifests (`manifests/01-*.json` through `manifests/13-*.json`) and a master `manifests/index.json` via `generate_manifests.py`.
- Configures Kali Linux and Parrot OS package sources with Debian Trixie pinning using `config/setup-sources.sh`.
- Groups curated toolsets into suite files under `suites/` (`kali-core`, `kali-top10`, `parrot-anon`, `parrot-core`, `zoth-ai`, `zoth-modern`, `zoth-opsec`, and `zoth-web3`).
- Automates per-tool and full-suite installation through `install.sh` and `scripts/install-tool.sh`.

## Tool Categories & Coverage

| Manifest | Suite Source | Highlights |
| --- | --- | --- |
| `01-info-gathering.json` | Kali & Parrot | `nmap`, `masscan`, `rustscan`, `amass`, `theharvester`, `dnsrecon` |
| `02-vulnerability-analysis.json` | Kali & Parrot | `nikto`, `nuclei`, `lynis`, `unix-privesc-check`, `yersinia` |
| `03-web-applications.json` | Kali & Parrot | `burpsuite`, `sqlmap`, `commix`, `ffuf`, `feroxbuster`, `wpscan` |
| `04-password-attacks.json` | Kali & Parrot | `john`, `hashcat`, `hydra`, `medusa`, `crunch`, `wordlists` |
| `05-wireless.json` | Kali & Parrot | `aircrack-ng`, `wifite`, `kismet`, `reaver`, `bully`, `pixiewps` |
| `06-reverse-engineering.json` | Kali & Parrot | `radare2`, `rizin`, `gdb`, `binwalk`, `ghidra`, `apktool` |
| `07-exploitation.json` | Kali & Parrot | `metasploit`, `responder`, `evil-winrm`, `netexec`, `ligolo-ng`, `sliver` |
| `08-sniffing-spoofing.json` | Kali & Parrot | `wireshark`, `tshark`, `tcpdump`, `bettercap`, `mitmproxy` |
| `09-post-exploitation.json` | Kali & Active Directory | `bloodhound`, `neo4j`, `mimikatz`, `impacket-scripts` |
| `10-forensics.json` | Kali & SleuthKit | `autopsy`, `sleuthkit`, `foremost`, `scalpel`, `testdisk` |
| `11-anonymity-opsec.json` | Parrot OS Anon | `anonsurf`, `tor`, `torsocks`, `proxychains4`, `macchanger`, `mat2` |
| `12-ai-red-teaming.json` | Zoth Sovereign AI | `hermes-agent`, `codex`, `claude`, `cline`, `ollama`, `garak`, `pyrit` |
| `13-web3-blockchain.json` | Zoth Web3 | Web3 and blockchain security suite (`suites/zoth-web3.txt`) |

## Tech Stack & Structure

- **Languages:** Python 3 (`generate_manifests.py`) and POSIX/Bash Shell (`install.sh`, `config/setup-sources.sh`, `scripts/install-tool.sh`)

| Path | Purpose |
| --- | --- |
| `config/setup-sources.sh` | Configures Kali and Parrot APT sources with Debian Trixie pinning |
| `generate_manifests.py` | Builds category JSON manifests and `manifests/index.json` |
| `install.sh` | Top-level arsenal installer script |
| `scripts/install-tool.sh` | Individual tool installer helper |
| `manifests/` | Categorized JSON manifests (`01`–`13`) and `index.json` |
| `suites/` | Plain-text package lists for Kali, Parrot, and Zoth suites |

## Quickstart

```bash
# Clone the Zoth Arsenal registry
git clone https://github.com/1nc0gn30/zoth-arsenal.git ~/.zoth-arsenal
cd ~/.zoth-arsenal

# Set up Kali and Parrot sources with safe Debian Trixie pinning
sudo bash ~/.zoth-arsenal/config/setup-sources.sh

# Regenerate JSON manifests or run the shell installer
python3 generate_manifests.py
bash install.sh

# Or install suites via ZothOS CLI
zoth install kali-top10
zoth install anonsurf
zoth install ai-stack
```

---

Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) • [NullAI Platform](https://nullai.tech)
