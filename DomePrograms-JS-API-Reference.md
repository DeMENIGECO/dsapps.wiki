# 📚 DomePrograms JS API Reference

Questa pagina contiene il riferimento delle funzioni disponibili nella
**DomePrograms JS API**.

La API è organizzata in categorie e ogni categoria contiene uno o più
moduli.

---

# 📱 Categoria `app`

La categoria `app` contiene funzioni relative alle applicazioni
pubblicate su DomePrograms.

---

## `get-app-download.js`

### `getAndRenderize(app, version, downloadHash)`

Cerca il link per il download di un'app e lo renderizza nella pagina.

#### Parametri

- `app` — nome dell'app.
- `version` — versione dell'app.
- `downloadHash` — Download Hash dell'app.

#### Esempio

    getAndRenderize("ferdor", "2.0", "9udey9d8wry-d9d9ufeh8f9-d8d97sg8d8s-8dud8s9de-d98dhdhusiw-d8dh8e77yfd8oi8s-42fdyue")

#### 💡 Download Hash

Puoi trovare i Download Hash nella pagina dedicata ai download hash
di DomePrograms:

https://demenigeco.github.io/dsapps/service/dh/

---

## `get-app-page.js`

> ⚠️ **Attenzione:** queste funzioni funzionano solamente con le app
> presenti nel percorso `https://demenigeco.github.io/dsapps/app/nomeapp/`.
> Non funzionano con siti o pagine esterne a questo percorso.

### `getAppPage(app)`

Crea il link alla pagina di un'app e lo renderizza.

#### Parametri

- `app` — nome dell'app.

#### Esempio

    getAppPage("febeta")

---

### `checkAppExists(app)`

Controlla se un'app esiste prima di renderizzarla.

#### Parametri

- `app` — nome dell'app da controllare.

#### Esempio

    checkAppExists("febeta")

---

# 🎨 Categoria `css`

La categoria `css` contiene funzioni relative agli stili utilizzati
da DomePrograms.

---

## `loadcss.js`

### `AddHomeCSS()`

Aggiunge alla pagina il CSS della HomePage di DomePrograms.

#### Parametri

Questa funzione non richiede parametri.

#### Esempio

    AddHomeCSS()

---

# 🔐 Categoria `auth`

La categoria `auth` contiene funzioni relative all'autenticazione
degli utenti DomePrograms.

---

## `api-management.js`

### `checkDomeProgramsAccount()`

Controlla se esiste un account DomePrograms nel `localStorage`,
utilizzando il dato `DSAPPSAuth`, e verifica se l'account è valido.

#### Esempio

    checkDomeProgramsAccount()

#### Valore restituito

Se l'account è valido, restituisce un oggetto simile a:

    {
      errorlevel: 0,
      message: "Account valido",
      user: "domenigeco",
      token: "..."
    }

#### Errorlevel

Il valore `errorlevel` indica il risultato del controllo:

| Errorlevel | Significato |
| --- | --- |
| `0` | Account valido |
| `1` | Nessun account trovato |
| `2` | Account non valido o corrotto |
| `3` | Token scaduto |
| `4` | Errore interno |

---

### `getAuthUser()`

Restituisce il nome dell'utente DomePrograms attualmente loggato.

#### Esempio

    getAuthUser()

#### Valore restituito

Se l'utente è loggato:

    "domenigeco"

Se non è loggato:

    null

---

### `addOAuth(yoursite)`

Avvia il login OAuth di DomePrograms.

#### Parametri

- `yoursite` — URL del sito al quale l'utente deve essere
  reindirizzato dopo il login.

#### Esempio

    addOAuth("https://tuosito.com")

La funzione reindirizza l'utente a un URL simile a:

    https://demenigeco.github.io/dsapps/auth/dsapps-oauth.html?next=https://tuosito.com

---

### `parseToken(token)`

Decodifica un token OAuth di DomePrograms.

#### Parametri

- `token` — token OAuth da decodificare.

#### Esempio

    parseToken(token)

#### Valore restituito

Restituisce un oggetto contenente le informazioni presenti nel token.

Esempio:

    {
      user: "domenigeco",
      time: 1717320000000,
      exp: 1717323600000
    }

Dove:

- `user` — nome dell'utente.
- `time` — timestamp relativo alla creazione del token.
- `exp` — timestamp relativo alla scadenza del token.

---

## 🧭 Riepilogo

### App

| Modulo | Funzione |
| --- | --- |
| `get-app-download.js` | `getAndRenderize()` |
| `get-app-page.js` | `getAppPage()` |
| `get-app-page.js` | `checkAppExists()` |

### CSS

| Modulo | Funzione |
| --- | --- |
| `loadcss.js` | `AddHomeCSS()` |

### Auth

| Modulo | Funzione |
| --- | --- |
| `api-management.js` | `checkDomeProgramsAccount()` |
| `api-management.js` | `getAuthUser()` |
| `api-management.js` | `addOAuth()` |
| `api-management.js` | `parseToken()` |