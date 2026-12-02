---
layout: single
ref: wallet
title: "Wallet crypto e custodia delle chiavi: hot wallet, cold wallet, seed phrase e rischi"
date: 2026-12-02
permalink: /blog/enciclopedia/wallet-crypto-custodia-chiavi-hot-cold/
excerpt: "Che cos'è un wallet crypto, differenza tra hot e cold wallet, custodia propria o su exchange e come proteggere chiavi e seed phrase. Guida informativa."
categories:
  - Enciclopedia
header:
  image: /assets/images/blog/wallet-custodia-chiavi.webp
  teaser: /assets/images/blog/wallet-custodia-chiavi.webp
---

Un wallet crypto non contiene monete: contiene le chiavi che permettono di spostarle sulla blockchain. Chi controlla le chiavi controlla i fondi. Per questo la scelta tra un wallet connesso a internet (hot wallet), uno tenuto offline (cold wallet) o un conto su un exchange decide chi risponde in caso di furto o di errore. Questo articolo spiega le differenze e i rischi. È un testo informativo e non una consulenza finanziaria.

## In breve

| Tipo | Dove stanno le chiavi | Vantaggio | Rischio principale |
|---|---|---|---|
| Hot wallet | app o estensione del browser, su un dispositivo connesso | comodo e immediato | malware, siti falsi, dispositivo compromesso |
| Cold wallet | dispositivo o supporto tenuto offline | chiavi isolate da internet | perdita o furto del dispositivo e della frase di recupero |
| Conto su exchange | la piattaforma, per conto dell'utente | nessuna gestione di chiavi | insolvenza, blocco dei prelievi, attacchi alla piattaforma |

## Chiavi e seed phrase

Ogni wallet usa una chiave privata, che autorizza i pagamenti, e una chiave pubblica da cui derivano gli indirizzi che si comunicano agli altri. Poiché la chiave privata è difficile da ricordare e da copiare, molti wallet la generano a partire da una seed phrase, detta anche frase di recupero: una sequenza di 12-24 parole che funziona da chiave generale. Con la frase si può ripristinare il wallet se il dispositivo si rompe o va perso.

Per questo la frase non va mai condivisa: chi la conosce può spostare tutti i fondi. Nessun servizio serio la chiede, e le richieste di inserirla in un sito o di inviarla "per verifica" sono un segnale di truffa. Va scritta e conservata offline, non in una foto né in un file sul telefono o nel cloud.

## Hot wallet e cold wallet

Un hot wallet è un software su un dispositivo connesso a internet, come un'app per telefono o un'estensione del browser. Si usa in pochi secondi, ma proprio perché è online è più esposto a malware e a siti che imitano quelli veri.

Un cold wallet tiene le chiavi offline. Un hardware wallet è un dispositivo fisico che firma le transazioni al suo interno: la transazione viene preparata su un dispositivo connesso, approvata sul dispositivo offline e poi inviata alla rete, senza che la chiave esca. Hardware wallet e cold wallet non sono sinonimi: "freddo" descrive lo stato delle chiavi, "hardware" il tipo di oggetto.

Una soluzione isola le chiavi, non l'utente. Anche un cold wallet non protegge se la frase di recupero viene rubata o se si approva una transazione dannosa senza leggerla. Una frase generata su un dispositivo online può essere stata vista da altri senza che l'utente lo sappia: per questo si consiglia di creare un nuovo wallet su un dispositivo dedicato e di spostare i fondi lì, invece di importare una frase già usata online.

Molti utenti usano entrambi: un hot wallet con una somma piccola per l'uso quotidiano e un cold wallet per ciò che si vuole conservare a lungo.

## Custodia propria o su exchange

Con la **custodia propria** (self-custody) si controllano le chiavi e si è l'unico responsabile della loro sicurezza. Se il wallet è perso, rubato o violato e non esiste una copia della frase, l'accesso ai fondi può andare perso in modo definitivo. L'autorità statunitense SEC lo ricorda nei suoi avvisi per i piccoli investitori.

Con la **custodia di terzi**, per esempio un conto su un exchange, non si gestiscono le chiavi ma ci si affida alla piattaforma. In caso di insolvenza o di blocco dei prelievi in una crisi, l'utente è esposto al rischio della piattaforma. Il confronto tra piattaforme centralizzate e decentralizzate è nell'articolo su [exchange e DEX]({{ '/blog/enciclopedia/crypto-su-exchange-sicuro-cex-dex/' | relative_url }}). Un esempio di attacco a una grande piattaforma è il furto a Binance, raccontato nell'articolo su [EIP-7702]({{ '/blog/news/eip-7702-piede-di-porco-binance/' | relative_url }}).

## Regole pratiche di sicurezza

- Non condividere mai la frase di recupero e non scriverla in file o foto online.
- Fare una copia della frase su supporto fisico, in un luogo sicuro. Perdere sia il dispositivo sia la frase significa perdere i fondi.
- Controllare l'indirizzo sul dispositivo prima di confermare un pagamento: le transazioni non si annullano.
- Scaricare app e dispositivi solo dal sito ufficiale del produttore.
- Non tenere sul wallet quotidiano più di quanto si accetterebbe di perdere.

Per capire che cosa si custodisce, vedi [Bitcoin]({{ '/blog/enciclopedia/bitcoin-btc-cose-e-come-funziona/' | relative_url }}).

## FAQ

**Che cosa si perde se si smarrisce il wallet?**
Se si ha la frase di recupero si può ripristinare l'accesso con un nuovo dispositivo. Senza frase i fondi possono andare persi in modo definitivo.

**Un hardware wallet è sempre sicuro?**
No. Protegge le chiavi dalla rete, ma non da una frase rubata, da un acquisto non ufficiale o da una transazione approvata senza controllo.

**Meglio un exchange o un wallet proprio?**
Dipende da quanto si vuole delegare. L'exchange è più semplice ma espone al rischio della piattaforma; il wallet proprio toglie quel rischio e lascia tutta la responsabilità all'utente.

**Qualcuno può chiedermi la frase di recupero?**
Nessun servizio legittimo la richiede. Una richiesta del genere è un tentativo di truffa.

## Fonti

- SEC Investor.gov, "Crypto asset custody basics for retail investors" (investor.gov)
- Ripple, "Cold and hot wallets: a guide to crypto storage" (ripple.com)
- Ledger Academy, "Hot wallet vs cold crypto wallet: what's the difference" (ledger.com)
- Blockworks, "Hot wallets vs. cold wallets: self custody 101" (blockworks.com)
- Charles Schwab, "How to keep your crypto wallet secure" (schwab.com)
- CoinGecko, "Hot wallet vs cold wallet" (coingecko.com)
- NerdWallet, "Crypto hot wallet vs. cold wallet: the biggest differences" (nerdwallet.com)
- Connecticut Department of Banking, "Cryptocurrency digital wallets" (portal.ct.gov)
