---
description: What an AMM pool is, how Xaman works with one, and how to stay safe
---

# AMM pools on the XRP Ledger

An automated market maker (AMM[^1]) pool holds two assets side by side, such as XRP and a stablecoin, and lets anyone trade one for the other at a rate a formula sets. AMM pools are built into the [XRP Ledger (XRPL)](#user-content-fn-2)[^2] itself, so they work without a company in the middle. Xaman can sign every kind of AMM transaction, and it already uses AMM pools behind the scenes when you swap. This article explains how pools work, where Xaman fits in, and what to check before you put assets into one.

### How an AMM pool works

Each pool holds a pair of assets, and the XRP Ledger has at most one pool for each pair. When someone trades, they add one asset to the pool and take the other out, and the pool's formula sets the rate from how much of each it holds. Every trade also pays a small trading fee, which stays in the pool. The assets in a pool come from people who add them, and anyone can do that.

When you add assets, the pool gives you [LP tokens](#user-content-fn-3)[^3], which represent your share of it. As the pool collects trading fees, your share is worth a little more. When you take your assets out, you return the LP tokens and receive your share of both assets, which may be in a different mix from what you put in.

### Why a pool can lose value

Adding assets to a pool is not risk free. If the price of one asset rises or falls a lot against the other, trading shifts the mix of assets you own, and your share can end up worth less than if you had simply held the two assets. The trading fees you earn may or may not make up the difference. Treat a pool as a way to earn trading fees with real risk, never as guaranteed income, and be wary of anyone who promises a steady return from one.

A pool with a token in it also depends on that token's issuer[^4]. Depending on its settings, an issuer may be able to freeze its token or claw it back, and if one of a pool's assets is frozen, the LP tokens for that pool are frozen too. [_Token freezes and clawback_](token-freezes-and-clawback.md) explains what an issuer can do.

### Where Xaman fits in

Xaman signs AMM transactions the same way it signs any other XRP Ledger transaction. When you use the **Swap** button on your **Home** screen, Xaman Swap finds a path through the XRP Ledger's DEX[^5] and AMM pools for you, so you may already be trading with pools without knowing it. [_Xaman Swap_](../xapps/xaman-xapps/xaman-swap.md) explains how a swap works.

Xaman itself has no way to add assets to a pool. To do that, you use an AMM interface: a website or xApp that prepares AMM transactions for you to sign in Xaman. We do not recommend any particular interface, so the choice is yours, and the next section explains what to check.

### Choosing an AMM interface

An AMM interface asks you to sign transactions that move your assets, which makes it a natural target for copycat sites. A few checks make a big difference:

* **Find it yourself.** Type an address you already know, or follow a link from the project's own channels, rather than one from a direct message, an ad, or a reply on social media.
* **Read every sign request.** Xaman shows what each [sign request](#user-content-fn-6)[^6] does before you sign it. If it would send your assets somewhere you did not expect, reject it.
* **Know who runs it.** A service with a public team, a track record, and its own support is easier to trust than one that appeared last week.

If you are weighing up a service you have not used before, [_Trust in the XRPL community_](../scams-and-staying-safe/trust-in-the-xrpl-community.md) goes through these checks in more detail.

{% hint style="danger" %}
Any site or app that asks for your account secret is trying to take your funds. With it, they control your account and everything in it. An AMM interface only ever needs you to sign in Xaman, so never type your account secret anywhere.
{% endhint %}

### Frequently asked questions

**How much can I earn from an AMM pool?**

There is no set amount. What you earn depends on how much trading the pool sees, its trading fee, and how the prices of its two assets move while you are in it. You can come out ahead, or with less than you put in.

**Can I use any AMM interface I like?**

Yes. Every interface works with the same pools on the XRP Ledger, so the interface you choose does not change the pool itself. Choose carefully, though, using the checks in the _Choosing an AMM interface_ section.

**How do I report AMM earnings or losses on my taxes?**

Each country has its own rules for crypto gains and losses, including from AMM pools, and a tax professional in your country can tell you what to report. If they need your account's history, [_Taxes and your XRPL/Xahau accounts_](../your-accounts/taxes-and-your-xrpl-account.md) explains how to export it.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

Still have questions about AMM pools? Tell us what you are trying to do, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Xaman Swap](../xapps/xaman-xapps/xaman-swap.md)
* [Trust in the XRPL community](../scams-and-staying-safe/trust-in-the-xrpl-community.md)
* [Token freezes and clawback](token-freezes-and-clawback.md)
* [Staking and earning yield with Xaman](../earning-yield-with-flare/does-xaman-offer-staking.md)

[^1]: Automated Market Maker: a pool of two assets on the XRP Ledger that anyone can trade with or add to.

[^2]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^3]: A token you receive for adding assets to an AMM pool. It represents your share of that pool.

[^4]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.

[^5]: The XRP Ledger's built-in marketplace, where you can trade XRP and tokens straight from your account.

[^6]: A transaction an app or website prepares and sends to Xaman for you to review. Nothing happens unless you sign it.
