---
name: ui-responsive
description: "Usa per diagnosticare e correggere overflow, layout mobile, tabelle ampie, pannelli, barre fisse e comportamento al ridimensionamento."
---

# Adattamento responsive

Riproduci con il contenuto che causa il difetto. Registra larghezza effettiva del contenitore e viewport. Riduci gradualmente lo spazio e individua il primo elemento che supera il contenitore, risalendo fino alla regola responsabile.

- Esamina dimensioni minime intrinseche di grid e flex, larghezze fisse, parole senza spazi e posizionamento. Valuta min-inline-size: 0 sul figlio restringibile o minmax(0, 1fr) sulla traccia flessibile. Non nascondere globalmente lo scorrimento per coprire il difetto.
- Per dati bidimensionali conserva confrontabilità e intestazioni. Se necessario circoscrivi lo scorrimento alla tabella con un accesso da tastiera comprensibile. Per schede indipendenti valuta invece il riordino verticale.
- Per pannelli sovrapposti mantieni raggiungibili chiusura e azione primaria. Verifica tastiera virtuale, zoom e contenuti sotto le barre fisse. Distingui emulazione e dispositivo fisico.
- Implementa solo nel perimetro richiesto. Prova prima e dopo la soglia effettiva di rottura, sul formato ampio e con testo lungo.

Riporta dimensioni provate, causa, regola modificata e risultato. Esempio — in una chat con tabella larga verifica che il campo di scrittura resti nel viewport mentre si scorre solo la tabella.

## Perimetro

Rispetta il mandato e le regole del progetto. Per la PA italiana verifica se si applica [Design Italia Skills](https://github.com/aigconsulting/design-italia-skills). Se richiesto, consulta italia-design-orchestrator e segnala eventuali fonti mancanti. Una richiesta di analisi non autorizza modifiche.
