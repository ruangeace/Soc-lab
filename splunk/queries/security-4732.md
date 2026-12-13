# Security 4732 — Aggiunta a un gruppo locale

Ricerca dei record 4732 sul server del laboratorio, con estrazione dell’EventRecordID e del SID del gruppo di destinazione.

```spl
index=soc_windows source="WinEventLog:Security" host="WIN-50KTQU2DAV7"
| rex field=_raw "<EventID[^>]*>(?<win_id>[0-9]+)</EventID>"
| rex field=_raw "<EventRecordID>(?<record_id>[0-9]+)</EventRecordID>"
| rex field=_raw "Data Name=\"TargetSid\">(?<group_sid>[^<]+)</Data>"
| where win_id="4732"
| table _time host win_id group_sid record_id
| sort - _time
```

Per il gruppo locale Administrators, il SID è `S-1-5-32-544`. L’evento 4732 documenta l’aggiunta; per identificare l’account aggiunto, controllare il campo `MemberSid` nel dettaglio XML e risolvere il SID sul server.
