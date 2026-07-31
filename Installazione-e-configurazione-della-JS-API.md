# ⚙️ Installazione e configurazione della JS API

La **DomePrograms JS API** non richiede un'installazione tramite
package manager.

I moduli della API vengono caricati direttamente dal server di
DomePrograms e possono essere utilizzati all'interno delle pagine web.

---

## 📋 Requisiti

Per utilizzare la DomePrograms JS API hai bisogno di:

- una pagina web HTML;
- JavaScript abilitato nel browser;
- una connessione Internet;
- il percorso del modulo della JS API che vuoi utilizzare.

---

## 🌐 Importare un modulo

Per utilizzare un modulo, inserisci un elemento `<script>` nella
pagina HTML.

La struttura dell'indirizzo è:

    https://demenigeco.github.io/dsapps/api/categoria/modulo.js

Ad esempio, per importare `get-app-page.js`:

    <script src="https://demenigeco.github.io/dsapps/api/app/get-app-page.js">

Dopo aver inserito lo script, il modulo verrà caricato quando viene
aperta la pagina.

---

## 🧩 Configurare il modulo

La configurazione dipende dal modulo che stai utilizzando.

Non esiste una configurazione globale valida per tutta la
DomePrograms JS API.

Per sapere se un modulo richiede una configurazione specifica,
consulta la documentazione del modulo nella relativa categoria.

---

## ⚙️ Caricare un modulo tramite JavaScript

In alternativa, puoi caricare un modulo dinamicamente.

Ad esempio:

    const script = document.createElement("script");

    script.src = "https://demenigeco.github.io/dsapps/api/app/get-app-page.js";

    script.onload = () => {
      console.log("Script caricato!");
    };

    document.head.appendChild(script);

La funzione `onload` viene eseguita quando il browser ha terminato
di caricare il modulo.

---

## ✅ Verificare che il modulo sia stato caricato

Quando carichi un modulo dinamicamente, puoi utilizzare `onload`
per sapere quando il caricamento è terminato:

    script.onload = () => {
      console.log("Script caricato!");
    };

Se il messaggio viene visualizzato nella console del browser,
lo script è stato caricato correttamente.