# UniApp — distribuzione

UniApp è un progetto indipendente per accedere ai servizi universitari. Questo repository contiene il sito di distribuzione e il manifest degli aggiornamenti Android.

Versione **2.2.0**, build **1192**.

## Download Android

- [arm64-v8a](https://github.com/Anto426-Project/uniapp-upstream/releases/download/v2.2.0%2B1192/androidApp-release.apk)

Android e iOS hanno pubblicazioni indipendenti nelle GitHub Releases. Le IPA non firmate richiedono firma/provisioning.

[Release Android e iOS](https://github.com/Anto426-Project/uniapp-upstream/releases)

## Note di rilascio

- **Migrazione completa alle API native UniMol 4.0.0 (`UniSDK 2.0.41`).** Abbandonate le vecchie API `/3_0` e lo scraping HTML dei trasporti in favore del protocollo nativo `/api/v1` con sessione Bearer, rinnovo automatico del token, streaming progressivo e gestione corretta delle risposte vuote su cancellazione prenotazioni, domande e invio questionari.
- **Nuovo visualizzatore documenti nativo in-app (`Doc Engine SDK 1.0.5`).** Integrato il nuovo motore cross-platform Rust/KMP per aprire direttamente in app PDF e documenti Office (moduli abbonamento, quietanze tasse, avvisi e documenti d’Ateneo) sfruttando i font di sistema su Android e iOS, con condivisione e apertura esterna.
- **Documenti d’Ateneo e Dettaglio Tasse con PagoPA.** Nuova schermata **Documenti** con ricerca in tempo reale, paginazione e ordinamento cronologico per data, e nuova schermata **Dettaglio Tassa** con codice avviso PagoPA copiabile, QR di pagamento, voci di dettaglio e apertura immediata della quietanza PDF.
- **Trasporti rinnovati con Avvisi, Abbonamenti e Biglietto ridisegnato.** Aggiunte le sezioni dedicate per **Avvisi** e **Abbonamenti / Domanda** (con richiesta abbonamento e apertura modulo PDF), ridisegnata la card del biglietto fronte/retro con fermate di salita e arrivo separate, codice biglietto copiabile e rispetto del flag di cancellabilità della corsa.
- **Notifiche Push e preferenze sincronizzate nel cloud.** Nuova schermata **Notifiche Push** nelle Impostazioni per gestire avvisi, promemoria e notifiche di posto liberato sui trasporti con sincronizzazione sul profilo.
- **APK ridotto a ~11,3 MB e scanner QR Android nativo offline.** Sostituito su Android lo scanner ML Kit integrato con **CameraX + ZXing** (funzionante offline e senza Play Services, mantenendo intatta l’interfaccia Liquid Glass) e abilitata la compressione di librerie native e DEX, dimezzando il peso del pacchetto di installazione.
- **Rifiniture UX, Rubrica e Liquid Monet SDK.** Filtrati automaticamente dalla Rubrica i contatti senza email o numero di telefono, allineati i controlli della Home e gli approfondimenti dei corsi, aggiornate le stringhe in tutte e dieci le lingue e integrati i nuovi miglioramenti di **Liquid Monet SDK 2.0.62** (leggibilità adattiva e nuovi componenti `LiquidBanner`, `LiquidSegmentedControl`, `LiquidFloatingToolbar`, `LiquidNumberField`, `LiquidPinPad` e `LiquidTagInput`).
- **Nuovo accesso richiesto.** Per completare la migrazione alle API UniMol 4.0.0, al primo avvio di questa versione UniApp reimposta sessioni, cache e dati locali; i dati sul portale universitario restano invariati.

## Contenuto del repository

- `update.json`: un solo rilascio Android, con versioni, requisiti e download per architettura.
- `docs/`: sito statico di distribuzione, aggiornabile anche con correzioni indipendenti dagli APK.
- `release/`: metadati della build pubblicata.

- `release/platforms.json`: ultimi download verificati Android e iOS.

[Codice e segnalazioni](https://github.com/Anto426-Project/uniapp)
