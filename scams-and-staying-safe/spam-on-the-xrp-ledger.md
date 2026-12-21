---
description: What spam in your Events history means, and how to hide it
---

# Spam on the XRP Ledger

Spam on the [XRP Ledger](#user-content-fn-1)[^1] is a transaction you did not ask for, sent by someone you do not know. It usually tries to get you to buy a token, join an airdrop, visit a website, or contact the sender. The spam itself cannot harm your account. The danger is the bait behind it, and this article explains how to spot it, how to hide it, and what to do when it arrives.

### What you see

Spam shows up on the **All** tab of the **Events** screen, as a transaction from an address you have never dealt with. It usually looks like one of these:

* **XRP dust.** A payment of 1 drop (0.000001 XRP). The amount does not matter, since the point is the message or the address itself.
* **XRP with a message.** A small payment carrying a link, a token name, or a "claim your airdrop" note.
* **NFT spam.** An unsolicited offer of a worthless NFT[^2]. No one can put an NFT in your account without you accepting it, but anyone can make you an offer, and [_NFT scams_](nft-scams.md) explains why accepting one can cost you.
* **A token drop.** A single unit of a token you already hold through a [trust line](#user-content-fn-3)[^3], again with a message or an address as the real point.

### Why it happens

Every address on the XRP Ledger is public, so anyone can send something to yours. A scammer can find your address if you received XRP from an exchange, added a token, joined an airdrop, or only activated your account. That is why people who have done nothing can still receive spam, sometimes within minutes of their first transaction.

The spam is the start of the scam, not the scam itself. It wants you to visit a website, buy a token, accept an offer, or contact the sender. The real attempt comes after you respond, which is why the safest thing to do is nothing at all.

### What you can do

Spam needs nothing from you. To keep flagged spam out of view, turn on **Hide spam/scam events** in **Settings** > **General**. The transactions stay on the XRP Ledger, but Xaman stops showing them on the **All** tab of the [_Events screen_](../using-the-xaman-app/understanding-the-settings-options/events-screen.md).

When spam does reach you, here is how to handle it:

1. Ignore the transaction. Replying only tells the sender you are reading.
2. Do not open any link in its message.
3. Do not send a token back to be polite. It costs a network fee and marks your account as active.
4. Do not pay anyone who offers to clean up your history. No one can delete a transaction from the XRP Ledger.
5. Treat anyone who contacts you about it afterward as part of the scam.

{% hint style="danger" %}
A link in a spam message leads to a site the sender chose, often one built to take your funds. Anything you sign there is final and cannot be reversed. Never sign a transaction you did not start yourself.
{% endhint %}

Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. If the spam keeps coming or you are unsure about something, ask us, and we can check the pattern and flag the accounts. If you already opened a link or sent funds, [_I've been scammed_](ive-been-scammed.md) walks you through what to do next.

### What Xaman does about scams

Xaman keeps a list of thousands of known scam and spam accounts, updated every day from several sources and our own monitoring. When a payment, offer, or escrow comes from an account on that list, Xaman flags it and hides its message, so a phishing link does not sit in your history looking like a real note. If you try to send to a listed address, Xaman warns you before you sign. We also report websites that pretend to be Xaman so they can be taken down, and report scam accounts on social media.

Some things are out of anyone's reach. Xaman cannot block what strangers send to your account, and no one can delete a transaction or reverse it once it is final. Xaman is a self-custody[^4] wallet, so only you hold your account secret, and Xaman cannot recover it, freeze your account, or undo a transaction. A brand-new scam account may not be on our list yet either, which is why your own care matters most.

### Frequently asked questions

**Is my account compromised?**

No. Spam does not spend your XRP, cost you network fees, change your settings, or give the sender any access to your account. Nobody can read your account secret from it, and spam cannot move your funds. Only someone who has your account secret can do that, so never share it.

**Can I stop spam from reaching my account?**

There is no setting that blocks only spam, and no way to make an address unfindable. Deposit Authorization can block every payment from senders you have not approved, but it is a broad tool. [_Dust attacks_](dust-attacks.md) explains how it works and what it costs you.

Not sure whether something in your history is spam? Tell us what you see, and we will take a look.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [I've been scammed](ive-been-scammed.md)
* [Dust attacks](dust-attacks.md)
* [NFT scams](nft-scams.md)
* [Escrow scams](escrow-scams.md)
* [Events screen](../using-the-xaman-app/understanding-the-settings-options/events-screen.md)



[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: A unique digital item on the XRP Ledger, such as artwork or a ticket. Each one is one of a kind.

[^3]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^4]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
