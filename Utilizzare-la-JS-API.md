# 💻 Utilizzare la JS API

Dopo aver importato un modulo della **DomePrograms JS API**, puoi
utilizzare le funzioni che il modulo mette a disposizione.

La JS API è divisa in moduli e categorie, quindi il modo in cui
utilizzare una funzione può cambiare in base al modulo.

---

## 1. Scegli il modulo

Per prima cosa, individua il modulo che vuoi utilizzare.

I moduli sono organizzati in categorie, ad esempio:

- **[API App](Di-app)**
- **[API CSS](Di-css)**
- **[API Auth](Di-auth)**

Consulta la documentazione della categoria per trovare il modulo
che ti interessa.

---

## 2. Importa il modulo

Inserisci il modulo nella tua pagina HTML utilizzando un elemento
`<script>`.

Ad esempio:

    <script src="https://demenigeco.github.io/dsapps/api/app/get-app-page.js">

Puoi anche caricarlo dinamicamente tramite JavaScript, come spiegato
nella guida **[Installazione e configurazione della JS API](Installazione-e-configurazione-della-JS-API)**.

---

## 3. Utilizza le funzioni del modulo

Dopo aver caricato il modulo, puoi utilizzare le funzioni documentate
per quel modulo.

Il modo esatto di chiamare una funzione dipende dal modulo.

Per questo motivo, consulta sempre il README o la documentazione
del modulo prima di utilizzarlo.

---

## 📖 Consultare la documentazione

La documentazione delle funzioni è organizzata per categoria.

Puoi trovare:

- il nome delle funzioni;
- i parametri richiesti;
- il comportamento della funzione;
- eventuali valori restituiti;
- esempi di utilizzo.

Consulta la documentazione della categoria che ti interessa:

- **[API App](Di-app)**
- **[API CSS](Di-css)**
- **[API Auth](Di-auth)**

---

## 🔄 Utilizzare più moduli

Puoi utilizzare più moduli della DomePrograms JS API nella stessa
pagina.

Per farlo, importa ciascun modulo di cui hai bisogno.

Ad esempio:

    <script src="https://demenigeco.github.io/dsapps/api/categoria/modulo-1.js">
    <script src="https://demenigeco.github.io/dsapps/api/categoria/modulo-2.js">

Ogni modulo deve essere utilizzato secondo la propria documentazione.

---

## ⚠️ Attenzione alle versioni

Ogni modulo della DomePrograms JS API può avere una propria versione.

Quando utilizzi un modulo, controlla la documentazione relativa
alla versione che stai utilizzando.

Se aggiorni il percorso del modulo a una versione diversa, verifica
che il codice utilizzato sia ancora compatibile.

---

## 🐛 Se qualcosa non funziona

Se una funzione non funziona come previsto:

1. Controlla di aver importato il modulo corretto.
2. Controlla il percorso del modulo.
3. Controlla la documentazione della funzione.
4. Controlla i parametri passati alla funzione.
5. Apri la console del browser e controlla eventuali errori
   JavaScript.
6. Verifica la versione del modulo che stai utilizzando.

Se il problema riguarda la DomePrograms JS API e non riesci a
risolverlo consultando la documentazione, contatta il team di
DomePrograms.