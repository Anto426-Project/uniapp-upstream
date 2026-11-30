# UniApp — distribuzione

UniApp è un progetto indipendente per accedere ai servizi universitari. Questo repository contiene il sito di distribuzione e il manifest degli aggiornamenti Android.

Versione **2.2.1**, build **1195**.

## Download Android

- [arm64-v8a](https://github.com/Anto426-Project/uniapp-upstream/releases/download/v2.2.1%2B1195/androidApp-release.apk)

Android e iOS hanno pubblicazioni indipendenti nelle GitHub Releases. Le IPA non firmate richiedono firma/provisioning.

[Release Android e iOS](https://github.com/Anto426-Project/uniapp-upstream/releases)

## Note di rilascio

- **Allineamento protocollo UniMol 4.1.1 (`UniSDK 2.0.42`) e questionari rifiniti.** Aggiornato il protocollo client alla versione UniMol `4.1.1` con supporto al nuovo endpoint corsi Moodle e allineato il flusso di compilazione dei questionari: l’ultima domanda è facoltativa, le pagine vuote non vengono più inviate alla conferma, il campo testo libero (`open_text`) si abilita solo quando l’opzione corrispondente è selezionata (svuotandosi alla deselezione) e il salvataggio non dipende più dai dettagli studente.
- **Prenotazione trasporti e notizie migliorate.** Rifinite le schermate di prenotazione navette (selezione tratta, direzione e date) e la resa delle card e dei dettagli notizie, insieme ai relativi test.
- **Visualizzatore documenti e aggiornamenti più puliti.** Estratto lo stato del lettore documenti Android, corretto il contatore singolare «1 pagina», unificati i modelli di build con `UniSDK`, migliorati i messaggi di errore per notifiche e installazione aggiornamenti e aggiunta la simulazione dell’aggiornamento obbligatorio in build debug.
- **Architettura dati, navigazione e dipendenze snellite.** Modularizzati gateway biblioteca, dataset, contratti dati, slot azioni e barra superiore di navigazione, rimossa la sincronizzazione cloud delle preferenze non più usata e aggiornato CameraX alla versione `1.7.0` (con traduzioni allineate in tutte e dieci le lingue).

## Contenuto del repository

- `update.json`: un solo rilascio Android, con versioni, requisiti e download per architettura.
- `docs/`: sito statico di distribuzione, aggiornabile anche con correzioni indipendenti dagli APK.
- `release/`: metadati della build pubblicata.

- `release/platforms.json`: ultimi download verificati Android e iOS.

[Codice e segnalazioni](https://github.com/Anto426-Project/uniapp)
