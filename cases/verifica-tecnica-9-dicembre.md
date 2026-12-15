# Verifica tecnica successiva — 9 dicembre

Questa seconda sequenza documenta le modifiche di gruppo e la creazione di attività pianificate osservate il 9 dicembre, con verifica incrociata tra Security, Task Scheduler e Sysmon.

## Modifiche e prime attività

Alle 14:29:24 CET, Security 4732, record 3193, registra l’aggiunta di `soc-lab-member` al gruppo locale `Administrators`. Alle 14:39:47 CET, Security 4698, record 3197, registra la creazione di `\\SOC-Lab-Report`.

![Risultati Security 4732 del 9 dicembre](../evidence/verifica-9-dic/01-security-4732.png)

La riga evidenziata è il record 3193; la ricerca restituisce anche eventi precedenti.

![Security 4698, record 3197](../evidence/verifica-9-dic/02-security-4698-report.png)

L’evento registra la creazione di `\\SOC-Lab-Report` alle 14:39:47 CET.

## Seconda attività: SOC-Lab-Report-B3

Alle 15:14:15 CET, Security 4698, record 3210, registra la creazione di `\\SOC-Lab-Report-B3`. Task Scheduler restituisce gli eventi 200, record 1018, 1024 e 1037; il record 1037 è delle 15:20:11 CET.

![Security 4698, record 3210](../evidence/verifica-9-dic/03-security-4698-report-b3.png)

La schermata mostra la creazione della task `SOC-Lab-Report-B3`.

![Risultati Task Scheduler per SOC-Lab-Report-B3](../evidence/verifica-9-dic/04-task-scheduler-b3.png)

I tre record mostrati sono 1018, 1024 e 1037; il 1037 corrisponde all’orario delle 15:20:11 CET.

Sysmon 1, record 13205, registra `cmd.exe` alle 15:20:11 CET con una riga di comando che scrive `task-proof-B3.txt`. Il campo `UtcTime` riporta 14:20:11.173 UTC, equivalente alle 15:20:11.173 CET nel fuso usato dal progetto. Il ProcessGuid è `{f4403293-639b-6b19-fc02-000000001100}`.

![Sysmon 1, record 13205](../evidence/verifica-9-dic/05-sysmon-b3.png)

La schermata mostra il processo, la riga di comando, `UtcTime` e ProcessGuid usati per il confronto con Task Scheduler.
