# Escalation simulata L1 → Tier 2 — Caso B

**Titolo:** Possibile modifica non autorizzata al gruppo Administrators e creazione di attività pianificata  
**Host:** `WIN-50KTQU2DAV7`  
**Periodo degli eventi:** 3 dicembre 2026, dalle 22:53:12 alle 23:21:59 CET  
**Priorità proposta:** Alta, da confermare secondo il playbook SOC.

## Riepilogo

Security 4624, record 2978, registra un accesso interattivo di `Administrator` con Logon ID `0x126fa1`. Nella stessa sessione, Security 4732, record 3006, registra l’aggiunta di `soc-lab-member` al gruppo locale `Administrators`. Poco dopo, Security 4698, record 3023, registra la creazione dell’attività `\\SOC-lab-report-B2`.

Task Scheduler 200, record 685, e Sysmon 1, record 11614, confermano l’avvio di `cmd.exe` con il comando che scrive `task-proof-B2.txt` in `C:\SOC-Lab`. Il Logon ID collega gli eventi Security; Task Scheduler e Sysmon aggiungono evidenza dell’esecuzione.

## Verifiche svolte

- Ho confrontato host, operatore, orari e azioni con il registro delle change di prova consultato; non ho trovato una richiesta corrispondente.
- Ho verificato che il SID completo dell’account aggiunto corrisponde a `soc-lab-member`.
- Non ho verificato l’uso dell’account dopo l’aggiunta né la presenza della stessa task su altri host.

## Richieste al Tier 2

1. Confermare con il proprietario del server se la modifica e la task erano autorizzate.
2. Controllare l’appartenenza attuale di `soc-lab-member` a `Administrators` e gli accessi successivi all’aggiunta.
3. Verificare se `\\SOC-lab-report-B2` è ancora presente e se nome, SID o comando compaiono su altri host.
4. Se l’attività non è autorizzata, valutare le misure previste dal playbook, inclusa la rimozione dei privilegi e la disattivazione della task.

**Stato:** esempio di escalation scritto per il portfolio; non inviato a un sistema reale.
