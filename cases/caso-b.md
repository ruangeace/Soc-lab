# Caso B — Modifica dei privilegi e attività pianificata

## Obiettivo

Ricostruire gli eventi collegati alla modifica dei privilegi e alla creazione di un’attività pianificata, quindi preparare un’escalation simulata da L1 a Tier 2.

## Attività osservata

Il 3 dicembre 2026, sul server `WIN-50KTQU2DAV7`, Security registra tre eventi associati allo stesso Logon ID `0x126fa1`:

| Ora CET | Evento | Record | Dettaglio |
| --- | --- | ---: | --- |
| 22:53:12.926 | 4624 | 2978 | Accesso interattivo di `Administrator`. |
| 23:01:57 | 4732 | 3006 | Aggiunta al gruppo locale `Administrators` dell’account il cui SID completo è stato verificato come `soc-lab-member`. |
| 23:20:46 | 4698 | 3023 | Creazione dell’attività `\\SOC-lab-report-B2`. |

Task Scheduler 200 (record 685) e Sysmon 1 (record 11614) mostrano l’avvio di `cmd.exe` e il comando che scrive `task-proof-B2.txt`. Il ProcessGuid riportato in Sysmon è `{f4403293-eb87-6b11-8702-000000001000}`.

Il Logon ID collega gli eventi 4624, 4732 e 4698 alla stessa sessione. Gli EventRecordID sono diversi perché identificano eventi distinti; non sono l’elemento usato per correlare la sessione.

## Valutazione L1

Nel registro delle change di prova consultato non è stata trovata una richiesta corrispondente a host, operatore e azioni osservate. Questo non prova da solo un intento malevolo, ma l’aggiunta di privilegi seguita dalla creazione e dall’esecuzione di una task richiede una verifica.

**Esito:** escalation simulata a Tier 2 per confermare l’autorizzazione, controllare l’appartenenza attuale di `soc-lab-member` e verificare eventuali accessi o attività successivi. Non ho verificato se l’account sia stato usato dopo l’aggiunta né se la stessa task sia presente su altri host.

**Nota:** l’escalation è un esempio per il portfolio e non è stata inviata a un sistema reale. Il ticket completo è in [`tickets/escalation-caso-b.md`](../tickets/escalation-caso-b.md).

## Evidenze

![Correlazione degli eventi 4624, 4732 e 4698 tramite Logon ID](../evidence/caso-b/01-logon-id-correlation.png)

La tabella mostra il Logon ID `0x126fa1` nell’accesso e nei due eventi successivi; gli EventRecordID restano distinti.

![Dettaglio Security 4732, record 3006](../evidence/caso-b/02-security-4732-record-3006.png)

Il log registra l’aggiunta al gruppo `Administrators` e riporta il Logon ID della sessione.

![Task Scheduler 200, record 685](../evidence/caso-b/03-task-scheduler-200-record-685.png)

L’evento documenta l’avvio dell’azione della task `SOC-lab-report-B2`.

![Sysmon 1, record 11614](../evidence/caso-b/04-sysmon-record-11614.png)

Sysmon mostra `cmd.exe`, la riga di comando che scrive `task-proof-B2.txt` e il ProcessGuid correlato.

