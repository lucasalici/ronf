# Ronf!

Un gioco natalizio da smartphone, con un dito solo: Babbo Natale corre soltanto mentre chi dorme russa.

![Una stanza di Ronf!](docs/screenshot.png)

## Come si gioca

Tieni premuto per correre, lascia prima che il russare finisca. Se corri nel silenzio si sveglia; se ti fermi troppo si consuma la candela. Dopo ogni consegna scegli: incassi i punti oppure rischi un'altra stanza con un moltiplicatore più alto. Se lasci all'ultimo istante prendi il bonus "Per un pelo!".

Si alternano quattro dormienti: il nonno (regolare), la bambina (veloce), lo zio (si interrompe a metà) e il cane (fa finta di ricominciare). A ogni giro il ritmo si stringe.

Da tastiera si gioca con la barra spaziatrice.

## Metterlo online con GitHub Pages

1. Crea un repository pubblico chiamato `ronf`.
2. Carica **il contenuto** di questa cartella (non la cartella stessa): `index.html` deve stare nella pagina principale del repository.
3. Settings → Pages → "Deploy from a branch" → `main`, cartella `/ (root)` → Save.
4. Dopo un paio di minuti il gioco è su https://lucasalici.github.io/ronf/

Se usi un altro nome, cambia `og:url` e `og:image` in cima a `index.html`.

## File

| File | A cosa serve |
| --- | --- |
| `index.html` | Tutto il gioco |
| `manifest.webmanifest` | Per aggiungerlo alla schermata Home |
| `icons/` | Icone |
| `og-image.png` | Anteprima del link condiviso |
| `docs/screenshot.png` | Immagine di questo README |

Nessuna dipendenza e niente da compilare. I suoni sono sintetizzati nel browser; su iPhone si sentono solo con la suoneria attiva. L'unica risorsa esterna è il font Fredoka di Google Fonts.

## Regolare la difficoltà

Le costanti sono in cima allo script in `index.html`: `REFLEX`, `MARGIN` e `MARGIN_LOOP` decidono quanto dura la candela, `SLEEPERS` il ritmo di ogni dormiente.
