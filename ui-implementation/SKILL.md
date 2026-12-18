---
name: ui-implementation
description: "Usa quando è richiesto scrivere o modificare codice frontend per schermate, componenti, interazioni, prototipi o restyling a partire da requisiti, audit o mockup."
---

# Implementazione frontend

Leggi le istruzioni del progetto e identifica il punto di ingresso, il componente, gli stili, la sorgente dei dati e i test vicini. Riproduci la situazione iniziale quando possibile. Se il mandato è solo progettuale, consegna una specifica senza modificare file.

1. Traduci il compito in condizioni verificabili. Per ogni interazione descrivi stato iniziale, evento, aggiornamento visibile, destinazione del focus e recupero. Individua quali stati sono davvero esposti dal contratto esistente.
2. Riusa struttura, primitive semantiche, token, icone e convenzioni di localizzazione. Per una nuova schermata componi prima l'ordine di lettura e l'azione principale, poi applica griglia e dettagli. Per una schermata esistente limita il diff ai punti necessari.
3. Collega gli eventi ai gestori esistenti. Rendi visibili attesa, esito ed errore quando disponibili. Evita doppi invii e perdita di input. Se il contratto manca, separa la dipendenza dalla modifica UI. Usa simulazioni solo in prototipi dichiarati.
4. Aggiungi o aggiorna una prova che eserciti l'azione tramite ruolo e nome accessibile, controllando l'esito visibile. Esegui i comandi pertinenti definiti dal progetto. Esamina il diff e prova la schermata con input reale o sintetico autorizzato.
5. Consegna file toccati, comportamento ottenuto, test eseguiti ed eventuali limiti di rendering. Non estendere l'incarico a backend, merge o deploy.

Esempio — sostituendo un'icona d'invio conserva tipo del pulsante, nome accessibile, gestore, stato disabilitato e scorciatoie. Prova sia clic sia tastiera e verifica un solo invio per azione.

## Perimetro

Rispetta il mandato e le regole del progetto. Per la PA italiana verifica se si applica [Design Italia Skills](https://github.com/aigconsulting/design-italia-skills). Se richiesto, consulta italia-design-orchestrator e segnala eventuali fonti mancanti. Una richiesta di analisi non autorizza modifiche.
