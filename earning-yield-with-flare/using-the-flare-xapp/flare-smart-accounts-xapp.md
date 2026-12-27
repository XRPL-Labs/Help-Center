---
description: What the Flare Smart Accounts xApp does, and how your XRP earns yield on Flare
---

# Flare Smart Accounts xApp

The **Flare Smart Accounts** xApp lets you put XRP from your XRP Ledger (XRPL) account to work on the Flare[^1] network, where it can earn yield in a vault. You never leave Xaman to do it. Each step is an ordinary XRP Ledger transaction that you review and sign, and Flare carries out the rest on its own network for you. You also do not need a second wallet or any FLR, the Flare network's own coin.

Flare makes the xApp and runs the products behind it, and the companies that run the vaults choose their own strategies and fees. Xaman is the app you sign with, and it never holds your funds. This article explains how the pieces fit together, what the vaults are, and what changed if you used the older **Flare XRPFi Yield** xApp.

### How your XRP earns yield on Flare

The xApp is built on two of Flare's products. The first is FAssets, which turns your XRP into FXRP[^2], a token on Flare that stands in for your XRP one for one. Each FXRP is backed by XRP held on the XRP Ledger, and turning FXRP back into XRP is how you withdraw later. The second is a Flare Smart Account, your own account on the Flare network, tied to your XRPL account. Only transactions signed by your XRPL account can control it, which is why Xaman is all you need.

Once your XRP has become FXRP, it can go into a vault. A vault pools FXRP from many people and puts it to work, and the yield it earns is shared among everyone in it. The value of your share grows as the vault earns, though it can also fall if the vault's strategy loses money. FXRP that sits outside a vault stays in your Flare Smart Account and does not earn anything.

{% hint style="danger" %}
Anyone who asks for your account secret is trying to take your funds, even if they say they are from Flare or Xaman. With your account secret, they control your account and everything in it. The xApp only ever asks you to sign, so never share your account secret with anyone.
{% endhint %}

### The vaults

The xApp lists its vaults under **Available Vault(s)**. As of December 2026, there are two, **Firelight** and **Clearstar**, and both are labeled **FXRP On-chain Yield**. Each one is run by a different company, with its own strategy and its own fees, and Xaman does not choose between them for you. Flare can add or remove vaults, so the list you see may change over time.

Each vault card shows three figures, and it helps to know what each one means:

* **TVL: how much is in the vault.** Total value locked is the value of all the FXRP everyone has put into the vault, shown in US dollars and in FXRP.
* **Target APY: what the vault aims to earn.** The yearly return the vault is aiming for. It is a goal, not a promise.
* **30D APY: what the vault actually earned lately.** The vault's real return over the last 30 days, written as a yearly rate.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FxJNicvKr7xp1sa64LHxP%2Fflare-smart-accounts-vaults%402x.png?alt=media&#x26;token=d365929e-7af6-43ab-a45d-202de702d54a" alt="The Available Vault(s) list with the Firelight and Clearstar vault cards, each with a Deposit button" width="376"><figcaption><p>Each vault card shows its TVL, target APY, and 30-day APY</p></figcaption></figure>

The target and the 30-day figure can be quite different, since the 30-day figure shows what a vault has really been earning while the target shows what it hopes to earn. Neither one tells you what you will earn in the future. Rates move, and each vault can change its fees.

Tap a vault's card to open its own screen, with more detail than the card has room for. Under **Overview**, **Provider** names the company that runs the vault. Each vault shows its fees in its own way: **Clearstar** lists a **Management Fee** and a **Performance Fee**, while **Firelight** says the APY it shows already has its fees taken out. The **Description** says in a few words how the vault aims to earn its yield.

### Two ways to get started

Under **Getting started**, the xApp offers two paths. Both begin with minting, Flare's word for turning XRP into FXRP, and they differ in where your FXRP goes next:

* **Mint directly to vault: mint and deposit in one step.** You choose a vault and tap **Deposit** on its card. Your XRP becomes FXRP and goes straight into that vault, so it starts earning right away.
* **Mint now, deposit later: hold FXRP first.** Your XRP becomes FXRP and waits in your Flare Smart Account, outside any vault. You can move it into a vault when you are ready, and it does not earn until you do.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FBzi3QusTLddBbRcTKZUP%2Fflare-smart-accounts-getting-started%402x.png?alt=media&#x26;token=3e4f289e-1295-4467-b0e4-eb269978e476" alt="The Getting started area with the Mint directly to vault and Mint now, deposit later options" width="378"><figcaption><p>The two ways to start, under Getting started</p></figcaption></figure>

The **Mint** screen asks for at least 10 XRP. Each deposit also has fees, and the **Mint** screen lists them under **Fees** before you mint, so you can see the cost before you commit. You sign each step in Xaman, and nothing leaves your account until you do.

