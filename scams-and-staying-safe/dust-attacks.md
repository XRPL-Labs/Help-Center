---
description: What tiny payments from strangers mean, and how to stay safe from them
---

# Dust attacks

A dust attack is when unknown accounts send you extremely small payments, as little as 1 drop (0.000001 XRP) or a single unit of a token[^1]. They are called dust because they are worthless. No one can meaningfully spend them, and your balance barely changes. The dust itself is not the attack. It is the setup for one, and this article explains what the sender is after and how to stay out of the trap.

### What you see

Dust shows up on the **All** tab of the **Events** screen, as payments you did not expect. Most dust looks like this:

* Payments of 1 drop (0.000001 XRP) from addresses you have never dealt with.
* Payments that arrive on a schedule, for example every few days.
* Payments from a rotation of several different addresses, not just one.
* Addresses that look similar to exchanges or services you use, so they feel familiar.
* A balance that barely moves. That is deliberate, so it does not catch your eye.

A dust token can only reach you if your account already has a [trust line](#user-content-fn-2)[^2] to that token's issuer, so the sender knew you could receive it. One tiny payment on its own is not evidence of anything, since anyone on the [XRP Ledger](#user-content-fn-3)[^3] can send anyone 1 drop. The red flag is a series of tiny payments from a rotating set of addresses, especially right after a scam.

### Why it happens

The usual goal is address poisoning. The sender wants their address in the places you naturally look when you send XRP: your transaction history, your wallet's address book, or your app's autocomplete. Since that address is already in your own history, it looks familiar, and you are more likely to copy it without checking. The theft only happens later, if you send funds to the look-alike address instead of the real one.

### What you can do

Dust needs nothing from you, and most people never need to act on it. Here is how to stay safe:

1. Ignore the payments. They are worthless and cannot be used against you directly.
2. Never copy an address from your transaction history.
3. Take the address from a source you trust, such as a verified contact in your Address Book.
4. Check the r-address character by character before you send.
5. Do not pay anyone who offers to remove the payments. No one can delete a transaction from the XRP Ledger.
6. Treat anyone who contacts you about a refund, recovery, or cleanup as part of the scam.

{% hint style="danger" %}
A look-alike address in your history can belong to the scammer. Funds sent to the wrong address cannot be reversed by Xaman or by anyone else. Always take the address from a source you trust, and check every character.
{% endhint %}

Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. If you already sent funds to an unfamiliar address, [_I've been scammed_](ive-been-scammed.md) walks you through reporting it and what to do next. Recovery scams are a common follow-up after a loss, so bring anything you are unsure about to us first.

#### Stop the payments with Deposit Authorization

Most people do not need this, but if you want the payments to stop landing, the XRP Ledger has an account setting called Deposit Authorization. When it is on, your account blocks every payment, XRP or token, from accounts you have not approved. Only two things can still reach you: a payment from an account you approved, and a transaction you start yourself to receive funds, such as finishing an escrow.

Know these before you turn it on:

* **It blocks every unapproved payment, not just dust.** There is no way to block only small payments.
* **Exchanges and services need approval first.** If you receive from one and have not approved it, its payments will not arrive.
* **Each approval adds to your reserve.** Every sender you approve holds part of your reserve[^4], so your account must hold more XRP.
* **It was built for regulated businesses.** It is meant for businesses that must know the sender of every payment, not as a simple spam switch.
* **A nearly empty account is not fully covered.** A balance at or below the minimum reserve can still receive a small amount of XRP.

Deposit Authorization is an account setting, changed with a transaction. If you want to use it, contact us through the Xaman Support xApp, and we will help you set it up. Once it is on, each sender you approve appears on the **Owned** tab of the [_Events screen_](../using-the-xaman-app/understanding-the-settings-options/events-screen.md), where you can also remove it.

For most people, the best response to dust is still to ignore it and never copy an address from your history. Deposit Authorization is strong, but it is broad and easy to set up wrong. Use it only if you want a hard block and are willing to manage your list of approved senders.

### What Xaman does about scams

Xaman keeps a list of thousands of known scam and spam accounts, updated every day from several sources and our own monitoring. When a payment, offer, or escrow comes from an account on that list, Xaman flags it and hides its message, so a phishing link does not sit in your history looking like a real note. If you try to send to a listed address, Xaman warns you before you sign. We also report websites that pretend to be Xaman so they can be taken down, and report scam accounts on social media.

Some things are out of anyone's reach. Xaman cannot block what strangers send to your account, and no one can delete a transaction or reverse it once it is final. Xaman is a self-custody[^5] wallet, so only you hold your account secret, and Xaman cannot recover it, freeze your account, or undo a transaction. A brand-new scam account may not be on our list yet either, which is why your own care matters most.

### Frequently asked questions

**Is my account compromised?**

No. A dust payment does not spend your XRP, cost you network fees, change your settings, or give the sender any access to your account. It is a completed, public transaction, so no one can reverse or delete it. The only thing it changes is your transaction history, and that is exactly the point.

Seeing tiny payments you cannot explain? Tell us what you see, and we will help you make sense of them.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [I've been scammed](ive-been-scammed.md)
* [Spam on the XRP Ledger](spam-on-the-xrp-ledger.md)
* [NFT scams](nft-scams.md)
* [Escrow scams](escrow-scams.md)
* [Events screen](../using-the-xaman-app/understanding-the-settings-options/events-screen.md)



[^1]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^2]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^3]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^4]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.

[^5]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
