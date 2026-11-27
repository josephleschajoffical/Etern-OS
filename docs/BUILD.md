# Compilare l'ISO / Build

La build avviene su GitHub Actions (workflow `build-iso`, file `.github/workflows/build-os.yml`).
Parte a ogni push su `main` o da **Actions → build-iso → Run workflow**. Il workflow libera spazio sul
disco, avvia un container `debian:trixie` con `--privileged` ed esegue `scripts/build-etern-iso.sh`.

Lo script `scripts/build-etern-iso.sh`:

1. installa gli strumenti (`live-build`, `debootstrap`, `xorriso`, `syslinux`, `grub`…);
2. copia `live/` in una cartella di lavoro e vi aggiunge le immagini di `assets/` (sfondi, icona, logo);
3. controlla gli elenchi dei pacchetti: un pacchetto che non esiste NON ferma la build, viene solo segnalato;
4. configura `live-build` (Debian 13 "trixie", `main contrib non-free-firmware`, ISO ibrida BIOS+UEFI, GRUB EFI e syslinux);
5. costruisce l'immagine con `lb build`;
6. salva `Etern-Security-OS-1.0-amd64.iso` e il file `.sha256` (formato `SHA256 (nome) = hash`), caricati come artifact
   `etern-security-os-iso`.

Non è ancora mai stata eseguita: i tempi e la dimensione dell'ISO non sono misurati.

Su un host Debian 13, come root: `./scripts/build-etern-iso.sh` (servono rete e circa 20 GB liberi).

Se la build si ferma, il file `build.log` nella cartella di lavoro (`/var/tmp/etern-build`) e le ultime righe del
log di GitHub Actions dicono quale passo è fallito.

## Kernel proprio (facoltativo)

Il workflow `build-kernel` compila il kernel Linux di Debian 13 con le opzioni di sicurezza di
`kernel/etern-hardening.config` e produce i pacchetti `.deb` (artifact `etern-kernel`). Non è ancora
inserito nell'ISO, che usa il kernel Debian. Non è mai stato eseguito: la prima compilazione può fallire
e richiede diverse ore.
