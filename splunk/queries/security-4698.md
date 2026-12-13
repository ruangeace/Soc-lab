# Security 4698 — Creazione di un’attività pianificata

```spl
index=soc_windows source="WinEventLog:Security" host="WIN-50KTQU2DAV7"
| rex field=_raw "<EventID[^>]*>(?<win_id>[0-9]+)</EventID>"
| rex field=_raw "<Data Name=\"TaskName\">(?<task_name>[^<]+)</Data>"
| rex field=_raw "<EventRecordID>(?<record_id>[0-9]+)</EventRecordID>"
| where win_id="4698"
| table _time host win_id task_name record_id
| sort - _time
```

Controllare il dettaglio dell’evento per verificare l’operatore e il contenuto della definizione della task.
