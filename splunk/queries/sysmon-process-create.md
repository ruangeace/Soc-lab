# Sysmon EventCode 1 — Creazione di processo

La ricerca mostra gli eventi Sysmon di creazione processo sul server del laboratorio. I campi `EventCode`, `RecordNumber`, `ProcessGuid`, `Image` e `CommandLine` sono stati verificati nei risultati Splunk.

```spl
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" host="WIN-50KTQU2DAV7" earliest=-30d latest=now
| where EventCode=1
| table _time EventCode RecordNumber ProcessGuid Image CommandLine
| sort - _time
```

Nel controllo tecnico del 9 dicembre, il record 13205 delle 15:20:11.175 CET mostra `cmd.exe` con il comando che scrive `C:\\SOC-Lab\\task-proof-B3.txt`. Il ProcessGuid riportato è `{f4403293-639b-6b19-fc02-000000001100}`. Il controllo incrociato con Task Scheduler è documentato in [Verifica tecnica del 9 dicembre](../../cases/verifica-tecnica-9-dicembre.md).
