# Installare Etern Security OS / Install

1. Scarica l'artifact `etern-security-os-iso` da GitHub (Actions → build-iso) oppure dalla pagina del progetto, ed estrai lo ZIP.
2. Verifica il file: `sh tools/verify-iso.sh Etern-Security-OS-1.0-amd64.iso`.
3. Scrivi l'`.iso` su una chiavetta USB (almeno 8 GB) con Rufus in modalità **Immagine DD**, oppure con `dd`.
4. Avvia il PC dalla chiavetta, in modalità **UEFI**. Se non parte, disattiva Secure Boot (la versione 1.0 non lo supporta).
5. La sessione live entra da sola nel desktop XFCE: utente `admin`, password `admin` (solo per la prova).
6. Per installare sul disco: icona **Installa Etern Security OS** sul desktop, oppure da terminale `sudo etern-installer`.
   L'installatore **cancella il disco scelto** e chiede:
   - il nome del disco e la parola **INSTALLA** per confermare;
   - se cifrare il disco con LUKS2 (consigliato: premi Invio) e la password di cifratura;
   - una **password nuova** per l'utente `admin` (almeno 12 caratteri, non `admin`).
7. Spegni, togli la chiavetta e riaccendi. Se il disco è cifrato, a ogni accensione viene chiesta la password di cifratura, poi si entra con `admin` e la password scelta.

Il disco viene diviso in: EFI (512 MB), `/boot` (1 GB, non cifrato) e sistema (il resto, cifrato se scegli la cifratura).
L'installatore funziona solo con avvio UEFI. Il sistema installato non ha l'accesso automatico.

## Dopo l'installazione

- Aggiornare: `sudo etern-update`
- Controllo di sicurezza: `sudo etern-check`
- Attivare SSH (solo con chiave): `sudo etern-enable-ssh`
- Bloccare i moduli del kernel (facoltativo): `sudo etern-lockdown on`
- Scegliere la lingua: `etern-language`