### Your position

Under **Your Position**, the xApp shows two balances side by side. **XRP balance** is the XRP your XRPL account can spend, the same figure Xaman's **Home** screen shows. **FXRP balance** is the FXRP in your Flare Smart Account that is not in a vault. Your FXRP in each vault shows on that vault's own screen, under **Your Position in this Vault**: **FXRP in this vault** is what you hold there, and **Your Earnings** is what it has earned so far. The same screen has the **Withdraw** button for taking FXRP back out.

The **Manage FXRP** button underneath is where you work with FXRP outside the vaults. Its **Mint** option turns XRP from your XRPL account into FXRP, and **Redeem** turns FXRP back into XRP. **Transfer** sends FXRP to another address on the Flare network. Like any transfer, it cannot be undone, so check the address before you sign.

Below your balances, **Processing Transactions** lists anything Flare is still working on, and **Recent Transactions** lists what has finished. If you have just signed something and your balance has not changed yet, **Processing Transactions** is the place to look. Flare's work can take a little while after you sign, and an item waiting there usually only needs time.

### If you used the Flare XRPFi Yield xApp

Earlier, Xaman offered Flare's yield vault through an xApp called **Flare XRPFi Yield**. That xApp is no longer listed in the xApps directory, and **Flare Smart Accounts** now gives you the same vault and more. The vault the old xApp used, Upshift's earnXRP vault, is the one called **Clearstar** here, and both xApps use the same Flare Smart Account, the one tied to your XRPL account. Your earnXRP[^3] is your share of that vault, so **Clearstar** is the place to look for a deposit you made with the old xApp. If you cannot find it there, our support team can help you check through the Xaman Support xApp.

### Frequently asked questions

**Does Xaman hold my XRP?**

No. Xaman is a self-custody[^4] wallet: it is the app you sign with, and only you hold your account secret. While your FXRP exists, the XRP behind it is held on the XRP Ledger by Flare's FAssets system, and your FXRP and vault shares sit in your Flare Smart Account. A confirmed XRP Ledger transaction cannot be reversed by Xaman or by the network, and Xaman cannot recover funds held on Flare.

**Do I need FLR to use the xApp?**

No. Your XRPL account controls your Flare Smart Account, and you pay for each step in XRP from your XRPL account. You do not need a Flare wallet or any FLR.

**Can I see my Flare Smart Account?**

Yes. Tap the button at the top right of the xApp, the one with the XRP logo, and a panel opens with both of your accounts. Under **Flare Smart Account**, you see your account's address on the Flare network, which starts with 0x, along with your FXRP balance. Tap the copy icon to copy the address, or the arrow beside it to look the account up in Flare's block explorer. Until you mint your first FXRP, the explorer shows no transactions for the account, and that is normal.

**Who can help me with a question about a vault?**

We are glad to help with anything about Flare Smart Accounts through the Xaman Support xApp, our only official support channel, so start there. Some details, such as how a vault invests, are only known to Flare and the company that runs the vault, and Flare answers those in its community chats. The details behind the **ⓘ** on the xApp's card link to Flare's Discord, and the xApp's **Support** link leads to its Telegram channel. If you join either one, be wary of anyone who messages you privately to offer help, since scammers often pose as support staff. Xaman does not offer support through social media, and no real support team will ever ask for your account secret.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

Still have questions about Flare Smart Accounts? Tell us what you see on your screen, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Xaman and the Flare network](../xaman-and-the-flare-network.md)

***

### **Important Disclaimer**

**Flare Smart Accounts, FAssets, and any associated vault products are developed, operated, and managed by Flare and their respective third-party partners. They are not developed, operated, or controlled by XRPL Labs or Xaman.** Xaman serves solely as a signing interface for XRPL transactions.

While the Flare Smart Accounts architecture is designed to maintain user custody through XRPL key governance, interacting with DeFi protocols and vault strategies still carries inherent risks including but not limited to: smart contract vulnerabilities, cross-chain execution failures, counterparty exposure at the protocol level, liquidity constraints, and market volatility. Self-custody of keys does not eliminate protocol-level risk. Estimated returns are not guarantees of future results.

**Do your own research.** Before interacting with any third-party product through an xApp, understand how it works, what the risks are, where your assets go, and what you are agreeing to. Xaman does not endorse, guarantee, or take responsibility for the performance, security, or outcomes of any third-party xApp, protocol, or platform.

[^1]: A separate network that works with the XRP Ledger. Xaman's Flare xApp uses it to earn yield on XRP.

[^2]: A token on the Flare network that represents XRP, one for one.

[^3]: Your share of the Flare yield vault. Each earnXRP becomes worth a little more FXRP as yield builds up.

[^4]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
