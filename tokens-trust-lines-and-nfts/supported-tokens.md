---
description: Which tokens Xaman can hold, and why it does not support other blockchains
---

# Supported tokens

Xaman works with two networks: the XRP Ledger (XRPL) and Xahau. It holds XRP on the XRP Ledger and XAH on Xahau, and any token issued on either network, once you add it to your account. Tokens and coins that live on other blockchains, such as Bitcoin or Ethereum, cannot be held in Xaman. This article explains the difference, which often catches people out, and what to do if you are not sure where a token lives.

### Tokens issued on the XRP Ledger and Xahau

Anyone can issue a token on the XRP Ledger or Xahau, from stablecoins such as RLUSD and USDC to community projects. To hold one in Xaman, you add it to your account, which creates a [Trust Line](#user-content-fn-1)[^1] to its issuer[^2]. A token's value depends entirely on the issuer that stands behind it.

Xaman can hold any of these tokens, but holding one is not the same as recommending it. We are not affiliated with any token on the XRP Ledger or Xahau, and we do not endorse any of them. Before you add a token, check who issued it and what backs it, as [_Token vetting and the token warning_](token-vetting-and-the-token-warning.md) explains.

### Tokens named after other blockchains' coins

You may see tokens such as BTC, ETH, SGB, or FLR on the XRP Ledger. These are issued tokens, created on the XRP Ledger to represent an asset from another blockchain, usually by a company that holds the real coins on your behalf. They are not the native coins themselves.

This means you cannot send BTC issued on the XRP Ledger to the Bitcoin network, or ETH issued on the XRP Ledger to an Ethereum wallet. The networks are separate and cannot talk to each other. To turn such a token into the real coin, you go through its issuer, usually by depositing it with them and withdrawing on the other blockchain. To see how this works with one well-known issuer, read [_GateHub's issued tokens_](gatehubs-issued-tokens.md).

### Coins from other blockchains

Coins that are native to another blockchain cannot be sent to your XRP Ledger or Xahau account. Here are some that people ask about most:

* **ETH**, native to Ethereum
* **XLM**, native to Stellar
* **SGB**, native to Songbird
* **XDC**, native to XDC Network (formerly XinFin)
* **BTC**, native to Bitcoin

{% hint style="warning" %}
A coin sent from another blockchain never arrives in your Xaman account. Many exchanges reject an r-address for these coins, but if a transfer does go through, the coins may be lost for good. Always send XRP Ledger assets to your r-address, and nothing else.
{% endhint %}

### Why Xaman does not support other blockchains

The XRP Ledger is what we know best and care about most. Rather than spreading ourselves across many blockchains and doing none of them well, we focus on the XRP Ledger and Xahau, and on the people who use them. We have no plans to add other blockchains.

### Finding a token

No complete, official list of tokens on the XRP Ledger exists, since anyone can issue one at any time. You can search for most of them on the [XRP Ledger Services token list](https://xrpl.services/tokens), made by an independent XRP Ledger developer. A token showing up there, or anywhere else, does not mean it is safe, so always check its issuer before you add it.

### Frequently asked questions

**Can I send XRP from my Lobstr wallet to my Xaman account?**

No. Lobstr is a wallet for the Stellar network, so anything called XRP there is a token issued on Stellar, not real XRP. Stellar and the XRP Ledger are separate networks, so it cannot be sent to your XRP Ledger account. To move value between them, you need an exchange that supports both.

**Is USDT on the XRP Ledger?**

As of December 2026, Tether has not issued USDT on the XRP Ledger or Xahau. Two well-known dollar stablecoins are on the XRP Ledger: RLUSD, issued by Ripple, and USDC, issued by Circle. You can add either one to your account, as [_How to create a RLUSD Trust Line_](how-to-create-a-rlusd-trust-line.md) and [_How to create a USDC Trust Line_](how-to-create-a-usdc-trust-line.md) explain.

**Which tokens is Xaman affiliated with, or does it endorse?**

None. Xaman is not affiliated with any token on the XRP Ledger or Xahau, and we do not endorse any of them. If someone tells you a token is approved or backed by Xaman, they are not telling the truth.

**Will Xaman ever support other blockchains?**

No. We have no plans to support other blockchains. Our focus stays on the XRP Ledger and Xahau.

Not sure whether a token can live in your Xaman account? Tell us which token and where you hold it now, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [How issued tokens work on the XRP Ledger](how-issued-tokens-work-on-the-xrp-ledger.md)
* [Token vetting and the token warning](token-vetting-and-the-token-warning.md)
* [Trust lines on the XRP Ledger](trust-lines-on-the-xrp-ledger.md)
* [GateHub's issued tokens](gatehubs-issued-tokens.md)
* [Understanding the XAH token on the XRP Ledger](../xahau/understanding-the-xah-token-on-the-xrp-ledger.md)

[^1]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^2]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.
