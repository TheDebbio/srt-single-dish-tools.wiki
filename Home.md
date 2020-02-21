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
### Dovrebbe gestire i fitslike i ogni subscan in termini di dati, traiettorie ed on off cal





