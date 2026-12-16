# Release Notes

## 2.0.4 — 2026-12-16

Versione di manutenzione del Giornale degli Eventi per la linea GovPay 3.10. Corregge altre segnalazioni di qualità del codice e toglie dal repository il file di configurazione del profilo di sviluppo. Nessuna modifica di comportamento delle API.

### Correzioni — Qualità del codice (SpotBugs, fb-contrib)

- `EventoFilters`: i filtri per categoria ed esito usano uno switch che restituisce direttamente il valore, senza variabili enum inizializzate a `null`; il filtro per ruolo confronta l'enum con `==`. Il comportamento non cambia.
- Test `UC_1_FindEventiTest`, `UC_2_GetEventoTest`, `UC_3_AddEventoTest`, `UC_6_DateEventoTest`: charset esplicito in `getBytes`, `char` al posto di stringhe di un carattere, niente conversioni inutili di boolean, niente array con indici costanti, stringhe di formato senza `\n`; `verificaCampiComuni` confronta il JSON inviato con quello letto.

### Correzioni — Configurazione di sviluppo

- `src/main/resources/application-dev.properties` non è più nel repository (è in `.gitignore`): conteneva le credenziali del database di sviluppo locale. Chi usa il profilo `dev` tiene il file in locale. Il war, il jar e le immagini Docker non lo usavano.

### Compatibilità

Nessun cambiamento rispetto alla 2.0.3:

- GovPay 3.10
- Java 21 (runtime delle immagini Docker: Java 25)
- parent `govpay-bom` 2.0.6, `govpay-common` 2.0.5
- contratto OpenAPI, configurazione di produzione, database e Dockerfile invariati

## 2.0.3 — 2026-12-14

Versione di manutenzione del Giornale degli Eventi per la linea GovPay 3.10. Completa la pulizia delle segnalazioni di qualità del codice e rende più leggibili gli errori della pipeline di build. Nessuna modifica di comportamento delle API.

### Correzioni — Qualità del codice (SonarQube, FindSecBugs)

- `GdeController`: la scelta dell'offset per la paginazione è dentro il costruttore di `PageInfo` (java:S9358). Il comportamento non cambia.
- Test `UC_6_DateEventoTest`: query con testo fisso al posto del nome di colonna concatenato, segnalato da FindSecBugs come possibile SQL injection.
- Test `UC_3_AddEventoTest`: asserzioni comuni raccolte in un metodo di supporto, sotto il limite di 25 per metodo (java:S5961). I campi controllati sono gli stessi.
- La cartella `.github` (script della pipeline) è esclusa dalle analisi Sonar con `sonar.exclusions`.

Dopo le correzioni l'analisi non riporta issue, security hotspot né segnalazioni SpotBugs.

### Correzioni — Pipeline di build

- Le versioni del progetto e del plugin OWASP, nel job di build e nella verifica del tag, si leggono con `help:evaluate -Doutput`: un errore di Maven ora compare nel log invece di far fallire il passo senza messaggi.

### Compatibilità

Nessun cambiamento rispetto alla 2.0.2:

- GovPay 3.10
- Java 21 (runtime delle immagini Docker: Java 25)
- parent `govpay-bom` 2.0.6, `govpay-common` 2.0.5
- contratto OpenAPI, configurazione, database e Dockerfile invariati

## 2.0.2 — 2026-12-12

Versione di manutenzione del Giornale degli Eventi per la linea GovPay 3.10. Corregge le segnalazioni di qualità del codice di SonarCloud, senza modifiche di comportamento delle API.

### Correzioni — Qualità del codice (SonarCloud)

- `GdeController`: campi resi `final` e logger `static final` (regola java:S9438).
- `OffsetDateTimeSerializer`: formatter `final` senza `transient`, perché il serializer di Jackson 3 non è `Serializable` (java:S2065, java:S9438).
- Test `UC_4_AddEventoFailTest`: rimosso il campo `mapper` non usato (java:S1068).

Dopo la correzione SonarCloud non riporta issue aperte (bug, vulnerabilità, code smell e security hotspot a zero).

### Compatibilità

Nessun cambiamento rispetto alla 2.0.1:

- GovPay 3.10
- Java 21 (runtime delle immagini Docker: Java 25)
- parent `govpay-bom` 2.0.6, `govpay-common` 2.0.5
- contratto OpenAPI, configurazione, database e Dockerfile invariati
