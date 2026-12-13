# Caso B — Modifica dei privilegi e attività pianificata

**Obiettivo:** ricostruire la sequenza e preparare un’escalation simulata.

**Sequenza:** il 3 dicembre 2026, su `WIN-50KTQU2DAV7`, Security 4624 (record 2978), 4732 (record 3006) e 4698 (record 3023) condividono il Logon ID `0x126fa1`. Task Scheduler 200 e Sysmon 1 documentano l’esecuzione della task e del comando osservato.

**Esito:** escalation simulata da L1 a Tier 2 perché nei registri di test consultati non è stata trovata una change corrispondente. L’assenza di una corrispondenza nel registro consultato non prova da sola un intento malevolo.

**Evidenze:** aggiungere schermate leggibili in `../evidence/caso-b/`.
