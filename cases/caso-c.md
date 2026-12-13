# Caso C — Login e controllo degli eventi successivi

**Obiettivo:** verificare se, dopo un login, compaiono nuovi eventi Security 4732 o 4698.

**Evento:** Security 4624, record 3265, 9 dicembre 2026 alle 15:46:47 CET; login interattivo di `soc-lab-member` (LogonType 2).

**Contesto e limite:** l’account risultava aggiunto in precedenza al gruppo `Administrators` (Security 4732, record 3193). Le prove raccolte non confermano se l’appartenenza fosse ancora attiva al momento del login. Non descrivere quindi l’accesso come sicuramente non privilegiato.

**Esito:** nelle ricerche Splunk del periodo esaminato non sono stati trovati eventi 4732 o 4698 successivi al login. Questo documenta i risultati della finestra controllata, non dimostra l’assenza di ogni altra attività.

**Evidenze:** aggiungere schermate leggibili in `../evidence/caso-c/`.
