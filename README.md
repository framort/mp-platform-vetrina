# MP-Platform

**Il gestionale di famiglia, sul proprio server.**

> Il codice è privato: queste immagini sono ricostruzioni con dati inventati.

![MP-Platform](immagini/copertina.jpg)

## Cosa risolve

Spese, calendario, casa e pasti finiscono sparsi fra fogli di calcolo, promemoria e memoria. I programmi che tengono tutto insieme di solito vogliono quei dati sui loro server.

## Come funziona

Sette moduli (spese, calendario, casa, pasti, assistente, sicurezza, amministrazione) su un server scelto da chi possiede i dati.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="immagini/schema-scuro.svg">
  <img src="immagini/schema-chiaro.svg" width="560" alt="Schema: telefono e computer, accesso a due strati, server proprio, assistente con anteprima e conferma">
</picture>
</p>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/1-spese-stretto.webp">
  <img src="immagini/1-spese.webp" width="100%" alt="Mockup: le spese del mese per categoria, con gli ultimi movimenti">
</picture>

<p align="center">
<img src="immagini/2-assistente.webp" width="410" alt="Mockup: l’assistente mostra l’anteprima e chiede conferma">
<img src="immagini/4-pasti.webp" width="410" alt="Mockup: pasti della settimana e lista della spesa">
</p>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/3-calendario-stretto.webp">
  <img src="immagini/3-calendario.webp" width="100%" alt="Mockup: il calendario di famiglia">
</picture>

## Scelte tecniche, in parole semplici

| Scelta | Perché |
|---|---|
| L’assistente mostra un’anteprima e scrive solo dopo il sì | Nessuna modifica silenziosa. |
| Server proprio | Nessun servizio altrui che cambia prezzo o chiude. |
| Accesso a due strati e registro di chi ha fatto cosa | Sono dati di famiglia. |
| Codice diviso in moduli | Il file principale è passato da 2.045 righe a circa 184. |
| Test automatici su ogni proposta di modifica | Quello che funzionava deve continuare a funzionare. |
| Python, Flask, SQLAlchemy, Docker | Strumenti solidi, facili da rimettere in piedi. |

I numeri del progetto, contati ad agosto 2026: 12.365 righe di codice su 83 file, 139 funzioni, 17 tabelle, 158 test.

## Cosa ho imparato

- L’AI è utile quando propone e pericolosa quando decide da sola.
- Un file troppo grande si paga a ogni modifica: conviene dividerlo presto.

---

Di [Francesco Mortillaro](https://github.com/framort) · [mp-software.org](https://mp-software.org)
