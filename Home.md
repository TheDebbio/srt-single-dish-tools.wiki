# Note sviluppo

## fitszilla_awareness 
Raccoglie i dati di una subscan, single o multi feed
Separa i dati per ch_x quindi per polarizzazione dei vari feed
Include in ogni polarizzazione i dati generali di osservazione, quindi ogni ch_x è chiuso rispetto ai dati utili
### todo
Portare i calcoli degli offset dei feed dentro i dati di osservazione?

## fitslike
Prende la struttura dati divisa per ch_x 
Esegue alcuni calcoli se richiesto:
* integrazione
###todo
Dovrebbe raggruppare le polarizzazioni per creare un unico dato dove si può
dovrebbe esporre con facilità, on - off -cal

## fitslike scan handler

Esegue la conversione fitslike dei file di input.
Riceve per ogni subscan la scomposizione in ch_x ovvero dati chiusi per ogni polarizzazione di ogni feed.
*A riguardo sarebbe meglio trattare i dati almeno per condensare le polarizzazioni sia in spettro che in stokes*
Ogni ch_x contiene posizioni comandate ed osservate, oltre che ai dati.
Ogni ch_x può tradursi in un entry classfits a meno di on off cal

### On Off Cal

Ogni feed ha il suo on off call, per eseguire la normalizzazione in un PSW(on off) cerchi l'off più vicino come coordinate osservate e normalizzi, oppure permetti di indicare una posizione per l'off nel caso mappe ( forse per le mappe di off ce n'è solo uno per feed quindi viene da se)
Devo quindi mediare le posizioni quando integro ed assegnare ad ogni on il suo off e cal se presenti.







