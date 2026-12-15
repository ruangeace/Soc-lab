# Caso D — Creazione autorizzata di un’attività pianificata

**Obiettivo:** verificare il rilevamento della creazione e dell’esecuzione di una task prevista dal ticket di laboratorio LAB-CHG-D.

**Eventi:** il 9 dicembre 2026 alle 23:11:41.821 CET, Security 4698, record 3385, registra la creazione di `\\SOC-Lsb-Report-D3` su `WIN-50KTQU2DAV7`. Task Scheduler 200, record 1640, alle 23:12:09.112 e 201, record 1642, alle 23:12:09.415 CET, documenta avvio e completamento.

**Esito:** Benign Positive, senza escalation. La schermata “Visualizza risultati” dell’avviso 4698 mostra il record 3385. L’intervallo 23:11:41–23:12:09 descrive gli orari dei log, non una finestra di autorizzazione.

## Evidenze

![Security 4698, record 3385](../evidence/caso-d/01-security-4698-record-3385.png)

L’evento registra la creazione della task `SOC-Lsb-Report-D3` sul server di laboratorio.

![Task Scheduler 200 e 201, record 1640 e 1642](../evidence/caso-d/02-task-scheduler-200-201.png)

I due eventi documentano l’avvio e il completamento dell’azione.

![Risultati dell’avviso pianificato 4698](../evidence/caso-d/03-alert-results-4698.png)

La riga del record 3385 mostra che l’avviso ha restituito la creazione della task.

