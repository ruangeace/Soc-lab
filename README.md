# Windows SOC L1 Lab — Splunk

Laboratorio personale in cui ho esercitato il triage di eventi Windows con Splunk Enterprise. Ho usato un Windows Server e un Ubuntu Server in una rete di test; gli account, i ticket e le attività descritte sono simulati.

## Obiettivo

Ho monitorato l’aggiunta di account ai gruppi locali e la creazione di attività pianificate. Per ogni caso ho cercato l’evento in Splunk, verificato i dettagli nel log, correlato le fonti disponibili e documentato la valutazione o l’eventuale escalation.

## Architettura e raccolta dei log

Il Windows Server `WIN-50KTQU2DAV7` genera i log. Ho verificato che il servizio Splunk Universal Forwarder fosse in esecuzione e configurato per inviare i dati sulla porta 9997. Sul server Ubuntu, dove gira Splunk Enterprise, ho verificato che `splunkd` fosse in ascolto sulla stessa porta. Le ricerche in Splunk confermano che i log arrivano dal Windows Server.

Nella ricerca di copertura degli ultimi 30 giorni ho trovato questi dati:

| Indice | Sorgente | Eventi trovati |
| --- | --- | ---: |
| `main` | Sysmon Operational | 10.060 |
| `main` | Windows Security | 491 |
| `soc_windows` | Task Scheduler Operational | 2.062 |
| `soc_windows` | Windows Security | 920 |

La ricerca ha estratto gli ID evento e gli ID record da tutti e quattro i gruppi. Gli eventi Security in `main` usano il sourcetype `WinEventLog:Security`; quelli in `soc_windows` usano `XmlWinEventLog:Security`. Ho confrontato sorgente, Event ID e ID record tra i due indici: nella finestra cercata non ho trovato record corrispondenti in entrambi. I conteggi sono una fotografia della ricerca e possono cambiare con l’arrivo di nuovi eventi.

## Avvisi pianificati

Ho configurato due avvisi pianificati: uno per Security 4732, relativo alle aggiunte ai gruppi locali, e uno per Security 4698, relativo alla creazione di attività pianificate. Ho verificato che entrambi usino una pianificazione cron ogni cinque minuti (`*/5 * * * *`) e una finestra di ricerca di sette giorni. Si attivano quando il numero dei risultati è maggiore di zero e sono impostati per attivarsi per ogni risultato. L’azione configurata aggiunge l’attivazione alla pagina «Allarmi attivati» con severità Media; l’opzione «Limitazione» è disattivata.

Con la finestra di sette giorni, un evento già visto può ricomparire nelle esecuzioni successive. Questo spiega perché, dopo l’avvio della macchina virtuale, gli alert hanno mostrato eventi più vecchi dell’ora di esecuzione. Come miglioramento, valuterei un intervallo di ricerca più vicino alla frequenza dell’alert e una gestione delle riattivazioni, dopo averne verificato l’effetto sui test.
## Casi

- **Caso A:** test autorizzato in laboratorio per l’aggiunta di `soc-lab-member` a `Administrators`; Security 4732 e verifica dell’avviso.
- **Caso B:** correlazione tra accesso, modifica ai privilegi e attività pianificata; escalation simulata a Tier 2.
- **Caso C:** login di `soc-lab-member` e controllo degli eventi 4732/4698 successivi. L’account era stato aggiunto in precedenza a `Administrators`, quindi non ho trattato il login come sicuramente non privilegiato.
- **Caso D:** test autorizzato in laboratorio per la creazione di un’attività pianificata; Security 4698 e Task Scheduler 200/201.

La [verifica tecnica del 9 dicembre](cases/verifica-tecnica-9-dicembre.md) raccoglie un’ulteriore sequenza di controlli tra Security, Task Scheduler e Sysmon. Le [schermate iniziali degli avvisi](evidence/README.md) e le altre prove sono organizzate nelle pagine dei casi.

## Ricerche SPL

Nel repository ho documentato ricerche per Security 4732, Security 4698, correlazione tramite Logon ID, Task Scheduler 200/201 e Sysmon EventCode 1 per la creazione di processo. Ho usato i campi ProcessGuid, Image e CommandLine per verificare l’esecuzione di cmd.exe nei test.

## Limiti del laboratorio

I ticket LAB-CHG-A e LAB-CHG-D sono simulazioni, non richieste provenienti da un sistema aziendale. L’escalation del Caso B è un esempio scritto per il portfolio e non è stata inviata a un sistema reale. Il controllo dei duplicati e i conteggi descritti sopra si riferiscono alla finestra di ricerca usata durante la verifica.
