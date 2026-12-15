# Caso A — Aggiunta autorizzata al gruppo Administrators

**Obiettivo:** verificare che una modifica di gruppo prevista dal ticket simulato LAB-CHG-A venga registrata e trovata dalla ricerca/avviso Splunk.

**Evento osservato:** Security 4732, record 3456, 12 dicembre 2026 alle 19:06:02.581 CET, host `WIN-50KTQU2DAV7`. Il log riporta `Administrator`, il gruppo `Administrators` (SID `S-1-5-32-544`) e l’account aggiunto, verificato come `soc-lab-member`.

**Finestra del test annotata:** 19:03–19:18 CET. È l’intervallo riferito per il test, non un ticket aziendale.

**Esito:** Benign Positive. La schermata “Visualizza risultati” dell’avviso 4732 mostra il record 3456.

## Evidenze

![Risultato dell’avviso 4732 con il record 3456](../evidence/caso-a/01-alert-results-4732.png)

La tabella mostra l’evento trovato dall’avviso, con data, host e EventRecordID.

![Dettaglio XML dell’evento Security 4732, record 3456](../evidence/caso-a/02-security-4732-3456.png)

Il dettaglio mostra l’operatore, il gruppo di destinazione e il `MemberSid` dell’account aggiunto. La corrispondenza tra SID e `soc-lab-member` è stata verificata sul server.

