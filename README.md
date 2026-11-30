# UniApp — distribuzione

UniApp è un progetto indipendente per accedere ai servizi universitari. Questo repository contiene il sito di distribuzione e il manifest degli aggiornamenti Android.

Versione **2.2.2**, build **1196**.

## Download Android

- [arm64-v8a](https://github.com/Anto426-Project/uniapp-upstream/releases/download/v2.2.2%2B1196/androidApp-release.apk)

Android e iOS hanno pubblicazioni indipendenti nelle GitHub Releases. Le IPA non firmate richiedono firma/provisioning.

[Release Android e iOS](https://github.com/Anto426-Project/uniapp-upstream/releases)

## Note di rilascio

- **Stabilità della sessione e rinnovo token blindati (`UniSDK 2.0.43`).** Risolta la race condition sulle richieste in parallelo durante la rotazione del token (`isReplacedSessionToken` + attesa automatica del rinnovo in corso), evitata la disconnessione su errori transitori di `rinnovaSessione` o accesso tramite matricola numerica, isolati gli identificativi dispositivo tra build Release e Debug e allineata la versione client inviata a `aggiornaDeviceInfo`.
- **Navigazione e transizioni uniformate per Note di rilascio.** Integrata la schermata Note di rilascio nel flusso standard di `NavDisplay` con transizioni di pagina complete (anche durante l’aggiornamento obbligatorio e con Predictive Back) e corretto il cambio scheda dalla barra inferiore quando le note sono aperte.
- **Liquid Monet SDK aggiornato alla versione `2.0.63`.** Unificati i profili fisici delle animazioni e rifinite le transizioni del lettore documenti Android e della prenotazione trasporti.

## Contenuto del repository

- `update.json`: un solo rilascio Android, con versioni, requisiti e download per architettura.
- `docs/`: sito statico di distribuzione, aggiornabile anche con correzioni indipendenti dagli APK.
- `release/`: metadati della build pubblicata.

- `release/platforms.json`: ultimi download verificati Android e iOS.

[Codice e segnalazioni](https://github.com/Anto426-Project/uniapp)
