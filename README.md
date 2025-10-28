# PDF P2P — Documentazione del sito

## Descrizione generale
Il sito **PDF P2P** permette a due utenti di inviare e ricevere file PDF **uno alla volta** in maniera **peer-to-peer (P2P)**, senza necessità di un server centrale per il trasferimento dei file. È completamente client-side e funziona direttamente dal browser, anche su GitHub Pages.

---


Istruzioni rapide (in italiano)

Entrambi aprono la pagina (su GitHub Pages dopo il deploy).

Chi inizia clicchi Crea offerta → copia l’SDP mostrato in SDP locale e lo invii (chat, messaggio, ecc.) all’altro.

L’altro incolla l’offer nell’area SDP remoto e preme Rispondi → copia il testo di SDP locale e lo rimanda al primo.

Il primo incolla la risposta in SDP remoto e preme Imposta risposta.

Quando lo stato dice Connesso (DataChannel aperto), seleziona/trascina un PDF (solo .pdf) e premi Invia PDF.

L’altro vedrà la barra di progresso e, alla fine, potrà scaricare il file con Scarica PDF ricevuto. Il nuovo PDF ricevuto sostituirà quello precedente nel browser (locale).****
