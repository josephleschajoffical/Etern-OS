# Changelog

Formato basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/).

## [1.0] – Prima versione

### Aggiunto
- Base **Debian 13 "trixie"** amd64, ISO live e installabile (avvio UEFI e BIOS) costruita con `live-build` su GitHub Actions
- Desktop XFCE con accesso automatico nella sessione live, utente `admin` / password `admin` (solo per prova)
- **Installatore su disco** (`etern-installer`, solo UEFI): disco GPT, EFI, `/boot` e sistema; **cifratura LUKS2** proposta di default; password nuova di almeno 12 caratteri
- Firewall **`nftables`**: tutto in ingresso bloccato, SSH spento di default (`sudo etern-enable-ssh`, solo chiave), `fail2ban`
- Protezioni del kernel (`sysctl`), parametri di avvio (`init_on_alloc`, `init_on_free`, `slab_nomerge`…), AppArmor, `auditd` con regole, password robuste (`pwquality`), root bloccato
- Moduli e protocolli poco usati disattivati (`dccp`, `sctp`, FireWire, Thunderbolt…)
- `sudo etern-update`: aggiorna il sistema e controlla le vulnerabilità (`debsecan`); aggiornamenti di sicurezza automatici
- `sudo etern-check` (anche ogni notte) e controllo dei file con **AIDE** (`etern-integrity`, ogni notte)
- `sudo etern-lockdown`: blocco facoltativo del caricamento dei moduli del kernel
- **Oltre 100 lingue**: `etern-language` (menu Impostazioni → Lingua / Language) sceglie lingua e tastiera
- Strumenti di sicurezza: `nmap`, `tcpdump`, `lynis`, `rkhunter`, `chkrootkit`, `clamav`, `keepassxc`
- Marchio: logo (scudo con la E), scritta, sfondi 4K, icona, animazione di avvio e schermata Plymouth
- Documentazione (`docs/`), `release/`, `tests/check.sh`, `tools/verify-iso.sh`
- Licenza BSD a 2 clausole per il codice originale
