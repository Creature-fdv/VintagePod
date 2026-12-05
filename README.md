# VintagePod

**Un lettore musicale in stile iPod Classic, che gira direttamente nel browser, pensato per dare nuova vita ai vecchi iPhone.**

VintagePod è una web app (un unico file HTML, senza server e senza account) che trasforma un vecchio smartphone in un lettore musicale dedicato, con la rotella cliccabile, i menu e l'aspetto di un iPod Classic.

---

## Perché nasce

In un cassetto avevo un vecchio **iPhone 6** fermo a **iOS 12**: ancora perfettamente funzionante, ma ormai troppo vecchio per la maggior parte delle app, che non supportano più il suo sistema operativo e non si aggiornano più.

Invece di lasciarlo inutilizzato, ho pensato di riutilizzarlo come **lettore musicale dedicato**. Esistono già molte app di musica, ma sui vecchi iPhone si scontrano con due limiti:

- **Compatibilità**: le app moderne richiedono versioni recenti di iOS.
- **Importazione dei brani**: nell'app File di iOS 12 non è possibile selezionare più file insieme, quindi caricare un intero album era impraticabile. Per questo VintagePod permette di importare **cartelle compresse (ZIP)**, un album alla volta.

Una web app è la soluzione ideale: non serve l'App Store, non serve un computer con Xcode, funziona anche su dispositivi molto datati e, una volta aggiunta alla schermata Home, si comporta come una vera app, anche **offline**.

Il progetto è nato anche per divertimento: costruire qualcosa di nostalgico, con il fascino della rotella di un iPod, e imparare nel frattempo come si sviluppa una web app compatibile con browser vecchi.

---

## Funzioni

### Lettore
- Interfaccia ispirata all'**iPod Classic**, con **rotella cliccabile** (scorrimento, tasto centrale, avanti/indietro, menu, play/pausa).
- **Suono della rotella** (come i vecchi iPod), a volume fisso e delicato, anche sui tasti.
- Schermata "In riproduzione" con titolo, artista, copertina e barra di avanzamento.
- Modalità di riproduzione, cambiabile premendo il tasto centrale durante l'ascolto: **normale**, **casuale**, **ripeti brano corrente**, con icone sul display.
- Controlli dalla schermata di blocco e dalle cuffie (Media Session).
- **Blocco comandi** con un lucchetto sul corpo dell'iPod: un tocco per bloccare, uno per sbloccare.

### Libreria
- Importazione di **file singoli**, **più file** o **cartelle compresse (ZIP)**.
- Lettura automatica dei **tag** (titolo, artista, album, copertina) per MP3 e M4A/AAC.
- Sezione **Artisti**: i brani vengono suddivisi automaticamente per artista, in ordine alfabetico.
- Elenco **Brani** in ordine alfabetico.
- **Playlist**: scegli dove mettere i brani *prima* dell'importazione (playlist esistente, nuova o solo "Brani"), così vengono catalogati man mano.
- **Sposta brani** da una playlist all'altra, anche creando nuove playlist.
- **Elimina brano** singolo dalle impostazioni.
- Formati supportati: MP3, M4A / AAC, WAV, FLAC e OGG (se supportati dal dispositivo).

### Personalizzazione
- Colore del corpo (grigio chiaro, antracite, varie tinte ispirate ai colori degli iPhone recenti e altre colorazioni).
- Colore dell'anello (bianco o nero) e della barra di selezione.
- **Modalità notte**: display in bianco e nero, sfondo più scuro, corpo antracite e anello nero.
- Regolazione di dimensione e posizione di **anello**, **display** e **testo**, e posizione del **lucchetto**.

### Privacy e funzionamento
- I brani restano **solo sul dispositivo** (IndexedDB del browser): nessun caricamento online, nessun account, nessuna pubblicità.
- Funziona **offline** dopo il primo caricamento (service worker).

---

## Compatibilità

Scritta in **JavaScript ES5**, senza framework né librerie esterne, per funzionare su Safari molto datati.

| Dispositivo | Stato |
|---|---|
| iPhone 6 (iOS 12) | Dispositivo principale di test |
| Altri iPhone / iPad recenti e datati | Supportati |

---

## Come usarla

1. Apri l'indirizzo della web app con **Safari** sul dispositivo.
2. Tocca **Condividi → Aggiungi a Home**, per averla a schermo intero come una vera app.
3. Dal menu **Impostazioni / Importa**, scegli i file o uno ZIP.
4. Scegli in quale playlist mettere i brani: l'importazione parte e li cataloga subito.

### Consigli per i vecchi iPhone
- Importa **un album alla volta**, con ZIP di dimensioni contenute (idealmente sotto i 100 MB): i vecchi dispositivi hanno poca memoria.
- Se l'importazione si interrompe, riapri l'app e ripeti lo stesso ZIP: i brani già importati vengono saltati e si riprende da dove si era fermato.

---

## Struttura del progetto

```
index.html          l'intera app (HTML + CSS + JavaScript)
sw.js               service worker per il funzionamento offline
apple-touch-icon.png  icona per la schermata Home
README.md           questo file
```

## Pubblicazione

Il progetto è pensato per essere ospitato gratuitamente su **GitHub Pages**: basta caricare i file nella radice del repository e attivare Pages dalle impostazioni.

---

## Note

Progetto personale e amatoriale, nato per riutilizzare un vecchio dispositivo. L'aspetto richiama l'iPod Classic per puro omaggio; non è affiliato né approvato da Apple.
