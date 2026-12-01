---
description: How to trade XRP and tokens on the XRP Ledger's built-in DEX
---

# DEX Trade

The [XRP Ledger](#user-content-fn-1)[^1] has a marketplace built right into it, called the decentralized exchange (DEX[^2]). Anyone can place an offer there to trade XRP for a token[^3], or one token for another. The XRP Ledger matches buyers and sellers by itself, with no company in the middle. DEX Trade is Xaman's own xApp for that marketplace. With it, you can watch the live order book for a trading pair, place orders, and keep track of the orders you have open.

Your funds never pass through DEX Trade or through Xaman while you trade. Every order is a transaction from your own account, and nothing happens until you review it and sign[^4] it. An order that is waiting for a buyer or seller does not move your XRP or tokens anywhere, either. They stay in your account until the moment the order trades.

The **Swap** button on the Home screen also trades on the DEX. Swap is the quick route. You choose what to give and what to get, and Xaman finds a path through the DEX and [Automated Market Maker (AMM)](#user-content-fn-5)[^5] pools for you. With DEX Trade, you pick the trading pair and see every offer waiting in the order book. Then you decide whether to trade at the market price now, or set your own price and wait.

### Before you get started

You need three things to trade with DEX Trade:

* A **Full access** account in Xaman, so you can sign your orders.
* Enough XRP for the reserve[^6] as well as the trade itself. Each order that waits in the order book adds to your reserve until it fills or you cancel it. Buying a token you do not hold yet adds to it too, since the XRP Ledger adds a [trust line](#user-content-fn-7)[^7] for that token. [_Reserves on the XRP Ledger_](../../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md) explains how the reserve works.
* Enough XRP for the fees. Every order pays a tiny network fee, and Xaman's service fee applies when an order trades. If you sell with the slider at 100%, keep a little XRP back to cover them.

### Open DEX Trade

1. Tap **xApps** in the bottom navigation bar.
2. Tap the search icon.
3. Enter "DEX Trade".
4. Tap **DEX Trade**. The xApp opens with the account you are using in Xaman.

The trading pair shows at the top of the screen when DEX Trade is ready. You can also open DEX Trade on your phone with this link: [DEX Trade](https://xaman.app/detect/xapp:xumm.dex).

### Find your way around the screen

DEX Trade fits a lot onto one screen. The order form sits on the left, the order book on the right, and your own orders underneath. Each number in this list matches a badge on the image.

<figure><img src="../../.gitbook/assets/dex-trade-screen-overview@2x.png" alt="The DEX Trade screen with its trading pair, order form, order book, and Orders list, numbered 1 to 8" width="375"><figcaption><p>The parts of the DEX Trade screen</p></figcaption></figure>

1. Trading pair: The pair you are trading, such as XRP and RLUSD, with its recent price change beside it. Tap the pair to choose a different one.
2. Your account: The account DEX Trade is using, shown as a shortened r-address.
3. **Buy** and **Sell**: These choose whether you buy or sell the first asset in the pair. For XRP and RLUSD, **Buy** spends RLUSD to get XRP, and **Sell** spends XRP to get RLUSD.
4. Order type: It shows **Market** until you change it. Tap it to switch to a limit order.
5. **Quantity** and the slider: Enter how much to buy or sell, or drag the slider to use a share of your funds, from 0 to 100%.
6. **Funds**, **Quantity**, and **Receive**: **Funds** is what you have available to trade, not counting your reserve, **Quantity** is what you are putting in, and **Receive** is roughly what you get back.
7. Order book: It lists every offer waiting on the DEX for this pair, with its **Price** and **Quantity**. Offers to sell sit above the middle line, in red, and offers to buy sit below it, in green. The price on the middle line is the last traded price.
8. **Orders**, **Charts**, and **History**: **Orders** lists your open orders, with how many you have in brackets. **Charts** shows how the price has moved, and **History** shows past trades.

### Choose a trading pair

A trading pair is the two assets you trade between, such as XRP and RLUSD. The first one is the base, the asset you buy or sell. The second is the quote, the asset you pay with or receive in return. Each token in a pair comes from an issuer[^8], and the **Currency Pair** panel shows its name under the token, so check it before you trade.

1. Tap the trading pair at the top of the screen. The **Currency Pair** panel opens.
2. To change the first asset, tap the asset under **Base**.
3. Select an asset from the list, or enter its name in the search field.
4. To change the second asset, tap the asset under **Quote**.
5. Select an asset from the list.
6. Check the issuer name under each token.
7. Tap the close button in the top corner of the panel.<br>

<figure><img src="../../.gitbook/assets/dex-trade-currency-pair@2x.png" alt="The Currency Pair panel with XRP as the base and RLUSD as the quote" width="375"><figcaption><p>The issuer's name shows under each token</p></figcaption></figure>

To swap the base and the quote, tap the arrows between them. The order book shows the new pair once you close the panel.

### Place a market order

A market order trades right away against the best offers already in the order book. DEX Trade sends it as an all-or-nothing order. Either the whole order fills at once, at the price you reviewed or better, or the XRP Ledger cancels it and nothing is traded. That way, a market order never leaves part of your trade waiting in the order book.

#### Choose the amount

Start on the DEX Trade screen, with the pair you want at the top. Tap **Buy** or **Sell**. Check that the order type shows **Market**. Enter the amount in **Quantity**, or drag the slider to use a share of your funds. **Receive** then shows roughly what you get back.

<figure><img src="../../.gitbook/assets/dex-trade-market-sell@2x.png" alt="The DEX Trade order form set to sell 1 XRP at market price, with the estimated amount to receive" width="375"><figcaption><p>Receive shows roughly what you get back</p></figcaption></figure>

When **Receive** looks right, tap the button under the form, such as **Sell XRP**. The **Review transaction** screen opens in Xaman.

{% hint style="warning" %}
On a token with few offers, a market order can trade far below the last traded price. The difference can cost a large part of the trade's value. Check **Receive** before you tap the button, or place a limit order instead.
{% endhint %}

#### Check the review screen

The **Review transaction** screen is your last chance to check the order, so it is worth reading each line. The same details appear whether you buy or sell, so on a buy, **Selling** shows what you pay:

* **Type** shows **Create offer**, the XRP Ledger's name for an order on the DEX.
* **Sign with** shows the account placing the order. Tap the chevron to switch to another account.
* **Issuer** shows the account that created the token, called its issuer. Check that it is the issuer you expect.
* **Selling** shows exactly what leaves your account.
* **In exchange for at least (receive)** shows the least you will receive. If the order book allows, you receive more, never less.
* **Issuer fee** shows a fee the token's issuer charges, as a percentage, when its token changes hands. The issuer sets it, not Xaman, and it shows 0% when the token has none.
* **Flags** shows technical settings for the order. `tfFillOrKill` means the whole order fills at once or not at all. `tfImmediateOrCancel` means whatever cannot trade at once is canceled. `tfSell` means you sell the full amount shown, even when that gets you more than the minimum. A **Good Till Cancel** limit order shows only `tfSell`, since it is allowed to wait in the order book.
* **Network & Service Fee** shows the [network fee](#user-content-fn-9)[^9] and Xaman's [service fee](#user-content-fn-10)[^10] added together. Market, **Immediate Or Cancel**, and **Fill Or Kill** orders include the service fee. A **Good Till Cancel** limit order shows only the network fee here, and Xaman charges its usual service fee when the order fills. Tap the info icon beside it to see each fee on its own. You can also choose a **Low**, **Medium**, or **High** network fee there, then tap **Apply**. [_Understanding Xaman Service Fees_](../../getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee.md) explains which transactions have one.

<figure><img src="../../.gitbook/assets/dex-trade-review-market-sell@2x.png" alt="The Review transaction screen for a Create offer transaction, selling 1 XRP for at least a set amount of RLUSD" width="375"><figcaption><p>The least you receive, shown before you sign</p></figcaption></figure>

When everything matches what you expect, drag **Slide to accept** to the right. Confirm with your passcode or biometrics. When the trade goes through, your new balances show under **Funds** in DEX Trade and on the Home screen in Xaman. If the order could not fill in full, nothing is traded and no order is left open.

### Place a limit order

A limit order lets you set the price. If no one is offering that price yet, your order waits in the order book until someone accepts it, which could take minutes, days, or never happen. It can also fill a little at a time, as matching offers arrive. If your price already matches an offer in the order book, that part trades right away, at your price or better. With the standard setting, **Good Till Cancel**, the order stays open until it fills completely or you cancel it, and it adds to your reserve while it waits.

#### Set your price and amount

Tap **Buy** or **Sell**. Then tap **Market**, which opens a short list. Select **Limit**, and a **Limit Price** field appears above **Quantity**.

In **Limit Price**, enter your price for one unit of the first asset in the pair. Enter the amount in **Quantity**. **Receive** then shows what you get if the whole order fills at your price.

<figure><img src="../../.gitbook/assets/dex-trade-limit-buy@2x.png" alt="The DEX Trade order form for a limit order to buy XRP at a chosen price" width="375"><figcaption><p>                                You set the price your order waits for</p></figcaption></figure>

#### Choose a setting

The setting under the button decides what happens to any part of your order that cannot trade right away. It shows **Good Till Cancel** unless you change it. Tap it to pick another:

* **Good Till Cancel: the rest waits.** Whatever cannot trade right away waits in the order book until it fills or you cancel it.
* **Immediate Or Cancel: the rest is canceled.** Your order trades whatever it can right away, at your price or better, and the XRP Ledger cancels the rest. Nothing is left waiting in the order book.
* **Fill Or Kill: all or nothing.** The whole order trades right away at your price or better, or nothing trades at all. A market order in DEX Trade works this way too.

#### Sign the order

Tap the button under the form, such as **Buy XRP**. The **Review transaction** screen opens, with the same details the _Check the review screen_ section above describes. Drag **Slide to accept** to the right. Confirm with your passcode or biometrics.

With **Good Till Cancel**, any part of your order that does not trade right away shows under **Orders**, and the number beside **Orders** goes up by one.

### Cancel an open order

An open order stays in the order book until it fills or you cancel it. Canceling is a transaction of its own, so it needs your signature and costs a network fee. Once the order is canceled, the XRP it held in your reserve becomes yours to spend again.

1. Find the order under **Orders**. Each order shows **Filled/Total**, how much has traded so far, and its price.
2. Tap **Cancel Order** under the order. The **Review transaction** screen opens.
3. Check that **Type** shows **Cancel offer**.
4. Drag **Slide to accept** to the right.
5. Confirm with your passcode or biometrics.

<figure><img src="../../.gitbook/assets/dex-trade-cancel-order@2x.png" alt="The Orders list in DEX Trade showing one open limit order and its Cancel Order button" width="375"><figcaption><p>Each open order has its own Cancel Order button</p></figcaption></figure>

Once the cancellation is done, the order disappears from **Orders**, and the XRP it held for your reserve shows under **Funds** again.

### Check a token before you trade it

Anyone can issue a token on the XRP Ledger, and any issuer can give a token any name. A token called USD is only worth what its issuer stands behind, and two tokens with the same name can come from completely different issuers. That is why the **Review transaction** screen names the issuer of every token you trade. [_Token vetting and the token warning_](../../tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning.md) explains what Xaman checks and what the token warning means.

Tokens also come with powers that XRP does not have. Depending on its settings, an issuer can freeze its token or claw it back from your account, as [_Token freezes and clawback_](../../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md) explains. Trades on the XRP Ledger are final as well. Once a trade is validated, neither Xaman nor the network can reverse or cancel it.

If a token, an xApp, or an account looks suspicious, let us know through the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does DEX Trade show a different price from Account Worth?**

DEX Trade shows the last price something traded at. Account Worth works out what you would actually get if you sold now, based on the offers waiting in the order book. On a token with few offers, the two can be far apart, since a large sale would use up the best offers quickly. [_Account Worth_](https://help.xaman.app/app/xapps/xaman-xapps/account-worth) explains how it calculates value.

**What happens to my funds while an order is open?**

They stay in your account, and you can still send or trade them. An open order only promises to trade if someone accepts it. If your balance drops below what the order needs, the order can fill only for what you still have. The part of your reserve that the order uses comes back when it fills or you cancel it.

**Why did my market order not go through?**

A market order in DEX Trade fills completely or not at all. The offers in the order book can change between the moment you review your order and the moment it reaches the XRP Ledger, and there may no longer be enough at your price. The XRP Ledger then cancels the whole order, and nothing is traded. You still pay the network fee, since the XRP Ledger processed the transaction. Check the order book and try again, or place a limit order at the price you want.

**Why do I see "The price difference between selling and buying is too high"?**

Xaman shows this message to stop an instant trade on a pair with a wide spread, the gap between the best offer to buy and the best offer to sell. A wide spread usually means few people are trading that token. An instant trade could then cost you a large part of its value, and trading back later could cost you even more. To trade anyway, place a limit order at a price you choose, and it waits in the order book until someone accepts it.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Account Worth](account-worth.md)
* [Token vetting and the token warning](../../tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning.md)
* [Token freezes and clawback](../../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md)
* [Trust lines on the XRP Ledger](../../tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger.md)
* [Reserves on the XRP Ledger](../../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md)
* [Understanding Xaman Service Fees](../../getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee.md)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: The XRP Ledger's built-in marketplace, where you can trade XRP and tokens straight from your account.

[^3]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^4]: Approving a transaction with your account's key. In Xaman, you slide to accept and confirm with your passcode or biometrics.

[^5]: Automated Market Maker: a pool of two assets on the XRP Ledger that anyone can trade with or add to.

[^6]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.

[^7]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^8]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.

[^9]: A tiny amount of XRP paid with every transaction. It is destroyed, not paid to anyone, which protects the network from spam.

[^10]: A small fee Xaman charges for some features. It shows before you sign, except on waiting limit orders, which pay it when they fill.
