# Sito iscrizioni bivacco ACR

Struttura del progetto:

```
public/index.html            il sito (modulo, controllo prima dell'invio, pagina di successo, PDF)
public/logo.png + favicon*   logo in alto e icona del sito
functions/api/iscrizione.js  riceve l'iscrizione e la manda a Google Fogli
google-apps-script/Code.gs   da incollare nello script del Foglio Google
```

## 1. Google Fogli

1. Crea un nuovo Foglio Google (es. "Iscrizioni bivacco ACR").
2. Menu **Estensioni > Apps Script**.
3. Cancella il codice presente e incolla il contenuto di `google-apps-script/Code.gs`.
4. A sinistra apri **Impostazioni progetto** (icona ingranaggio) > **Proprietà script** > **Aggiungi proprietà**:
   - Nome: `SHARED_SECRET`
   - Valore: una stringa lunga e casuale (es. 30+ caratteri). Annotala, serve al punto 2.
5. In alto a destra: **Distribuisci > Nuova distribuzione** > tipo **App web**:
   - Esegui come: **Me**
   - Chi ha accesso: **Chiunque**
6. Autorizza l'accesso quando richiesto e **copia l'URL dell'app web** (finisce con `/exec`).

Alla prima iscrizione lo script crea da solo il foglio "Iscrizioni" con le intestazioni.
Se modifichi il codice in futuro, usa **Distribuisci > Gestisci distribuzioni > Modifica > Nuova versione**: l'URL resta lo stesso.

## 2. Cloudflare Pages

**Con GitHub (consigliato):** carica questa cartella in un repository, poi su Cloudflare:
Workers & Pages > Create > Pages > Connect to Git. Impostazioni di build:
- Framework preset: None
- Build command: (vuoto)
- Build output directory: `public`

**Oppure da terminale**, dentro la cartella del progetto:

```
npx wrangler pages deploy public --project-name bivacco-acr
```

Poi, in **Settings > Variables and Secrets** del progetto Pages, aggiungi:

| Nome | Valore |
|---|---|
| `APPS_SCRIPT_URL` | l'URL `/exec` copiato al punto 1.6 |
| `SHARED_SECRET` | la stessa stringa del punto 1.4 (tipo: Secret) |

Dopo aver salvato le variabili, fai un nuovo deploy (Deployments > Retry deployment) perché abbiano effetto.

## 3. Prova

- `tuosito.pages.dev/?demo=1` : prova tutto (coriandoli, PDF, reiscrizione) senza inviare né salvare nulla.
- `tuosito.pages.dev/?reset=1` : azzera il contatore delle iscrizioni del tuo dispositivo, utile per i test.
- Fai poi un'iscrizione vera e controlla che compaia la riga nel Foglio.

## 4. Personalizzare

Tutto in cima allo script di `public/index.html`, blocco `CONFIG`:
titolo, descrizione dell'evento, logo (`logoUrl`, con il file in `public/`), testo del consenso, contatti in fondo alla pagina, numero massimo di iscrizioni.
I colori sono le variabili CSS in cima al file.

## Note

- Il limite di 3 iscrizioni è per dispositivo/browser (salvato nel browser): serve a guidare le famiglie, non è un blocco a prova di furbi. Se ti serve un limite vero (es. per numero di telefono) si può aggiungere nello script di Google.
- Il testo delle autorizzazioni promette che i dati diventino illeggibili dopo il bivacco: ricordati di cancellare o anonimizzare il Foglio a fine evento.
- Il PDF si crea nel browser ed è disponibile solo nella pagina di successo.
- Si raccolgono dati di minori e dati sulla salute: tieni il Foglio condiviso solo con gli educatori necessari e valuta di aggiungere un'informativa privacy.
