# Caso C — Login e controllo degli eventi successivi

**Obiettivo:** verificare se, dopo un login, compaiono nuovi eventi Security 4732 o 4698.

**Evento:** Security 4624, record 3265, 9 dicembre 2026 alle 15:46:47 CET; login interattivo di `soc-lab-member` (LogonType 2).

**Contesto e limite:** l’account risultava aggiunto in precedenza al gruppo `Administrators` (Security 4732, record 3193). Le prove raccolte non confermano se l’appartenenza fosse ancora attiva al momento del login. Non descrivere quindi l’accesso come sicuramente non privilegiato.

**Esito:** nelle ricerche Splunk del periodo esaminato non sono stati trovati eventi 4732 o 4698 successivi al login. Questo documenta i risultati della finestra controllata, non dimostra l’assenza di ogni altra attività.

## Evidenze

![Ricerca dell’accesso Security 4624 di soc-lab-member](../evidence/caso-c/01-security-4624-login.png)

La riga selezionata mostra il login interattivo e il record 3265.

![Risultati della ricerca Security 4698](../evidence/caso-c/02-security-4698-results.png)

La schermata documenta i risultati della ricerca sulle creazioni di task; per il caso conta l’intervallo successivo al login.

![Risultati della ricerca Security 4732](../evidence/caso-c/03-security-4732-results.png)

La schermata documenta il controllo degli eventi di aggiunta a gruppi locali nell’intervallo esaminato.

