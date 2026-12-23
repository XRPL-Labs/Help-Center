---
description: >-
  Which transactions have a service fee, how much it is, and why Xaman charges
  it
---

# Understanding Xaman service fees

Xaman is free to download, and most of what you do in it is free too. A small service fee on some transactions, such as swaps and very large payments, is how XRPL Labs keeps building Xaman, runs its servers, and pays for support. This article lists which transactions are free, which ones have a fee, and how to check the fee before you sign.

The rates on this page are current as of December 2026. Xaman can change them, and the **Review transaction** screen shows the fee for your transaction before you sign, with one exception: a limit order that waits on the DEX pays its fee when it fills.

### Transactions that are free

Most transactions have no service fee at all, including these:

* Sending XRP or tokens worth up to $50,000
* Receiving any amount of XRP or tokens
* Sending any amount to another account you manage in Xaman
* Creating, changing, or removing [Trust Lines](#user-content-fn-1)[^1]
* Canceling offers
* Deleting an XRP Ledger account
* Minting, listing, and trading NFTs
* Creating and voting on AMMs
* Changing account settings

### Transactions with a service fee

A service fee applies to transactions that use extra processing or trading resources.

#### Trading: 0.8%

Token swaps, AMM deposits and withdrawals, and trades on the XRP Ledger DEX have a 0.8% service fee. A swap is only charged when the trade actually moves value, so a swap that did nothing costs no service fee. A limit order that waits on the DEX pays its fee when it fills, rather than when you sign.

#### Yield products: 0.5%

Depositing into a supported yield product has a 0.5% service fee. Xaman shows which yield products are supported when you deposit. Withdrawals, reward claims, and receiving funds have no service fee.

#### Pathfinding payments: 0.15 XRP

A pathfinding payment, which pays someone in a different currency than the one you send, has a fixed service fee of 0.15 XRP. Xaman needs extra calculation to find the best route for it.

#### High-value payments: 0.1% or 0.07%

Sending XRP or tokens worth more than $50,000 has a 0.1% service fee, and more than $100,000 has a 0.07% service fee. The thresholds count everything sent between the same two accounts within a rolling 12-hour window, so several payments to the same account in that time count together. Payments to another account you manage in Xaman are always free, at any amount.

### Checking the fee before you sign

Every transaction shows a **Network & Service Fee** line on the screen where you sign it: **Review transaction** for most transactions, or **Summary** when you send XRP or tokens from Xaman. That line is the total in XRP: the [network fee](#user-content-fn-2)[^2] plus the Xaman service fee. To see the two parts separately, follow these steps.

1. On the **Review transaction** or **Summary** screen, tap the info icon beside **Network & Service Fee**. <br>

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FGKEC93I6k8YTIvwNl3aG%2Ffees-review-transaction-swap%402x.png?alt=media&#x26;token=57c1e871-d9df-4a15-8cf2-436b81bc6b6f" alt="The Review transaction screen for a swap, with the Network &#x26; Service Fee line and its info icon" width="457"><figcaption><p>The total includes the network fee and the service fee</p></figcaption></figure>

2.  The **Fees** sheet opens. Check the amount next to **Service Fee**.\
    <br>

    <figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FJBw9YLXqiMGNEn8Issp3%2Ffees-sheet-service-fee%402x.png?alt=media&#x26;token=cacef3c5-ef40-4fb9-aee9-a56235cb18d6" alt="The Fees sheet, with the three network fee speeds and the Service Fee amount" width="452"><figcaption><p>                             The Fees sheet shows each part on its own</p></figcaption></figure>
3. To change the network fee speed, select **Low**, **Medium**, or **High**, then tap **Apply**.
4. Back on the screen you came from, slide to sign: **Slide to accept** on **Review transaction**, or **Slide to send** on **Summary**.

Here is an example from swapping 1 XRP for RLUSD, at the 0.8% trading rate. The service fee is 0.8% of the XRP value that the trade actually moved:

| Part                                             | Amount       |
| ------------------------------------------------ | ------------ |
| Service fee                                      | 0.008 XRP    |
| Network fee (Low)                                | 0.000012 XRP |
| Total shown on the **Review transaction** screen | 0.008012 XRP |

If you would rather not see service fee events in your activity list, open **Settings** > **General** and turn on **Hide Service Fee events**. This only hides the events from the list, and any fee a transaction has still applies.

### Why Xaman charges a service fee

Instead of limiting features or charging for access, Xaman charges a small fee on some transactions. That fee pays for the app, the servers and backup systems, the security work, and the support team, and it keeps XRPL Labs independent. You pay only when you use a transaction that has a fee, at the rates on this page. To read how XRPL Labs made this choice, see its blog post [_Building a Sustainable Future for Xaman_](https://xaman.app/blog/building-a-sustainable-future-for-xaman-introducing-monetization-and-revenue-sharing).

### Frequently asked questions

**What is the difference between a service fee and a network fee?**

The network fee is a tiny amount of XRP that every transaction on the XRP Ledger pays, and it goes to no one, including us. The Xaman service fee goes to Xaman, and only some transactions have one. The **Fees** sheet shows each one on its own.

**Do I pay a fee to send XRP or tokens?**

Not for most payments. Sending XRP or tokens worth up to $50,000 is free, and so is sending any amount to another account you manage in Xaman. A payment worth more than $50,000 to someone else has a 0.1% service fee, and more than $100,000 has a 0.07% service fee.

**The fee was small last time. Why is it larger now?**

The fee depends on the size of the transaction, so a larger transaction has a larger fee. The rate did not change, only the size of your transaction. You can check the exact fee on the **Review transaction** screen each time.

**Why did I not see a service fee when I placed my limit order?**

A limit order that waits on the DEX pays its service fee when it fills, not when you sign. If part of the order fills, the fee applies to the part that filled. Your **Events** screen shows the fee once it is paid.

**I did not know Xaman had service fees. Can I get a refund?**

Xaman has charged a service fee on some transactions since September 2024, when Xaman 3.0 introduced it. Apart from waiting limit orders, the **Review transaction** screen shows the fee before you sign, and you only sign a transaction if you choose to. We do not refund service fees.

Not sure whether a transaction you are planning has a service fee? Tell us what you would like to do, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [What is Xaman?](./)
* [Swapping tokens from the Home screen](../../using-the-xaman-app/swapping-tokens-from-the-home-screen.md)
* [DEX Trade](../../xapps/xaman-xapps/dex-trade.md)
* [Path Finding](../../xapps/xaman-xapps/path-finding.md)
* [Fees in the Flare xApp](../../earning-yield-with-flare/using-the-flare-xapp/fees-in-the-flare-xapp.md)

[^1]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^2]: A tiny amount of XRP paid with every transaction. It is destroyed, not paid to anyone, which protects the network from spam.
