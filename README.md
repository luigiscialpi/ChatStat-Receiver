# ChatStat PC Receiver

Programma per il computer che riceve l'archivio esportato dall'app ChatStat (Android) tramite cavo USB. Funziona solo in locale: non invia nulla a Internet.

## Scarica

Vai alla pagina [Releases](../../releases/latest) e scarica il file per il tuo computer:

- `ChatStat-Receiver-<versione>-macos-arm64.zip`: Mac con chip Apple (M1, M2, M3, M4).
- `ChatStat-Receiver-<versione>-macos-x64.zip`: Mac con processore Intel.
- `ChatStat-Receiver-<versione>-windows-x64.zip`: Windows 10/11 (versione beta, non ancora verificata su tutti i PC).

Ogni file ha un `.sha256` per controllare che il download sia integro.

## Come si usa

1. Sul telefono attiva il **debug USB** (Impostazioni, Info sul telefono, tocca 7 volte "Numero build", poi Opzioni sviluppatore) e collegalo al computer con il cavo. Accetta la richiesta di autorizzazione sul telefono.
2. Apri il ricevitore, scegli una **cartella vuota** e premi "Avvia ricevitore". La finestra mostra una porta e un codice.
3. Nell'app ChatStat apri "Esporta verso PC", scegli le chat e inserisci porta e codice. Avvia l'esportazione.

Serve `adb` (Android platform-tools). Se manca, la finestra lo segnala: scaricalo da <https://developer.android.com/tools/releases/platform-tools>.

## Primo avvio: il programma non e' firmato

- **macOS**: se compare un avviso, apri Impostazioni di Sistema, Privacy e sicurezza, e premi "Apri comunque" accanto al nome del programma. In alternativa, da Terminale: `xattr -dr com.apple.quarantine ChatStatReceiver.app`.
- **Windows**: se compare "Windows ha protetto il PC", premi "Ulteriori informazioni" e poi "Esegui comunque".

## Verifica del download

- macOS: `shasum -a 256 -c ChatStat-Receiver-<versione>-macos-arm64.zip.sha256`
- Windows (PowerShell): `certutil -hashfile ChatStat-Receiver-<versione>-windows-x64.zip SHA256` e confronta il risultato con il contenuto del file `.sha256`.

## Privacy

- Il ricevitore ascolta solo su `127.0.0.1` del tuo computer e riceve i dati attraverso il cavo USB.
- Gli archivi `.chatstat` **non sono cifrati**: contengono le tue chat in chiaro. Tienili al sicuro ed eliminali quando non servono piu'.

## Segnalazioni

Per problemi o domande apri una issue in questo repository, senza allegare chat o dati personali.
