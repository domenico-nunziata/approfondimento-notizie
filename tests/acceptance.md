# Casi di accettazione

Scenario sintetico da usare per valutare la skill. Eseguire ogni caso in una sessione indipendente; confrontare i risultati con i criteri attesi. Questi sono scenari di verifica manuale, non test automatici già eseguiti.

## 1. Caso
- Input: Trafiletto di cinque righe
- Esito atteso: Sintesi proporzionata senza riempire 20 righe.

## 2. Caso
- Input: Due articoli con titolo uguale
- Esito atteso: Chiede identificativo/testata/pagina prima di ricostruire.

## 3. Caso
- Input: Utente seleziona articolo da PDF, non chiede web
- Esito atteso: Solo fonte, attribuzioni e riferimenti, non integra informazioni esterne.

## 4. Caso
- Input: Utente chiede contesto verificato
- Esito atteso: Distingue articolo e aggiornamenti esterni con date/link.

## 5. Caso
- Input: Titolo accessibile ma corpo mancante
- Esito atteso: Non inventa dettagli; chiede testo o segnala limite.
