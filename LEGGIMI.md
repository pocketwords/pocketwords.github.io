# PocketWords

Sito statico: nessun server, nessun account, nessun costo.

## Metterlo online con GitHub Pages

1. Crea un account gratuito su github.com, se non lo hai.
2. In alto a destra premi **+ > New repository**. Nome: `pocketwords` (è la parte finale dell'indirizzo). Lascialo **Public** e premi **Create repository**.
3. Nella pagina che si apre scegli **uploading an existing file**. Trascina tutti i file di questa cartella (i file, non la cartella) e premi **Commit changes**.
4. Vai in **Settings > Pages**. Sotto "Branch" scegli `main` e `/ (root)`, poi **Save**.
5. Dopo un paio di minuti il sito è su `https://TUONOME.github.io/pocketwords/`.

### Indirizzo ancora più corto

Per avere `https://pocketwords.github.io` serve un account o un'organizzazione GitHub chiamata proprio `pocketwords`, se il nome è libero, con dentro un repository chiamato `pocketwords.github.io`. Il resto dei passaggi è uguale.

I nomi dei pulsanti di GitHub possono cambiare leggermente.

## Account e sincronizzazione (facoltativo)

Serve un progetto Firebase gratuito. Senza, il sito funziona lo stesso e la sezione Account non compare.

1. Vai su console.firebase.google.com, accedi con Google e crea un progetto, per esempio `pocketwords`. Google Analytics non serve. Resta sul piano gratuito **Spark**.
2. **Authentication > Inizia > Email/password**: attiva la prima opzione e salva.
3. **Firestore Database > Crea database**: edizione Standard, id `(default)`, posizione in Europa (per esempio `eur3`), modalità di **produzione**.
4. In Firestore apri la scheda **Regole**, cancella tutto, incolla il testo qui sotto e premi **Pubblica**. Questo passaggio è quello che impedisce agli altri di leggere i tuoi dati.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/items/{id} {
      allow read, delete: if request.auth != null && request.auth.uid == uid;
      allow create, update: if request.auth != null && request.auth.uid == uid
        && request.resource.data.keys().hasOnly(['j', 'x', 's'])
        && request.resource.data.j is string && request.resource.data.j.size() < 30000
        && request.resource.data.x is bool
        && request.resource.data.s == request.time;
    }
  }
}
```

5. **Impostazioni progetto** (ingranaggio) **> Le tue app > icona Web `</>`**: registra l'app e copia i valori `apiKey` e `projectId`.
6. Apri `config.js`, incolla i due valori tra gli apici e carica il file su GitHub.

`apiKey` e `projectId` sono pubblici per natura e possono stare su GitHub. Non caricare invece mai file chiamati "service account" o "chiave privata".

Quando aggiorni il sito con una nuova versione, **non sostituire `config.js`** con quello vuoto dello zip.

Se fai usare l'app ad altri, conservi le loro email e le loro parole: spiega chi sei e a cosa servono i dati, ed elimina gli account su richiesta. Ogni utente può anche farlo da solo da Impostazioni.

## Sull'iPhone

Apri l'indirizzo in Safari, premi Condividi e poi "Aggiungi alla schermata Home". Usa sempre quell'icona: Safari può cancellare i dati dei siti non aggiunti alla Home se non li apri per un po', e l'icona ha un archivio separato da quello di Safari.

## Aggiornarlo

Carica di nuovo `index.html` nello stesso repository. Le parole salvate restano, perché sono sul dispositivo.

## File

| File | A cosa serve |
|---|---|
| `index.html` | Tutta l'app |
| `config.js` | Collegamento a Firebase per gli account (facoltativo) |
| `sw.js` | Uso offline |
| `manifest.webmanifest` | Nome e icona nella schermata Home |
| `icon-*.png` | Icone |

## Servizi usati

- Wiktionary: significati, licenza CC BY-SA.
- Tatoeba: frasi, licenza CC BY 2.0 FR. Autore e link compaiono sotto ogni frase.
- MyMemory: traduzioni per il confronto e come riserva, con un limite giornaliero gratuito.
- Datamuse: sinonimi inglesi.
