# SMIA appunti 2026-29

Appunti del corso di laurea SMIA (Sapienza), scritti in LaTeX. Vengono aggiornati a ogni nuova lezione.

## Struttura

- **1 anno**
  - **1 semestre**
    - `algebra - Malvenuto`: *algebra con esempi ed esercizi.pdf* (appunti completi) e *Teoremi Algebra.pdf*
    - `analisi - Orsina`: *analisi 1 orsina 1-2.pdf* (appunti completi) e *Teoremi Analisi.pdf*
  - **2 semestre**
- **2 anno**: 1 semestre, 2 semestre
- **3 anno**: 1 semestre, 2 semestre

I file «Teoremi» contengono solo definizioni, teoremi, proposizioni, osservazioni e dimostrazioni, senza esempi ed esercizi.

## Sorgenti LaTeX

Ogni materia ha una cartella `latex/` con tutto quello che serve per ricompilare i due PDF. Basta compilare il file principale due volte (per l'indice), per esempio:

```
pdflatex "algebra con esempi ed esercizi.tex"
```

- **Algebra:**
  - le lezioni sono in `algebra_parti/` (`a01.tex`, `a02.tex`, …);
  - `algebra con esempi ed esercizi.tex` le mette insieme.
- **Analisi:**
  - la seconda parte è in `analisi_lezioni/` (`l1.tex`, …);
  - la prima parte è in `parte1_indice/`;
  - `analisi 1 orsina 1-2.tex` le unisce.
- **Teoremi:** i file `estratto.tex` nelle cartelle `teoremi_*` vengono rigenerati in automatico a partire dalle lezioni. Per correggere un teorema, conviene modificare la lezione corrispondente.
- **Barra in alto:** in ogni pagina mostra capitolo e argomento; è definita in `intestazione.tex`.

Per proporre una correzione: fai una modifica (o una pull request) sui file in `latex/`.

## PDF ricompilati in automatico

Quando qualcuno modifica un file in `latex/` su GitHub, i PDF di quella materia vengono ricompilati da soli e caricati al posto dei vecchi. Ci vogliono alcuni minuti; l'avanzamento si vede nella scheda **Actions**.

- Se il file non si compila, i PDF restano quelli di prima e nella scheda Actions compare una croce rossa con l'errore.
- I file `estratto.tex` dei Teoremi però non si rigenerano su GitHub. Quindi una modifica a una lezione arriva subito nel PDF completo, ma nel PDF dei Teoremi arriva solo al successivo aggiornamento degli appunti.
