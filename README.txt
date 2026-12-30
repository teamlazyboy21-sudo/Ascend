ASCEND — PWA fitness

CONTENUTO
- index.html: interfaccia
- app.js: logica e archivio locale IndexedDB
- manifest.webmanifest: installazione PWA
- sw.js: cache offline
- icone: icone PWA

PUBBLICAZIONE SU GITHUB PAGES
1. Crea una nuova repository GitHub (es. ascend).
2. Carica tutti i file e le due icone nella root.
3. In Settings > Pages scegli Deploy from a branch, branch main e folder /(root).
4. Attendi la pubblicazione e apri l'URL HTTPS su Safari iPhone.
5. Condividi > Aggiungi alla schermata Home.

DATI E BACKUP
I dati sono salvati localmente in IndexedDB nel browser. Premi SALVA TUTTO dopo aver completato gli esercizi principali per generare un backup JSON completo. Salvalo nell'app File o in un'altra destinazione. Per recuperarlo: Impostazioni > Ripristina backup.
Il backup esterno non è automatico: iOS/PWA non consente a una pagina web di scrivere silenziosamente in una cartella scelta dall'utente. Conserva più copie dei backup.
La cancellazione dei dati del sito o la rimozione dei dati Safari può eliminare l'archivio locale.

NOTA SULLA VERSIONE
Questa è una prima versione funzionante da provare. Prima di usarla come unico archivio, testare flussi, date e backup su iPhone e conservare copie esterne.
