---
description: >-
  What quantum computers could mean for your XRP Ledger account, and what is
  being done
---

# Quantum attacks and Xaman

Every so often, a headline warns that quantum computers are about to break crypto. In early December 2026, those warnings got louder. The US National Security Agency (NSA) told the people who run US national security systems to speed up their move to quantum-resistant encryption. If you hold XRP in Xaman, it is natural to wonder what that means for you.

Here is the short version. No quantum computer today can break the keys that protect XRP Ledger (XRPL) accounts, and work to replace those keys with quantum-resistant ones is already running on test networks. This article explains what a quantum attack is and which accounts would be exposed first. It also covers how close the threat looks as of December 2026, and what you can do now for extra peace of mind.

### How your account is protected today

Your [account secret](#user-content-fn-1)[^1] controls your account, and from it comes a public key. Anyone can use your public key to check that a signature came from you, which is how the XRP Ledger knows a transaction is yours. No computer today can work backward from your public key to a key that can sign[^2] for you. That one-way link rests on a kind of math called elliptic curve cryptography, which both of the XRP Ledger's key types (secp256k1 and Ed25519) use.

Your r-address[^3] is not your public key. It is a short fingerprint of the public key, made with a one-way function, so the public key stays hidden while you only receive. Your public key becomes public the first time your account signs a transaction, such as a payment or a new trust line. Every signed transaction carries it, so the network can check the signature. After that, it stays on the XRP Ledger for good, along with every other transaction.

### What a quantum attack is

A quantum computer is not a faster version of the computer you know. It works in a different way, and for a few kinds of math problems the difference is enormous. One of those problems is exactly the one-way link described in the _How your account is protected today_ section. A large enough quantum computer, running a method called Shor's algorithm, could start from a public key and work out a key that signs for it.

Researchers call a machine that can do this a "cryptographically relevant quantum computer", and nobody has built one yet. The attack would not need your phone, your account secret, or anything from Xaman, since it starts from public data on the XRP Ledger. The fingerprint behind your r-address holds up much better, because quantum computers speed up attacks on that kind of math only modestly. That is why an account that has never signed a transaction is in a stronger position, as the _Which accounts would be exposed first_ section explains.

### Which accounts would be exposed first

A quantum attack needs a public key to start from, so what matters is whether your account has ever signed a transaction:

* **An account that has never signed a transaction: not exposed.** Only its r-address is public, and an attack cannot start from that. Receiving XRP, tokens, NFTs, or spam does not change this, since incoming transactions are signed by the sender. Being activated by someone else does not change it either.
* **An account that has signed at least once: exposed in theory.** Its public key is on the XRP Ledger for good, so a future quantum computer could start from it. Most accounts in everyday use are in this group.
* **An account with its** [**master key**](#user-content-fn-4)[^4] **disabled: it depends on its other key.** A key worked out from the old public key cannot sign once the master key is off. What matters then is whether the [regular key](#user-content-fn-5)[^5] has signed for the account yet.

The same applies to an account you also use on Xahau. Signing a transaction there makes the same public key public, since both networks use the same keys.

### How close the threat is

Nobody can give a date, and the estimates have moved a lot. What has changed most is the size of machine researchers think an attack would take. A few years ago, estimates ran to millions of qubits, the basic building blocks of a quantum computer. In March 2026, Google researchers put the figure for a 256-bit elliptic curve key at fewer than 500,000. In September 2026, IonQ estimated about 20,000 qubits for its own design, with each attempt taking around 26 days.

Today's machines are far smaller. Physical qubits make frequent errors, so an attack needs about 1,200 to 1,500 error-corrected qubits, called logical qubits, each built from several physical ones. As of late 2026, the largest number of logical qubits shown working together is under 100. Most researchers expect a real threat to be several years away at least. Nobody knows exactly how many, which is why the work to prepare has already started.

### News from December 2026

On December 2, 2026, the NSA told the owners and suppliers of US national security systems to speed up their move to quantum-resistant encryption. Its advisory said AI companies had privately shared new discoveries that affect some encryption in use today. A wave of worried headlines followed. The NSA and two other US agencies also said those discoveries pose no immediate and widespread threat.

The research that drew the most attention, published by Anthropic on November 30, is about the math behind the new quantum-resistant standards. It does not touch the elliptic curve keys the XRP Ledger uses today, and it found no practical attack on those new standards as they are used. For your account, nothing changed that week. Your keys are exactly as strong as they were before the headlines, and the timeline in the _How close the threat is_ section still holds.

### What the XRP Ledger is doing

Teams across the XRP Ledger community are building quantum-resistant signatures, and the work is moving quickly. The XRP Ledger Foundation has proposed a new kind of key, based on a signature standard the US National Institute of Standards and Technology (NIST) approved in 2024. Under that design, you would add a quantum-resistant key to your existing account and then turn off the old one. Your r-address, XRP, and tokens would stay where they are.

In early December 2026, all six validators[^6] on a Foundation test network switched to quantum-resistant keys without stopping the network. A test account then sent a payment signed with the new kind of key. The test showed that wallets and validators can both work with the new keys, on a test network kept separate from the XRP Ledger itself.

Any change to how the XRP Ledger signs transactions needs an amendment, which the validators vote on. An amendment activates only after more than 80% of trusted validators support it for two weeks in a row. As of December 2026, the new keys run only on test networks, and nothing has changed on the XRP Ledger itself. We are also working on quantum protection in Xaman itself. When it is ready, this article will explain how it works and how to use it.

### What you can do now

There is nothing you need to do today, since no quantum computer can attack your account yet. When quantum-resistant keys are ready, moving to them is the real fix. Until then, two options give extra peace of mind for savings you rarely touch:

* **Move your savings to a new account.** Create a new account in Xaman with [_How to create an XRP Ledger account_](../../getting-started-with-xaman/what-is-xaman/how-to-create-an-xrpl-account.md), send your savings to it, and then leave it alone. Its public key stays hidden until it signs its first transaction, and it can still receive at any time. Keep everyday activity in your current account.
* **Rekey, then disable the master key, and keep your r-address.** Set a regular key from a new account with [_Rekeying your XRP Ledger account_](../how-to-rekey-your-account.md), then turn off the master key with [_Disabling your master key_](../how-to-disable-the-master-key.md). A key worked out from your old public key can no longer sign. The regular key's public key becomes public the first time it signs, so use it as little as you can. Guard its account secret as carefully as the original, since it is now the only way to sign.

{% hint style="danger" %}
Scammers use quantum headlines to sell fake "quantum-safe upgrades". Anyone who asks for your account secret, or asks you to set a regular key to their address, is trying to take your funds. Our support team will never ask for your account secret, so never share it, whatever reason you are given.
{% endhint %}

### Frequently asked questions

**Is my XRP at risk from quantum computers right now?**

No. No quantum computer today can work out a key from a public key, and the largest machines are far from the size an attack would need. The risk lies in the future, and the XRP Ledger community is preparing for it now. The _How close the threat is_ section has the details.

**Does receiving spam or tokens expose my account?**

No. Only transactions your account signs make its public key public. Incoming payments, tokens, and spam are signed by the sender, so they do not change your account's exposure.

**Will I need a new r-address when quantum-resistant keys arrive?**

Under the design the XRP Ledger Foundation has proposed, no. You would add a quantum-resistant key to your existing account and then turn off the old key, so your r-address, XRP, and tokens stay where they are. The design still needs the validators' approval, so the details can change.

**Does the NSA warning mean my keys were broken?**

No. The warning is about preparing for future risk, and the discoveries behind it concern the math of the new quantum-resistant standards. The elliptic curve keys your account uses were not part of that research. The _News from December 2026_ section explains more.

### See also

* [Rekeying your XRP Ledger account](../how-to-rekey-your-account.md)
* [Disabling your master key](../how-to-disable-the-master-key.md)
* [How to create an XRP Ledger account](../../getting-started-with-xaman/what-is-xaman/how-to-create-an-xrpl-account.md)
* [Security in Xaman](../security-in-xaman.md)
* [Official communication channels](../../scams-and-staying-safe/official-communication-channels.md)

[^1]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^2]: Approving a transaction with your account's key. In Xaman, you slide to accept and confirm with your passcode or biometrics.

[^3]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.

[^4]: The key created with your account, from its account secret. It can be turned off once another key is in place.

[^5]: A second key that can sign for your account, such as a Backup card.

[^6]: A computer that helps the XRP Ledger agree on which transactions are valid. Validators cannot reverse or change transactions.
