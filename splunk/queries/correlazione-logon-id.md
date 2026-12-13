# Correlazione degli eventi Security tramite Logon ID

La ricerca seguente illustra i campi usati nel Caso B. Il Logon ID dell’evento 4624 si trova in `TargetLogonId`; negli eventi 4732 e 4698 si usa `SubjectLogonId`.

```spl
index=soc_windows source="WinEventLog:Security" host="WIN-50KTQU2DAV7"
| rex field=_raw "<EventID[^>]*>(?<win_id>[0-9]+)</EventID>"
| rex field=_raw "<EventRecordID>(?<record_id>[0-9]+)</EventRecordID>"
| rex field=_raw "Data Name=\"TargetLogonId\">(?<target_logon_id>[^<]+)</Data>"
| rex field=_raw "Data Name=\"SubjectLogonId\">(?<subject_logon_id>[^<]+)</Data>"
| where (win_id="4624" AND record_id="2978") OR (win_id="4732" AND record_id="3006") OR (win_id="4698" AND record_id="3023")
| table _time win_id record_id target_logon_id subject_logon_id
| sort _time
```

Il valore osservato è `0x126fa1`. Adattare intervallo, host e record agli eventi effettivamente consultati.
