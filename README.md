# UniApp — distribuzione

UniApp è un progetto indipendente per accedere ai servizi universitari. Questo repository contiene il sito di distribuzione e il manifest degli aggiornamenti Android.

Versione **2.2.3**, build **1197**.

## Download Android

- [arm64-v8a](https://github.com/Anto426-Project/uniapp-upstream/releases/download/v2.2.3%2B1197/androidApp-release.apk)

Android e iOS hanno pubblicazioni indipendenti nelle GitHub Releases. Le IPA non firmate richiedono firma/provisioning.

[Release Android e iOS](https://github.com/Anto426-Project/uniapp-upstream/releases)

## Note di rilascio

- **Prenotazione esami disabilitata se il questionario OPIS non è compilato.** Incrociato lo stato dei questionari attivi negli appelli e nel dettaglio corso: finché la valutazione obbligatoria non è completata, la prenotazione resta disabilitata (con controllo anche lato repository), viene mostrato il badge dedicato e un pulsante diretto per aprire e compilare il questionario, senza influire sull’annullamento degli appelli già prenotati.
- **UniSDK 2.0.47 consolidato e più stabile.** Eliminato lo stato globale nell’SDK con configurazione per istanza (`UniClientInfo`, `UniEndpoints`, `pushTokenProvider`, `debugLogging`), corretto il timeout OkHttp su Android per i login Sebina fino a 90s, reso atomico e thread-safe il rinnovo del token fuori dal lock `renewalMutex`, aggiunta la protezione del ciclo di vita dopo `close()` e rafforzati i controlli su redirect e dimensione delle foto profilo.
- **Normalizzazione valute, date e parser più affidabile.** Corretto l’arrotondamento dei centesimi negli importi tasse (evitando errori di troncamento floating-point), esteso il supporto ai formati numerici EU/US e alle date senza orario nell’ordinamento e aggiunta la guardia di profondità nei parser JSON.
- **Metadati app, segnalazioni e controllo aggiornamenti gestiti nativamente in UniApp.** Spostati in `uniapp` `AppInfo`, `ProjectInfo` e il loader del manifest di aggiornamento, snellendo le dipendenze dell’SDK e migliorando la separazione dei moduli.

## Contenuto del repository

- `update.json`: un solo rilascio Android, con versioni, requisiti e download per architettura.
- `docs/`: sito statico di distribuzione, aggiornabile anche con correzioni indipendenti dagli APK.
- `release/`: metadati della build pubblicata.

- `release/platforms.json`: ultimi download verificati Android e iOS.

[Codice e segnalazioni](https://github.com/Anto426-Project/uniapp)
