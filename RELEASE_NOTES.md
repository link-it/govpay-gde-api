# Release Notes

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
