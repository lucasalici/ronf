# Sssh, Babbo!

La notte più silenziosa dell'anno. Un gioco stealth per smartphone: guidi Babbo Natale dentro cinque case buie, lasci i regali sotto le calze e torni al camino prima che qualcuno apra gli occhi.

![Una partita in corso nella quarta casa](docs/screenshot.png)

## Come si gioca

Trascini il dito per muovere Babbo. Se trascini poco va in punta di piedi, se trascini tanto va svelto e fa rumore. Ogni rumore è un'onda che si allarga sul pavimento: se arriva a chi dorme, l'anello attorno alla sua testa si riempie. Quando è pieno, la partita finisce.

Il sacco è la seconda metà del gioco. Le campanelle suonano se corri, tamburo e chitarra se sbatti contro un mobile, sveglia e robot suonano da soli a tempo. I regali morbidi (orsetto, sciarpa, calzettoni) attutiscono quelli che hanno ai lati: un regalo tra due morbidi è muto. Tocchi due regali per scambiarli di posto. Ogni consegna toglie un regalo dal sacco e cambia i vicini, quindi conta anche l'ordine delle consegne.

Le cinque case aggiungono una cosa per volta:

1. Casa Bianchi: tappeti, assi che scricchiolano, prime consegne.
2. Villa Rossi: il sacco che suona.
3. Casa dei nonni: il nonno russa e copre i rumori vicini, la sveglia suona ogni 10 secondi.
4. Il cascinale: un cane con l'udito fino, un gatto in corridoio, mattoncini per terra.
5. Villa Stella: una bambina sveglia fa la ronda con la torcia.

Ogni casa vale fino a tre stelle: una per averla finita, una se nessuno si è agitato nel sonno, una se resti nel tempo indicato. Latte e biscotti sono un bonus a parte. I progressi restano salvati nel browser di chi gioca.

Da tastiera: frecce o WASD per muoversi piano, Maiusc per andare svelto, tasti da 1 a 6 per il sacco, Esc per la pausa.

## Cosa c'è nella cartella

| File | A cosa serve |
| --- | --- |
| `index.html` | Tutto il gioco: grafica, livelli, suoni e logica |
| `manifest.webmanifest` | Permette di aggiungere il gioco alla schermata Home del telefono |
| `icons/` | Icona del sito e dell'app in cinque formati |
| `og-image.png` | Anteprima che compare quando condividi il link |
| `netlify.toml` | Impostazioni per Netlify |
| `docs/screenshot.png` | L'immagine di questo README |

Non ci sono dipendenze e non c'è niente da compilare. Il gioco è scritto in JavaScript semplice dentro `index.html` e disegna su un canvas. I suoni sono sintetizzati con la Web Audio API, quindi non ci sono file audio. L'unica risorsa esterna è il font Fredoka, caricato da Google Fonts; se non arriva, il browser usa un font di sistema.

## Provarlo sul computer

Apri `index.html` con un doppio clic. Per vedere anche icone e manifest serve un piccolo server locale, per esempio:

```
python3 -m http.server 8000
```

e poi `http://localhost:8000` nel browser.

## Metterlo online

**Netlify.** Da "Add new site" scegli "Import an existing project" e seleziona questo repository. Lascia vuoto il comando di build: `netlify.toml` dice già di pubblicare la cartella principale. In alternativa trascina la cartella su Netlify Drop.

**GitHub Pages.** In Settings → Pages scegli "Deploy from a branch", ramo `main`, cartella `/ (root)`.

Dopo la pubblicazione c'è una riga da sistemare in `index.html`: il tag `og:image` punta a `og-image.png` con un percorso relativo, e molti social vogliono l'indirizzo completo. Sostituiscilo con quello del tuo sito, per esempio `https://tuosito.netlify.app/og-image.png`.

## Modificare i livelli

I livelli sono nell'elenco `LEVELS` dentro `index.html`. Ogni casa è una griglia di testo, una riga per stringa, tutte della stessa lunghezza:

| Carattere | Significato |
| --- | --- |
| `#` | muro |
| `w` | muro con finestra |
| `F` | camino (la casella sotto dev'essere `@`) |
| `@` | punto di partenza e di uscita |
| `.` | pavimento di legno |
| `r` | tappeto, attutisce i passi |
| `c` | asse che scricchiola |
| `l` | mattoncini per terra |
| `B` | letto (due caselle) |
| `S` `T` `W` `X` | divano, tavolo, armadio, albero |
| `G` | cuccia del cane |
| `o` | latte e biscotti |
| `1`–`9` | calza della persona con quel numero in `people` |

Accanto alla mappa ci sono `people` (chi dorme, dove ha la testa e in che direzione è il letto), `items` (i regali nel sacco, nell'ordine di partenza, ciascuno con il numero del destinatario contando da zero) e `par` (i secondi per la terza stella). I tipi di regalo e il rumore che fanno sono nell'elenco `ITEMS`.

Per saltare a un livello mentre fai prove, apri la console del browser e scrivi `__sssh.act('level', 3)`: i livelli si contano da zero.

## Stato del progetto

Il gioco è stato provato in un browser simulato a misura di telefono, dove tutti e cinque i livelli si completano. Non è ancora stato provato su telefoni veri, e i tempi per la terza stella sono calcolati sul percorso più breve di ogni casa.

Il repository non include una licenza.
