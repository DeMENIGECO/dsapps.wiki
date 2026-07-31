# 💻 Introduzione alla JS API

La **DomePrograms JS API** è l'API JavaScript ufficiale di
DomePrograms.

È una raccolta di moduli JavaScript che possono essere utilizzati
nelle pagine web per accedere alle funzionalità messe a disposizione
da DomePrograms.

> **Stato:** Tests OK ✅

---

## 🧩 Come funziona

La JS API è organizzata in **moduli**.

Ogni modulo appartiene a una determinata categoria e può avere una
propria versione.

I moduli vengono caricati direttamente dagli indirizzi di
DomePrograms.

La struttura dell'indirizzo è:

    https://demenigeco.github.io/dsapps/api/categoria/modulo.js

Ad esempio, il modulo `get-app-page.js` della categoria `app` si trova
all'indirizzo:

    https://demenigeco.github.io/dsapps/api/app/get-app-page.js

---

## 🌐 Utilizzare un modulo in HTML

Il modo più semplice per utilizzare un modulo è inserirlo nella
pagina HTML tramite un elemento `<script>`.

Ad esempio:

    <script src="https://demenigeco.github.io/dsapps/api/app/get-app-page.js">

Una volta caricato lo script, il modulo può essere utilizzato secondo
le funzioni che mette a disposizione.

---

## ⚙️ Caricare un modulo tramite JavaScript

Un modulo può anche essere caricato dinamicamente tramite JavaScript.

Ad esempio:

    const script = document.createElement("script");
    script.src = "https://demenigeco.github.io/dsapps/api/app/get-app-page.js";

    script.onload = () => {
      console.log("Script caricato!");
    };

    document.head.appendChild(script);

Questo metodo può essere utile quando vuoi decidere
dinamicamente quale modulo caricare.

---


## 🔍 Dove trovo le funzioni?

Questa pagina è solamente un'introduzione alla JS API e non contiene
la documentazione completa di ogni funzione.

Per conoscere le funzioni disponibili, apri la pagina della categoria
corrispondente e consulta la documentazione del modulo che vuoi
utilizzare.

---

## ⚠️ Una cosa importante

La DomePrograms JS API è pensata per essere utilizzata **nel web**.

Prima di utilizzare una funzione, controlla sempre la documentazione
del relativo modulo per sapere come deve essere importata e quali
parametri richiede.

---

## 🚀 Da dove iniziare?

Se è la prima volta che utilizzi la DomePrograms JS API, ti
consigliamo di:

1. Scegliere la categoria del modulo che ti interessa.
2. Consultare la documentazione del modulo.
3. Importare il modulo nella tua pagina web.
4. Utilizzare le funzioni documentate dal modulo.