# viaggio-giappone

Presentazione interattiva 3D del viaggio in Giappone, 15 luglio – 3 agosto.
Il progetto è un singolo `index.html`: non richiede build, dipendenze o servizi esterni.

## Personalizzare prezzi e itinerario

Apri `index.html` e modifica gli oggetti `BUDGET_DATA` e `DAYS_DATA` all'inizio
dello script. Per ogni spesa inserisci `perPerson` e `total` in euro; i valori
sono indipendenti, così puoi riportare i prezzi reali verificati. Le stime
giornaliere distribuiscono le voci sui giorni indicati in `days` e sono già
comprese nel prospetto generale. Il confronto usa il target di 2.500 € a persona.

Le foto sono placeholder: ogni slide indica la foto reale suggerita. Usa
“Aggiungi foto” per caricarla in anteprima; viene salvata in localStorage nel
browser corrente e non viene caricata su GitHub.

## Attivare GitHub Pages

1. Apri **Settings → Pages** nel repository GitHub.
2. In **Build and deployment**, seleziona **Deploy from a branch**.
3. Scegli il branch `main` e la cartella `/(root)`, quindi premi **Save**.
4. Attendi il completamento della pubblicazione: l'indirizzo del sito apparirà
   nella sezione Pages. Il file `index.html` è già nella cartella radice.

Per stampare o salvare la presentazione in PDF, premi **Stampa / PDF** nella
barra dei comandi e scegli “Salva come PDF” nella finestra di stampa.
