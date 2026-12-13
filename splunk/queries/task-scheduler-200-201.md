# Task Scheduler 200 e 201 — Esecuzione della task

```spl
index=soc_windows source="WinEventLog:Microsoft-Windows-TaskScheduler/Operational" host="WIN-50KTQU2DAV7"
| rex field=_raw "<EventID[^>]*>(?<win_id>[0-9]+)</EventID>"
| rex field=_raw "<Data Name=\"TaskName\">(?<task_name>[^<]+)</Data>"
| rex field=_raw "<EventRecordID>(?<record_id>[0-9]+)</EventRecordID>"
| where win_id="200" OR win_id="201"
| table _time host win_id task_name record_id
| sort _time
```

L’evento 200 indica l’avvio dell’azione; il 201 ne registra il completamento. Correlare tramite nome della task e orario, senza aspettarsi che i due record ID coincidano.
