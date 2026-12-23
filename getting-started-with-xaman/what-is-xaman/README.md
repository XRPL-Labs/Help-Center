---
description: What Xaman is, how you stay in control, and what you can do with it
---

# 💸 What is Xaman?

Xaman is a self-custody wallet app for the XRP Ledger (XRPL) and Xahau, made by XRPL Labs. You install it on your phone and use it to manage your accounts: you can see your balances, send and receive XRP and tokens, and sign transactions. Only you hold the [account secret](#user-content-fn-1)[^1] that controls each account, and that is what makes Xaman a self-custody wallet.

### What self-custody means

In Xaman, you control your account. Your account secret is stored on your phone, encrypted and protected by your passcode[^2]. Xaman cannot see it, use it, or recover it for you.

Your XRP and tokens are not stored in the app either. They live in your account on the XRP Ledger, and Xaman is how you view that account and sign transactions for it. If your phone breaks, your funds are still safe on the XRP Ledger, as long as you have your account secret.

This gives you full control, and full responsibility. If you lose both your account secret and your phone, no one can restore your account, including us. Keep a backup of your account secret somewhere safe and offline, such as on paper. To learn more, read [_Understanding self-custody_](understanding-self-custody.md).

### What you can do with Xaman

Here is what you can do with Xaman:

* See the XRP, tokens, and NFTs in your account, with their balances, on the **Home** screen.
* Send and receive XRP and tokens, with **Send** and **Receive**.
* Swap one asset for another, with **Swap**.
* Add tokens to your account with **Add a token**, which creates a [Trust Line](#user-content-fn-3)[^3].
* Buy and sell XRP through third-party providers.
* Use xApps, small apps that run inside Xaman, from **xApps** in the bottom navigation bar.
* Sign transactions for websites and apps that work with the XRP Ledger.
* Manage several accounts in one app, and switch between them on the **Home** screen.
* Keep an account secret on a Xaman card instead of your phone.

### How signing works

Every transaction you make in Xaman needs your signature. Before you sign, Xaman shows the **Review transaction** screen, with the details of the transaction. Check the destination, the **Amount**, and the **Network & Service Fee** there, then use **Slide to accept**. For a few sensitive transactions, such as setting a regular key, Xaman first asks some safety questions. Once the XRP Ledger confirms a transaction, it cannot be reversed, by you or by us.

### Networks

Xaman works with two networks: the XRP Ledger and Xahau. You switch between them with **XRPL** and **XAHAU** at the top of the **Home** screen. The same account can exist on both networks, but its balances on each network are separate.

### Fees

Every transaction on the XRP Ledger and Xahau has a small [network fee](#user-content-fn-4)[^4], which never goes to Xaman. Some transactions also have a Xaman [service fee](#user-content-fn-5)[^5]. It shows before you sign, except on a limit order that waits to fill, which pays it when it fills. To see which transactions have one, read [_Understanding Xaman Service Fees_](understanding-the-xaman-service-fee.md).

### Get started

Ready to set up Xaman? These three articles walk you through it:

* [Installing Xaman](installing-xaman.md)
* [Your first XRP Ledger account](your-first-xrp-ledger-account.md)
* [Importing your account (XRPL)](../../your-accounts/importing-your-account/), if you already have an XRP Ledger account

### Frequently asked questions

**Is Xaman the same as Xumm?**

Yes. Xumm was renamed Xaman, and the app, your accounts, and your account secrets are the same. If you see Xumm on an older card or in an older guide, it means Xaman.

**Does Xaman hold my XRP?**

No. Your XRP is in your account on the XRP Ledger, and Xaman stores your account secret on your phone so you can sign transactions. To learn more, read [_Where are your funds stored?_](where-are-your-funds-stored.md).

**Can Xaman recover my account if I lose my account secret?**

No. Xaman never has a copy of your account secret, so we cannot restore your account. If you have lost it, read [_I've lost my account secret_](../../security/ive-lost-my-account-secret.md) for what you can still do.

**Is Xaman owned by Ripple?**

No. Xaman is developed by XRPL Labs, which is independent of Ripple. To learn how the two companies relate, read [_Xaman and Ripple_](../../about-xaman/is-xaman-owned-by-ripple.md).

**What happens to my account if Xaman shuts down?**

Your funds stay safe. They are on the XRP Ledger, not in Xaman, so any wallet that supports the XRP Ledger can reach them with your account secret. To learn how to keep your access, read [_What happens to my account if Xaman shuts down?_](what-happens-to-my-account-if-xaman-shuts-down.md).

Have a question about Xaman that this page does not answer? Tell us what you would like to know, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Understanding self-custody](understanding-self-custody.md)
* [Where are your funds stored?](where-are-your-funds-stored.md)
* [Security in Xaman](../../security/security-in-xaman.md)
* [Understanding Xaman Service Fees](understanding-the-xaman-service-fee.md)
* [Xaman and Ripple](../../about-xaman/is-xaman-owned-by-ripple.md)

[^1]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^2]: The six-digit code that unlocks Xaman and approves transactions on your phone. It is not your account secret.

[^3]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^4]: A tiny amount of XRP paid with every transaction. It is destroyed, not paid to anyone, which protects the network from spam.

[^5]: A small fee Xaman charges for some features. It shows before you sign, except on waiting limit orders, which pay it when they fill.
