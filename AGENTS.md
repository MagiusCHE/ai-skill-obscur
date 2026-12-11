# Obscur

**Aggiornamento automatico**: aggiorna questo file solo quando introduci modifiche importanti, strutturali e durevoli, come nuove librerie, cambi architetturali, nuove convenzioni, comandi/tooling, contratti API o procedure di deploy. Non aggiornarlo per fix ordinari, ritocchi UI, implementazioni banali, dettagli temporanei o cronologia delle attività. Mantieni il file snello e utile alle sessioni future.

- `SKILL.md` è l'intera skill, in inglese, con front matter YAML `name` e `description`. Deve essere utilizzabile autonomamente da qualsiasi agente compatibile con le skill Markdown.
- Nessuna dipendenza, script, installazione di componenti aggiuntivi o API specifica di un framework.
- Compressione esclusivamente per messaggi destinati ad altri agenti; comunicazioni umane in lingua naturale corretta. Preservare significato, verificabilità, autorizzazioni e vincoli.
- Nessuna build o test automatizzato: verificare front matter, coerenza delle istruzioni, esempi e indipendenza da file esterni. Non dichiarare risparmi quantitativi senza benchmark.
- `AGENTS.md` e `CLAUDE.md` servono esclusivamente per la manutenzione del progetto, non per l'utilizzo della skill.
