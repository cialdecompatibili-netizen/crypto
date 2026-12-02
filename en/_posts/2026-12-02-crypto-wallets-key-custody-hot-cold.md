---
layout: single
ref: wallet
title: "Crypto wallets and key custody: hot wallets, cold wallets, seed phrases and risks"
date: 2026-12-02
permalink: /en/blog/encyclopedia/crypto-wallets-key-custody-hot-cold/
excerpt: "What a crypto wallet is, hot versus cold wallets, self-custody versus exchanges, and how to protect your keys and seed phrase. A general guide."
categories:
  - Encyclopedia
header:
  image: /assets/images/blog/wallet-custodia-chiavi.webp
  teaser: /assets/images/blog/wallet-custodia-chiavi.webp
tr: tradotto
tr_hash: 1d81d5f
---

A crypto wallet does not hold coins: it holds the keys that let you move them on the blockchain. Whoever controls the keys controls the funds. That is why the choice between a wallet connected to the internet (hot wallet), one kept offline (cold wallet) or an account on an exchange decides who is responsible in case of theft or error. This article explains the differences and the risks. It is general information, not financial advice.

## At a glance

| Type | Where the keys are | Advantage | Main risk |
|---|---|---|---|
| Hot wallet | app or browser extension on a connected device | convenient and immediate | malware, fake sites, compromised device |
| Cold wallet | device or medium kept offline | keys isolated from the internet | loss or theft of the device and the recovery phrase |
| Exchange account | the platform, on the user's behalf | no key management | insolvency, withdrawal freezes, attacks on the platform |

## Keys and seed phrase

Every wallet uses a private key, which authorises payments, and a public key from which the addresses you share with others are derived. Because a private key is hard to remember and copy, many wallets generate it from a seed phrase, also called a recovery phrase: a sequence of 12-24 words that works as a master key. With the phrase you can restore the wallet if the device breaks or is lost.

This is why the phrase must never be shared: whoever knows it can move all the funds. No serious service asks for it, and requests to enter it on a website or send it "for verification" are a sign of a scam. It should be written down and kept offline, not in a photo or in a file on the phone or in the cloud.

## Hot wallets and cold wallets

A hot wallet is software on a device connected to the internet, such as a phone app or a browser extension. It works in seconds, but because it is online it is more exposed to malware and to sites that imitate real ones.

A cold wallet keeps the keys offline. A hardware wallet is a physical device that signs transactions internally: the transaction is prepared on a connected device, approved on the offline device and then sent to the network, without the key ever leaving it. Hardware wallet and cold wallet are not synonyms: "cold" describes the state of the keys, "hardware" the type of object.

A solution isolates the keys, not the user. Even a cold wallet does not protect you if the recovery phrase is stolen or if you approve a malicious transaction without reading it. A phrase generated on an online device may have been seen by others without the user knowing: for this reason it is advised to create a new wallet on a dedicated device and move the funds there, rather than import a phrase that has been used online.

Many users use both: a hot wallet with a small amount for everyday use and a cold wallet for what they want to keep long term.

## Self-custody or exchange

With **self-custody** you control the keys and are solely responsible for their security. If the wallet is lost, stolen or compromised and there is no copy of the phrase, access to the funds can be lost permanently. The US SEC points this out in its bulletins for retail investors.

With **third-party custody**, for example an account on an exchange, you do not manage the keys but rely on the platform. In case of insolvency or a freeze on withdrawals during a crisis, the user is exposed to the platform's risk. The comparison between centralised and decentralised platforms is in the article on [exchanges and DEX]({{ '/en/blog/enciclopedia/crypto-on-exchange-safe-cex-dex/' | relative_url }}). An example of an attack on a large platform is the Binance theft, told in the article on [EIP-7702]({{ '/en/blog/news/eip-7702-crowbar-binance/' | relative_url }}).

## Practical security rules

- Never share the recovery phrase and never write it in files or photos online.
- Keep a copy of the phrase on a physical medium in a safe place. Losing both the device and the phrase means losing the funds.
- Check the address on the device before confirming a payment: transactions cannot be undone.
- Download apps and devices only from the manufacturer's official site.
- Do not keep in your everyday wallet more than you would accept losing.

To understand what is being held, see [Bitcoin]({{ '/en/blog/encyclopedia/bitcoin-btc-what-it-is-and-how-it-works/' | relative_url }}).

## FAQ

**What do I lose if I lose my wallet?**
If you have the recovery phrase you can restore access with a new device. Without the phrase the funds may be lost permanently.

**Is a hardware wallet always safe?**
No. It protects keys from the network, but not from a stolen phrase, an unofficial purchase or a transaction approved without checking.

**Exchange or my own wallet?**
It depends on how much you want to delegate. An exchange is simpler but exposes you to the platform's risk; your own wallet removes that risk and leaves all responsibility with you.

**Can anyone legitimately ask for my recovery phrase?**
No legitimate service does. Such a request is a scam attempt.

## Sources

- SEC Investor.gov, "Crypto asset custody basics for retail investors" (investor.gov)
- Ripple, "Cold and hot wallets: a guide to crypto storage" (ripple.com)
- Ledger Academy, "Hot wallet vs cold crypto wallet: what's the difference" (ledger.com)
- Blockworks, "Hot wallets vs. cold wallets: self custody 101" (blockworks.com)
- Charles Schwab, "How to keep your crypto wallet secure" (schwab.com)
- CoinGecko, "Hot wallet vs cold wallet" (coingecko.com)
- NerdWallet, "Crypto hot wallet vs. cold wallet: the biggest differences" (nerdwallet.com)
- Connecticut Department of Banking, "Cryptocurrency digital wallets" (portal.ct.gov)
