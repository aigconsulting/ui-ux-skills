# UI/UX Skills

Catalogo AIGConsulting per analizzare, progettare, implementare e collaudare interfacce web. I moduli funzionano singolarmente o insieme. Il progetto di destinazione determina stack, design system, comandi di test e autorizzazioni.

## Catalogo

| Skill | Quando usarla |
| --- | --- |
| [ui-ux-orchestrator](ui-ux-orchestrator/SKILL.md) | Coordinamento UI/UX |
| [ux-flow-audit](ux-flow-audit/SKILL.md) | Analisi dei percorsi |
| [ux-information-architecture](ux-information-architecture/SKILL.md) | Architettura dell’informazione |
| [ux-content](ux-content/SKILL.md) | Testi e messaggi |
| [ui-visual-audit](ui-visual-audit/SKILL.md) | Revisione visiva |
| [ui-design-system](ui-design-system/SKILL.md) | Design system e componenti |
| [ui-implementation](ui-implementation/SKILL.md) | Implementazione frontend |
| [ui-responsive](ui-responsive/SKILL.md) | Adattamento responsive |
| [ui-accessibility](ui-accessibility/SKILL.md) | Accessibilità operativa |
| [ui-ux-validation](ui-ux-validation/SKILL.md) | Collaudo e regressioni |

## Uso

Copia le cartelle desiderate nella directory delle skill supportata dal client, ad esempio `.agents/skills/` per un progetto compatibile. Per il coordinamento installa anche i moduli da combinare. Il solo orchestratore non li scarica. Verifica che il client riconosca i nomi del catalogo.

Per la PA italiana con Designers Italia affianca [design-italia-skills](https://github.com/aigconsulting/design-italia-skills). Ad esempio, per un modulo di domanda usa italia-app-designer, italia-ui-components e italia-accessibility per le scelte specifiche e ui-implementation per tradurle nel frontend. Su un prodotto privato mantieni la sua identità. Il catalogo non certifica conformità.

## Scenari di prova

| Richiesta di esempio | Comportamento atteso |
| --- | --- |
| «Analizza questo screenshot dell'onboarding senza modifiche» | ux-flow-audit e ui-visual-audit circoscrivono i rilievi al visibile e indicano le ipotesi da provare. Nessuna patch. |
| «Sul gestionale privato correggi la tabella che allarga la pagina su mobile» | ui-responsive individua la causa. ui-implementation modifica il componente. ui-ux-validation verifica pagina e scorrimento locale senza introdurre un tema PA. |
| «Progetta la domanda di contributo per un Comune con Designers Italia» | ui-ux-orchestrator consulta il catalogo italiano se disponibile e restituisce percorso e specifica, senza scrivere codice. |
| «Collauda la modale della PR, non correggerla» | ui-ux-validation e ui-accessibility distinguono i test reali da quelli bloccati, inclusa la restituzione del focus. Nessun aggiornamento della PR. |

## Riferimenti di progetto

Confronto con [Impeccable](https://github.com/pbakaus/impeccable) per critica visiva e rifinitura e con [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills) per revisione del frontend. I testi di questo catalogo sono autonomi. Non richiedono l'installazione di questi progetti.
