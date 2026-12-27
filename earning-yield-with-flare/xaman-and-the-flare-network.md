---
description: How Xaman works with the Flare network, and what it does not support
---

# Xaman and the Flare network

Flare[^1] is a separate blockchain network, with its own native coin, FLR. The company behind it, Flare Networks, is separate from XRPL Labs, the company that makes Xaman. Xaman is a wallet for the XRP Ledger (XRPL) and Xahau, and it does not hold accounts or coins on the Flare network itself.

You can still use some of Flare's products from your XRPL account, through the **Flare Smart Accounts** xApp. This article explains what that xApp lets you do, what Xaman does not support on Flare, and where to get help with Flare questions.

### What you can do on Flare with Xaman

The **Flare Smart Accounts** xApp lets you earn yield on XRP from your XRPL account. It uses two of Flare's products. FAssets turns your XRP into FXRP[^2], a token on Flare that stands in for your XRP one for one. Flare Smart Accounts gives your XRPL account its own account on Flare, which only transactions signed by your XRPL account can control.

You sign every step in Xaman, as an ordinary XRP Ledger transaction, so you do not need a Flare wallet or any FLR. The vaults where your FXRP earns yield are run by other companies, each with its own strategy and fees. If you want to see how it all fits together, [_Flare Smart Accounts xApp_](using-the-flare-xapp/flare-smart-accounts-xapp.md) walks through the xApp, its vaults, and what changed from the older **Flare XRPFi Yield** xApp.

### What Xaman does not support

Outside the **Flare Smart Accounts** xApp, Xaman does not work with the Flare network. In Xaman, you cannot:

* Hold, send, or receive FLR.
* Delegate FLR to Flare Time Series Oracle (FTSO) providers, or stake FLR.
* Manage a Flare wallet of your own, beyond the Flare Smart Account the xApp creates for you.
* Use other apps on the Flare network.

For any of these, you need a wallet built for the Flare network. Flare can suggest wallets that work with its network.

### Frequently asked questions

**Is Xaman part of Flare?**

No. Flare Networks and XRPL Labs are separate companies. The **Flare Smart Accounts** xApp is available in Xaman, but Flare makes it, and each vault inside it is run by the company named on that vault's screen. Xaman is the app you sign with, and it never holds your funds.

**Can I send FLR to my XRPL account in Xaman?**

No. FLR exists only on the Flare network, and the XRP Ledger is a separate network. FLR sent to an XRPL address does not arrive.

**Why can I add a trust line to "Flare Spark"?**

GateHub issued tokens for Songbird and Flare on the XRP Ledger. A [trust line](#user-content-fn-3)[^3] to either one holds a token issued on the XRP Ledger, not FLR on the Flare network. Like any token, it depends on its issuer[^4], and depending on the issuer's settings, an issuer can freeze its token or claw it back. If you hold one of these tokens, [_GateHub’s issued tokens_](../tokens-trust-lines-and-nfts/gatehubs-issued-tokens.md) explains how they work, and [_Token freezes and clawback_](../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md) explains what an issuer can do.

**Can you recommend a Flare wallet?**

No. We do not know Flare wallets well enough to give an honest recommendation, and a wallet is too important to choose on a guess. Flare can suggest wallets that work with its network.

**How do I contact Flare support?**

We are glad to help with Flare questions through the Xaman Support xApp, our only official support channel, so start there. For details only Flare can see, its support page, [_Technical Support (Flare)_](https://flare.network/resources/technical-support) \[VERIFY LINK], sends questions about Flare Smart Accounts and FAssets to Flare's Telegram channel. The **Flare Smart Accounts** xApp's details in the xApps directory also link to Flare's Discord. If you join either one, be wary of anyone who messages you privately to offer help, since scammers often pose as support staff. Xaman does not offer support through social media, and our support team will never ask for your account secret.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

Still have questions about Xaman and Flare? Tell us what you are trying to do, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Flare Smart Accounts xApp](using-the-flare-xapp/flare-smart-accounts-xapp.md)
* [GateHub’s issued tokens](../tokens-trust-lines-and-nfts/gatehubs-issued-tokens.md)
* [Token freezes and clawback](../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md)

[^1]: A separate network that works with the XRP Ledger. Xaman's Flare xApp uses it to earn yield on XRP.

[^2]: A token on the Flare network that represents XRP, one for one.

[^3]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^4]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.
