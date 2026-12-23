---
description: Why your funds do not depend on Xaman, and how to keep your access
---

# What happens to my account if Xaman shuts down?

Your funds would stay right where they are. Xaman is a self-custody[^1] wallet, so your XRP and tokens live on the [XRP Ledger](#user-content-fn-2)[^2], not with Xaman or with XRPL Labs, the company behind it. Xaman is the app you use to see your account and sign transactions, and it works without us. If XRPL Labs disappeared tomorrow, the app on your phone would keep working.

This article covers why, and what you can do today so you never depend on any one app, including ours. It applies to your accounts on Xahau[^3] as well as the XRP Ledger, since both work the same way in Xaman. None of it takes long, and most of it you only need to do once.

### Your funds live on the XRP Ledger

The XRP Ledger is run by computers all over the world, called validators[^4] and full history nodes, operated by many different people and organizations. No single company owns it, and XRPL Labs is one of many builders on it. Your account and everything in it exist on the XRP Ledger itself, so they last as long as the network does, whatever happens to any app. To see how the network keeps running, read [_Xaman & natural disasters_](../../security/all-about-security/xaman-and-natural-disasters.md)_._

### Xaman works without us

Xaman is an interface to the XRP Ledger. It shows you what is in your account, and it signs your transactions on your phone with your [account secret](#user-content-fn-5)[^5] or your card. None of that needs XRPL Labs, so if we were gone, every part of the app on your phone would keep working.

The app would stop receiving updates from us. Xaman's code is public, though, so anyone could pick it up and keep it going. If that ever worried you, you could also import your accounts into another wallet that supports the XRP Ledger, as the _Moving your account to another wallet_ section explains.

### Your account secret is your fallback

Your account secret is the key to your account. Whichever app you use, it is what controls your funds, and it lets you open your account in another wallet if you ever stop using Xaman. XRPL Labs never has a copy of it, so we cannot recover a lost account secret for you. Looking after it is what keeps you independent of any app:

* **Write it down** and store it offline, somewhere only you can reach.
* **Check that you have it.** You can test your account secret in Xaman to make sure it is correct, as [_How to test your Account Secret_](../../security/how-to-test-your-account-secret.md) explains. If you cannot find it, deal with it now, while you can still use Xaman. [_I've lost my account secret!_](../../security/ive-lost-my-account-secret.md) walks you through what to do.

{% hint style="danger" %}
Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. We do not offer support through social media, so contact us only through the Xaman Support xApp.
{% endhint %}

### Moving your account to another wallet

If you ever want or need to use another wallet, what you enter depends on your account secret's format: a [Family Seed](#user-content-fn-6)[^6], a Mnemonic[^7], or Xaman's own [Secret Numbers](#user-content-fn-8)[^8].

* **A Family Seed or a Mnemonic: enter it as it is.** The Family Seed is the XRP Ledger's own format, and a Mnemonic is a list of words that many blockchains use. Either one works only in a wallet that supports the XRP Ledger, so check that the wallet does before you rely on it.
* **Secret Numbers: convert them first.** Not every wallet reads Secret Numbers, so convert them to a Family Seed and use a wallet that supports the XRP Ledger and the Family Seed format. To learn how, read [_Moving your XRPL account to another wallet_](../../your-accounts/importing-your-account/moving-your-xrpl-account-to-another-wallet.md).

Secret Numbers are an open, proposed standard, and the code that reads and converts them is public. Converting them never depends on Xaman, even if the app were gone.

{% hint style="danger" %}
Any wallet, website, or device you enter your account secret into could expose it. Anyone who sees your account secret can take your funds. Only use wallets you trust, and read [_Should I import my XRP Ledger account into Xaman?_](../../your-accounts/importing-your-account/should-i-import-my-xrp-ledger-account-into-xaman.md) before you import anywhere.
{% endhint %}

### What about Xaman cards?

Your cards do not depend on Xaman either. [Xaman cards](#user-content-fn-9)[^9] are made by Tangem, and a card set up in Xaman also works in the Tangem app, from the App Store or Google Play. If you ever cannot use Xaman, you can reach the account on each card there. There is no account secret to write down for a card, since the secret never leaves its chip, so the cards themselves are your fallback.

Since the cards are your fallback, where you keep them matters. Store your Primary card and Backup card in different places, so one fire, flood, or break-in cannot take both. [_Best security practices for the Xaman cards_](../../xaman-cards/best-security-practices-using-a-xaman-card.md) has more ways to protect your cards from loss and theft.

### Where to get help

If you have questions about keeping access to your account, we are glad to help. The [Xaman Support xApp](#user-content-fn-10)[^10] is the only official way to reach us.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Understanding self-custody](understanding-self-custody.md)
* [Self-custody 101: staying safe with Xaman](self-custody-101-staying-safe-with-xaman.md)
* [Moving your XRPL account to another wallet](../../your-accounts/importing-your-account/moving-your-xrpl-account-to-another-wallet.md)
* [Xaman & natural disasters](../../security/all-about-security/xaman-and-natural-disasters.md)
* [Best security practices for the Xaman cards](../../xaman-cards/best-security-practices-using-a-xaman-card.md)

[^1]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.

[^2]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^3]: A separate network, related to the XRP Ledger, with its own accounts and its own coin, XAH.

[^4]: A computer that helps the XRP Ledger agree on which transactions are valid. Validators cannot reverse or change transactions.

[^5]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^6]: An account secret written as a code that starts with "s". Anyone who has it controls your account.

[^7]: An account secret written as a list of 12, 16, or 24 words, sometimes called a recovery phrase. Anyone who has it controls your account.

[^8]: Xaman's format for an account secret: eight rows of six digits. Anyone who has them controls your account.

[^9]: A physical card with a secure chip that creates and keeps an account secret. The secret never leaves the card.

[^10]: The only official way to contact Xaman support. It opens inside the app.
