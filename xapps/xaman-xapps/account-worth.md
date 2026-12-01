---
description: What your XRP and tokens are worth on the DEX, and how the estimate works
---

# Account Worth

Account Worth is an xApp[^1] from XRPL Labs that adds up what everything in your account is worth, in the currency you use in Xaman. It counts all of your XRP[^2] and estimates a value for each token[^3] you hold, then shows you the total along with the figure for each one. The **Account Worth** row above your XRP balance on the **Home** screen shows a total too, once you turn it on. Open the xApp when you want to see where that total comes from, one asset at a time. [_Setting the currency in Xaman_](../../using-the-xaman-app/how-to-set-the-currency.md) explains how to choose the currency and how to show or hide the row.

The total is an estimate, and it helps to know what kind. For each token, Account Worth takes the last price it traded at on the [XRP Ledger (XRPL)](#user-content-fn-4)[^4], and multiplies it by how much you hold. That is not what you would get if you sold everything right now. A sale depends on the offers waiting at that moment, and for a token with few buyers it can bring in far less. This article explains how the estimate works, what it cannot tell you, and why other apps and exchanges can show a different number.

### Open Account Worth

If the **Account Worth** row is on your **Home** screen, tap it to open the xApp. Otherwise, tap **xApps** in the bottom navigation bar, tap the search icon, and search for Account Worth. You can also open it straight from your phone with this link: [Open Account Worth](https://xaman.app/detect/xapp:xumm.accountworth).

Account Worth opens with the account selected on your **Home** screen, and shows its r-address on the top card. To check a different account, tap the button with the purple dot and three dots at the top of the screen. Tap the account name in the panel that opens, and select another account.

<figure><img src="../../.gitbook/assets/account-worth-stargate_2x.png" alt="The Account Worth xApp for the Stargate account, showing the total, the XRP price chart, and the estimated value of XRP and RLUSD" width="375"><figcaption><p>Each asset's estimate adds up to the total</p></figcaption></figure>

The card at the top shows the account's r-address, how many assets it holds, and the total in your currency. Beside the number of assets, it also shows what 1 XRP is worth in your currency right now. Under the card, a chart shows how the price of XRP has moved against RLUSD, a token designed to match the US dollar. Tap **1D**, **1W**, or **1M** to see the last day, week, or month. **Your Tokens** then lists each asset with its balance and its estimated value, with the issuer's name under each token's value.

### How Account Worth values a token

A token has no single market price the way XRP does. People trade it on the decentralized exchange (DEX), the marketplace built into the XRP Ledger, where buyers and sellers place offers. They also trade it in [Automated Market Maker (AMM)](#user-content-fn-5)[^5] pools. Account Worth uses trades from both to find the last price each token traded at. It multiplies that price by how much of the token you hold, and the result is the token's value.

Account Worth works out each value in XRP first. It then converts it into your currency at the XRP price on the top card, and adds everything up for the total. To see more about a token, with its charts and trading data, tap any token other than XRP under **Your Tokens**.

A last trade price tells you what one trade was worth, not what yours would bring in. When you sell, your tokens go to the best offers waiting at that moment, and each offer only takes so much. For example, suppose the best offer on the DEX is from someone who will buy 100 of a token, and every other offer is lower. If you hold 1,000 of that token, only the first 100 would sell at the best price, and the other 900 would sell for less. The gap between the price you expect and the price you actually get is called slippage.

Traders say a token with many offers has plenty of liquidity, which means you can sell it without moving its price much. A token with little liquidity can still show a high value in Account Worth, if its last trade was at a high price. Selling it could bring in far less, or nothing at all if no one is offering to buy. The value also changes from moment to moment, as new trades happen.

{% hint style="warning" %}
Account Worth shows the last trade price, not what a sale would bring in. Selling a token with few buyers can bring in far less than its value in Account Worth, and a validated trade cannot be reversed. Check the least you will receive on the **Review transaction** screen before you sign.
{% endhint %}

### What the estimate cannot tell you

Account Worth shows the price a token last traded at. It cannot tell you whether a token is genuine, or what it will be worth later. Anyone can create a token on the XRP Ledger, and any issuer[^6] can give its token any name, even the name of a well-known asset. Depending on its settings, an issuer may also be able to freeze its token or claw it back, which no one can do with XRP.

[_Token vetting and the token warning_](../../tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning.md) explains how to check a token before you rely on its value, and [_Token freezes and clawback_](../../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md) explains what an issuer's powers mean for you. If a token looks suspicious, let us know through the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Does Account Worth count my reserve?**

Yes, Account Worth counts all of your XRP, including your reserve. The XRP Ledger requires every active account to keep a reserve, so you cannot send or sell that XRP while the account exists. It is still yours, though, and it stays in your account. Your **Home** screen shows only the XRP you can spend as your balance, with the reserve listed under it as **Reserved**, which is why the total in Account Worth can look higher. [_Reserves on the XRP Ledger_](../../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md) explains how the reserve works and how to get it back.

**Does Account Worth count my NFTs?**

No. Account Worth adds up your XRP and the tokens you hold, and leaves your NFTs[^7] out of the total. NFTs are not traded at one shared price the way tokens are, so there is no last trade price to multiply. Your NFTs are still in your account, and you can see them on the **NFTs** tab of your **Home** screen.

**Why does Account Worth show a different value from DEX Trade?**

Both start from the last price a token traded at, so the two are usually close. DEX Trade shows the last trade in its order book, on the middle line. Account Worth also counts trades in AMM pools, and the two may have updated at different moments, so small differences are normal. Neither one tells you what a sale would bring in, since that depends on the offers waiting when you sell. [_DEX Trade_](dex-trade.md) explains how to read the order book.

**Why is Account Worth different from what my exchange shows?**

Each exchange has its own buyers and sellers, and some take their prices from other companies, so every exchange sets its own price. Account Worth uses only trades on the XRP Ledger's DEX and AMM pools. A token can trade in several places at different prices at the same moment, so a gap between the two numbers is normal. It does not mean anything is wrong with your account or your tokens.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Setting the currency in Xaman](../../using-the-xaman-app/how-to-set-the-currency.md)
* [DEX Trade](dex-trade.md)
* [Reserves on the XRP Ledger](../../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md)
* [Token vetting and the token warning](../../tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning.md)
* [Token freezes and clawback](../../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md)
* [Xaman xApps](./)

[^1]: A small app that runs inside Xaman, made by Xaman or by other developers.

[^2]: The native coin of the XRP Ledger. Every account needs some to exist, and every transaction pays a tiny fee in XRP.

[^3]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^4]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^5]: Automated Market Maker: a pool of two assets on the XRP Ledger that anyone can trade with or add to.

[^6]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.

[^7]: A unique digital item on the XRP Ledger, such as artwork or a ticket. Each one is one of a kind.
