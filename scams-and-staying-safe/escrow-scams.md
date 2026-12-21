---
description: What to do when an escrow you did not expect shows up in your account
---

# Escrow scams

An escrow is a feature of the [XRP Ledger](#user-content-fn-1)[^1] that locks XRP or a token[^2] until a set time or condition. When the time comes, it releases the funds to a chosen account. Anyone can create an escrow that names your account, without asking you first, and scammers use this to make a large, tempting balance appear in your Xaman. A message attached to it asks you to visit a website to "release" or "finalize" the funds.

The escrow itself cannot hurt you. Receiving one does not give anyone access to your account, and it costs you nothing. The danger is the website it points to, and this article explains why, how to spot these escrows, and what to do when one arrives.

### What you see

An unexpected escrow shows up in **Events**, on the **Planned** tab, under the date it can be released. Most of these escrows share the same signs:

* It comes from an address you have never dealt with, and the same escrow may arrive from several addresses in turn.
* It holds a large amount of a token with a familiar-sounding name, sometimes even one claimed to be XRP.
* The token's issuer[^3] is an account you do not recognize.
* Its message carries a link, with wording such as "Finalize Escrow" and the name of a website.
* The same kind of escrow arrives more than once, or goes to many accounts at the same time.

When an escrow comes from an account Xaman already knows, Xaman hides its message, so you may see the escrow without its link. [_Events screen_](../using-the-xaman-app/understanding-the-settings-options/events-screen.md) explains the **Planned** tab and what else can appear there.

### Why it happens

The escrow is the bait, and the website is the trap. A large balance gets attention, so the scammer locks a worthless token in an escrow that names your account and attaches a link. The site behind the link asks you to connect your wallet and sign a transaction to "receive" the funds. That signature is the real attack.

What you would sign is not a release at all. It can send your XRP and tokens to the scammer, or set a [regular key](#user-content-fn-4)[^4] that hands the scammer control of your account. Once you sign it, it is final, and neither Xaman nor anyone else can reverse it.

The token on the screen has no value either. Any issuer can give a token any name, so a token called "XRP" or a well-known stablecoin is not the real thing just because of its name. The scammer also chose the escrow's release condition, so it may never release at all. Even if it did, you would get a worthless token, and depending on its settings, its issuer could freeze it or claw it back.

### What you can do

An unexpected escrow needs nothing from you. Here is how to handle one safely:

1. Leave the escrow where it is. You do not need to finish it, cancel it, or reply.
2. Do not open the link in its message.
3. Never sign a transaction a website gives you to "release" or "claim" the funds.
4. Do not pay anyone who offers to remove the escrow. No one can delete a record from the XRP Ledger.
5. Treat anyone who contacts you about it afterward as part of the scam.

{% hint style="danger" %}
A website that asks you to sign a transaction to release escrowed funds is trying to take your account. A signed transaction is final, and no one can reverse it. Close the site, and sign nothing it shows you.
{% endhint %}

Scams like this often come back as a second contact, from someone posing as Xaman support or a "recovery" service. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. We offer support only through the Xaman Support xApp, never through social media, and [_Recovery scams_](recovery-scams.md) shows how fake recovery offers work.

If you already opened the link or signed something, [_I've been scammed_](ive-been-scammed.md) walks you through securing your account and reporting what happened. If you are not sure whether an escrow is a scam, ask us before you act, and we will check it for you.

### What Xaman does about scams

Xaman keeps a list of thousands of known scam and spam accounts, updated every day from several sources and our own monitoring. When an escrow or payment comes from an account on that list, Xaman flags it and hides its message, so a phishing link does not sit in your history looking like a real note. If you try to send to a listed address, Xaman warns you before you sign. We also report websites that pretend to be Xaman so they can be taken down, and report scam accounts on social media.

Some things are out of anyone's reach. The XRP Ledger is a public network with no central authority, so no one can stop an escrow from arriving, delete one, or reverse a transaction once it is final. Xaman is a self-custody[^5] wallet, so only you hold your account secret, and Xaman cannot recover it, freeze your account, or undo a transaction. A brand-new scam account may not be on our list yet either, which is why your own care matters most.

### Frequently asked questions

**Is my account compromised?**

No. Receiving an escrow does not spend your XRP, cost you a fee, change your settings, or give the sender any access to your account. It does not add to your reserve[^6] either, since the escrow belongs to the account that created it. The only change is a new entry in your history, and that entry is permanent, like every record on the XRP Ledger.

**Can I block escrows from reaching my account?**

No. There is no setting that stops incoming escrows. The safe response is always the same: leave it alone, and never sign what its link sends you to.

Not sure about an escrow in your account? Tell us what you see before you act, and we will check it for you.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [I've been scammed](ive-been-scammed.md)
* [Recovery scams](recovery-scams.md)
* [Spam on the XRP Ledger](spam-on-the-xrp-ledger.md)
* [NFT scams](nft-scams.md)
* [Dust attacks](dust-attacks.md)
* [Events screen](../using-the-xaman-app/understanding-the-settings-options/events-screen.md)





[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^3]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.

[^4]: A second key that can sign for your account, such as a Backup card.

[^5]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.

[^6]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.
