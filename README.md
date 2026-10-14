# EPR nõuded (BN · KJ · AR)

Nõuete baas issue'tena, et [kemit-ee/epr](https://github.com/kemit-ee/epr) task'id saaksid otse-viidata üksikule nõudele.

## Issue tüübid

- **BN** — Ärinõue (business need). Mida süsteem peab tegema.
- **KJ** — Kasutusjuht (use case). Kuidas kasutaja (tootja/TVO/registripidaja) seda süsteemis teeb.
- **AR** — Ärireegel (business rule). Konkreetne reegel, mida süsteem rakendab.

## Allikas

`EPR_nouded_kasutusjuhud_29052026.xlsx` v9 — BPMN + 26 intervjuud + ELVR 20.02.2026.

## Kuidas kasutada

- Igal issue'l on tiitel kujul `[BN-xxx] <nimi>` ja body sisaldab Exceli algteksti sõna-sõnalt (kirjeldus, allikas, seotud KJ-d).
- Task-issue [kemit-ee/epr](https://github.com/kemit-ee/epr) all viitab nõudele cross-repo refina, nt `kemit-ee/epr-nouded#5`.
- Nõudeid ei muudeta kergelt — iga muudatus kajastub commit-ajaloos ja läbib review'i.
