---
description: How Checks work on the XRP Ledger, and how to cash or cancel one
---

# All about Checks

A Check is a promise of payment on the [XRP Ledger](#user-content-fn-1)[^1]. Someone writes you a Check for up to a set amount, and nothing moves until you cash it. Think of it like a paper check from a bank: the sender promises to pay, and you decide when to collect.

A Check is different from a normal payment. With a normal payment, the funds leave the sender right away. With a Check, the sender keeps control of the funds until you cash it, which is also why a Check can fail to cash.

### How a Check works

Every Check goes through the same stages:

* **The sender creates the Check.** It names you as the recipient and sets the most the sender agrees to pay.
* **You receive the Check.** It now waits for you on the XRP Ledger.
* **You cash the Check.** The XRP Ledger takes the funds from the sender and sends them to you.
* **The Check is removed.** Once it is cashed, it disappears from the XRP Ledger.

If the sender does not have enough funds when you cash the Check, the cash fails. The Check stays on the XRP Ledger, and you can try again later, for as long as it has not expired. Some Checks have an expiration date and some do not, and a Check without one stays until someone cancels it.

### Checks for XRP and for tokens

A Check can be written for XRP or for a token[^2], such as a stablecoin. The difference matters, since holding a token needs a [trust line](#user-content-fn-3)[^3]:

* **A Check for XRP: nothing to set up.** Cash it, and the XRP arrives.
* **A Check for a token: usually nothing to set up either.** Cashing it creates the trust line for you if you do not have one yet. That trust line adds to your reserve[^4], so your account needs enough XRP to cover it.
* **A token your own account issues: no trust line needed.** You can cash the Check as it is.

If a token Check still fails to cash, create a trust line to the token's issuer[^5] yourself and try again. [_How to create a trust line_](../tokens-trust-lines-and-nfts/how-to-create-a-trust-line.md) shows how. Keep in mind that the issuer controls its token: depending on its settings, the issuer can freeze the token or claw it back.

### Find a Check in Xaman

A Check that someone sends you shows up on the **Requests** tab of the **Events** screen.

1. Tap **Events** in the bottom navigation bar.
2. Tap the **Requests** tab.
3. Find the Check. From there you can cash it or cancel it.

When something new is waiting on **Requests**, a red dot with a number appears on **Events**. [_Events screen_](../using-the-xaman-app/understanding-the-settings-options/events-screen.md) explains the **Requests** tab and what else can appear there.

### Cash a Check

Open the Check on the **Requests** tab to cash it. You confirm how much to collect, in one of two ways:

* **An exact amount.** You enter how much to collect, up to the Check's maximum.
* **A flexible amount.** You enter the least you will accept, and the XRP Ledger delivers as much as it can, up to the maximum.

When you sign, the XRP Ledger tries to move the funds from the sender to you. If the sender has enough, the funds arrive and the Check is gone. If not, the cash fails, and the Check stays for you to try again.

### Why a cash can fail

A failed cash does not cost you the Check, and you can try again. Here are the common reasons, with the code you may see:

| What you may see                   | What it means                                                                                   | What to do                                                 |
| ---------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `tecPATH_PARTIAL` or `tecPATH_DRY` | There is no path to deliver the token to you. This usually means you cannot hold the token yet. | Create a trust line to the token's issuer, then try again. |
| `tecEXPIRED`                       | The Check has expired.                                                                          | It can no longer be cashed. Anyone can cancel it.          |
| `tecNO_PERMISSION`                 | You are not the recipient named on the Check.                                                   | Only the named recipient can cash this Check.              |
| The sender is low on funds         | The sender cannot pay the full amount right now.                                                | Wait and try again, or cash a smaller flexible amount.     |

A Check for a token with no holders and no visible backing is often a scam token. No trust line will make an empty token worth anything, so read _Stay safe with Checks_ before you act.

### Cancel a Check

A Check can be canceled at any time, and canceling removes it from the XRP Ledger without moving any funds. Who can cancel it depends on whether it has expired:

* **Before it expires:** only the sender or the recipient.
* **After it expires:** any account.

You can cancel a Check you received from the same **Requests** tab where you would cash it. That is useful when a Check reached you by mistake, or when it is a scam Check you do not want to keep.

### Stay safe with Checks

A Check is not money in your pocket until you cash it. Keep these points in mind:

* **Do not send anything to the person who sent you a Check.** A Check is a promise to pay you, not a request to pay them.
* **Watch for the advance fee pattern.** A stranger sends you a Check for an unusual or unknown token, then asks you to send XRP, pay a "fee", or release a payment so they can "claim" theirs. This is a common scam, so stop and check the token first.
* **Check the token before you cash.** If the token has no holders, no issuer you recognize, or no backing, treat the Check with strong suspicion.
* **When in doubt, ask.** Contact us through the Xaman Support xApp, and we can look at the Check and its token on the XRP Ledger before you act.

{% hint style="warning" %}
Scammers send Checks for unknown tokens, then ask you to send XRP or pay a fee to "claim" them. Anything you send is final and cannot be reversed. Never send funds to someone because they sent you a Check.
{% endhint %}

Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. If you already sent funds to someone, [_I've been scammed_](../scams-and-staying-safe/ive-been-scammed.md) walks you through what to do next.

### Frequently asked questions

**Do I need a trust line to cash a Check?**

For a Check written in XRP, no. For a Check written in a token, you must be able to hold that token, and cashing the Check usually creates the trust line for you. If the cash still fails, create a trust line to the token's issuer and try again.

**I cashed a Check and it failed. Can I try again?**

Yes. A failed cash does not remove the Check, so you can try again until the Check expires. If it keeps failing, check whether the sender has funds and whether your account can hold the token.

**Can I stop receiving Checks?**

Yes. An account setting can block incoming Checks. If you want to turn it on, contact us through the Xaman Support xApp, and we will walk you through it.

**What happens to a Check if I do nothing?**

If the Check has no expiration date, it stays on the XRP Ledger until the sender or you cancel it. If it has an expiration date, it expires and can no longer be cashed. Either way, it does not affect your other balances.

Not sure about a Check in your account? Tell us what you see before you act, and we will take a look.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [How to create a trust line](../tokens-trust-lines-and-nfts/how-to-create-a-trust-line.md)
* [Events screen](../using-the-xaman-app/understanding-the-settings-options/events-screen.md)
* [Reserves on the XRP Ledger](../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md)
* [I've been scammed](../scams-and-staying-safe/ive-been-scammed.md)
* [Spam on the XRP Ledger](../scams-and-staying-safe/spam-on-the-xrp-ledger.md)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^3]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^4]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.

[^5]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.
