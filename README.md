# Windows SOC L1 Lab — Splunk

Laboratorio personale per esercitarmi nel triage di eventi Windows con Splunk. Gli host, gli account e i ticket descritti appartengono a un ambiente di test.

## Obiettivo

Rilevare modifiche ai gruppi locali e creazioni di attività pianificate, verificare gli eventi nei log Windows e decidere se chiudere il caso o richiedere un approfondimento.

## Struttura

- `cases/`: sintesi dei casi e decisione di triage.
- `evidence/`: schermate Splunk raccolte durante il laboratorio, organizzate per caso.
- `splunk/queries/`: ricerche SPL usate nel laboratorio.
- `tickets/`: ticket simulati e modello di escalation.

## Casi

- **Caso A:** test autorizzato di aggiunta a `Administrators`; Security 4732 e verifica dell’avviso.
- **Caso B:** correlazione tra accesso, modifica ai privilegi e attività pianificata; escalation simulata a Tier 2.
- **Caso C:** login di `soc-lab-member` e controllo degli eventi 4732/4698 successivi. L’account era stato aggiunto in precedenza a `Administrators`, quindi il test non rappresenta un account sicuramente non privilegiato.
- **Caso D:** creazione autorizzata di un’attività pianificata; Security 4698 e Task Scheduler 200/201.

La [verifica tecnica del 9 dicembre](cases/verifica-tecnica-9-dicembre.md) raccoglie una seconda sequenza di test, con controlli incrociati tra Security, Task Scheduler e Sysmon.

Le schermate iniziali degli avvisi sono raccolte in [evidence/README.md](evidence/README.md); le altre sono inserite nelle pagine dei rispettivi casi.

## Avvisi pianificati
in Splunk ho configurato un avviso per Security 4732, relativo alle aggiunte ai gruppi locali, e uno per Security 4698, relativo alla creazione di attività pianificate. Al momento del test erano pianificati ogni cinque minuti con una finestra di ricerca di sette giorni. Per questo gli orari di esecuzione degli avvisi possono essere successivi agli eventi riportati nei risultati. Ridurre la finestra e gestire i duplicati sono possibili miglioramenti.

## Architettura del laboratorio
Il laboratorio usa due macchine: un Windows Server, host WIN-50KTQU2DAV7, che genera gli eventi, e un Ubuntu Server che ospita Splunk Enterprise e li riceve per l’analisi. In Splunk, gli eventi Security e Task Scheduler sono nell’indice soc_windows; gli eventi Sysmon sono nell’indice main. Le ricerche SPL e i casi documentati mostrano come ho correlato queste fonti durante il triage.

## Nota sul laboratorio

I ticket LAB-CHG-A e LAB-CHG-D sono simulazioni documentate nel portfolio, non richieste provenienti da un sistema aziendale. L’escalation del Caso B è un esempio scritto per il Tier 2 e non è stata inviata a un sistema reale.

