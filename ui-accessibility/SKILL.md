---
name: ui-accessibility
description: "Usa per revisionare o implementare semantica, tastiera, focus, contrasto, annunci dinamici e accessibilità di form, dialog e controlli."
---

# Accessibilità operativa

Identifica piattaforma e obiettivo di verifica. Per il web consulta quando pertinente [WCAG 2.2](https://www.w3.org/TR/WCAG22/) e [ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/). Distingui criteri applicabili ed esempi implementativi.

1. Mappa nomi, ruoli, valori e stati. Preferisci elementi nativi. Verifica etichette persistenti, istruzioni ed errori associati ai campi. Un segnale affidato al colore richiede un ulteriore indizio.
2. Esegui il compito con sola tastiera. Controlla ordine e visibilità del focus, attivazione, assenza di intrappolamenti e ritorno dopo chiusura. In una modale prova ingresso, contenimento, uscita e ripristino sul controllo di origine o su una destinazione logica.
3. Controlla combinazioni di colori effettivamente renderizzate, stati e sfondi, zoom e riduzione del movimento. Per aggiornamenti asincroni annuncia l'esito utile evitando ripetizioni, ad esempio una risposta completa invece di ogni frammento di testo.
4. Se autorizzato correggi alla fonte, poi ripeti lo scenario. Separa ispezione statica, scansione automatica, tastiera e prove con tecnologie assistive. Non dichiarare una prova con lettore di schermo sulla sola base del DOM.

Restituisci per rilievo elemento, impatto, passi, atteso, osservato, riferimento verificato e riesame. Un controllo parziale non dimostra conformità complessiva.

## Perimetro

Rispetta il mandato e le regole del progetto. Per la PA italiana verifica se si applica [Design Italia Skills](https://github.com/aigconsulting/design-italia-skills). Se richiesto, consulta italia-design-orchestrator e segnala eventuali fonti mancanti. Una richiesta di analisi non autorizza modifiche.
