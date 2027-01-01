# Lettore con sottotitoli italiani

Pagina web per le giurie di Nebrodi Cinema Doc: legge i sottotitoli inglesi impressi in un film aperto in un'altra scheda e li mostra in italiano. Il film non viene scaricato né registrato; lettura e traduzione avvengono sul computer di chi guarda.

Serve Google Chrome aggiornato, su computer.

La lettura del testo usa [Tesseract.js](https://github.com/naptha/tesseract.js) (licenza Apache 2.0), incorporato in `index.html`.

Il tasto "Voce italiana" legge i sottotitoli con le voci disponibili sul computer. Per correggere gli errori di lettura si usa un elenco di parole inglesi del progetto SCOWL (vedi `SCOWL-Copyright.txt`).

La traduzione usa il traduttore integrato di Chrome; se non risponde subentra [Bergamot](https://github.com/browsermt/bergamot-translator) con il modello inglese-italiano di [Firefox Translations](https://github.com/mozilla/translations), entrambi con licenza MPL 2.0, nella cartella `motore/`. Gira sul computer di chi guarda: nessun testo viene inviato.
