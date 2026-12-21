---
description: Your account's history, open items, requests, and what it owns, in one place
---

# Events screen

The **Events** screen is where Xaman keeps track of everything happening in your account. It lists the transactions[^1] your account has been part of on the [XRP Ledger](#user-content-fn-2)[^2]. It also shows what is still waiting to happen, the requests that need your answer, and the lasting records your account keeps on the network. To open it, tap **Events** in the bottom navigation bar, the second button from the left.

Events shows one account, the one selected on your **Home** screen, on the network you are connected to. The screen works the same way on Xahau[^3], so this article covers both networks and points out the few items found only on Xahau. There are four tabs, and each one answers a different question about your account. **All** is your history, **Planned** is what is still open, **Requests** is what needs you, and **Owned** is what your account keeps.

### The Events screen at a glance

A search field at the top helps you find a particular event on the tab you are viewing. The filter icon at the top of the screen narrows your history by direction, type of transaction, token, and amount. Tap any item in a list to open its details. Xaman explains there, in plain words, what the item is and what it did or will do. When you can act on an item, such as canceling a trade you placed, the button for that appears on the same screen.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FJ2WyPKttSpq2DyXY98M8%2Fevents-all-tab%402x.png?alt=media&#x26;token=dce18e8e-fa9c-40ab-942b-1255a69f3eb1" alt="The Xaman Events screen with the All, Planned, Requests, and Owned tabs and a list of recent transactions" width="384"><figcaption><p>Four tabs, with search and filter above them</p></figcaption></figure>

### The All tab

**All** is your account's history, newest first and grouped by day. It holds the most recent 1,000 transactions your account was part of, and Xaman loads older ones as you scroll, up to that limit. Anything waiting for you on the **Requests** tab, such as a [sign request](#user-content-fn-4)[^4] or a reply from Xaman Support, also appears at the top of this list, so it does not get lost among older events.

Not everything in your history is something you did. The XRP Ledger is public, so anyone can send a tiny payment or a token to your account. Many come with a message that tries to lure you to a website. [_Spam on the XRP Ledger_](../../scams-and-staying-safe/spam-on-the-xrp-ledger.md) explains why these transactions do not give anyone access to your account.

Xaman flags known spam, and turning on **Hide spam/scam events** in **Settings** > **General** keeps it out of this list. **Hide Service Fee events**, on the same screen, does the same for the entries that record Xaman's service fee. Both settings change only what you see, since every transaction stays on the XRP Ledger.

### The Planned tab

**Planned** shows what your account has set up that has not finished yet. Each item stays on the XRP Ledger until it is used, released, or canceled, and most hold part of your reserve[^5] while they wait. Tap an item to open its **Object details** screen, which shows how much of your reserve it holds. The tab has two parts. **Open** lists items that wait for someone to act, and a second list below it holds transfers that unlock on a set date, grouped by that date.

Here is what you may find under **Open**:

* **Trades waiting to fill.** A trade you placed on the DEX[^6] stays here until it fills or you cancel it. Tap it to check its price and amounts. To remove it and free its reserve, tap **Cancel offer**.
* **Offers you made for a digital collectible.** When you offer to buy someone's NFT[^7], or put one of yours up for sale, the offer waits here until someone accepts it. To take it back, tap **Cancel offer**.
* **Payments you promised.** A Check[^8] you wrote waits here until the receiver cashes it. The funds stay in your account until then, and you can cancel the Check from its details screen if you change your mind.
* **Tickets.** These are XRP Ledger Tickets, not support tickets, which show up on the **Requests** tab instead. A Ticket sets aside a transaction number, so an app or service can send a transaction for your account later, outside the usual order. You will only see one if an app or service created it for your account. When it is no longer needed, you can cancel it from its details screen, which frees its reserve.
* **Channels for small payments.** A [payment channel](#user-content-fn-9)[^9] linked to your account stays here while it is open. Apps that send many small payments use them, and most people never see one.
* **Permissions you gave another account.** If you allowed another account to sign certain transactions on behalf of yours, that permission appears here. To end it, open it and revoke the permission from its details screen.
* **Credentials you issued.** A credential is a record that one account attaches to another on the XRP Ledger, for example after a company has checked someone's identity. When your account issues one, it waits here until the other account accepts it.
* **Hook schedules (Xahau only).** Xahau accounts can run small programs called Hooks. A Hook your account set to run on a schedule appears here, and you can stop the schedule from its details screen.

{% hint style="danger" %}
An account you gave permissions to can sign the transactions you allowed, on behalf of your account. Anything it signs is final, the same as if you had signed it yourself. Revoke any permission you do not recognize or no longer need.
{% endhint %}

In that second list, Xaman shows each escrow[^10] linked to your account, grouped by the date it can be released. When that date arrives, the escrow's details screen lets you release it. Once an escrow has expired, you can cancel it there instead, which returns the funds to their creator. Some escrows also carry a condition, a kind of digital lock, and Xaman cannot release those for you. Use the app or service that created the escrow instead.

An escrow you did not expect is worth a second look. Anyone can create an escrow that names your account, often to lure you to a website, and [_Escrow scams_](../../scams-and-staying-safe/escrow-scams.md) explains what to watch for.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FtpbO5TjONKZRInaKIfo4%2Fevents-planned-tab%402x.png?alt=media&#x26;token=78c970e0-5fb0-4296-995b-e05bd5a5e9ab" alt="The Planned tab with one open DEX order to sell 1 XRP for RLUSD under the Open heading" width="383"><figcaption><p>An order waiting to fill, under Open</p></figcaption></figure>

### The Requests tab

**Requests** is the tab for things waiting on you. Each item here asks for a decision, and nothing happens on the XRP Ledger until you make one. Some requests come from apps you use, and others can come from any account on the network, including people you do not know. Here is what you may find:

* **Sign requests.** Apps, websites, and xApps you use can send a transaction to Xaman for you to review. Open the request and check every detail. Use **Slide to accept** only when everything matches what you expected. Otherwise, decline it.
* **Messages from xApps.** An xApp can leave a message for you here, such as a reply to a ticket you opened with Xaman Support. Tap it to open the xApp and read the message. For a Support reply, the Xaman Support xApp opens on your ticket, where you can write back.
* **Checks sent to you.** Someone wrote a Check to your account. Open it to cash it and collect the funds, or to cancel it if you do not want it. [_All about Checks_](../../sending-receiving-and-cashing-out/all-about-checks.md) explains how cashing works, and what to do when it fails.
* **Offers on your NFTs.** Someone has offered to buy an NFT you own. To accept, open the offer and check the price. Then use the button on that screen to sell.
* **NFTs offered to you.** Someone has offered you an NFT, sometimes at a price and sometimes for free. Accepting a priced offer pays that price from your account, so check whether XRP is leaving your account before you sign. Accept only an offer you expected, and cancel any you do not want. [_NFT scams_](../../scams-and-staying-safe/nft-scams.md) shows how fake offers work.
* **Credentials offered to you.** An account wants to attach a credential to yours, for example a service that has checked your identity. Accept it from its details screen to add it, and it moves to the **Owned** tab. If you do not want it, delete it from the same screen.
* **URI Tokens offered to you (Xahau only).** URI Tokens are the NFTs of Xahau, and an offer for one works the same way. Accept only an offer you expected.

{% hint style="danger" %}
Scammers send Checks, NFT offers, and sign requests to get you to sign something you did not plan. A signed transaction is final, and neither Xaman nor anyone else can reverse it. Act only on requests you started yourself or were expecting.
{% endhint %}

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FSCbkcNGwwieCs7L83dfK%2Fevents-requests-tab%402x.png?alt=media&#x26;token=3548f8b0-404a-4ced-a362-c86006fde5d6" alt="The Requests tab with a reply from the Xaman Support xApp" width="380"><figcaption><p>A Support reply waiting on Requests</p></figcaption></figure>

### The Owned tab

**Owned** lists the lasting records your account keeps on the XRP Ledger. Your XRP balance is never listed here, since it lives on the **Home** screen. A token you created, a vault you run, or a credential you accepted would all appear here. These records stay in place until someone removes them, and most of them hold part of your reserve while they exist. Many accounts see nothing here at all, only the message **No information to show**, since most of these records come from newer XRP Ledger features.

Tap any item to see its details. When Xaman can change or remove an item, the buttons for it appear on that screen. Removing an item releases its reserve, so that XRP becomes spendable again. An item still in use cannot be removed. For example, a token you issued stays in place while anyone still holds some of it.

Here is what you may find:

* **Tokens you created.** When your account is the issuer[^11] of a [Multi-Purpose Token (MPT)](#user-content-fn-12)[^12], the issuance appears here with its settings. Once no one holds any of the token, you can delete the issuance from its details screen.
* **MPTs you hold.** Your account opts in to each MPT before it can hold any, and that opt-in appears here with its own reserve. Once your balance of the token is zero, you can remove it from its details screen, which frees the reserve. Depending on its settings, an MPT's issuer may be able to lock your tokens or claw them back.
* **Credentials you accepted.** A credential you accepted on the **Requests** tab stays here and holds part of your reserve. Some services use a credential to decide what you can do, so removing one can change what those services let you do. You can remove it from its details screen.
* **Approved senders.** Some accounts turn on a setting called deposit authorization, which accepts payments only from senders they approve. Each sender or credential your account has approved appears here. You can withdraw an approval from its details screen.
* **Permissioned domains.** A permissioned domain is a list of credentials that decides which accounts may take part in something, such as a members-only marketplace. A domain your account set up appears here. When you no longer need it, you can delete it from its details screen.
* **Vaults.** A vault pools one asset, such as XRP or RLUSD, from many depositors. A vault your account created appears here, and its details screen lets you deposit funds, withdraw them, or delete the vault once it is empty. If you deposited into someone else's vault, your share of it is an MPT, and it appears with the MPTs you hold.
* **Loan brokers.** A loan broker offers loans on the XRP Ledger, funded by a vault. If your account runs one, it appears here. Its details screen lets you add or withdraw cover, the funds that protect the vault's depositors against unpaid loans. You can also delete the broker there once it has no active loans.
* **Loans.** A loan your account took out through the XRP Ledger's lending feature appears here. You can make a payment from its details screen, and remove the record there once the loan is paid off.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FjX2bFiqOjYIlBxbJmwSv%2Fevents-owned-tab%402x.png?alt=media&#x26;token=6ec68cb7-471f-458a-8618-7cafcef09be5" alt="The Owned tab showing the message No information to show" width="383"><figcaption><p>What most accounts see on Owned</p></figcaption></figure>

### Frequently asked questions

**I see a red dot on the Events button. What does it mean?**

The red dot shows how many items are waiting for you on the **Requests** tab. They can be sign requests, or a reply from Xaman Support to a ticket you opened. Tap **Events**, then **Requests**, to see them, and the dot goes away once nothing is waiting. Decline any sign request you did not start yourself.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2Fj7ITQHP1JGCgkVeiql7J%2Fevents-red-dot%402x.png?alt=media&#x26;token=849bab54-8d0a-4930-adcd-69c979a78663" alt="The bottom navigation bar with a red dot on the Events button" width="381"><figcaption><p>The red dot sits on the Events button</p></figcaption></figure>

**I bought XRP, but nothing shows under Owned. Where is it?**

**Owned** never shows your balances, so your XRP will not appear there. Look on the **Home** screen for your XRP balance, and on the **All** tab, where the purchase shows up as **Payment received**. If you see neither, the partner you bought from may still be processing your order, and their support team can tell you where it stands. [_Buying XRP_](../../getting-xrp-into-xaman/buying-xrp/) explains how purchases through our partners work.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

Still not sure what an item on your Events screen is? Tell us what you see, and we will help you make sense of it.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Reserves on the XRP Ledger](../../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md)
* [All about Checks](../../sending-receiving-and-cashing-out/all-about-checks.md)
* [How Multi-Purpose Tokens (MPTs) work on the XRP Ledger](../../tokens-trust-lines-and-nfts/how-multi-purpose-tokens-mpts-work-on-the-xrp-ledger.md)
* [Spam on the XRP Ledger](../../scams-and-staying-safe/spam-on-the-xrp-ledger.md)
* [Escrow scams](../../scams-and-staying-safe/escrow-scams.md)
* [NFT scams](../../scams-and-staying-safe/nft-scams.md)

[^1]: Any action recorded on the XRP Ledger, such as a payment or adding a trust line. Each one needs a signature.

[^2]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^3]: A separate network, related to the XRP Ledger, with its own accounts and its own coin, XAH.

[^4]: A transaction an app or website prepares and sends to Xaman for you to review. Nothing happens unless you sign it.

[^5]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.

[^6]: The XRP Ledger's built-in marketplace, where you can trade XRP and tokens straight from your account.

[^7]: A unique digital item on the XRP Ledger, such as artwork or a ticket. Each one is one of a kind.

[^8]: A promise of payment on the XRP Ledger. The funds move only when the receiver cashes it.

[^9]: A way to send many small XRP payments quickly, settling them on the XRP Ledger together later.

[^10]: XRP or tokens locked on the XRP Ledger until a set time or condition, then released to a chosen account.

[^11]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.

[^12]: A newer kind of XRP Ledger token, with settings its issuer fixes when it is created.
