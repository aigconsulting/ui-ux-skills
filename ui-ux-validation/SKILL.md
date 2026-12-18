---
name: ui-ux-validation
description: "Usa per collaudare un frontend, confrontare prima e dopo, verificare criteri di accettazione o individuare regressioni visive e funzionali in una PR."
---

# Collaudo e regressioni

Identifica versione, ambiente, requisiti e riferimento di confronto. Se manca una baseline verifica gli esiti osservabili senza attribuire una regressione a una modifica specifica.

1. Costruisci una matrice con requisito, dati iniziali, azione, esito atteso e prova. Includi il percorso principale, un errore recuperabile e un uso adiacente del componente condiviso dove pertinenti.
2. Usa dati sintetici e contesti di prova autorizzati. Per confronti visivi allinea dimensioni, scala, font, tema e stato di caricamento. Isola dati variabili senza mascherare l'area da verificare. Non aggiornare automaticamente le immagini attese per far passare il confronto.
3. Prova l'interazione e il suo effetto. Dopo una transizione controlla il focus e la conservazione dei dati. Dopo un filtro verifica righe effettive e contatore. Se cambia layout controlla i limiti dei contenitori oltre allo screenshot.
4. Classifica ogni caso come superato, fallito, bloccato o non eseguito. Allega evidenza riproducibile priva di dati sensibili. Tieni distinti test locali, CI, verifica manuale e review.
5. Riporta prima i problemi che impediscono il compito. Se è richiesta solo la verifica, non correggere né approvare la PR.

Esempio — con 21 righe e pagina da 10, vai alla terza pagina e applica un filtro che lascia due risultati. Verifica che siano raggiungibili, il contatore sia coerente e il comando avanti risulti inattivo.

## Perimetro

Rispetta il mandato e le regole del progetto. Per la PA italiana verifica se si applica [Design Italia Skills](https://github.com/aigconsulting/design-italia-skills). Se richiesto, consulta italia-design-orchestrator e segnala eventuali fonti mancanti. Una richiesta di analisi non autorizza modifiche.
