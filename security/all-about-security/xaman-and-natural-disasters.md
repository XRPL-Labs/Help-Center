---
description: What a disaster could and could not do to your funds, and how to prepare
---

# Natural disasters and your funds

People sometimes ask what would happen to their XRP after a flood, a fire, or an earthquake, or after something rarer, like a huge solar storm or an electromagnetic pulse (EMP). It is a fair question when your account holds savings you care about. The short answer is that your funds are far harder to destroy than your phone. What a disaster can take away, usually for a while, is your way of reaching them, and that is the part you can prepare for today.

This article explains where your funds really are, how the [XRP Ledger](#user-content-fn-1)[^1] keeps going when part of the world goes dark, and what you can do now so that a broken phone never means lost funds. Most of the preparation takes a few minutes, and you only need to do it once. If you have Xaman cards, there is a section for you too.

### Your funds are not on your phone

Xaman is a self-custody[^2] wallet. Your XRP and tokens are recorded on the XRP Ledger itself, not stored inside the app or on your phone. Xaman shows you what is in your account, and it signs your transactions with your [account secret](#user-content-fn-3)[^3] or your Xaman card. If your phone is lost, crushed, or soaked, your funds stay exactly where they were. [_Where are your funds stored?_](../../getting-started-with-xaman/what-is-xaman/where-are-your-funds-stored.md) goes into more detail.

What your phone holds is a way in. Your account secret, or your Xaman card, lets you open the same account on any other phone. That makes them far more important in a disaster than the phone itself, and it is why the _Your disaster checklist_ section starts with them.

### The XRP Ledger is spread around the world

The XRP Ledger runs on a large number of independent computers, owned by companies, universities, and individuals in many countries. Each of these servers keeps its own copy of every account and every balance. A storm, a power cut, or a network outage in one region can take some of them offline, while the rest carry on as before. For your XRP to be lost, every copy in every country would have to be destroyed at the same time.

Some of these computers are validators[^4], which agree on each new batch of transactions. If so many validators went offline that they could no longer agree, the XRP Ledger would pause. It would stop confirming new transactions rather than risk confirming wrong ones. Balances stay as they are during a pause, and the network carries on from the last confirmed transactions once enough validators are back.

### What a disaster can affect

The weak spots in a disaster are the things between you and the XRP Ledger, and each one affects you in a different way.

* **Your phone: replaceable.** If your phone is damaged or lost, install Xaman on another phone and add your account again with your account secret or your Xaman card. [_Got a new phone?_](../../your-accounts/importing-your-account/migrate-to-a-new-phone.md) walks you through it. Your funds wait on the XRP Ledger in the meantime.
* **Power and internet: needed to reach your account.** Xaman connects to the XRP Ledger over Wi-Fi or mobile data. Without a connection, you cannot send anything, and Xaman cannot show you anything new from the XRP Ledger. Your funds are not affected, and everything works again once your phone is back online.
* **Xaman's own servers: not needed for the basics.** XRPL Labs, the company behind Xaman, runs servers that add extra features to the app. If Xaman cannot reach them, it switches automatically to talking to the XRP Ledger directly, so you can still send transactions and add [trust lines](#user-content-fn-5)[^5] yourself. You can also choose which XRP Ledger servers Xaman connects to, under **Settings** > **Advanced** > **Network settings**.

[_What happens to my account if Xaman shuts down?_](../../getting-started-with-xaman/what-is-xaman/what-happens-to-my-account-if-xaman-shuts-down.md) covers what would happen if XRPL Labs itself were gone.

### What about Xaman cards?

[Xaman cards](#user-content-fn-6)[^6] are built for rough conditions. Each card is tested against extreme environments, some bending, an EMP, static discharge, and X-rays, within the limits of ISO/IEC 7810, the international standard for cards like these. Your account secret is created on the card's chip and never leaves it, so there is nothing to write down and nothing on your phone to lose.

A card is still a physical object, though. A fire can melt it, and a flood can carry it away. If a card is destroyed, the way into its account goes with it, unless a second card can sign for that account.

That is why Xaman cards come in pairs. The second card becomes your [Backup card](#user-content-fn-7)[^7] once you link it to the account on your [Primary card](#user-content-fn-8)[^8], so either card can sign for that account. We recommend keeping the two cards in different places, so one fire, flood, or break-in cannot take both. [_Setting up a Backup card_](../../xaman-cards/setting-up-a-backup-card.md) explains how to link one, and [_Lost or damaged cards_](../../xaman-cards/lost-or-damaged-cards.md) covers what to do if a card is gone. To use either card, you also need a phone with NFC[^9] (near-field communication) and an internet connection.

### Your disaster checklist

None of this takes long, and most of it you only need to do once. The best time is today, while everything still works.

* **Check that you have your account secret.** Make sure it is written down and correct. [_How to Test or Verify your Account Secret_](../how-to-test-your-account-secret.md) explains how. If you cannot find it, read [_I've lost my account secret_](../ive-lost-my-account-secret.md) now, while Xaman still works on your phone.
* **Keep it away from your phone.** Store your written account secret offline, somewhere protected from fire and water, and not in the same place as your phone. A copy that sits next to your phone can be lost in the same flood.
* **Keep your Xaman cards apart.** Store your Primary card and Backup card in different places, as the _What about Xaman cards?_ section explains.
* **Know how you would get back in.** Read [_Got a new phone?_](../../your-accounts/importing-your-account/migrate-to-a-new-phone.md) before you need it, so setting up Xaman on a new or borrowed phone already feels familiar.

{% hint style="danger" %}
Your account secret controls your account and everything in it. If you lose it and your phone together, no one can recover the account, including Xaman. Store it offline, in a different place from your phone.
{% endhint %}

### Frequently asked questions

**Would an EMP or a solar storm wipe out my XRP?**

An EMP or a very large solar storm could damage electronics, power grids, and phone networks in the area it reaches. That could include your phone and some of the XRP Ledger's servers. Your XRP is recorded in copies kept by servers all over the world, so it lasts as long as copies survive somewhere else. What you would be waiting for is a working phone, power, and an internet connection.

**Can I use Xaman without an internet connection?**

Not to send or to see new activity. Xaman needs Wi-Fi or mobile data to reach the XRP Ledger, since that is where your account lives. Your funds are not affected while you are offline, and Xaman shows your account as it is now once your connection is back.

**What happens if Xaman's servers are destroyed?**

You can still send transactions and add trust lines. When Xaman cannot reach its own servers, it switches automatically to talking to the XRP Ledger directly. Your funds were never on Xaman's servers in the first place, since they are recorded on the XRP Ledger. [_What happens to my account if Xaman shuts down?_](../../getting-started-with-xaman/what-is-xaman/what-happens-to-my-account-if-xaman-shuts-down.md) explains the rest.

### Where to get help

If you want help preparing your accounts, or a disaster has already cut you off from them, we are glad to help. The [Xaman Support xApp](#user-content-fn-10)[^10] is the only official way to reach us, and we do not offer support through social media.

{% hint style="danger" %}
Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it.
{% endhint %}

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [What happens to my account if Xaman shuts down?](../../getting-started-with-xaman/what-is-xaman/what-happens-to-my-account-if-xaman-shuts-down.md)
* [Where are your funds stored?](../../getting-started-with-xaman/what-is-xaman/where-are-your-funds-stored.md)
* [Got a new phone?](../../your-accounts/importing-your-account/migrate-to-a-new-phone.md)
* [How to Test or Verify your Account Secret](../how-to-test-your-account-secret.md)
* [Setting up a Backup card](../../xaman-cards/setting-up-a-backup-card.md)
* [Best security practices for the Xaman cards](../../xaman-cards/best-security-practices-using-a-xaman-card.md)
* [Lost or damaged cards](../../xaman-cards/lost-or-damaged-cards.md)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.

[^3]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^4]: A computer that helps the XRP Ledger agree on which transactions are valid. Validators cannot reverse or change transactions.

[^5]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^6]: A physical card with a secure chip that creates and keeps an account secret. The secret never leaves the card.

[^7]: A second Xaman card linked to your Primary account, so either card can sign for it.

[^8]: The Xaman card whose account holds your funds.

[^9]: The technology your phone uses for tap-to-pay. Xaman uses it to talk to your Xaman cards.

[^10]: The only official way to contact Xaman support. It opens inside the app.
