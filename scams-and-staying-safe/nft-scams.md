---
description: What to do when an NFT offer you did not expect appears
---

# NFT scams

On the [XRP Ledger](#user-content-fn-1)[^1], an NFT offer is the built-in way to buy or sell an NFT[^2]. One account creates an offer, another accepts it, and the moment it is accepted, the NFT goes one way and the payment goes the other. Scammers use this to get you to pay for an NFT that is worth nothing. The offer appears in Xaman on its own, it looks legitimate, and accepting it is final.

No one contacts you first, which is exactly why this scam catches people out. This article explains how it works, how to spot a fake offer, and how to keep these offers out of your account. If you already accepted one, the _If you already accepted an offer_ section tells you what to do next.

### What you see

A fake offer usually shows these signs:

* It appears on the **Requests** tab without anyone contacting you, for an NFT you do not recognize.
* The name sounds official, but the issuer[^3] is an account you do not know, or the NFT was minted minutes ago.
* The price sounds too good to miss, or there is pressure to act right now.
* The NFT's image is stored on a free image hosting site.
* The wording on the screen is unclear about whether XRP is coming in or going out.

[_Events screen_](../using-the-xaman-app/understanding-the-settings-options/events-screen.md) explains the **Requests** tab and the other kinds of offers that can appear there.

### Why it happens

These steps come from a real case, checked on the XRP Ledger:

1. **The scammer mints a fake NFT.** Creating an NFT costs a fraction of a cent. The scammer gives it a name that sounds valuable, such as "Ripple Credit Certificate" or "Earning XRPL Key", and points its image at a free image host. The NFT has no value.
2. **The scammer offers to sell it to you.** No one messages you. The offer appears on the **Requests** tab of Events, as an NFT offered to you at a price, and that is the point: it shows up looking like it belongs there.
3. **You accept the offer.** The screen may show the seller's side of the trade, such as "selling for _x_ XRP", which can read as if you are the one receiving XRP. Accepting means you agree to pay that price for the NFT.
4. **The trade happens at once.** The moment your acceptance is validated, your XRP goes to the scammer and the worthless NFT comes to you. Nothing is left for the scammer to do, and the trade is final.

Less often, a website or message gets you to sign a new offer to buy an NFT, and the scammer accepts it seconds later. It ends the same way, with your XRP gone. An NFT offer can also ask for a token instead of XRP, so check what you are paying, whatever it is.

### What you can do

An offer you did not expect needs nothing from you, and the safest answer is no. Here is how to protect yourself:

* **Do not accept an NFT offer that appears out of nowhere.** If an offer for an NFT you do not recognize shows up, the answer is no, however legitimate it looks.
* **Check the direction before you sign.** Every signature in Xaman shows what you are signing. If XRP is leaving your account, you are buying, so be certain you want to.
* **Check the NFT's history.** An NFT minted minutes ago by an account with no history is worthless.
* **Turn off incoming NFT offers with the Account Settings xApp.** This blocks offers made out to your account, which only you could accept. It does not stop you from signing an offer yourself, which is why the first three points matter most.

{% hint style="danger" %}
Accepting an NFT offer pays its price from your account at once. Neither Xaman nor anyone else can reverse the trade. Accept only an offer you expected, after checking that what leaves your account is what you meant to pay.
{% endhint %}

#### Block incoming NFT offers

The Account Settings xApp is a community xApp that changes this setting for your account. It stops other accounts from creating new NFT offers made out to you.

1. Open the [Account Settings xApp](https://xaman.app/detect/xapp:xrplwin.settings).
2. Tap **Allow Incoming NFT Offers**.
3. Turn off the **Allow** toggle.
4. Tap **Save**.
5. Sign the transaction.

Once the transaction is validated, other accounts can no longer create new NFT offers made out to you.

#### If you already accepted an offer

The XRP cannot be recovered, and anyone who promises to get it back for a fee is running a second scam. Report the theft to the police, and include these details:

* The amount lost
* The transaction ID
* The scammer's r-address
* Your r-address
* The date and time of the trade

If you are not sure where to find these, contact us through the Xaman Support xApp, and we will help you pull them from the XRP Ledger. Then turn off incoming NFT offers, as the _Block incoming NFT offers_ section describes, so new ones cannot reach you. [_I've been scammed_](ive-been-scammed.md) covers the rest, including how to report and what to watch for next.

#### Watch for follow-up contact

After a scam, your account is often targeted again. Someone may contact you, posing as support or a crypto recovery service, offering to get your funds back for a fee or asking for your account secret. That is a second scam. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it.

You may also see tiny payments from unknown addresses, often 1 drop of XRP or 1 unit of a token you already hold. These can be address poisoning: the sender's address lands in your history, in the hope you copy it by mistake later. Never copy an address from your transaction history, and [_Dust attacks_](dust-attacks.md) explains how to stay safe from these.

### What Xaman does about scams

Xaman keeps a list of thousands of known scam and spam accounts, updated every day from several sources and our own monitoring. When a payment, offer, or escrow comes from an account on that list, Xaman flags it and hides its message, so a phishing link does not sit in your history looking like a real note. If you try to send to a listed address, Xaman warns you before you sign. We also report websites that pretend to be Xaman so they can be taken down, and report scam accounts on social media.

Some things are out of anyone's reach. Xaman cannot block what strangers send to your account, and no one can delete a transaction or reverse it once it is final. Xaman is a self-custody[^4] wallet, so only you hold your account secret, and Xaman cannot recover it, freeze your account, or undo a transaction. A brand-new scam account may not be on our list yet either, which is why your own care matters most.

Not sure about an NFT offer in your account? Tell us what you see before you accept anything, and we will check it for you.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [I've been scammed](ive-been-scammed.md)
* [Recovery scams](recovery-scams.md)
* [Spam on the XRP Ledger](spam-on-the-xrp-ledger.md)
* [Escrow scams](escrow-scams.md)
* [Dust attacks](dust-attacks.md)
* [Events screen](../using-the-xaman-app/understanding-the-settings-options/events-screen.md)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: A unique digital item on the XRP Ledger, such as artwork or a ticket. Each one is one of a kind.

[^3]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.

[^4]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
