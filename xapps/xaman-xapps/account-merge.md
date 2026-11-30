---
description: How to delete an account and move its XRP to another of your accounts
---

# Account merge

Account merge deletes an account from the [XRP Ledger (XRPL)](#user-content-fn-1)[^1] and sends its remaining XRP to another account in your Xaman. It is the tidy way to retire an account you no longer use, such as an old account, a test account, or a spare that only holds its reserve[^2]. A deleted account no longer needs that reserve, so most of the XRP comes back to you. The rest pays a special fee the XRP Ledger charges for deleting an account.

You can also delete an account on XRP Ledger Services, as [How to delete an XRPL account](../../your-accounts/importing-your-account/how-to-delete-an-xrpl-account.md) explains. The difference is where the XRP can go: Account merge only sends it to another account you have in Xaman, and you sign in with that account to choose it. That keeps your XRP with you, and it rules out the most common deletion mistake, sending the XRP to an exchange[^3] that does not credit it. This article covers what to clear from the account first, what the deletion costs, and each step in the xApp.

### Before you get started

* The account you want to delete, in Xaman with **Full access** or on a Xaman card.
* Another account of your own in Xaman, with **Full access** or on a Xaman card, to receive the XRP. It must already be activated[^4], and it cannot have the Require Destination Tag or Deposit Authorization setting turned on. Most accounts never turn these on.

### Clear the account first

The XRP Ledger only deletes an account that has nothing left tied to it, so that nothing in progress with other people disappears along with it. Account merge goes a step further, and asks for an account with nothing left on it at all. Check the account against this list, and clear anything that applies:

* **Tokens: send them away, then remove each trust line.** Send or sell every token[^5] balance, then remove its [trust line](#user-content-fn-6)[^6]. The same goes for any [Multi-Purpose Tokens (MPTs)](#user-content-fn-7)[^7] the account holds. [How to remove a Trust Line](../xrpl-services/token-trasher/how-to-remove-a-trust-line.md) explains how.
* **NFTs: sell, send, or burn every one.** The account cannot hold any NFTs[^8] when it is deleted. If it ever minted NFTs, each of those must be burned[^9] too, even ones that someone else owns now. See [How to Burn an NFT](../../tokens-trust-lines-and-nfts/nfts/nft-burn-process.md).
* **Escrows, Checks, and payment channels: finish or close them.** An open escrow[^10], Check[^11], or [payment channel](#user-content-fn-12)[^12] blocks the deletion. Finish or cancel the escrow, cash or cancel the Check, and close the payment channel. If an escrow or payment channel cannot be finished, canceled, or closed yet, you need to wait until it can. [How to release an escrow](../xrpl-services/escrow-creator/how-to-release-an-escrow.md) covers escrows.
* **Open offers and a signer list: remove them too.** The XRP Ledger would remove these along with the account, but Account merge's own error message names them, so clearing them first saves you a second try. Cancel any open offers on the decentralized exchange (DEX), and remove any signer list for multi-signing[^13].
* **A new account: wait about 15 minutes.** The XRP Ledger does not delete an account until about 15 minutes after it was activated. A similar short wait applies after an account mints NFTs.
* **Tokens this account issued: not while anyone holds them.** An account that issued a token, including an MPT, cannot be deleted while other accounts still hold that token.

To see everything the account still holds, tap **Reserved** under your XRP balance on the **Home** screen. Each item listed there holds part of your reserve, so the list works as a checklist. When it shows nothing but the base reserve, the account is ready.

### What deleting an account costs

Deleting an account costs 0.2 XRP (as of November 2026). It is the XRP Ledger's own fee for an account deletion, so you pay the same whichever app or service you use. The XRP Ledger can change it in the future, and the **Review transaction** screen always shows the current amount under **Transaction fee**. You receive the rest of the account's XRP, so an account that holds only its reserve returns most of it.

### Open Account merge

Tap **xApps** in the bottom navigation bar, tap the search icon, and search for Account merge. You can also open it straight from your phone with this link: [Open Account merge](https://xaman.app/detect/xapp:xumm.accountmerge) . Opening it from the account you want to delete saves a step, since Account merge starts with the account selected on your **Home** screen. You can still change it inside the xApp.

### Delete an account with Account merge

The example in this section deletes Universe, one of our test accounts, and sends its XRP to Stargate, another test account. They are not real accounts. Account merge works in three steps, shown down the left of the screen, and the steps below follow them. When it opens, it first lists what you need: the account you want to delete, and an account to receive its XRP. Tap **I'm ready, continue**.

<figure><img src="../../.gitbook/assets/account-merge-welcome@2x.png" alt="The Account merge welcome screen, listing the account to delete and a destination account as what you need" width="375"><figcaption><p>Check you have both accounts ready</p></figcaption></figure>

#### Step 1: Select the account to delete

Under **Step 1**, tap **Select account**, and the **Sign In** screen opens. **Sign As** starts with the account selected on your **Home** screen. If that is not the account you want to delete, tap the down arrow beside it, and select it under **My accounts**. Slide to accept, and confirm with your passcode or biometrics, or your Xaman card.

<figure><img src="../../.gitbook/assets/account-merge-sign-in@2x.png" alt="The Sign In screen for Account merge, with the account to delete under Sign As" width="375"><figcaption><p>Sign in with the account you want to delete</p></figcaption></figure>

If a **Signing** window asks which account to sign with, select the card you have with you, and tap **Sign**. Account merge then checks the account. If an **Oops** message appears, something on the account still blocks the deletion. Tap **OK**, then see the _If Account merge says Oops_ section below to find and remove it.

#### Step 2: Choose the account that receives the XRP

Under **Step 2**, tap **Next step**, and the **Sign In** screen opens again. This time, **Sign As** picks where the XRP goes. Tap the down arrow, and select the account that will receive the XRP. Slide to accept, and confirm the same way as before.

#### Step 3: Check and sign the deletion

Under **Step 3**, tap **Next step**, and the **Review transaction** screen opens. Check that **Type** shows **Delete Account**, and that **Sign with** shows the account you want to delete. Then check that **To** shows the account that will receive the XRP, since this is your last chance to catch a mistake. **Transaction fee** shows the deletion fee.

<figure><img src="../../.gitbook/assets/account-merge-review@2x.png" alt="The Review transaction screen for an account deletion, showing the account being deleted and the account receiving its XRP" width="375"><figcaption><p>Check the receiving account one last time</p></figcaption></figure>

When everything looks right, slide to accept. Xaman shows a **Danger** warning, explaining that the account will be deleted. Read it, then slide to continue, and confirm with your passcode or biometrics, or your Xaman card. On the **Submitted successfully** screen, tap **Close**.

When the deletion is validated[^14], Account merge ticks off all three steps and shows a green message saying your account has been deleted. The XRP is now in the receiving account. Switch to that account on the **Home** screen to check its new balance.

The deleted account stays in your list of accounts, and Xaman shows it as not activated, just like a brand-new account. Its **Events** list keeps a **Delete Account** entry for the deletion. Tap it to open **Transaction details**, which shows the XRP sent and, under **Transaction cost**, the deletion fee.

{% hint style="warning" %}
Deleting an account is permanent, and no one can undo it once it is validated. The XRP Ledger charges the deletion fee even when a deletion fails. Use the _Clear the account first_ section to make sure everything is removed from your account, and check the receiving account, before you slide to accept.
{% endhint %}

### If Account merge says Oops

The **Oops** message appears right after you sign in with the account you want to delete. Account merge checks the account at that point, and the message means it found something still on it. The message lists a few examples, such as pending escrows, offers, and signer lists, but it does not say which one your account has. Nothing has been deleted and no fee has been charged, so your XRP is safe.

<figure><img src="../../.gitbook/assets/account-merge-oops@2x.png" alt="Account merge&#x27;s Oops message, saying account objects prevent the account from being deleted" width="375"><figcaption><p>The Oops message means something is still on the account</p></figcaption></figure>

Trying again brings the same message back until whatever is blocking the deletion is gone. To find it, select the account you want to delete on the **Home** screen, and tap **Reserved** under your XRP balance. Every item listed there, apart from the base reserve, is something the account still owns. Clear each one using the list in the _Clear the account first_ section, then open Account merge again.

Two blockers cause the message far more often than anything else:

* **A trust line, even one with no balance:** it still counts until you remove it, even when the token shows a zero balance. [How to remove a Trust Line](../xrpl-services/token-trasher/how-to-remove-a-trust-line.md) explains how.
* **An NFT, including one the account minted:** the account cannot hold any NFTs, and every NFT it ever minted must be burned, even ones someone else owns now. [How to Burn an NFT](../../tokens-trust-lines-and-nfts/nfts/nft-burn-process.md) explains how.

If Account merge keeps showing **Oops**, and you cannot find what is blocking the deletion, we can look at it with you.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Keep the account secret, even after deletion

Deleting an account removes it from the XRP Ledger, but its address and its past transactions stay public. Anyone can still send XRP to that address, and enough XRP to cover the reserve brings the account back as a fresh account. To reach those funds, you need the same [account secret](#user-content-fn-15)[^15], or the same Xaman card. Keep it stored the way you always have, even once the account is gone.

If you no longer want to see the deleted account in Xaman, you can remove it. [How to remove an account from Xaman](../../your-accounts/importing-your-account/how-to-remove-an-account-from-xaman.md) explains how. Removing it deletes the account secret from Xaman on this phone, so check that your own backup is in a safe place first.

### Frequently asked questions

**I removed my account from Xaman. Why did I not get my reserve back?**

Removing an account from Xaman is not the same as deleting it from the XRP Ledger. Removing it from Xaman deletes the account secret from the app, but the account stays on the XRP Ledger with all of its XRP, including the reserve. To get the reserve back, add the account to Xaman again with its account secret, then delete it with Account merge.

**Can I send the XRP to my exchange account?**

No. Account merge only sends the XRP to an account you sign in with in Xaman, and that is on purpose. Many exchanges do not credit XRP that arrives from an account deletion, and getting it back then depends entirely on the exchange. Delete the account into one of your own accounts first, then send the XRP to your exchange as a normal payment, with your [Destination Tag](#user-content-fn-16)[^16].

**I removed all my NFTs, but I still cannot delete my account. Why?**

If the account ever minted NFTs, every NFT it minted must be burned before the account can be deleted, even NFTs that other people own now. This is a rule of the XRP Ledger, and neither Xaman nor Account merge can work around it. The current owners would need to burn them, so the account may have to stay. If you minted recently, a short wait applies too, so try again after about 15 minutes.

### See also

* [How to delete an XRPL account](../../your-accounts/importing-your-account/how-to-delete-an-xrpl-account.md)
* [Reserves on the XRP Ledger](../../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md)
* [How to remove a Trust Line](../xrpl-services/token-trasher/how-to-remove-a-trust-line.md)
* [How to Burn an NFT](../../tokens-trust-lines-and-nfts/nfts/nft-burn-process.md)
* [How to remove an account from Xaman](../../your-accounts/importing-your-account/how-to-remove-an-account-from-xaman.md)
* [Xaman xApps](./)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.

[^3]: A company that holds crypto for its customers, the way a bank holds money. You do not hold the keys to funds kept there.

[^4]: Sending an account its first XRP, enough to cover its reserve. Until then, the account does not exist on the XRP Ledger.

[^5]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^6]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^7]: A newer kind of XRP Ledger token, with settings its issuer fixes when it is created.

[^8]: A unique digital item on the XRP Ledger, such as artwork or a ticket. Each one is one of a kind.

[^9]: Permanently destroying an NFT, so it no longer exists.

[^10]: XRP or tokens locked on the XRP Ledger until a set time or condition, then released to a chosen account.

[^11]: A promise of payment on the XRP Ledger. The funds move only when the receiver cashes it.

[^12]: A way to send many small XRP payments quickly, settling them on the XRP Ledger together later.

[^13]: A setup where several keys must sign together before a transaction goes through.

[^14]: Confirmed by the XRP Ledger. A validated transaction is permanent and cannot be reversed.

[^15]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^16]: A number that tells an exchange which customer a payment is for. Copy it exactly from the exchange's deposit page.
